Al migrar una BD, se creo un archivo .ps1 principal que ejecuta los archivos .ps1 de las dos fases y la creación de la BD. Este archivo es ejecutado por un archivo de tipo .bat.

<img width="160" height="80" alt="image" src="https://github.com/user-attachments/assets/5bfefc65-95dc-4357-8b48-68d1a6244d6b" />


## Solución a error de conexiones viejas activas al crear el .ps1 principal para migrar todas las fases de BD especifica que utilizaba paquetes de tipo .dtsx

Mensaje del error en consola

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/6678f84d-e4f4-4ec2-b271-ca955cc34e1b" />

# Cierre de conexiones a bases de datos durante el proceso de migración

## 1. Objetivo

Garantizar la liberación de las conexiones abiertas a las bases de datos una vez finalizada la carga de información del proceso de migración, con el propósito de permitir la ejecución de operaciones administrativas que requieren acceso exclusivo, tales como:

* Cambiar el estado de una base de datos.
* Renombrar una base de datos.
* Modificar las rutas de los archivos físicos.
* Renombrar los archivos físicos asociados a una base de datos.

Para realizar el cierre de las conexiones restantes, se utiliza la herramienta <code>sqlcmd.exe</code>, mediante la ejecución de una consulta SQL desde PowerShell.

## 2. Justificación de la implementación

Durante la ejecución del proceso de migración se utilizan diferentes comandos del módulo <code>dbatools</code> para realizar operaciones de consulta, inserción, actualización y copia de información entre bases de datos.

```powershell
    #Ejecucion de F1 de migracion
    #Creacion de base de datos
    #Ejecucion de F2 de migracion

    $archivos = @(
        '3 BD- MIG - F1.ps1'
        '3 BD- BD.ps1'
        '3 BD- MIG - F2.ps1'
    )

    foreach ($nombreArchivo in $archivos) {
        # Ejecuta el archivo .ps1 y espera a que termine
        .(Join-Path -Path $PSScriptRoot -ChildPath $nombreArchivo) 
    }
```

Una vez finalizadas estas operaciones, se identificó que algunas de las conexiones generadas durante el proceso permanecían abiertas en SQL Server, incluso después de ejecutar las siguientes instrucciones:

Instrucción | Funcionalidad
-- | --
ConnectionContext.Disconnect() | Desconecta la conexión asociada a un objeto específico.
Get-DbaConnectedInstance | Obtiene las instancias conectadas que administra dbatools.
Disconnect-DbaInstance | Desconecta las instancias proporcionadas.
Clear-DbaConnectionPool | Limpia los pools de conexiones correspondientes.
Remove-Variable | Elimina las variables de PowerShell, pero no garantiza el cierre de las conexiones asociadas.

Al consultar las sesiones existentes en SQL Server, se identificaron conexiones correspondientes al módulo `dbatools` en estado `sleeping`.
El estado `sleeping` indica que una sesión permanece abierta, aunque en ese momento no se encuentre ejecutando ninguna instrucción SQL.
Como consecuencia, al intentar modificar el estado o el nombre de la base de datos, SQL Server generaba los siguientes errores:

| Código de error | Descripción |
|---|---|
| 5070 | No es posible cambiar el estado de la base de datos mientras otros usuarios la están utilizando. |
| 5069 | No fue posible ejecutar la instrucción `ALTER DATABASE`. |
| 5030 | No fue posible obtener acceso exclusivo a la base de datos para realizar la operación solicitada. |

Debido a que las instrucciones de desconexión utilizadas inicialmente no garantizaban la liberación de todas las sesiones, fue necesario implementar un mecanismo adicional que permitiera cerrar directamente las conexiones restantes desde SQL Server.

## 3. Identificación de conexiones abiertas

Para identificar las sesiones que mantienen como contexto la base de datos que se desea modificar, se puede ejecutar la siguiente consulta desde la base de datos `master`:

```sql
USE master;

SELECT
    s.session_id,
    s.login_name,
    s.host_name,
    s.program_name,
    s.status,
    DB_NAME(s.database_id) AS BaseDatos
FROM sys.dm_exec_sessions s
WHERE s.database_id = DB_ID('AUT');
```

La vista de administración dinámica `sys.dm_exec_sessions` permite obtener información sobre las sesiones existentes en la instancia de SQL Server.

| Columna | Descripción |
|---|---|
| `session_id` | Identificador de la sesión. |
| `login_name` | Usuario utilizado para establecer la conexión. |
| `host_name` | Nombre del equipo desde el cual se estableció la conexión. |
| `program_name` | Aplicación o herramienta que generó la conexión. |
| `status` | Estado actual de la sesión. |
| `database_id` | Identificador de la base de datos que constituye el contexto actual de la sesión. |

Entre los estados que se pueden identificar se encuentran:

| Estado | Descripción |
|---|---|
| `running` | La sesión se encuentra ejecutando una o más solicitudes. |
| `sleeping` | La sesión permanece abierta, pero no se encuentra ejecutando solicitudes. |
| `dormant` | La sesión se encuentra restablecida debido a la reutilización de conexiones y está en estado de inicio de sesión previo. |
| `preconnect` | La sesión se encuentra en el proceso de clasificación de Resource Governor. |

La visualización de sesiones pertenecientes a otros usuarios requiere contar con los permisos correspondientes en SQL Server.

## 4. Implementación del cierre de conexiones

Una vez finalizada la ejecución de los scripts correspondientes a la migración, y antes de ejecutar el script encargado de ajustar el nombre de la base de datos, se incorpora el siguiente bloque de código:

```powershell
# Cierra las conexiones abiertas a la base de datos.
Write-Host "Cerrando conexiones a la base de datos $bdNombreAUT..."

& sqlcmd.exe `
    -S $servidor `
    -d master `
    -E `
    -Q "
        DECLARE @SQL NVARCHAR(MAX) = N'';

        SELECT @SQL = @SQL +
            N'KILL ' + CAST(session_id AS NVARCHAR(10)) + N';'
        FROM sys.dm_exec_sessions
        WHERE database_id = DB_ID('$bdNombreAUT')
            AND session_id <> @@SPID
            AND is_user_process = 1;

        IF @SQL <> N''
            EXEC sp_executesql @SQL;
    " `
    -b

if ($LASTEXITCODE -ne 0) {
    throw "No fue posible cerrar las conexiones a la base de datos '$bdNombreAUT'."
}
```

Este bloque permite identificar las sesiones de usuario cuyo contexto actual corresponde a la base de datos indicada y generar dinámicamente las instrucciones necesarias para finalizarlas.

### 4.1. Declaración de la variable SQL

```sql
DECLARE @SQL NVARCHAR(MAX) = N'';
```

Se declara una variable de tipo `NVARCHAR(MAX)` que permite almacenar las instrucciones SQL que serán generadas dinámicamente.

### 4.2. Generación de las instrucciones KILL

```sql
SELECT @SQL = @SQL +
    N'KILL ' + CAST(session_id AS NVARCHAR(10)) + N';'
FROM sys.dm_exec_sessions
WHERE database_id = DB_ID('$bdNombreAUT')
    AND session_id <> @@SPID
    AND is_user_process = 1;
```

Se consultan las sesiones existentes en SQL Server y se genera una instrucción `KILL` por cada sesión que cumpla con las condiciones establecidas.
La instrucción `KILL` permite finalizar una sesión de SQL Server mediante su identificador.
Las condiciones utilizadas son las siguientes:

| Condición | Descripción |
|---|---|
| `database_id = DB_ID('$bdNombreAUT')` | Identifica las sesiones cuyo contexto actual corresponde a la base de datos indicada. |
| `session_id <> @@SPID` | Excluye la sesión desde la cual se está ejecutando la consulta, evitando que esta intente finalizarse a sí misma. |
| `is_user_process = 1` | Considera únicamente las sesiones de usuario, excluyendo los procesos internos de SQL Server. |

Por ejemplo, si se identifican las sesiones 85, 87 y 91, la variable `@SQL` contendrá las siguientes instrucciones:

```sql
KILL 85;
KILL 87;
KILL 91;
```

### 4.3. Ejecución de las instrucciones generadas

```sql
IF @SQL <> N''
    EXEC sp_executesql @SQL;
```

Se verifica que la variable `@SQL` contenga instrucciones antes de proceder con su ejecución.
En caso de que no existan sesiones que cumplan con las condiciones establecidas, no se ejecutará ninguna instrucción `KILL`.
El procedimiento almacenado del sistema `sp_executesql` permite ejecutar las instrucciones SQL generadas dinámicamente.

### 4.4. Validación del resultado de la ejecución

```powershell
if ($LASTEXITCODE -ne 0) {
    throw "No fue posible cerrar las conexiones a la base de datos '$bdNombreAUT'."
}
```

La variable automática `$LASTEXITCODE` de PowerShell almacena el código de salida del último programa nativo ejecutado.

| Valor | Descripción |
|---|---|
| `0` | El ejecutable finalizó sin reportar errores mediante su código de salida. |
| Diferente de `0` | El ejecutable reportó un error durante su ejecución. |

En caso de que se presente un error, se genera una excepción mediante la instrucción `throw`, lo que permite cancelar el proceso de migración y evitar que se continúe con el ajuste del nombre de la base de datos.

### 4.5. Flujo de ejecución
<img width="511" height="395" alt="image" src="https://github.com/user-attachments/assets/b682481a-37d8-494a-94ec-b6367ff0f59c" />

## 5. Herramienta SQLCMD

### 5.1. ¿Qué es SQLCMD?

`sqlcmd.exe` es una herramienta de línea de comandos proporcionada por Microsoft que permite establecer conexiones con instancias de SQL Server y ejecutar instrucciones SQL sin necesidad de utilizar una interfaz gráfica, como SQL Server Management Studio (SSMS).

Entre sus principales funcionalidades se encuentran:

- Ejecutar consultas SQL.
- Ejecutar procedimientos almacenados.
- Ejecutar archivos con extensión `.sql`.
- Enviar parámetros a scripts SQL.
- Realizar operaciones administrativas sobre bases de datos.
- Automatizar procesos mediante scripts.
- Obtener códigos de salida que permiten identificar errores durante la ejecución.

En el proceso de migración, esta herramienta se ejecuta desde PowerShell mediante el operador de llamada `&`.

```powershell
& sqlcmd.exe
```

El operador `&` permite invocar comandos, scripts o programas ejecutables desde PowerShell.

### 5.2. Significado de los parámetros utilizados

| Parámetro | Significado | Descripción |
|---|---|---|
| `-S` | Server | Especifica la instancia de SQL Server a la cual se establece la conexión. |
| `-d` | Database | Especifica la base de datos inicial desde la cual se ejecutan las instrucciones. |
| `-E` | Trusted Connection | Utiliza la autenticación integrada de Windows. |
| `-Q` | Query | Ejecuta la consulta SQL indicada y finaliza la ejecución de SQLCMD. |
| `-q` | Query | Ejecuta la consulta SQL indicada y mantiene abierta la sesión interactiva de SQLCMD. |
| `-b` | Abort on Error | Permite finalizar la ejecución con un código de error cuando se presentan errores SQL con una severidad superior a 10, de forma predeterminada. |
| `-i` | Input File | Especifica la ruta del archivo `.sql` que se desea ejecutar. |
| `-v` | Variables | Permite asignar valores a las variables utilizadas dentro de los scripts SQLCMD. |
| `-s` | Column Separator | Especifica el carácter utilizado como separador de columnas en los resultados. |
| `-?` | Help | Muestra los parámetros disponibles en la versión instalada de SQLCMD. |

Para el cierre de conexiones se utiliza el parámetro `-d master`, debido a que la operación debe realizarse desde una base de datos diferente de aquella cuyas sesiones se desean finalizar.

Asimismo, se utiliza `-Q` en lugar de `-q`, ya que se requiere que SQLCMD finalice su ejecución una vez procesadas las instrucciones SQL.

### 5.3. Manejo de errores mediante el parámetro -b

El parámetro `-b` permite que SQLCMD devuelva un código de salida diferente de cero cuando se presentan determinados errores durante la ejecución de las instrucciones SQL.

Este parámetro se utiliza en conjunto con la variable `$LASTEXITCODE` de PowerShell.

```powershell
& sqlcmd.exe `
    -S $servidor `
    -d master `
    -E `
    -Q "SELECT * FROM sys.databases" `
    -b

if ($LASTEXITCODE -ne 0) {
    throw "No fue posible ejecutar la consulta."
}
```

Sin este parámetro, determinados errores SQL podrían no reflejarse en el código de salida del ejecutable, provocando que el proceso de migración continúe a pesar de haberse presentado un error.

Es importante considerar que el parámetro `-b` no realiza automáticamente la reversión de las operaciones ejecutadas anteriormente. Asimismo, las instrucciones posteriores que pertenezcan al mismo lote SQL podrían ejecutarse antes de que SQLCMD finalice, dependiendo del tipo de error presentado.

### 5.4. Uso de parámetros abreviados

SQLCMD es una herramienta de línea de comandos que cuenta con sus propios parámetros definidos por Microsoft, principalmente mediante letras individuales.

A diferencia de los comandos diseñados específicamente para PowerShell, los parámetros tradicionales de SQLCMD no pueden sustituirse libremente por palabras completas, debido a que estas no se reconocen necesariamente como parámetros equivalentes.

| Parámetro válido | Parámetro no equivalente en la sintaxis tradicional |
|---|---|
| `-S` | `-Server` |
| `-d` | `-Database` |
| `-E` | `-TrustedConnection` |
| `-Q` | `-Query` |
| `-b` | `-AbortOnError` |
| `-i` | `-InputFile` |
| `-v` | `-Variables` |

El uso de parámetros abreviados responde a las convenciones tradicionales de diseño de las herramientas de línea de comandos.

Adicionalmente, SQLCMD distingue entre letras mayúsculas y minúsculas, lo que permite asignar diferentes funcionalidades a una misma letra.

Por ejemplo:

| Parámetro | Funcionalidad |
|---|---|
| `-Q` | Ejecuta una consulta y finaliza la sesión. |
| `-q` | Ejecuta una consulta y mantiene abierta la sesión interactiva. |
| `-S` | Especifica la instancia de SQL Server. |
| `-s` | Especifica el separador de columnas. |

Para consultar los parámetros admitidos por la versión instalada, se puede ejecutar el siguiente comando:

```powershell
sqlcmd.exe -?
```

Existen diferentes implementaciones de SQLCMD, por lo que los parámetros adicionales disponibles pueden variar según la versión utilizada.

## 6. Módulo dbatools

### 6.1. ¿Qué es dbatools?

`dbatools` es un módulo de PowerShell de código abierto, desarrollado y mantenido por la comunidad, que proporciona comandos especializados para la administración y automatización de operaciones relacionadas con SQL Server.

Este módulo facilita la ejecución de tareas administrativas y de migración sin necesidad de desarrollar manualmente todas las instrucciones SQL o utilizar herramientas gráficas.

Entre sus principales funcionalidades se encuentran:

- Establecer conexiones con instancias de SQL Server.
- Ejecutar consultas y procedimientos almacenados.
- Importar información desde archivos CSV.
- Copiar información entre bases de datos.
- Realizar respaldos y restauraciones.
- Administrar usuarios y permisos.
- Automatizar tareas de administración de bases de datos.

Algunos de los comandos utilizados durante el proceso de migración son:

| Comando | Funcionalidad |
|---|---|
| `Connect-DbaInstance` | Establece una conexión con una instancia de SQL Server. |
| `Invoke-DbaQuery` | Ejecuta consultas SQL y procedimientos almacenados. |
| `Import-DbaCsv` | Importa información desde archivos CSV hacia tablas de SQL Server. |
| `Copy-DbaDbTableData` | Copia información entre tablas de bases de datos. |
| `Get-DbaConnectedInstance` | Obtiene las instancias conectadas que administra el módulo. |
| `Disconnect-DbaInstance` | Desconecta las instancias proporcionadas. |
| `Clear-DbaConnectionPool` | Limpia los pools de conexiones correspondientes. |

### 6.2. Comando Invoke-DbaQuery

El comando `Invoke-DbaQuery` permite ejecutar instrucciones SQL desde PowerShell utilizando las funcionalidades proporcionadas por el módulo `dbatools`.

A diferencia de SQLCMD, este comando sigue las convenciones de nomenclatura de parámetros de PowerShell, las cuales permiten utilizar nombres más descriptivos.

Por ejemplo:

```powershell
Invoke-DbaQuery `
    -SqlInstance $servidor `
    -Database master `
    -Query "SELECT * FROM sys.databases" `
    -EnableException
```

| Parámetro | Descripción |
|---|---|
| `-SqlInstance` | Especifica la instancia de SQL Server. |
| `-Database` | Especifica la base de datos desde la cual se ejecuta la consulta. |
| `-Query` | Contiene las instrucciones SQL que se desean ejecutar. |
| `-EnableException` | Permite que los errores sean propagados como excepciones para su manejo mediante bloques `try/catch`. |

La utilización de nombres descriptivos facilita la lectura, comprensión y mantenimiento del código.

## 7. Diferencias entre SQLCMD e Invoke-DbaQuery

Ambas herramientas permiten ejecutar instrucciones SQL desde PowerShell. Sin embargo, presentan diferencias relacionadas con su implementación, administración de conexiones, manejo de errores y procesamiento de resultados.

| Característica | `sqlcmd.exe` | `Invoke-DbaQuery` |
|---|---|---|
| Tipo de herramienta | Programa ejecutable independiente. | Comando del módulo dbatools. |
| Desarrollo | Microsoft. | Comunidad de código abierto. |
| Dependencia de dbatools | No requiere el módulo. | Requiere el módulo. |
| Administración de conexiones | Independiente del proceso de PowerShell que lo invoca. | Administrada mediante objetos de conexión y pools. |
| Reutilización de conexiones | No comparte conexiones entre ejecuciones independientes del ejecutable. | Puede reutilizar conexiones. |
| Cierre de conexión | Al finalizar el proceso con `-Q`. | Depende de la administración de la conexión y de su pool. |
| Manejo de errores | Parámetro `-b` y variable `$LASTEXITCODE`. | Parámetro `-EnableException` y bloques `try/catch`. |
| Nomenclatura de parámetros | Principalmente letras individuales en su sintaxis tradicional. | Nombres descriptivos. |
| Distinción entre mayúsculas y minúsculas en parámetros | Sí. | Generalmente no. |
| Ejecución de archivos SQLCMD | Soporte nativo. | No necesariamente admite todas las directivas específicas de SQLCMD. |
| Procesamiento de resultados | Principalmente texto. | Objetos de PowerShell. |
| Integración con PowerShell | Mediante la ejecución de un programa externo. | Integración directa con PowerShell. |

### 7.1. Ejemplo de ejecución mediante SQLCMD

```powershell
& sqlcmd.exe `
    -S $servidor `
    -d master `
    -E `
    -Q "SELECT * FROM sys.databases" `
    -b
```

### 7.2. Ejemplo de ejecución mediante Invoke-DbaQuery

```powershell
Invoke-DbaQuery `
    -SqlInstance $servidor `
    -Database master `
    -Query "SELECT * FROM sys.databases" `
    -EnableException
```

Ambos ejemplos permiten ejecutar la misma consulta SQL. La diferencia se encuentra principalmente en la forma en que se establece y administra la conexión, se procesan los resultados y se manejan los errores.

## 8. Ventajas de utilizar SQLCMD para el cierre de conexiones

En el proceso de migración se determinó utilizar SQLCMD para finalizar las conexiones restantes, debido a que las sesiones que permanecían abiertas habían sido generadas, principalmente, mediante el módulo `dbatools`.

Aunque es posible ejecutar las instrucciones `KILL` mediante `Invoke-DbaQuery`, esto implicaría utilizar nuevamente el módulo encargado de administrar las conexiones que se desean liberar.

La utilización de SQLCMD permite separar la operación de cierre de conexiones de la administración de conexiones realizada por `dbatools`.

### 8.1. Administración de conexiones mediante Invoke-DbaQuery

```mermaid
flowchart TD
    A[PowerShell] --> B[Módulo dbatools]
    B --> C[Administración de conexiones]
    C --> D[SQL Server]
    D --> E[Finalización de la consulta]
    E --> F[La conexión puede permanecer disponible para su reutilización]
```

Al ejecutar una consulta mediante `Invoke-DbaQuery`, la conexión puede ser administrada mediante mecanismos de reutilización de conexiones, dependiendo de la configuración y del objeto de conexión utilizado.

Este comportamiento resulta beneficioso cuando se requiere ejecutar múltiples operaciones consecutivas, ya que permite reducir la necesidad de establecer nuevas conexiones.

Sin embargo, puede representar una dificultad cuando se requiere garantizar que no permanezcan sesiones abiertas a una base de datos.

### 8.2. Administración de conexiones mediante SQLCMD

```mermaid
flowchart TD
    A[PowerShell] --> B[Ejecución de sqlcmd.exe]
    B --> C[Proceso independiente]
    C --> D[Conexión a SQL Server desde master]
    D --> E[Ejecución de instrucciones KILL]
    E --> F[Finalización del ejecutable]
    F --> G[Cierre de su propia conexión]
```

Al ejecutar SQLCMD mediante el parámetro `-Q`, se inicia un proceso independiente que establece su propia conexión con SQL Server, ejecuta las instrucciones correspondientes y finaliza.

Una vez finalizado el ejecutable, se cierra la conexión establecida por dicho proceso.

Entre las ventajas de utilizar SQLCMD para esta operación se encuentran:

- Independencia de las conexiones administradas por dbatools.
- Cierre de su propia conexión al finalizar la ejecución.
- Ejecución de las instrucciones desde la base de datos `master`.
- Identificación de errores mediante el código de salida del ejecutable.
- Integración con los scripts SQL utilizados para las operaciones administrativas posteriores.

La finalización de las conexiones existentes se realiza mediante las instrucciones `KILL`, no por el simple hecho de utilizar SQLCMD.

## 9. Uso de las herramientas dentro del proceso de migración

La selección de la herramienta se realiza de acuerdo con las características y necesidades de cada operación.

No se considera necesario sustituir todos los comandos de `dbatools` por SQLCMD, debido a que ambas herramientas proporcionan funcionalidades que resultan beneficiosas en diferentes etapas del proceso.

| Operación | Herramienta utilizada o recomendada |
|---|---|
| Establecer conexiones con SQL Server. | `Connect-DbaInstance` |
| Importar archivos CSV. | `Import-DbaCsv` |
| Ejecutar procedimientos almacenados. | `Invoke-DbaQuery` |
| Consultar registros. | `Invoke-DbaQuery` |
| Insertar registros. | `Invoke-DbaQuery` |
| Actualizar registros. | `Invoke-DbaQuery` |
| Copiar información entre bases de datos. | `Copy-DbaDbTableData` |
| Liberar las conexiones administradas por dbatools. | `Disconnect-DbaInstance` |
| Limpiar los pools de conexiones. | `Clear-DbaConnectionPool` |
| Finalizar las sesiones restantes de la migración. | `sqlcmd.exe` |
| Eliminar bases de datos mediante scripts SQL. | `sqlcmd.exe` |
| Renombrar bases de datos mediante scripts SQL. | `sqlcmd.exe` |
| Ejecutar scripts SQL que utilizan variables de SQLCMD. | `sqlcmd.exe` |

### 9.1. Secuencia de ejecución del proceso

```mermaid
flowchart TD
    A[Eliminación de bases de datos anteriores] --> B[Fase 1 - Migración de información hacia MIG]
    B --> C[Creación de la base de datos destino]
    C --> D[Fase 2 - Migración de información hacia AUT]
    D --> E[Liberación de conexiones de dbatools]
    E --> F[Limpieza de pools de conexiones]
    F --> G[Cierre de sesiones restantes mediante SQLCMD]
    G --> H[Ajuste del nombre de la base de datos]
    H --> I[Finalización del proceso de migración]
```

## 10. Consideraciones técnicas

Antes de ejecutar el cierre de conexiones, se deben considerar los siguientes aspectos:

- La carga de información debe haber finalizado correctamente.
- Las transacciones correspondientes a la migración deben encontrarse confirmadas.
- La consulta debe ejecutarse desde la base de datos `master`.
- Se debe contar con los permisos necesarios para consultar y finalizar las sesiones de otros usuarios.
- La instrucción `KILL` finaliza las sesiones y revierte las transacciones que no hayan sido confirmadas.
- La reversión de transacciones pendientes puede requerir tiempo adicional.
- El filtro utilizado identifica sesiones cuyo contexto actual corresponde a la base de datos indicada, pero no necesariamente todas las sesiones que mantienen bloqueos o transacciones relacionadas con ella.
- El cierre de las sesiones existentes no impide que otras aplicaciones o usuarios establezcan nuevas conexiones posteriormente.
- Se debe garantizar el acceso exclusivo a la base de datos antes de ejecutar operaciones que modifiquen su estado, nombre o archivos físicos.
- Si se requiere colocar la base de datos fuera de línea, se puede considerar la instrucción `SET OFFLINE WITH ROLLBACK IMMEDIATE`, siempre que se cuente con autorización para desconectar las sesiones existentes y revertir sus transacciones pendientes.

Adicionalmente, si ocurre un error durante la modificación de las rutas de los archivos físicos, se debe verificar que las rutas registradas en el catálogo de SQL Server coincidan con la ubicación real de los archivos antes de volver a ejecutar el proceso.

## 11. Conclusión

La implementación del cierre de conexiones mediante SQLCMD surge como una medida adicional para finalizar las sesiones que permanecen abiertas después de ejecutar las operaciones de migración mediante el módulo `dbatools`.

La utilización de SQLCMD permite realizar esta operación mediante un proceso independiente, evitando depender nuevamente de los mecanismos de administración de conexiones de `dbatools`.

Por otra parte, se mantienen los comandos de `dbatools` para las operaciones de importación, consulta, validación, actualización y copia de información, aprovechando las funcionalidades que proporciona dicho módulo.

Si bien ambas herramientas permiten ejecutar las instrucciones necesarias para finalizar las sesiones, la utilización de SQLCMD en esta etapa facilita la separación de responsabilidades y el control del ciclo de vida de la conexión utilizada para realizar el cierre.

No obstante, ninguna de las dos herramientas garantiza por sí sola que no se establezcan nuevas conexiones. Por lo tanto, las operaciones administrativas posteriores deben contemplar los mecanismos necesarios para obtener acceso exclusivo a la base de datos.

## 12. Referencias

- [Microsoft Learn - Utilidad sqlcmd](https://learn.microsoft.com/es-es/sql/tools/sqlcmd/sqlcmd-utility)
- [Microsoft Learn - KILL (Transact-SQL)](https://learn.microsoft.com/es-es/sql/t-sql/language-elements/kill-transact-sql)
- [Microsoft Learn - sys.dm_exec_sessions](https://learn.microsoft.com/es-es/sql/relational-databases/system-dynamic-management-views/sys-dm-exec-sessions-transact-sql)
- [Microsoft Learn - sp_executesql](https://learn.microsoft.com/es-es/sql/relational-databases/system-stored-procedures/sp-executesql-transact-sql)
- [Microsoft Learn - Variables automáticas de PowerShell](https://learn.microsoft.com/es-es/powershell/module/microsoft.powershell.core/about/about_automatic_variables)
- [Documentación oficial de dbatools](https://dbatools.io/)
- [Documentación de Invoke-DbaQuery](https://docs.dbatools.io/Invoke-DbaQuery)
- [Repositorio de dbatools en GitHub](https://github.com/dataplat/dbatools)



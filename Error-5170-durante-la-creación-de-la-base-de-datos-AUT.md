## 1. Descripción del error

Durante la ejecución del proceso de migración, específicamente en la creación de la base de datos `AUT`, se presenta el siguiente error:

```text
Msg 5170
Cannot create file because it already exists.
Change the file path or the file name, and retry the operation.
```

<img width="1000" height="200" alt="image" src="https://github.com/user-attachments/assets/8b50d7b2-b48f-4014-9e06-d82fa34c9ddd" />


El script `AUT - Modelo.sql` realiza la creación de la base de datos utilizando rutas y nombres predefinidos para sus archivos físicos:

| Archivo | Tipo |
| --- | --- |
| `AUT_PRIMARY.mdf` | Archivo de datos principal. |
| `AUT_LOG.ldf` | Archivo de registro de transacciones. |
| `AUT_PRIMARY_IDX.mdf` | Archivo de datos destinado a índices. |

Estos archivos se encuentran en el directorio de datos de SQL Server:

```text
C:\Program Files\Microsoft SQL Server\MSSQL16.SQLSERVER\MSSQL\DATA\
```

SQL Server no permite crear un archivo de datos o de registro de transacciones cuando ya existe un archivo físico con el mismo nombre en la ruta especificada.
Por lo tanto, la existencia de estos archivos impide la creación de la base de datos y, como consecuencia, la continuidad del proceso de migración.

## 2. Causa raíz

El origen del problema se encuentra en las ejecuciones fallidas del siguiente script:

```text
...\Script Base Datos Ajustar Nombre.sql
```

Este script tiene como finalidad ajustar el nombre de la base de datos resultante del proceso de migración, así como los nombres de sus archivos físicos.
Durante las ejecuciones fallidas se presentó la siguiente secuencia de eventos.

### 2.1. Inconsistencia entre el catálogo y los archivos físicos

Como resultado de las operaciones anteriores, se generó una inconsistencia entre las rutas registradas en el catálogo de SQL Server y los archivos existentes físicamente en el servidor.

| Archivo registrado en el catálogo | Archivo existente en disco |
| --- | --- |
| `D796E139E9624F32B1E7B4C7E4FF462C_PRIMARY.mdf` | `AUT_PRIMARY.mdf` |
| `D796E139E9624F32B1E7B4C7E4FF462C_LOG.ldf` | `AUT_LOG.ldf` |
| `D796E139E9624F32B1E7B4C7E4FF462C_PRIMARY_IDX.mdf` | `AUT_PRIMARY_IDX.mdf` |

Las rutas registradas en el catálogo fueron modificadas correctamente; sin embargo, los archivos físicos conservaron sus nombres originales debido a que no fue posible realizar su movimiento.

## 3. Generación de archivos físicos huérfanos

Al iniciar una nueva ejecución del proceso de migración, se realiza la eliminación de las bases de datos utilizadas en ejecuciones anteriores mediante la instrucción `DROP DATABASE`.
Sin embargo, debido a la inconsistencia generada durante la ejecución anterior, SQL Server tenía registradas las rutas correspondientes a los archivos con nombres GUID.
En condiciones normales, `DROP DATABASE` elimina la base de datos y sus archivos físicos asociados, sujeto al estado de la base de datos y de sus archivos.
En este caso, las rutas registradas no correspondían a los archivos físicos originales.
Como consecuencia, los siguientes archivos permanecieron en el directorio de datos de SQL Server:

```text
AUT_PRIMARY.mdf
AUT_LOG.ldf
AUT_PRIMARY_IDX.mdf
```

Estos archivos quedaron huérfanos, es decir, permanecieron físicamente en el servidor sin estar asociados a una base de datos registrada en SQL Server.
Posteriormente, al ejecutar nuevamente el script `AUT - Modelo.sql`, SQL Server intentó crear archivos con esos mismos nombres, generando el error 5170.

## 4. Persistencia del error después de reiniciar el servidor

El reinicio del sistema operativo o del servicio de SQL Server no elimina automáticamente los archivos físicos de bases de datos que hayan quedado huérfanos.
Por esta razón, aunque se reinicie el servidor, los archivos originales permanecen en el directorio de datos.
Cuando se ejecuta nuevamente el script de creación de la base de datos, SQL Server detecta que los archivos físicos ya existen y vuelve a generar el error 5170.
Por lo tanto, el reinicio del servidor no constituye una solución para este problema.

## 5. Verificación de los archivos físicos

Para consultar las rutas de los archivos registrados en el catálogo de SQL Server, se puede ejecutar la siguiente consulta desde la base de datos `master`:

```sql
USE master;

SELECT
    DB_NAME(database_id) AS BaseDatos,
    name AS NombreLogico,
    physical_name AS RutaFisica,
    state_desc AS Estado
FROM sys.master_files
ORDER BY BaseDatos, NombreLogico;
```

El resultado debe compararse con los archivos existentes físicamente en el directorio de datos de SQL Server.
Esta verificación permite identificar posibles inconsistencias entre las rutas registradas y los archivos existentes en disco.
Antes de eliminar cualquier archivo físico, se debe verificar que:

- No se encuentre asociado a una base de datos registrada.
- No esté siendo utilizado por SQL Server u otro proceso.
- No contenga información que deba conservarse o recuperarse.
- Se cuente con la autorización correspondiente para realizar su eliminación.

Como solución se poseído a eliminar los archivos y a volver a ejecutar el .bat

## 6. Conclusión

El error 5170 se origina por la existencia de archivos físicos que permanecieron en el servidor como consecuencia de ejecuciones fallidas del script encargado de ajustar el nombre de la base de datos.
La modificación de las rutas en el catálogo de SQL Server, seguida de los errores al colocar la base de datos fuera de línea y mover sus archivos físicos, generó una inconsistencia entre el catálogo y el sistema de archivos.
Como consecuencia, los archivos originales permanecieron en disco después de eliminar la base de datos, impidiendo su creación en ejecuciones posteriores del proceso de migración.
Para evitar la recurrencia del problema, se requiere garantizar la liberación de las conexiones, validar el resultado de cada operación administrativa y detener la ejecución cuando se presente un error que impida completar correctamente el ajuste de nombre de la base de datos.

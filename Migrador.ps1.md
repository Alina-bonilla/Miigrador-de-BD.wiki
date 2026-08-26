# Migrador.ps1

## Descripción

El archivo `Migrador.ps1` es el script principal encargado de **orquestar la ejecución de los diferentes procesos de migración**.

Su función es ejecutar una serie de archivos `.bat` en un orden específico, validar que cada proceso se ejecute correctamente y detener la migración inmediatamente si alguno de los procesos presenta un error.

El script también controla las excepciones y devuelve un código de salida que permite al archivo `Migrador.bat` determinar si la migración finalizó correctamente o con errores.

---

## Código

```powershell
$ErrorActionPreference = 'Stop'

try {
    # Archivos que se ejecutarán en el orden indicado
    #Realiza las tareas iniciales del proceso de migracion
    #Realiza la ejecucion de Fase 1 de migracion de la base de datos
    #Realiza la creacion de la base de datos de AUD
    #Realiza la ejecucion de Fase 2 de migracion de la base de datos
    #Realiza las tareas finales del proceso de migracion
    $archivosBat = @(
        '1 Migrador Iniciar.bat'
        '2 AUD - MIG - F1.bat'
        '2 AUD - BD.bat'
        '2 AUD - MIG - F2.bat'
        '1 Migrador Finalizar.bat'
    )

    foreach ($nombreBat in $archivosBat) {
        $filePath = Join-Path -Path $PSScriptRoot -ChildPath $nombreBat

        # Verifica que el archivo exista antes de ejecutarlo
        if (-not (Test-Path -LiteralPath $filePath -PathType Leaf)) {
            throw "No se encontro el archivo: $filePath"
        }

        # Ejecuta el archivo y espera a que termine
        & $filePath
    }
    exit 0
}
catch {
    throw "Migracion cancelada. Detalle: $($_.Exception.Message)"
    exit 1
}

```

---

## Comportamiento de PowerShell cuando ocurre un error

```powershell
$ErrorActionPreference = 'Stop'
```

Al utilizar el valor `Stop`, los errores que normalmente podrían generar únicamente una advertencia o permitir que el script continúe provocan una excepción.

Esto permite que el bloque `try/catch` pueda detectar los errores y detener el proceso de migración.

En este caso, el objetivo es evitar que la migración continúe si ocurre un error durante alguna de las etapas.

---

## `$PSScriptRoot`

```powershell
$PSScriptRoot
```

`$PSScriptRoot` contiene la ruta de la carpeta donde se encuentra el archivo `Migrador.ps1`.

Esto permite que el script encuentre los archivos `.bat` independientemente de la ubicación desde donde se ejecute el script.

Por ejemplo, si:

```text
C:\Migracion\Migrador.ps1
```

se encuentra en:

```text
C:\Migracion\
```

entonces `$PSScriptRoot` tendrá como valor:

```text
C:\Migracion
```

---

## Validación de existencia

Antes de ejecutar cada archivo se utiliza:

```powershell
if (-not (Test-Path -LiteralPath $rutaBat -PathType Leaf)) {
    throw "No se encontró el archivo: $rutaBat"
}
```

### `Test-Path`

Comprueba si existe un elemento en la ruta especificada.

En este caso:

```powershell
-PathType Leaf
```

indica que se espera encontrar un archivo y no una carpeta.

### `-not`

Invierte el resultado de la validación.

Por lo tanto:

```powershell
-not (Test-Path ...)
```


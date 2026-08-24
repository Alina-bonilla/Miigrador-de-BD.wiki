# Migrador.bat

## Descripción

El archivo `Migrador.bat` es un script de Windows cuya función principal es ejecutar el script de PowerShell `Migrador.ps1` y determinar si el proceso de migración finalizó correctamente o presentó errores.

El archivo permite iniciar la migración mediante un archivo `.bat`, sin necesidad de ejecutar directamente el script de PowerShell.

---

## Código

```bat
@echo off

powershell.exe -NoProfile -ExecutionPolicy Bypass -File "%~dp0Migrador.ps1"

if errorlevel 1 (
    echo.
    echo El proceso de migracion finalizo con errores.
    pause
    exit /b 1
)

echo.
echo El proceso de migracion finalizo correctamente.
pause
```

---

## Explicación del código

### `@echo off`

```bat
@echo off
```

Evita que la consola muestre cada uno de los comandos que se están ejecutando.

El símbolo `@` evita que la propia instrucción `echo off` sea mostrada.

Esto permite que la consola tenga una salida más limpia y fácil de leer.

---

### `powershell.exe`

```bat
powershell.exe
```

Inicia PowerShell desde el archivo `.bat`.

A partir de este comando se especifican diferentes parámetros para controlar cómo se ejecutará el script.

---

### `-NoProfile`

```bat
-NoProfile
```

Indica a PowerShell que no cargue el perfil personalizado del usuario.

Esto permite ejecutar el script en un entorno más limpio y reduce la posibilidad de que configuraciones personales de PowerShell interfieran con la ejecución.

---

### `-ExecutionPolicy Bypass`

```bat
-ExecutionPolicy Bypass
```

Indica a PowerShell que omita temporalmente las restricciones de ejecución de scripts para esta ejecución.

Esto permite ejecutar `Migrador.ps1` aunque la política de ejecución configurada en Windows normalmente impida ejecutar scripts.

> **Importante:** `Bypass` no hace que el script sea seguro automáticamente. Se debe utilizar únicamente con scripts confiables.

---

### `-File`

En este caso:

```bat
-File "%~dp0Migrador.ps1"
```

Esto indica que PowerShell debe ejecutar el archivo `Migrador.ps1`.

---

### `%~dp0`

```bat
%~dp0
```

Busca `Migrador.ps1` en la misma carpeta donde se encuentra `Migrador.bat`.

---

## Validación del resultado

Después de ejecutar `Migrador.ps1`, el archivo `.bat` utiliza:

```bat
if errorlevel 1 (
```

para determinar si PowerShell terminó con un código de error.

`errorlevel` contiene el código de salida del comando ejecutado anteriormente.

Generalmente:

| Código | Significado |
|---:|---|
| `0` | Ejecución correcta |
| `1` o superior | Se produjo un error |

## Bloque de error

El siguiente bloque se ejecuta cuando `errorlevel` es igual o superior a `1`:

```bat
if errorlevel 1 (
    echo.
    echo El proceso de migracion finalizo con errores.
    pause
    exit /b 1
)
```

### `echo.`

```bat
echo.
```

Imprime una línea vacía en la consola.

Se utiliza para separar visualmente los mensajes y facilitar su lectura.

---

### Mensaje de error

```bat
echo El proceso de migracion finalizo con errores.
```

Esto indica que el script de PowerShell devolvió un código de error.

---

### `pause`

```bat
pause
```

Pausa la ejecución del archivo `.bat`.

La consola mostrará un mensaje similar a:

```text
Presione una tecla para continuar . . .
```

Esto permite que el usuario pueda leer el resultado antes de que la ventana se cierre.

---

### `exit /b 1`

```bat
exit /b 1
```

Finaliza la ejecución del archivo `.bat` y devuelve el código de salida `1`.

El parámetro `/b` indica que se debe salir del archivo batch sin cerrar necesariamente toda la sesión de `cmd.exe`.

El valor `1` indica que el proceso terminó con un error.

---

## Ejecución exitosa

Si `Migrador.ps1` termina correctamente y devuelve un código `0`, la condición:

El bloque de error se omite y el archivo continúa con:

```bat
echo.
echo El proceso de migracion finalizo correctamente.
pause
```

---

### Mensaje de éxito

```bat
echo El proceso de migracion finalizo correctamente.
```

Esto indica que el proceso de migración terminó sin devolver un código de error.

---

## Flujo de ejecución

El funcionamiento general del archivo es:

```text
Migrador.bat
     │
     ▼
Ejecuta Migrador.ps1
     │
     ▼
Obtiene el código de salida
     │
     ├──────────────────┐
     │                  │
   Código 0          Código >= 1
     │                  │
     ▼                  ▼
   Éxito              Error
     │                  │
     ▼                  ▼
  Mensaje             Mensaje
  de éxito            de error
     │                  │
     ▼                  ▼
   pause              pause
     │                  │
     ▼                  ▼
  Finaliza           exit /b 1
```

---




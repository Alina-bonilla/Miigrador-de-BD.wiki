# Validaciones globales

Se recomienda realizar validaciones globales en el archivo principal `Migrador.ps1` tales como si se encuentra instalado las librerías sqlcmd y dbatools.

## sqlcmd 
```powershell
if (-not (Get-Command sqlcmd.exe -ErrorAction SilentlyContinue)) {
    throw 'No se encontro el comando sqlcmd.exe'
}

```
---

## dbatools
```powershell
if (-not (Get-Module -ListAvailable -Name dbatools)) {
    throw 'No se encontro el modulo dbatools instalado.'
}

```
---

## Validar la instalación del PowerShell 7 (debe ser en el archivo que llama al `Migrador.ps1`)

```powershell
where pwsh.exe >nul 2>&1
if %errorlevel% neq 0 (
    echo No se encuentra Powershell 7 instalado.
    pause
    exit /b 1
)

```
---

# Parámetros globales

Existen dos formas de pasar parámetros entre archivos de PowerShell

1. Declararlos globalmente

En el archivo padre 

```powershell
$servidor = 'nomServidor'
$bdNombreMIG = 'MIG'
```

Para llamar al archivo hijo se usa

```powershell
. $filePath
```

En el archivo hijo no se debe realizar ningún ajuste solo se usan los parámetros 
---

2. Enviar los parámetros al hijo

En el archivo padre 

```powershell
$params = @{
   $servidor = 'nomServidor'
   $bdNombreMIG = 'MIG'
}
```

Para llamar al archivo hijo se usa

```powershell
& $filePath @params
```
En el archivo hijo

```powershell
param(
    [string]$Servidor,
    [string]$BdNombreMIG,
)
```
---


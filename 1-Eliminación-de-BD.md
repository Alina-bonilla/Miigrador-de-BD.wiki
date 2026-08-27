# Usando dbatools

```powershell

$basesDatos = @(
    $bdNombreMIG
    $bdNombreAUD
) |
Where-Object {
    -not [string]::IsNullOrWhiteSpace($_)
} |
Select-Object -Unique

foreach ($nombre in $basesDatos) {
    # Equivalente al IF EXISTS del script SQL
    $bd = Get-DbaDatabase `
        -SqlInstance $servidor `
        -Database $nombre `
        -EnableException:$false `
        -ErrorAction SilentlyContinue

    if ($null -eq $bd) {
        Write-Host "La base de datos '$nombre' no existe. Se omite." 
        continue
    }
    Remove-DbaDatabase `
        -SqlInstance $servidor `
        -Database $nombre `
        -Confirm:$false `
        -TrustServerCertificate `
        -EnableException `
        -ErrorAction Stop
    Write-Host "Base de datos '$nombre' eliminada correctamente." 
}

```
---

# Usando sqlcmd

```powershell
function Remove-Database {
        param (
            [Parameter(Mandatory)]
            [string]$NombreBaseDatos
        )

        Write-Host "Eliminando la base de datos: $NombreBaseDatos" `

        & sqlcmd.exe `
            -S $servidor `
            -i $scriptBorrarBD `
            -v "nombre=$NombreBaseDatos" `
            -b

        if ($LASTEXITCODE -ne 0) {
            throw "No fue posible eliminar la base de datos '$NombreBaseDatos'."
        }
    }

```
---



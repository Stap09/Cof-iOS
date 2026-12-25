# Compilar para iOS

La compilación la hace GitHub Actions con el workflow
[`compilar-ios.yml`](../.github/workflows/compilar-ios.yml), en una máquina macOS.

## Cuándo se ejecuta

- Al subir un cambio en `cof-port.zip` o en el propio workflow.
- A mano, desde la pestaña **Actions** > **Compilar para iOS** > **Run workflow**.

Los cambios en otros archivos (por ejemplo, `src/` o `docs/`) no lanzan la compilación.
Si se lanza una nueva mientras hay otra en curso, la anterior se cancela.

## Qué hace

1. Descarga el repositorio y descomprime `cof-port.zip`.
2. Recupera SDL3 de la caché, si ya estaba compilado.
3. Ejecuta `port/ci/build_ios.sh`, que está dentro del zip.

## Resultado

Se descarga desde la página de cada ejecución y se conserva 7 días:

- `CryOfFear-iOS`: el archivo `CryOfFear.ipa`, solo si la compilación termina bien.
- `registros`: los registros en texto, también cuando falla.

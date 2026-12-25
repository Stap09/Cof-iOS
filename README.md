# Cry of Fear para iOS

Port no oficial de **Cry of Fear** (versión 1.6a de Steam) para iPhone, sin jailbreak. Parte de [DeCoF](https://github.com/caixax/DeCoF), la descompilación del juego hecha por caixax, y usa el motor [Xash3D FWGS](https://github.com/FWGS/xash3d-fwgs).

> [!IMPORTANT]
> Este repositorio no incluye el juego. Necesitas tu propia copia de Cry of Fear, que es gratuita en [Steam](https://store.steampowered.com/app/223710/).
>
> El repositorio debe seguir siendo **privado**: el código reconstruido de Cry of Fear no tiene licencia para redistribuirse.

## Estado

| Parte | Estado |
|---|---|
| Menús originales, sonido, guardar partida | Funciona en un iPhone 18 Pro con LiveContainer |
| Asignar y combinar armas con el táctil | Hecho, falta confirmarlo en el iPhone |
| Escribir usuario y contraseña en el ordenador del juego | Hecho, falta confirmarlo en el iPhone |
| Mando (PlayStation, Xbox y otros) | Hecho, falta confirmarlo en el iPhone |
| Haz de la linterna, cielos en 3D, blanco y negro, desenfoque | Hecho, falta confirmarlo en el iPhone |
| Límite de 60 fps para ahorrar batería | Hecho, falta confirmarlo en el iPhone |
| Juego incluido dentro del .ipa | Herramienta hecha, falta confirmarla |
| Relieve y detalle de texturas, foto del móvil | Pendiente |

## Qué necesitas

- Un iPhone con [LiveContainer](https://github.com/LiveContainer/LiveContainer). Solo se ha probado en un iPhone 18 Pro.
- Un PC con Cry of Fear instalado desde Steam.
- No hace falta un Mac: GitHub Actions compila la app en los suyos.

## Compilar el .ipa

1. Sube el nuevo `cof-port.zip` a la raíz del repositorio, **sin descomprimirlo**, y pulsa **Commit changes**. La compilación empieza sola.
2. Abre la pestaña **Actions** y espera a que "Compilar para iOS" termine en verde.
3. En esa ejecución, descarga `CryOfFear-iOS`. Dentro está `CryOfFear.ipa`.

Para repetir una compilación sin cambios, usa **Run workflow** en Actions. Si falla, descarga `registros`: ahí está el error. Las descargas se borran a los 7 días.

## Instalar

Hay dos formas de añadir los archivos del juego.

### Opción A: copiarlos al iPhone

1. Instala `CryOfFear.ipa` en LiveContainer y ábrelo una vez.
2. Copia la carpeta `cryoffear` de tu instalación de Steam a la carpeta Documents de la app. Si también hay una carpeta `valve`, cópiala al lado.
3. Abre la app y elige Cry of Fear.

### Opción B: meterlos en el .ipa desde Windows

1. Descomprime el último paquete `CoF-iOS-paquete` y abre `herramienta-windows`.
2. Pon `CryOfFear.ipa` en esa carpeta y ejecuta `Meter el juego en el ipa.bat`. Busca el juego en Steam y, si no lo encuentra, te pide la carpeta.
3. Instala en LiveContainer el archivo acabado en `-completo.ipa`.

Ese .ipa contiene los archivos del juego: es solo para tu uso personal. No lo subas a este repositorio ni lo compartas.

### Actualizar

Instala el .ipa nuevo **encima** de la app, sin borrarla, para conservar tus partidas.

## Teclado

En el ordenador del juego el teclado sale solo. Si lo cierras, toca la casilla del usuario o la de la contraseña para que vuelva.

## Mando

Empareja el mando por Bluetooth con el iPhone. Los botones táctiles se esconden al usarlo y vuelven al tocar la pantalla.

| Mando de Xbox | Mando de PlayStation | En el juego | En menús y paneles |
|---|---|---|---|
| Palancas | Palancas | Andar y mirar | Mover el cursor |
| A | Cruz | Saltar | Pulsar |
| B | Círculo | Agacharse | Cerrar |
| X | Cuadrado | Recargar | |
| Y | Triángulo | Usar | |
| RT / LT | R2 / L2 | Atacar / ataque secundario | |
| LB / RB | L1 / R1 | Correr / esquivar | |
| Cruceta arriba | Cruceta arriba | Linterna | Cursor lento |
| Cruceta izquierda, abajo, derecha | Igual | Accesos rápidos 1, 2 y 3 | Cursor lento |
| Pulsar palanca izquierda / derecha | L3 / R3 | Documentos / golpe | |
| Vista | Create o Share | Inventario | Cerrar el inventario |
| Menú | Options | Menú de pausa | |

## Controles del inventario

Abre el inventario y toca un arma. Aparece un menú con cuatro filas y los números 1, 2 y 3.

- **Acceso rápido:** toca 1, 2 o 3. Durante la partida, el botón "123" muestra esos números.
- **Combinar objetos:** toca la segunda fila y después el otro objeto.
- **Llevar dos a la vez**, como el móvil y la navaja: toca la cuarta fila y después la otra arma.

## Si algo falla

| Problema | Qué hacer |
|---|---|
| La app no detecta el juego | Comprueba que existe `Documents/cryoffear/liblist.gam`, sin una carpeta `cryoffear` dentro de otra |
| Sale una ventana de error | Haz una captura: indica la función en la que ha fallado |
| La app se cierra sin avisar | Busca el informe de LiveContainer en Ajustes > Privacidad y seguridad > Análisis y mejoras > Datos de análisis |

Para cambiar el límite de imágenes, escribe `fps_limit 30` en la consola del motor, o `fps_limit 0` para quitarlo. No se guarda al cerrar la app.

## Qué hay en el repositorio

| Ruta | Contenido |
|---|---|
| `cof-port.zip` | Código del port. Es lo único que se compila |
| `.github/workflows/compilar-ios.yml` | Compilación en GitHub Actions |
| `src/`, `docs/`, `tools/` | Archivos originales de DeCoF, como referencia. No intervienen en la compilación para iOS |
| `LICENSE`, `LICENSES/` | Licencias de DeCoF y del SDK de Half-Life |

Dentro de `cof-port.zip`, los cambios para iOS están en `port/`: el código del cliente, los parches del motor (`port/patches/xash`), los botones táctiles, el script de compilación y la herramienta de Windows. El código del juego adaptado está en `src/`.

## Créditos

- [DeCoF](https://github.com/caixax/DeCoF), de caixax: descompilación en la que se basa el port.
- [Xash3D FWGS](https://github.com/FWGS/xash3d-fwgs): motor, con licencia GPL.
- [SDL](https://github.com/libsdl-org/SDL): ventana, sonido y entrada táctil.
- [Half-Life SDK](https://github.com/ValveSoftware/halflife), de Valve, y [Paranoia](https://github.com/HLSources/Paranoia): código del que desciende el juego.
- Cry of Fear, de Team Psykskallar.

## Licencia

El código procede de varias fuentes y cada una conserva sus condiciones. Consulta [LICENSE](LICENSE) y [LICENSES](LICENSES). El código reconstruido de Cry of Fear pertenece a sus autores originales.

Este proyecto no está afiliado a Team Psykskallar, Valve, caixax ni FWGS, ni cuenta con su aprobación.

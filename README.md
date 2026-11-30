# Nord_BitwigTheme
Tema para Bitwig Studio inspirado en la paleta de colores [Nord](https://www.nordtheme.com/docs/colors-and-palettes).
Todos los colores del tema pertenecen a la paleta oficial de Nord.

## Requisitos
- Bitwig Studio 6.x (probado en 6.1.7)
- [Bitwig Theme Editor](https://github.com/Berikai/bitwig-theme-editor) 2.5.0 o superior
- Java 8 o superior (64-bit)

## Instalación
1. Descarga [Bitwig Theme Editor](https://github.com/Berikai/bitwig-theme-editor/releases) y parchea tu `bitwig.jar` siguiendo sus instrucciones (**haz una copia de seguridad de `bitwig.jar` antes**).
2. Abre Bitwig Studio una vez para que se genere la carpeta de configuración del tema.
3. Descarga el archivo [`nord.bte`](nord.bte).
4. Reemplaza el archivo `theme.bte` de tu versión de Bitwig por el contenido de `nord.bte`:

   | Sistema | Ruta |
   |---|---|
   | Windows | `%APPDATA%\.bitwig-theme-editor\versions\<versión>\theme.bte` |
   | macOS | `~/.bitwig-theme-editor/versions/<versión>/theme.bte` |
   | Linux | `~/.config/bitwig-theme-editor/versions/<versión>/theme.bte` |

   También puedes importarlo desde el editor en **File → Import file**.
5. Con Bitwig abierto, haz clic en el botón **Dashboard** o cambia el tamaño de la ventana para recargar el tema.

De manera **opcional** puedes usar la paleta de colores que se encuentra en la carpeta `Palette`.

### Bitwig 5.x (formato antiguo)
El archivo [`nord.json`](nord.json) se mantiene para versiones anteriores del Theme Editor, pero el formato `.json` está **obsoleto**. Este archivo no incluye las claves nuevas de Bitwig 6 y no recibirá más mejoras.

## Notas del tema
- `Gradient: false` desactiva los degradados de la interfaz, para que los botones queden planos y uniformes.
- `Deactivated Overlay` usa el color Nord0, así los dispositivos y pistas desactivados mantienen el tono del tema.

## Capturas
Configuración de las capturas en Bitwig:
- Medios tonos: 10%
- Nivel de negro: 80%
- Líneas de la rejilla: 10%

![Captura1](img/Nord_BitwigTheme_1.png)
![Mixer](img/Nord_BitwigTheme_Mixer.png)
![TheGrid](img/Nord_BitwigTheme_TheGrid.png)
![Editor de automatización](img/Nord_BitwigTheme_Editor_Automation.png)
![Piano Roll](img/Nord_BitwigTheme_PianoRoll.png)

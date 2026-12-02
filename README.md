# Noria

**Noria** es una configuración personal de escritorio para CachyOS, basada en Niri y Noctalia. También configura Kitty y Dolphin y aplica una paleta oscura violeta. La sesión que instala es Niri; no instala un escritorio GNOME.

> **Versión:** `0.2.1-alpha`. Versión alpha: está en pruebas y puede cambiar mientras se sigue ajustando la instalación y la configuración.

> **Nota de desarrollo:** la mayor parte de este proyecto fue creada con *vibecoding*: desarrollo iterativo asistido por modelos de inteligencia artificial a partir de instrucciones y revisiones humanas. Las decisiones, pruebas en el equipo y ajustes finales siguen siendo responsabilidad de quien mantiene el proyecto.

## Características

- **Niri:** configuración modular para animaciones, pantalla, input, layout, reglas de ventanas, atajos y aplicaciones de inicio. Usa el paquete `niri-git` de CachyOS para habilitar el atajo de soltar Super y abrir Overview con ventanas y espacios de trabajo.
- **Enfoque del puntero:** no usa `focus-follows-mouse`; mover el puntero entre ventanas no cambia el foco automáticamente.
- **Noctalia v5:** barra, paneles, tema oscuro personalizado, paleta actual, transparencias y wallpaper. El plugin Niri Displays permite cambiar resolución y frecuencia por monitor; se abre con `Mod+Shift+M`.
- **Selector de archivos:** configura `xdg-desktop-portal` para preferir el backend KDE de Dolphin y usar GTK como alternativa. Mantiene el tema Breeze y la paleta Noctalia en las aplicaciones Qt y en el portal KDE.
- **Dolphin y KDE:** aplica la paleta oscura `noctalia`, iconos Breeze oscuros y el estilo Breeze. Dolphin conserva visible su barra de menú; el selector KDE usa vista de detalles, panel de lugares más ancho, ruta completa y previsualización.
- **Kitty:** instala un tema BlueDusk derivado de la paleta Noctalia, con el contraste y la transparencia actuales de Kitty. La paleta está duplicada en `current-theme.conf` porque Kitty no lee directamente el archivo JSON de Noctalia.
- **Navegador:** instala Firefox, abierto con `Mod+B`.
- **Video:** instala VLC y lo registra como reproductor predeterminado para formatos de video comunes.
- **Grabación:** habilita el plugin Screen Recorder de Noctalia y su motor `gpu-screen-recorder`; `Alt + Shift + S` inicia o detiene la grabación. Usa codificación por CPU por defecto para evitar fallos en GPUs/drivers sin codificador H.264; mientras grabas utiliza más CPU, y puedes cambiar a GPU desde los ajustes del plugin si tu hardware lo admite.
- **Fastfetch:** instala el logo ASCII de Arch y un resumen de sistema con acentos violeta y datos de CPU, GPU, memoria y disco.
- **Cursor:** configura el cursor Windows 10 que usa Niri. El instalador lo obtiene desde AUR mediante `yay`.
- **Inicio de sesión:** instala LightDM, el greeter WebKit2 y una variante de Glorious con los colores de la paleta Noctalia y el mismo wallpaper que usa Niri. Conserva el resto de la configuración del greeter, activa depuración y detección de errores, y configura el tema para el próximo arranque. Los paquetes del gestor anterior se conservan.
- **Dependencias de sesión:** instala `niri-git`, Noctalia, Firefox, Dolphin, VLC, el portal de escritorio y los backends KDE/GTK, soporte Wayland para Qt y utilidades de multimedia, brillo y clipboard. El backend GNOME se usa solo para ScreenCast; no instala ni habilita la sesión GNOME.
- **Instalador actualizable:** al volver a ejecutar `install.sh`, actualiza las configuraciones, conserva los respaldos de la primera instalación y registra los paquetes agregados en cada ejecución.
- **Desinstalador:** guarda una copia de las configuraciones instaladas, restaura las configuraciones anteriores y propone quitar los paquetes que incorporó el instalador.

## Requisitos

- CachyOS.
- Ejecutar los scripts como usuario normal, sin `sudo`.
- `yay` instalado para obtener `windows-10-cursor` y el tema Glorious desde AUR.
- Conexión a Internet y `sudo` disponible para instalar paquetes con `pacman`.
- Python 3 para las comprobaciones previas de TOML, JSON y la paleta.

## Rendimiento y compatibilidad

La configuración conserva el diseño visual, los efectos, las transparencias y el espaciado originales. Para facilitar su mantenimiento, la selección de paquetes está separada del instalador y no se instala una sesión GNOME completa. La referencia de rendimiento es un Intel Core i3-6100, Intel HD Graphics 530, Radeon HD 6670 y 16 GiB de RAM. La grabación usa codificación por CPU por defecto para ser compatible con sistemas sin codificador H.264 por hardware; al grabar, el consumo de CPU será mayor. En equipos con codificación H.264 acelerada, se puede seleccionar GPU en Noctalia → Settings → Plugins → Screen Recorder.

No se fija una resolución, frecuencia de refresco, nombre de monitor, GPU ni ruta de inicio de usuario. Niri deja la salida de ejemplo comentada; el instalador guarda el wallpaper en la carpeta Imágenes que informa XDG y actualiza la ruta de Noctalia. Niri Displays abre un panel independiente para cambiar resolución y frecuencia por monitor durante la sesión; Niri no conserva esos cambios temporales al reiniciar. El Monitor integrado de Noctalia 5.6 solo expone controles de brillo, así que el acceso al panel se hace con `Mod+Shift+M`. Para establecer valores permanentes, configura la salida correspondiente en `config/niri/cfg/display.kdl`. El instalador sigue dirigido a CachyOS y requiere una GPU con aceleración gráfica compatible con Niri/Wayland.

## Binds

`Mod` es la tecla Super (Windows). Esta tabla se revisa junto con `config/niri/cfg/keybinds.kdl` y agrupa los atajos principales:

| Atajo | Acción |
| --- | --- |
| `Mod + Enter` | Abrir Kitty |
| `Mod + B` | Abrir Firefox |
| `Mod + E` | Abrir Dolphin |
| `Mod + S` | Abrir el Centro de control de Noctalia |
| `Mod + Shift + S` | Abrir los ajustes de Noctalia |
| `Mod + Shift + Enter` | Abrir el selector de wallpaper |
| `Mod + Shift + M` | Abrir Niri Displays para cambiar resolución y frecuencia por monitor |
| `Mod + W` o `Mod + Ctrl + Enter` | Abrir el lanzador de Noctalia |
| `Mod + Alt + L` | Bloquear la sesión |
| `Mod + Shift + Q` | Abrir el menú de sesión |
| `Mod + Q` | Cerrar la ventana enfocada |
| `Alt + Tab` | Cambiar a la ventana enfocada anteriormente |
| `Mod + H/J/K/L` o flechas | Mover el foco entre ventanas y columnas |
| `Mod + Ctrl + flechas` o `H/J/K/L` | Mover columnas o ventanas |
| `Mod + Shift + flechas` | Enfocar otro monitor |
| `Mod + Shift + Ctrl + flechas` | Mover la columna a otro monitor |
| `Mod + 1` … `Mod + 9` | Cambiar al espacio de trabajo indicado |
| `Mod + Ctrl + 1` … `Mod + Ctrl + 9` | Mover la columna al espacio indicado |
| `Mod + ←/→` | Cambiar de espacio de trabajo |
| `Mod + F` | Maximizar la columna enfocada |
| `Mod + Shift + F` | Alternar pantalla completa |
| `Mod + Tab` | Volver al espacio de trabajo anterior; `Mod + O` abre Overview |
| `Super` (soltar) | Abrir Overview de ventanas y espacios de trabajo |
| `Alt + Shift + S` | Iniciar/detener la grabación de pantalla de Noctalia |
| `Print` | Captura de región con anotación |
| `Shift + Print` | Captura de pantalla completa con anotación |
| `Mod + Shift + Esc` | Mostrar la ayuda de atajos |
| `Mod + Shift + P` | Apagar los monitores; `Ctrl + Alt + Delete` cierra Niri |
| Teclas multimedia | Controlar volumen, micrófono, brillo y reproducción |

Los controles de ventana incluyen también `Mod + T` (flotante), `Mod + Shift + W` (pestañas), `Mod + C` (centrar), `Mod + R` (ancho predefinido) y `Mod + ,/.` (combinar/separar ventanas). Las capturas completas y de ventana también están en `Ctrl + Shift + 2/3`. Niri muestra su resumen con `Mod + Shift + Esc`.

## Instalar o actualizar

Desde la carpeta del proyecto, ejecuta:

```bash
./install.sh
```

Antes de instalar paquetes, el script revisa los archivos requeridos, la paleta, los TOML de Noctalia y el JSON de Fastfetch. Si Niri y Noctalia ya están disponibles, valida también sus configuraciones de origen en esta fase. En una instalación limpia instala las dependencias y valida las configuraciones con las herramientas instaladas antes de copiar ajustes o cambiar LightDM. Registra el inicio de la transacción; si se interrumpe, ejecuta `./uninstall.sh` para retirar los paquetes agregados y, si ya se habían respaldado los archivos, restaurar la configuración.

En la primera instalación, el script respalda las configuraciones que ya existan en `~/.config` y copia los archivos del proyecto. Si ya existe el marcador `~/.local/state/niri-noctalia-dotfiles/installed`, el mismo comando funciona como actualizador: reemplaza los archivos administrados por el proyecto y conserva los respaldos originales.

Si ya existe el wallpaper en la carpeta `Noctalia` dentro de Imágenes, el instalador lo conserva tanto si es distinto como si coincide con el del proyecto; el desinstalador tampoco lo elimina. Si no existía, instala su copia y la retira al desinstalar. Después de instalar o actualizar, reinicia el equipo para que LightDM tome el lugar del gestor anterior. En la pantalla de inicio, elige **Niri** como sesión.

## Desinstalar

Desde la carpeta del proyecto, ejecuta:

```bash
./uninstall.sh
```

El desinstalador restaura las configuraciones anteriores y la selección del gestor de inicio guardada antes de instalar LightDM. Reinicia para aplicar esa selección. La configuración que estaba activa justo antes de desinstalar se conserva en `~/.local/state/niri-noctalia-dotfiles/uninstall-saved`; los respaldos de la primera instalación permanecen en `~/.local/state/niri-noctalia-dotfiles/backup`. El script solicita confirmación de `pacman` antes de quitar paquetes agregados por el instalador.

## Estructura

```text
.
└── config/
    ├── dolphinrc
    ├── environment.d/
    │   ├── 90-kde-qt.conf
    │   └── 90-terminal.conf
    ├── fastfetch/
    │   ├── arch.txt
    │   └── config.jsonc
    ├── kdeglobals
    ├── mimeapps.list
    ├── kitty/
    │   ├── current-theme.conf
    │   └── kitty.conf
    ├── niri/
    │   ├── config.kdl
    │   └── cfg/
    ├── noctalia/
    │   ├── BlueDusk.json
    │   ├── bar.toml
    │   └── config.toml
    ├── wallpaper/
    └── xdg-desktop-portal/niri-portals.conf
```

`install.sh` instala y actualiza la configuración; `scripts/packages.sh` mantiene separadas las listas de paquetes de repositorio y AUR. `uninstall.sh` restaura los respaldos y retira los archivos instalados.

## Notas

- La salida de pantalla de ejemplo permanece comentada en `config/niri/cfg/display.kdl`; ajusta ese archivo si necesitas fijar resolución o escala.
- Si Noctalia no encuentra el wallpaper, revisa que la carpeta `Noctalia` dentro de Imágenes exista y que `config/noctalia/config.toml` apunte a ese directorio.
- `QT_QPA_PLATFORMTHEME` y `QT_STYLE_OVERRIDE` aparecen en `environment.d` para que los procesos de la sesión de usuario, incluido el portal KDE, hereden Breeze; también aparecen en Niri para establecerlos explícitamente en los procesos iniciados desde el compositor. Ambos valores se mantienen iguales para evitar diferencias entre aplicaciones.

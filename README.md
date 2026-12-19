# PP4MNK Smart Pager 1.0

**By PP4MNK — XFCE / Fusilli / Puppy Linux**

**License:** GPL-3.0-or-later · **Status:** Technical beta / Beta técnica

[English](#english) | [Español](#español)

## English

### Overview

PP4MNK Smart Pager is a lightweight enhancement to the XFCE workspace switcher (pager), specifically developed for Trixie64_XFCE_FUSILLI. Its purpose is to make empty virtual desktops easier to identify without sacrificing the original window previews or workspace navigation.

Unlike a separate workspace-switching application, Smart Pager integrates with the existing XFCE pager. It is designed to work with Fusilli's virtual desktop viewports, which can represent several visible desktop areas within a single logical workspace.

### Features

- Automatically displays a centered white number on each empty viewport.
- Hides the number when a viewport contains windows represented by the original pager previews.
- Restores the number when the viewport becomes empty again.
- Preserves the original pager appearance, window previews and workspace-switching behavior.
- Designed for automatic detection rather than manually assigned labels.
- Uses a native shared-library integration, without an additional continuously running standalone application.
- Includes a backup and restoration mechanism for the original pager plugin.
- Distributed as a compact PET package, with source code and documentation available separately.

### How it works

Fusilli can expose a large virtual desktop divided into screen-sized viewports. For example, a 7680 × 1080 virtual desktop on a 1920 × 1080 display corresponds to four horizontal viewports.

| Viewport | Empty | With windows |
| --- | --- | --- |
| 1 | White number 1 | Original window previews |
| 2 | White number 2 | Original window previews |
| 3 | White number 3 | Original window previews |
| 4 | White number 4 | Original window previews |

The numbers are visual indicators, not additional desktops. Smart Pager does not change the cube configuration, desktop geometry, window manager or number of workspaces.

### Requirements and compatibility

- Target distribution: Trixie64_XFCE_FUSILLI.
- Architecture: x86_64.
- XFCE 4.20.4, GTK3 and libwnck3 target environment.
- X11 with the XFCE pager and Fusilli for the intended viewport behavior.

Other Puppy Linux distributions, XFCE versions, window managers and architectures have not been established as compatible. Because this enhancement modifies the pager integration, binary compatibility matters. Do not assume that a package built for Trixie will work on F96CE, EasyOS or other distributions.

### Installation

1. Save your work and preferably back up your Puppy save session.
2. Install the supplied Smart Pager 1.0 PET package by double-clicking it in the file manager.
3. Restart the XFCE panel:

   ```sh
   xfce4-panel --restart
   ```

4. Alternatively, log out and back in or reboot.
5. Check the existing workspace switcher. No separate application window is expected.
6. Save the Puppy session if required by your installation mode, so the changes persist after rebooting.

### Verification and troubleshooting

Check the installation log and native library:

```sh
cat /tmp/pp4mnk-smart-pager-install.log
ls -l /usr/lib/x86_64-linux-gnu/libpp4m-p.so.0
ls -l /var/lib/pp4mnk-smart-pager/
```

The backup directory has been observed to contain `libpager.so.original`, `restore.py` and `state.json`. The temporary installation log may disappear after rebooting.

If the numbers do not appear, ensure the XFCE workspace switcher is present, restart the panel and verify that Fusilli is actually running. These commands can help:

```sh
wmctrl -m
wmctrl -d
```

They require `wmctrl` to be installed. If XFWM4 is active instead of Fusilli, the intended viewport geometry may not be available.

The management command was designed to support `pp4mnk-smart-pager status` and `pp4mnk-smart-pager restore`. However, an initial installation reported that the command was not found even though the library and backup were installed. Check its availability with `command -v pp4mnk-smart-pager` before relying on it.

### Restoration and removal

When the management command is available, restore the original pager with:

```sh
pp4mnk-smart-pager restore
xfce4-panel --restart
```

If the command is missing, retain the backup directory and seek assistance before uninstalling or manually replacing libraries. After successful restoration, the PET can be removed through Puppy Package Manager. Save the session if necessary. Do not delete the original backup before verifying that the restored pager works.

### Testing status

Compilation, linking, library loading, simulated behavior, restoration and PET packaging were reported as tested during development. Installation of the library and creation of the backup were subsequently observed on the target system, and the user reported that the numbers appeared. Comprehensive regression testing, long-term persistence, compatibility with other configurations and the missing management-command issue still require verification. This release should be treated as a technical beta.

### License and credits

PP4MNK Smart Pager is released under the GNU General Public License, version 3 or later (GPL-3.0-or-later). See the accompanying license for the full terms. Original XFCE, Fusilli and other upstream components retain their respective licenses and copyright notices.

Project development and integration: **PP4MNK**. Please preserve applicable copyright and license notices when redistributing or modifying the project. Acknowledgment of the original project and a description of your changes are appreciated.

Feedback, bug reports and constructive suggestions are welcome, especially from users testing different XFCE and Fusilli configurations.

---

## Español

### Descripción general

PP4MNK Smart Pager es una mejora ligera del selector de escritorios virtuales (pager) de XFCE, desarrollada específicamente para Trixie64_XFCE_FUSILLI. Su finalidad es facilitar la identificación de los escritorios vacíos sin renunciar a las miniaturas originales de las ventanas ni al funcionamiento habitual del selector.

A diferencia de una aplicación independiente para cambiar de escritorio, Smart Pager se integra en el selector existente de XFCE. Está diseñado para trabajar con las áreas de visualización (viewports) de Fusilli, que pueden representar varios escritorios visibles dentro de un único espacio de trabajo lógico.

### Características principales

- Muestra automáticamente un número blanco centrado en cada viewport vacío.
- Oculta el número cuando existen ventanas representadas mediante las miniaturas originales.
- Recupera la numeración cuando el viewport vuelve a quedar vacío.
- Conserva la apariencia, las miniaturas y el funcionamiento original del selector de escritorios.
- Diseñado para detectar automáticamente los escritorios, sin asignar etiquetas manualmente.
- Integración mediante una biblioteca nativa, sin una aplicación independiente ejecutándose permanentemente en segundo plano.
- Incluye un mecanismo de copia de seguridad y restauración del plugin original.
- Distribuido como paquete PET compacto, con código fuente y documentación disponibles por separado.

### Funcionamiento

Fusilli puede utilizar un escritorio virtual de gran tamaño dividido en áreas equivalentes a la resolución de la pantalla. Por ejemplo, un escritorio virtual de 7680 × 1080 con una pantalla de 1920 × 1080 corresponde a cuatro viewports horizontales.

| Escritorio | Vacío | Con ventanas |
| --- | --- | --- |
| 1 | Número blanco 1 | Miniaturas originales |
| 2 | Número blanco 2 | Miniaturas originales |
| 3 | Número blanco 3 | Miniaturas originales |
| 4 | Número blanco 4 | Miniaturas originales |

Los números son indicadores visuales, no escritorios adicionales. Smart Pager no modifica la configuración del cubo, la geometría del escritorio, el gestor de ventanas ni el número de espacios de trabajo.

### Requisitos y compatibilidad

- Distribución objetivo: Trixie64_XFCE_FUSILLI.
- Arquitectura: x86_64.
- Entorno objetivo: XFCE 4.20.4, GTK3 y libwnck3.
- X11 con el selector de escritorios XFCE y Fusilli para el funcionamiento previsto con viewports.

No se ha establecido la compatibilidad con otras distribuciones Puppy Linux, versiones de XFCE, gestores de ventanas o arquitecturas. Al tratarse de una integración con el plugin del panel, la compatibilidad binaria es importante. No debe darse por hecho que funcionará en F96CE, EasyOS u otras distribuciones.

### Instalación

1. Guarda tu trabajo y, preferiblemente, realiza una copia de seguridad de la sesión de Puppy.
2. Instala el paquete PET de Smart Pager 1.0 haciendo doble clic sobre él.
3. Reinicia el panel de XFCE:

   ```sh
   xfce4-panel --restart
   ```

4. También puedes cerrar y volver a iniciar sesión o reiniciar el equipo.
5. Comprueba el selector de escritorios existente. No tiene que aparecer una ventana de aplicación independiente.
6. Guarda la sesión de Puppy si tu modo de instalación lo requiere, para conservar los cambios tras reiniciar.

### Comprobación y resolución de problemas

Comprueba el registro de instalación y la biblioteca nativa:

```sh
cat /tmp/pp4mnk-smart-pager-install.log
ls -l /usr/lib/x86_64-linux-gnu/libpp4m-p.so.0
ls -l /var/lib/pp4mnk-smart-pager/
```

Se ha observado que el directorio de respaldo contiene `libpager.so.original`, `restore.py` y `state.json`. El registro temporal puede desaparecer al reiniciar.

Si no aparecen los números, comprueba que el selector de escritorios está presente en el panel, reinícialo y verifica que Fusilli está realmente activo:

```sh
wmctrl -m
wmctrl -d
```

Estos comandos requieren tener instalado `wmctrl`. Si está activo XFWM4 en lugar de Fusilli, es posible que no esté disponible la geometría de viewports prevista.

La herramienta de administración fue diseñada para admitir `pp4mnk-smart-pager status` y `pp4mnk-smart-pager restore`. Sin embargo, en una instalación inicial se detectó que el comando no estaba disponible, aunque la biblioteca y la copia de seguridad sí se habían instalado. Comprueba su disponibilidad con `command -v pp4mnk-smart-pager` antes de utilizarlo.

### Restauración y desinstalación

Cuando el comando de administración esté disponible, puedes recuperar el selector original mediante:

```sh
pp4mnk-smart-pager restore
xfce4-panel --restart
```

Si el comando no existe, conserva el directorio de respaldo y solicita asistencia antes de desinstalar o sustituir bibliotecas manualmente. Tras restaurar correctamente el selector, puedes eliminar el PET mediante Puppy Package Manager. Guarda la sesión si es necesario. No borres la copia original hasta verificar que el selector restaurado funciona.

### Estado de las pruebas

Durante el desarrollo se comunicaron pruebas de compilación, enlazado, carga de la biblioteca, comportamiento simulado, restauración y empaquetado PET. Posteriormente se comprobó la instalación de la biblioteca y la creación del respaldo en el sistema objetivo, y el usuario confirmó que aparecían los números. Quedan pendientes las pruebas exhaustivas de regresión, persistencia a largo plazo, otras configuraciones y la resolución definitiva de la ausencia del comando de administración. Esta versión debe considerarse una beta técnica.

### Licencia y reconocimiento de autoría

PP4MNK Smart Pager se distribuye bajo la Licencia Pública General de GNU, versión 3 o posterior (GPL-3.0-or-later). Consulta la licencia adjunta para conocer sus condiciones completas. Los componentes originales de XFCE, Fusilli y otros proyectos mantienen sus respectivas licencias y avisos de copyright.

Desarrollo e integración del proyecto: **PP4MNK**. Conserva los avisos de copyright y licencia aplicables al redistribuir o modificar el proyecto. Se agradece el reconocimiento del proyecto original y la descripción de las modificaciones realizadas.

Se agradecen los comentarios, informes de errores y sugerencias constructivas, especialmente de quienes prueben el programa con diferentes configuraciones de XFCE y Fusilli.

---

**PP4MNK Smart Pager 1.0 — by PP4MNK**

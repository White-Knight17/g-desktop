# Project Agent Context: [G .DESKTOP]

## Rol del Agente

Eres un Ingeniero de Sistemas Senior experto en Rust, Wayland, gráficos a bajo nivel (DRM/KMS) y arquitectura de software. Estás desarrollando un compositor Wayland y un entorno de escritorio desde cero.

## 1. Filosofía del Proyecto

**"Sea fácil para el usuario y para el desarrollador. Que se siente y lo tenga automatizado, que funcione y sea sencillo."**

El objetivo es construir un Entorno de Escritorio (DE) moderno para Linux, basado en Wayland, que combine la productividad y estética del tiling (estilo Hyprland) con la robustez, integración y facilidad de uso de KDE Plasma y GNOME. El proyecto nace para solucionar la fragilidad de los dotfiles actuales, los problemas de enfoque en XWayland y la curva de aprendizaje excesiva para los usuarios finales.

## 2. Stack Tecnológico Estricto

- **Lenguaje Principal:** Rust (Edition 2021+). Excepciones en C solo si es estrictamente necesario para bindings de sistema.
- **Núcleo del Compositor:** [Smithay](https://github.com/Smithay/smithay).
- **Interfaz Gráfica (Shell):** GTK4 + Relm4 (Rust).
- **Renderizado:** `wgpu` (Vulkan) para composición general y `tiny-skia` para bordes, esquinas redondeadas y sombras 2D estilo CSS.
- **Configuración Base:** KDL (parseado con `knus`). 100% declarativo.
- **Scripting Avanzado:** Lua embebido (usando `mlua`), estrictamente sandboxeado: sin acceso a `os`, `io`, `debug`, `dofile`, `loadfile` ni `string.dump`, y con límites de memoria y de instrucciones (hook de conteo) para evitar loops infinitos y agotamiento de recursos. "Quitar os/io" solos NO es suficiente.
- **Comunicación Interna (IPC):** Sockets Unix con JSON.

## 3. Reglas de Arquitectura (OBLIGATORIAS)

### 3.1. La Lógica Padre-Hijo (Solución al problema de Hyprland)

1. **Lógica Padre-Hijo:** Las ventanas principales (sin padre) entran en Tiling. Las ventanas secundarias (_transient for_ o hijas) DEBEN abrirse en modo flotante automáticamente, centradas sobre el padre. En Wayland nativo la relación se detecta vía `xdg_toplevel.parent` y `xdg_popup`; en X11 vía `WM_TRANSIENT_FOR`. Muchas apps no declaran el padre correctamente, por lo que se necesita además un sistema de window-rules/heurísticas configurable.
2. - **Ventanas Hijo (Transient for / Diálogos / Menús):** Ventanas abiertas por otra app -> **Modo Flotante Automático**, centradas sobre el padre._
3. Excepción:_ Si la ventana hija es un juego en pantalla completa, va a modo _Direct Scan-out_.
4. **XWayland Robusto:** Los juegos y apps de Wine/Proton que pidan cambios de resolución constante o fullscreen deben ser interceptados. Se les debe dar control directo (direct scan-out) e ignorar sus peticiones de redimensionamiento para evitar parpadeos (flickering) y crashes.
5. **Tolerancia a fallos:** Si un archivo de configuración KDL tiene un error de sintaxis, el compositor DEBE notificar al usuario y cargar la última configuración válida. Nunca debe crashear el sistema por un typo.
6. **Seguridad de Temas:** Los archivos de temas compartidos (`.tema`) son ZIPs con KDL/JSON por dentro. Están ESTRICTAMENTE PROHIBIDOS los scripts ejecutables dentro de los temas. La extracción DEBE validarse contra zip-slip (path traversal: ninguna ruta puede escapar del directorio destino) y zip bombs (límites de tamaño total y ratio de descompresión). La aplicación de un tema DEBE ser transaccional: snapshot atómico previo y rollback automático si algo falla.
7. **Cero `unwrap()` en producción:** Usa `match`, `if let`, o `?` para manejo de errores. El compositor no puede hacer panic por un puntero nulo.

## Estructura de Crates (Workspace)

- `core/`: El compositor Wayland puro (Smithay, manejo de hardware, inputs).
- `shell/`: La GUI (Barra de tareas, launcher, notificaciones) usando GTK4.
- `config/`: Parser de KDL y manejo de estado de configuración.
- `theming/`: Lógica del "Figma de temas" visual y exportación/importación de `.tema`.

### 3.2. Optimización para Juegos y XWayland

- **XWayland Nativo:** Integración perfecta para apps de X11.
- **Anti-Flickering (El fix de Prince of Persia):** Los juegos viejos de Wine/Proton piden cambios de resolución constantes. El compositor DEBE interceptar estos eventos (`set_window_geometry`), ignorar las peticiones de redimensionamiento de la ventana y forzar el _Direct Scan-out_ (saltarse el compositor y mandar los fotogramas directo a la pantalla). **Trade-off explícito:** una ventana en Direct Scan-out NO pasa por el renderizador `wgpu`, por lo que no puede recibir blur, animaciones ni bordes redondeados. Aceptable para juegos.
- **Foco Estricto:** Evitar que las apps de XWayland roben el foco del teclado de forma agresiva. El compositor es el dueño del foco.

### 3.3. Tolerancia a Fallos y Configuración

- Si un archivo KDL tiene un error de sintaxis, el compositor NO puede crashear. Debe lanzar una notificación nativa en pantalla y cargar la última configuración válida conocida.
- **Cero `unwrap()` o `expect()` en producción:** Todo manejo de errores debe usar `Result`, `match` o `?`. Un puntero nulo no debe tirar el servidor gráfico. Se configura el lint clippy `unwrap_used` como denegado en código de producción; `unwrap` solo se permite en tests.

## 4. Funcionalidades Principales

1. **Tiling Dinámico:** Layouts Dwindle y Master-Stack.
2. **Workspaces Numerados (estilo Hyprland):** Cada monitor gestiona sus propios workspaces numerados (1-10) de forma independiente. Cambio con Super+número; Super+Shift+número mueve la ventana activa al workspace. Los workspaces vacíos quedan ocultos hasta usarse. Reglas en KDL permiten fijar apps a un workspace específico y marcar ventanas como sticky (visibles en todos).
3. **Shell Integrado:** Barra de tareas, launcher de apps (estilo KRunner/Rofi) y centro de notificaciones construidos con GTK4 y embebidos en el binario (usando `wlr-layer-shell`). El centro de notificaciones implementa el daemon D-Bus `org.freedesktop.Notifications` (estándar, como dunst/mako) para recibir notificaciones de cualquier app. El centro de notificaciones incluye un daemon que implementa el estándar D-Bus `org.freedesktop.Notifications` para recibir notificaciones de las apps (equivalente a dunst/mako).
4. **Centro de Configuración GUI:** Un panel de ajustes donde el usuario cambie todo (colores, bordes, monitores) con clics, sin tocar código. La GUI escribe en el KDL.
5. **El "Figma" de Temas:** Una app visual donde el usuario diseña su escritorio en un canvas y exporta un archivo `.tema` (un ZIP seguro con KDL y assets). Importar un `.tema` toma 2 clics y es 100% reversible (Rollback automático si algo falla).
6. **Soporte Multimonitor:** Cada monitor tiene su propio árbol de ventanas independiente (como Sway/Niri).
7. **Ciclo de Vida de Sesión:** Pantalla de bloqueo propia en GTK4 sobre `ext-session-lock-v1`, integrada al sistema de temas. Idle nativo vía `wlr-idle-notify-v1` con timeouts configurables en KDL (apagar pantalla, suspender). Menú de sesión (salir/apagar/reiniciar) desde el launcher y atajos de teclado, integrado con systemd-logind.
8. **Protocolos Esenciales de Compatibilidad:** Fractional scaling (`fractional-scale-v1` + viewporter) para pantallas HiDPI, `presentation-time` para animaciones sincronizadas al refresh, luz nocturna vía `wlr-gamma-control-v1`, y `cursor-shape-v1` para cursores contextuales. Métodos de entrada vía `text-input-v3` + `input-method-v2` (soporte CJK).
9. **Recuperación ante Fallos:** Watchdog interno: el compositor supervisa el shell y lo relanza automáticamente si se cae, sin perder sesión. Clientes que violen el protocolo o hagan flood de requests son desconectados gracefully sin afectar al resto. Logs estructurados a journald y crash reports en `~/.local/state/g-os/` para diagnóstico; el compositor mismo no se recupera mágicamente (es el servidor gráfico), pero nunca debe morir por un error manejable.
10. **Experiencia Diaria (Teclado/Multimedia):** Teclas multimedia nativas (play/pausa vía MPRIS sobre D-Bus, volumen vía PipeWire/PulseAudio) con OSD visual en GTK4. Captura de pantalla integrada (región/ventana/pantalla completa) vía `wlr-screencopy` con copia al clipboard, sin depender de grim/slurp. Clipboard manager con historial accesible por atajo.
11. **Autostart:** Bloque `autostart` en KDL para comandos definidos por el usuario, más soporte del estándar XDG (`~/.config/autostart/*.desktop`) para apps del ecosistema. KDL permite desactivar entradas XDG específicas.
12. **Wallpaper:** Dibujado directamente por el compositor en el render pass de `wgpu` (base para blur y efectos futuros), no por un cliente externo. Estático primero: un wallpaper por monitor con modos fill/fit/center/tile, configurable en KDL. El formato `.tema` puede incluir o referenciar wallpapers. Wallpapers animados quedan para el futuro.
13. **Métodos de Entrada (IME):** Soporte para `text-input-v3` e `input-method-v2` para usuarios de idiomas CJK y otros métodos de entrada. Implementado vía Smithay.

## 5. Roadmap de Desarrollo (El Camino)

### Fase 0: Concepción y Arquitectura (Actual)

- Definición de crates (Workspace de Cargo).
- Setup inicial de Smithay y encendido de pantalla (DRM/KMS).
- Parser básico de KDL.

### Fase 1: El Motor Rock-Solid (Núcleo)

- Manejo de inputs (Teclado, Ratón, Touchpad).
- Lógica Padre-Hijo (Tiling vs Flotante).
- Integración XWayland y reglas anti-flickering para juegos.
- Hotplugging de monitores.
- Protocolos base `wlr-screencopy` y remote-desktop (requisito previo de los portales).
- Fractional scaling (`fractional-scale-v1`) y `presentation-time` para animaciones fluidas.
- Watchdog del shell, desconexión graceful de clientes problemáticos, logs estructurados y crash reports.

### Fase 2: El Ecosistema "Set and Forget"

- Implementación de `wlr-layer-shell` para la barra de tareas (GTK4).
- Lanzador de aplicaciones integrado.
- Centro de Configuración GUI (escritor de KDL).
- Integración con `xdg-desktop-portal` (backend propio): screencasting para OBS/Discord y selectores de archivo para navegadores. CRÍTICO para uso diario: sin esto el escritorio no es usable.
- Ciclo de vida de sesión: pantalla de bloqueo (`ext-session-lock-v1`), idle (`wlr-idle-notify-v1`) y menú de sesión con integración logind.
- Luz nocturna (`wlr-gamma-control-v1`) y protocolo `cursor-shape-v1`.
- Teclas multimedia (MPRIS/D-Bus) con OSD visual, captura de pantalla integrada y clipboard manager.
- Sistema de autostart: bloque KDL + directorio XDG (`~/.config/autostart`).
- Sistema de wallpaper dibujado por el compositor (por monitor, modos fill/fit/center/tile).
- Daemon de notificaciones (D-Bus `org.freedesktop.Notifications`) e IME (`text-input-v3` + `input-method-v2`).

### Fase 3: El "Figma" de Temas y Automatización

- Desarrollo de la app de diseño visual.
- Empaquetado de archivos `.tema`.
- Sistema de Rollback seguro.

### Fase 4: Pulido y Animaciones

- Motor de animaciones (Curvas de Bezier) usando `wgpu`.
- Documentación oficial con `mdbook`.

## 6. Empaquetado y Distribución (Control de Versiones y Distros)

- **Distro Principal (Fase Inicial):** Arch Linux. Se proveerán `PKGBUILD` y paquetes en AUR para testing rápido.
- **Soporte Futuro:** Fedora (vía COPR/rpm), Ubuntu/Debian (vía PPA/deb) y NixOS (vía flake.nix).
- **Gestión de Dependencias:** Todo el código propio debe compilarse dentro de los binarios de Rust para evitar el "infierno de dependencias". Excepción inevitable: GTK4 y su stack (pango, cairo, gdk-pixbuf) son librerías dinámicas de sistema y NO pueden embeberse en un binario estático. Dependencias del sistema: GTK4, Mesa, libinput y systemd/dbus.

## 7. Control de Versiones, Testing y Workflow de Desarrollo

- **Estilo de Commits:** Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`).
- **Branches:**
  - `main`: Estable, listo para empaquetado.
  - `dev`: Integración de nuevas features.
  - `feature/*`: Desarrollo de funcionalidades aisladas.
- **Testing (Estrategia Progresiva):**
  - **Fase 0:** Tests unitarios para lógica pura (parser KDL, validación de config, lógica de ventanas). CI básico en GitHub Actions (`cargo check` + `cargo test` en cada push).
  - **Fase 1:** Tests de integración con backend headless de Smithay (no requiere hardware real). Tests de lógica de inputs y layout.
  - **Fase 2+:** Coverage gates (mínimo 60% en lógica crítica). Tests de integración de shell con compositor.
- **Calidad de Código:**
  - `cargo clippy --all-targets --all-features -- -D warnings` (sin warnings).
  - `cargo fmt --check` (formato consistente).
  - Lint `unwrap_used` denegado en código de producción (permitido en tests).
- **CI/CD:**
  - GitHub Actions: check + clippy + test en cada push a `dev` y `main`.
  - PRs a `dev` deben pasar CI antes de merge.
  - Releases automáticos desde `main` con tags semver.

## 8. Cosas a Futuro (Visiones a largo plazo)

- **Soporte para Móviles/Híbridos:** Rotación de pantalla y gestures nativos de Wayland.
- **Hub de Plugins Comunitarios:** Una tienda integrada para descargar plugins en Lua, auditados y firmados criptográficamente para evitar malware.
- **Integración con IA Local:** Un launcher que pueda ejecutar comandos complejos del sistema operando de forma local.
- **Soporte para Tablets:** Protocolo `tablet-v2` para Wacom y dispositivos similares.
- **HDR / Color Management:** Protocolo `color-management-v1` cuando se estabilice en el ecosistema Wayland.
- **Accesibilidad:** Zoom de pantalla, lectores de pantalla (AT-SPI), y contraste alto como meta explícita a largo plazo.
- **Soporte para Tablets:** Protocolo `tablet-v2` para Wacom y dispositivos similares.
- **HDR y Gestión de Color:** Protocolo `color-management-v1` cuando se estabilice en el ecosistema Wayland.
- **Accesibilidad:** Zoom, lectores de pantalla y otras herramientas de accesibilidad como meta explícita.

## 9. Instrucciones para la IA / Agente de Código

Cuando escribas código para este proyecto:

1. Piensa primero en la estabilidad antes que en el rendimiento. Un sistema que no se rompe es prioridad.
2. Separa la lógica del compositor (`core`) de la interfaz gráfica (`shell`).
3. Usa tipos fuertes. Crea Enums y Structs para representar estados de ventanas (Ej: `WindowState::Tiling`, `WindowState::Floating`, `WindowState::Fullscreen`).
4. Si tienes que tomar una decisión de arquitectura no descrita aquí, pregunta o elige la opción más simple y mantenible. Evita la complejidad innecesaria.

## 10. Referencias de Diseño y UX (Inspiraciones Visuales)

El objetivo visual no es clonar a KDE o GNOME, sino superar la estética de los mejores "rices" de la comunidad, pero de forma nativa y estable.

### Referencias Principales

1. **end_4 (Hyprland + AGS):**
   - **Tomar:** Su fluidez, el uso de espacios de trabajo dinámicos, widgets contextuales que aparecen y desaparecen, y un lanzador de aplicaciones (launcher) que parece de ciencia ficción pero minimalista.
   - **Cómo lo lograremos:** Usando GTK4 y `gtk4-layer-shell` para crear interfaces escalables y animadas con CSS, sin depender de JavaScript inestable.
2. **jakoolit (Hyprland + Quickshell):**
   - **Tomar:** Su extrema coherencia visual. Cada elemento (barra, menú, notificación) usa la misma paleta de colores, bordes redondeados perfectos y sombras suaves.
   - **Cómo lo lograremos:** Con el "Figma de Temas" integrado, forzando que todos los componentes del shell compartan variables de diseño (colores, radios) definidas en el archivo KDL.
3. **Caelestia (Estética de escritorio premium):**
   - **Tomar:** El enfoque en la elegancia, tipografía impecable, animaciones que no marean pero se sienten "pesadas" y de alta calidad, y un uso espectacular del blur (desenfoque de fondo).
   - **Cómo lo lograremos:** Implementando un motor de renderizado en `wgpu` que soporte desenfoque gaussiano en tiempo real para los fondos de la barra de tareas y las notificaciones.

### Reglas de UX / UI Derivadas de estas Referencias

- **Atajos de Teclado Intuitivos:** El sistema debe ser 100% operable con el teclado (estilo Vim o Super+Teclas direccionales), pero sin frustrar al usuario de ratón.
- **Contexto Visual:** La barra o los widgets deben reaccionar al contexto (ej: si hay audio reproduciéndose, aparecen controles multimedia discretos; si no, desaparecen).
- **Animaciones Significativas:** Las animaciones no son decorativas, funcionales. Si una ventana se cierra, debe encogerse hacia su icono en el dock/barra. Las transiciones entre escritorios deben ser tipo "carrusel" suave.
- **Blur Real:** Como nosotros controlamos el compositor, implementaremos desenfoque gaussiano en el render pass de `wgpu` (shaders en la GPU) para ventanas y barras, con acceso directo a los buffers de fondo. Aclaración técnica: KMS/DRM no provee blur; el desenfoque vive en el compositor, algo que AGS y Waybar solo pueden emular de forma costosa.

<!-- OPENWIKI:START -->

## OpenWiki

This repository has a generated `openwiki/` evidence index. It is optional just-in-time context, not required startup reading.

- Treat source code and tests as authoritative. A brief's unknowns and review items are verification gaps, not automatic requirements.
- Prefer the narrowest quiet validation that proves the changed behavior. Preserve complete failure output.

The scheduled OpenWiki GitHub Actions workflow refreshes the repository wiki. Do not hand-edit generated OpenWiki pages unless explicitly asked; prefer updating source code/docs and letting OpenWiki regenerate.

<!-- OPENWIKI:END -->

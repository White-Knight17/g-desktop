1. Lenguaje y Arquitectura Base

   Rust (Avanzado): Manejo estricto de Ownership, Borrowing, Lifetimes, y Pattern Matching. Uso de Traits para abstraer componentes.
   Cargo Workspaces: Manejo de múltiples crates en un solo repositorio (core, shell, config, theming).
   Manejo de Errores en Rust: Uso exhaustivo de Result, Option, el operador ? y la librería anyhow / thiserror. Cero uso de unwrap() en producción.

2. El Núcleo del Compositor (Wayland y Hardware)

   Smithay: Uso de EventLoop, manejo del State, registro de globals de Wayland y gestión de clientes.
   Protocolo Wayland: Entender a fondo wl_surface, xdg_toplevel, xdg_popup, y cómo los clientes (apps) dibujan sus ventanas.
   DRM/KMS (Direct Rendering Manager): Cómo Linux habla con la tarjeta gráfica. Entender qué son los CRTCs, Connectors, y cómo hacer Direct Scan-out (vital para que los juegos no parpadeen).
   libinput: Manejo a bajo nivel de eventos de teclado, ratón y touchpad (gestos).
   XWayland: Integración del servidor X11 embebido. Manejo de ventanas transient for (hijas), foco de teclado e interceptación de cambios de geometría (el fix para Prince of Persia/Wine).

3. Renderizado y Gráficos

   wgpu (Vulkan/WebGPU): Para renderizar las texturas de las ventanas en la pantalla de forma acelerada por hardware.
   tiny-skia (2D Vector): Para dibujar los bordes de las ventanas, esquinas redondeadas y sombras (estilo CSS) sin consumir recursos de la GPU innecesariamente.
   Gestión de Buffers: Entender cómo recibir los píxeles de una app (vía DMA-BUF o SHM) y ponerlos en la pantalla.

4. Interfaz Gráfica y Shell (GTK4)

   GTK4 + Relm4: Construcción de interfaces de usuario reactivas en Rust. Creación del Centro de Configuración y la app de diseño "Figma".
   gtk4-layer-shell: El protocolo de Wayland que permite anclar la barra de tareas, el launcher y las notificaciones a los bordes de la pantalla.
   Diseño de UI/UX: Principios de diseño centrado en el usuario. Hacer que las cosas funcionen con 2 clics y sin leer manuales.

5. Configuración y Scripting

   KDL (knus): Parseo de archivos declarativos. Derivar structs de Rust desde un archivo KDL.
   File Watcher (notify crate): Escuchar cambios en el archivo de configuración en tiempo real para aplicarlos sin reiniciar el compositor.
   Lua (mlua): Embeber Lua en Rust. Creación de un sandbox seguro (quitar permisos de os e io) y exposición de la API del compositor (ej: compositor.move_window()).

6. Integración de Sistema y IPC

   Sockets Unix: Creación de un servidor IPC local para que la barra de tareas y el compositor se comuniquen (vía JSON).
   D-Bus (zbus): Para integrar el centro de notificaciones, controlar el volumen del sistema (PulseAudio/PipeWire), el brillo y la batería.
   xdg-desktop-portal: Implementación de los portales necesarios para que OBS Studio pueda capturar la pantalla y para que los navegadores puedan abrir selectores de archivos.

7. Empaquetado y DevOps

   Git / Conventional Commits: Uso estricto de commits estructurados (feat:, fix:, chore:) para mantener un historial limpio.
   Empaquetado Arch (PKGBUILD): Creación de paquetes para AUR (Arch User Repository) para la fase inicial de testing.
   CI/CD (GitHub Actions): Automatización para que cada vez que hagas un push, el código se compile y pase los tests automáticamente.

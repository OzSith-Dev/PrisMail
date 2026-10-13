# Handoff de OzMail para Codex en Visual Studio Code

Actualizado: 13 de octubre de 2026. Este documento resume el trabajo y los acuerdos del chat anterior; no es una transcripción completa. Lee también `README.md`, `ARCHITECTURE.md`, `ROADMAP.md` y `CHANGELOG.md`, y verifica el estado local antes de modificarlo.

## Objetivo y preferencias del usuario

- Desarrollar OzMail como cliente de correo **desktop para macOS y Windows**, con Tauri 2. El usuario quiere abrir una ventana nativa, no quedarse solo con la demo en el navegador.
- La referencia visual es Spark: tres columnas, tema gris carbón, selección azul, menús desplegables y cuentas expandibles bajo la bandeja de entrada.
- La petición más reciente de producto fue tener animaciones fluidas al abrir/cerrar el acordeón y los demás elementos. Ya se implementó un primer conjunto, probado en Chromium; queda revisarlo en la ventana nativa y ajustar con el usuario.
- Mantener marca, iconos y recursos propios. No se incluyeron recursos propietarios de Spark.
- Hablar en español, dar instrucciones concretas y continuar con autonomía dentro de lo autorizado.
- Se autorizaron commits locales. **No hacer push, publicar ni crear una entrega remota sin autorización explícita.** El usuario autorizó después publicar únicamente este `handoff.md` en GitHub; esa autorización no incluye subir la implementación de la app.
- No borrar cambios locales ni reiniciar el proyecto. Examinar `git status` y las instrucciones locales aplicables antes de editar.

## Ubicación y entregas

Repositorio de referencia: `OzSith-Dev/OzMail`, inicialmente seleccionado en `main`.

En la nube, el checkout usado fue `/workspace/OzMail`. **Esta ruta no existe por defecto en el Mac del usuario.** Su carpeta original local fue `/Users/ozsith/Proyectos/OzMail`.

Se entregaron archivos ZIP descargables con código, sin la carpeta `.git`:

- `OzMail-V1R01.zip`: persistencia y adjuntos, anterior al nuevo tema.
- `OzMail-Tema.zip`: tema y desplegables; se descomprime en `OzMail-Tema/`.
- **`OzMail-Animaciones.zip`**: entrega más reciente de código, tema y animaciones; se descomprime en `OzMail-Animaciones/`.
- `OzMail-Animaciones.mp4`: demostración de animaciones grabada en Chromium; no muestra una ventana Tauri nativa.

Estos artefactos estaban fuera del checkout, bajo `/workspace`, y no se deben asumir disponibles en otra máquina. El usuario puede estar trabajando con una carpeta extraída del ZIP, sin historial Git. No recomendar `git pull` ni asumir que GitHub contiene las últimas modificaciones.

## Estado de GitHub al publicar este handoff

Se comprobó `origin/main`: apuntaba al commit inicial `7cad46e`, con el README inicial y sin el código de la app. Esta publicación añade únicamente `handoff.md`. Los archivos de implementación y commits descritos aquí **siguen siendo locales a la nube o a los ZIP entregados**. Si abres solo un clon de GitHub, no encontrarás todavía `package.json`, `src/` ni `src-tauri/`; usa la entrega descargada del usuario para continuar y solicita autorización antes de publicar el código.

## Estado funcional

Versión de trabajo: **V1R01 en desarrollo**, paquetes `1.1.0`. La UI aún usa el nombre propio **Mail Desktop**. No confundir este nombre con ausencia del proyecto OzMail.

Stack: React, TypeScript, Vite, Tailwind/CSS, Zustand, Radix UI, Lucide; Tauri 2, Rust y SQLite.

Implementado:

- Interfaz de tres columnas, 3 cuentas ficticias, 50 mensajes y 3 borradores iniciales.
- Carpetas, categorías, búsqueda, filtros, favoritos, acciones individuales/múltiples, archivo, papelera con confirmación y recuperación.
- Pospuestos vencidos regresan al iniciar y cada minuto con la UI abierta.
- Lectura de HTML sanitizado con DOMPurify, iframe aislado y CSP restrictiva; recursos remotos bloqueados.
- Redacción, respuestas, CC/CCO, validación, minimización, borradores y archivos adjuntos con bytes reales persistidos.
- Tema claro/oscuro/sistema, acentos y preferencias persistentes; diseños para ventanas estrechas.
- Atajos de teclado, navegación y protección de cambios ante fallos de guardado.

**No hay cuentas reales, OAuth, Gmail/Outlook/IMAP/SMTP, sincronización, envío real ni IA.** El botón `Enviar · demo` valida y conserva el borrador; no debe fingir un envío exitoso.

## Tema y menús recientes

- Instalaciones nuevas: oscuro con azul. Preferencias anteriores se conservan; para aplicar la referencia usar **Bandeja de entrada → Oscuro con azul**.
- Paleta oscura: lateral `#1f2022`, lista `#27292c`, fondo `#202123`, tarjeta `#252729`, selección de bandeja `#0656ce`, acento `#368bf5`.
- `src/components/layout/AccountMenu.tsx`: selector de cuentas mediante Radix DropdownMenu.
- `src/components/mail/InboxMenu.tsx`: menú de bandeja, filtro de no leídos y presets de apariencia.
- `Sidebar.tsx`: cuentas anidadas y expandibles, barra lateral plegable y redimensionable.
- `Reader.tsx`: asunto y tarjeta de conversación; la apariencia del documento del iframe se genera en `src/utils/safeHtml.ts`.
- `src/app/App.tsx` solicita el tema de la ventana mediante Tauri `setTheme`; permiso añadido en `src-tauri/capabilities/default.json`. Su resultado nativo sigue pendiente de verificar.

## Animaciones recientes

Implementación principal en `src/styles/app.css`, sección final de movimiento compartido:

- Acordeón mantenido en el DOM: grid `1fr ↔ 0fr`, opacidad y curva `cubic-bezier(0.22, 1, 0.36, 1)`, duración 280 ms. Permite invertir el movimiento sin esperar al final.
- Flecha gira; cuentas cerradas tienen `inert` y `aria-hidden`, evitando foco en contenido oculto.
- Menús Radix: entrada 200 ms, salida 140 ms, transform-origin del componente.
- Ventanas: entrada 280 ms, salida 160 ms; overlay y tooltips animados.
- Barra lateral anima el ancho, pero desactiva la transición durante el arrastre del separador.
- Lectura entra suavemente al cambiar de mensaje; compositor minimizado también tiene entrada.
- `prefers-reduced-motion: reduce` deshabilita las animaciones y transiciones.

Para permitir salidas reales, `Settings` recibe `open` y permanece montado después de su primera carga. `Compose` conserva su estado durante el cierre: primero guarda, luego cierra el Modal y espera 170 ms antes de avisar al padre; con movimiento reducido no espera. **Preservar el orden de guardado y los bloqueos de cargas de archivos.**

`src/components/ui/dialog.tsx` captura/restaura el foco del elemento que abrió la ventana. `src/test/setup.ts` incluye un mock de ResizeObserver, ausente en jsdom y necesario para los tooltips Radix al devolver foco. Las pruebas del navegador usan el observer real.

## Persistencia y puntos que no deben romperse

- `src/stores/mailStore.ts`: Zustand persist, clave `mail-desktop-v1`, versión de estado 1; espera hidratación antes de sembrar mocks.
- `src/services/storage/persistence.ts`: localStorage en web; snapshot mediante IPC/SQLite en nativo. Agrupa escrituras durante 200 ms, las serializa, conserva pendientes ante errores y permite reintentar.
- No reemplazar datos tras errores de lectura o ante versiones incompatibles. Un estado vacío guardado no se repuebla con mocks.
- Adjuntos: IndexedDB en web y SQLite BLOB en nativo, separados del JSON. Referencias `contentId` inmutables; solo enlazar metadatos después de guardar bytes.
- Límites de nuevas cargas: 10 archivos, 10 MiB por archivo, 20 MiB por borrador; contenido SQLite total 100 MiB.
- Eliminar contenido solo después de guardar correctamente los metadatos y verificar referencias compartidas. Interrupciones pueden dejar archivos huérfanos; limpieza por antigüedad pendiente.
- `uploadBarrier.ts` y `shutdown.ts` protegen cargas y guardados al cerrar. El comportamiento de cierre de la ventana Tauri está preparado pero no validado de extremo a extremo.
- Rust: `src-tauri/src/database.rs`, migraciones 001/002/003 y crate independiente `src-tauri/crates/mail-storage`. Pruebas SQLite sin necesidad de GTK/WebKit.
- Datos de demostración sin cifrado. Adaptador de credenciales del SO reservado para futuros proveedores, sin conexión real al frontend.

## Cómo ejecutar en el Mac

Primero comprobar qué carpeta abrió el usuario en VS Code. Usar la terminal integrada en la raíz que contiene `package.json` y `src-tauri/`. Si usa el último ZIP en `Proyectos`:

```sh
cd /Users/ozsith/Proyectos/OzMail-Animaciones
node --version
npm --version
cargo --version
npm ci
npm run tauri -- dev
```

Requisitos fijados: Node **24.19.0** (rango admitido 24.19.x hasta antes de 25), Rust **1.99.0**, Xcode Command Line Tools. Consultar `.nvmrc`, `.node-version` y `rust-toolchain.toml`.

El usuario inicialmente no tenía npm; luego consiguió instalar dependencias y ejecutar Vite. En su último error nativo mostrado faltaba **cargo**: `failed to run cargo metadata ... No such file or directory`. Ya tenía las herramientas de Xcode. Se indicó instalar Rust mediante rustup; **no hay confirmación de que haya arrancado la app nativa**.

Si falta cargo, revisar instalación de rustup y PATH en el Mac. Fuente oficial: <https://rustup.rs/>. Si Rust ya está instalado, puede ser necesario abrir una terminal nueva o cargar `source "$HOME/.cargo/env"`.

`npm run dev` solo inicia la demo web. `npm run tauri -- dev` arranca Vite automáticamente y abre escritorio; evitar otro servidor ocupando el puerto 1420. Compilar instaladores con `npm run tauri -- build` en la plataforma correspondiente. Firma y notarización no están configuradas.

## Validación conocida

Última entrega de animaciones:

- **49 pruebas unitarias** Vitest aprobadas.
- **14 flujos de navegador** Playwright con Chromium aprobados, incluidos acordeón reversible, salida de menús/ventanas, foco y movimiento reducido.
- ESLint, TypeScript/build, formato y revisión de whitespace aprobados.
- **15 pruebas SQLite** aprobadas en el incremento anterior de persistencia; el cambio visual no modificó almacenamiento Rust.

No se verificaron compilación/ejecución nativa en macOS o Windows, puente IPC completo, rendimiento nativo ni instaladores. Linux carecía de bibliotecas de desarrollo GTK/GLib/WebKit y no permitió instalarlas. Los workflows de escritorio están preparados, pero no se ejecutaron.

Comandos normales desde la raíz:

```sh
npm test
npm run lint
npm run format:check
npm run build
npm run test:db
npm run test:e2e
```

En la nube original, Chromium era `/usr/bin/chromium` y Rust estaba instalado dentro de `/workspace`; estos comandos son exclusivos de ese entorno:

```sh
PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH=/usr/bin/chromium npm run test:e2e
CARGO_HOME=/workspace/.cargo RUSTUP_HOME=/workspace/.rustup /workspace/.cargo/bin/cargo test --locked --manifest-path src-tauri/Cargo.toml -p mail-storage
```

## Historial local relevante

Último commit de implementación al redactar este handoff: `469330b`.

| Commit    | Contenido                                                |
| --------- | -------------------------------------------------------- |
| `469330b` | Animaciones reversibles, ventanas/menús y foco           |
| `538d8fb` | Tema gris carbón/azul y navegación desplegable           |
| `32f909e` | Documentación de adjuntos persistentes y límites nativos |
| `999fc2b` | Adjuntos durables frontend y protección de cargas        |
| `fc3020e` | Bytes de adjuntos en SQLite y limpieza por referencias   |

## Próximos pasos recomendados

1. Revisar la carpeta local, las herramientas instaladas y cualquier modificación del usuario; no asumir que su copia coincide con la nube.
2. Resolver cargo/PATH si sigue faltando y abrir la **ventana Tauri real en el Mac**.
3. Revisar junto al usuario tema, menús, animaciones y movimiento reducido dentro de la webview nativa. Ajustar fluidez con observaciones reales, sin afirmar equivalencia exacta con Spark.
4. Verificar persistencia tras reiniciar la app, archivos binarios, cierre seguro y comportamiento ante fallos en el entorno nativo.
5. Solo después, seguir el roadmap autorizado. La siguiente tarea concreta debe venir del usuario; no implementar proveedores reales ni publicar por inferencia.

## Prompt sugerido para retomar

> Lee `handoff.md` y la documentación del proyecto. Inspecciona mi carpeta y los requisitos instalados. Ayúdame a ejecutar OzMail como app desktop en este Mac y a comprobar el tema, los desplegables y las animaciones. Conserva mis cambios y datos. No hagas push ni publiques sin mi autorización.

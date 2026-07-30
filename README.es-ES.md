

# QA Studio

Una plataforma de pruebas de extremo a extremo sin código impulsada por Playwright. Crea, registra, ejecuta y gestiona pruebas automatizadas del navegador a través de una interfaz visual intuitiva: no se requiere código.

![Playwright](https://img.shields.io/badge/Playwright-45ba4b?style=for-the-badge&logo=playwright&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=for-the-badge&logo=fastify&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

## Características

### Pruebas principales
- **Constructor visual de pruebas** — Interfaz de arrastrar y soltar con 17 tipos de acción, ayudantes de selectores y edición en vivo de pasos
- **Pruebas multínavegador** — Ejecuta pruebas en Chromium, Firefox y WebKit
- **Grabación de pruebas** — Registra interacciones del navegador vía transmisión WebSocket con generación inteligente de selectores (prioridad de 10 niveles con validación de unicidad)
- **Registro de retardos** — Opcionalmente captura los tiempos naturales entre acciones como pasos de espera automáticos
- **Ejecución en vivo** — Observa el progreso de la prueba en tiempo real con transmisión SSE paso a paso
- **Grabación de vídeo** — Cada ejecución de prueba se captura automáticamente como vídeo
- **Capturas de fallo** — Capturas de pantalla automáticas ante fallos de pasos
- **Cursor visual del ratón** — Un indicador de punto rojo sigue al ratón durante las ejecuciones de navegador real

### Regresión visual
- **Gestión de líneas base** — Establece capturas de referencia a partir de ejecuciones exitosas
- **Comparación a nivel de píxel** — Detecta diferencias visuales usando pixelmatch
- **Visor de diferencias** — Comparación lado a lado con porcentaje de diferencia
- **Flujo de aprobación/rechazo** — Revisa y gestiona cambios visuales

### Flujos reutilizables y flujo de control
- **Flujos reutilizables** — Crea secuencias de pasos compartidas y haz referencia a ellas en varias pruebas
- **Pasos condicionales** — Bloques if/else/end-if con 6 tipos de condición
- **Bucles** — Bloques loop/end-loop con iteraciones máximas configurables
- **Anidación** — Soporte completo para estructuras de flujo de control anidadas

### Suites de pruebas y ejecución paralela
- **Suites de pruebas** — Agrupa pruebas en colecciones con nombre
- **Ejecuciones por lotes** — Ejecuta todas las pruebas del proyecto o una suite específica
- **Ejecución paralela** — Concurrencia configurable (1–5 pruebas simultáneas)
- **Historial de ejecuciones de suites** — Rastrea resultados de ejecuciones por lotes a lo largo del tiempo

### Panel de analíticas
- **Tendencias de tasa de éxito** — Historial diario de éxito/fallo de 30 días
- **Detección de pruebas inestables** — Puntuación automática de inestabilidad basada en alternancias de estado
- **Salud de las pruebas** — Desglose de pruebas exitosas, fallidas y sin probar
- **Métricas resumidas** — Pruebas totales, ejecuciones, tasa de éxito y duración promedio

### Programación y mantenimiento
- **Ejecuciones programadas** — Ejecución automatizada de pruebas basada en cron
- **Limpieza de datos** — Retención configurable para ejecuciones antiguas, capturas y vídeos

### Gestión de datos
- **Clonación de pruebas** — Duplica pruebas con un clic
- **Exportar/Importar** — Exporta pruebas individuales o proyectos completos como JSON; importa con remapeo de ID de flujo
- **Historial paginado** — Navegación eficiente de historiales de ejecución grandes

### Configuración del navegador
- **Emulación de dispositivos** — Prueba en más de 17 dispositivos preconfigurados (iPhone 15, iPad Pro, Galaxy S24, Chrome de escritorio, etc.) con configuración automática de área de visualización, agente de usuario, toque y escala
- **Modo navegador real** — Usa Chrome del sistema para omitir la detección de bots (Cloudflare, Akamai, etc.)
- **Permisos del navegador** — Concede geolocalización, cámara, micrófono, portapapeles y notificaciones
- **Geolocalización simulada** — Establece coordenadas de latitud/longitud personalizadas
- **Retardo por paso** — Retardo configurable (ms) antes de cada paso para manejar páginas de carga lenta
- **Área de visualización y tiempo de espera** — Configuraciones del navegador configurables por prueba

### Interfaz/Experiencia de usuario
- **Organización de proyectos** — Agrupa pruebas por proyecto con URLs base y variables de entorno
- **Notificaciones emergentes** — Retroalimentación de éxito/error para todas las acciones
- **Diálogos de confirmación** — Diálogos modales estilizados para operaciones destructivas (eliminar proyecto/prueba/flujo) y advertencias (cambio de dispositivo)
- **Búsqueda y filtrado** — Encuentra pruebas por nombre y filtra por estado

## Inicio rápido

### Requisitos previos

- **Node.js** >= 20.0.0
- **pnpm** (`npm install -g pnpm`)
- **Google Chrome** (opcional — solo requerido para el modo navegador real)

### Configuración

```bash
# Clona el repositorio
git clone <repo-url>
cd qa-studio

# Configuración con un solo comando: instala dependencias, navegadores de Playwright e inicializa la base de datos
pnpm setup
```

### Ejecutar

```bash
pnpm dev
```

Esto inicia tanto el servidor API como el panel de control en paralelo:

| Servicio   | URL                  |
|-----------|----------------------|
| Panel     | http://localhost:5173 |
| API       | http://localhost:3001 |

## Guía de uso

### 1. Crear un proyecto

Abre http://localhost:5173 y haz clic en **Nuevo proyecto**. Asígname un nombre y opcionalmente una URL base. Los proyectos agrupan pruebas relacionadas y comparten variables de entorno.

### 2. Crear una prueba

Dentro de un proyecto, haz clic en **Nueva prueba**. Esto abre el Constructor de pruebas.

### 3. Construye tu prueba

El Constructor de pruebas tiene un diseño de tres paneles:

- **Izquierda: Paleta de acciones** — Haz clic en acciones para añadir pasos. Las acciones estándar (navegar, hacer clic, rellenar, etc.) y el flujo de control (if/else, bucles) se agrupan por separado.
- **Centro: Lista de pasos** — Tus pasos de prueba en orden de ejecución. Arrastra para reordenar. Los pasos de flujo de control están visualmente indentados para mostrar la anidación.
- **Derecha: Editor de pasos** — Configura las propiedades del paso seleccionado (selector, valor, condiciones, etc.).

### 4. Grabar una prueba

Haz clic en el botón **Grabar** para abrir la barra de grabación. Introduce una URL de inicio, selecciona opcionalmente un dispositivo y activa **Registrar retardos**, luego haz clic en **Iniciar grabación**. Se abre una ventana del navegador en primer plano que captura tus interacciones:

- Los clics, entrada de texto, selección de menús desplegables y alternancia de casillas se registran automáticamente
- Los selectores se generan usando un sistema inteligente de prioridad de 10 niveles con **validación de unicidad**:
  1. `data-testid` → 2. `id` → 3. `name` attr → 4. **unique class** → 5. `placeholder` → 6. `aria-label` → 7. `label` → 8. `role+name` → 9. `text content` → 10. CSS path
- Cada selector candidato se valida mediante `querySelectorAll` para asegurar que coincida exactamente con un elemento
- Los nombres de clase dinámicos/generados (módulos CSS, styled-components, etc.) se filtran automáticamente
- La entrada de texto tiene rebote (800 ms) para capturar valores completos
- **Registrar retardos** — Cuando está habilitado, las pausas naturales entre acciones (>500 ms) se capturan como pasos de espera
- Haz clic en **Detener grabación** para guardar los pasos capturados en tu prueba

### 5. Ejecutar tu prueba

Haz clic en **Ejecutar prueba** en la esquina superior derecha. Los cambios no guardados se guardan automáticamente antes de ejecutar. La ejecución transmite el progreso en tiempo real: cada paso muestra su estado a medida que se ejecuta.

### 6. Ver resultados e historial

Después de que se completa una ejecución, el panel **Detalles de ejecución** muestra:

- Estado de éxito/fallo y duración total
- Resultados paso a paso con tiempos individuales
- Mensajes de error para pasos fallidos
- Capturas de pantalla y vídeos de la ejecución
- Diferencias de regresión visual (si existen pasos de captura de pantalla)

Haz clic en el botón **Ejecuciones** para navegar por el historial de ejecuciones paginado. Haz clic en cualquier ejecución para ver todos sus detalles.

### 7. Flujos reutilizables

Navega a **Flujos** desde la página del proyecto. Crea un flujo con una secuencia de pasos y luego haz referencia a él en cualquier prueba usando la acción **Usar flujo**. Los flujos pueden hacer referencia a otros flujos hasta 10 niveles de profundidad.

### 8. Regresión visual

Añade pasos de **Captura de pantalla** a tu prueba. Después de una ejecución exitosa, abre el panel **Líneas base** y haz clic en **Establecer líneas base desde la ejecución**. Las futuras ejecuciones compararán automáticamente las capturas con las líneas base y reportarán diferencias a nivel de píxel con controles de aprobación/rechazo.

### 9. Suites de pruebas y ejecuciones por lotes

Crea suites para agrupar pruebas. Ejecuta todas las pruebas de un proyecto o una suite específica con concurrencia configurable (1–5 pruebas paralelas). El panel de progreso de ejecución por lotes muestra el estado en vivo de cada prueba.

### 10. Ejecuciones programadas

Crea programaciones con expresiones cron para ejecutar pruebas automáticamente. Elige entre preajustes o introduce sintaxis cron personalizada. Habilita/deshabilita programaciones y visualiza el estado de la última ejecución.

### 11. Variables de entorno

Abre el panel **Variables** desde la página de pruebas del proyecto. Define pares clave-valor que se sustituyen en los campos de pasos usando la sintaxis `{{clave}}`. Las variables funcionan en todos los campos de pasos basados en texto (URLs, selectores, valores, etc.).

### 12. Exportar e importar

- **Exportar una prueba**: Descarga una prueba individual como JSON desde la lista de pruebas
- **Exportar un proyecto**: Descarga todas las pruebas y flujos como un paquete JSON
- **Importar**: Sube un archivo JSON a un proyecto. Los ID de flujo se remapean automáticamente para evitar conflictos.

### 13. Panel de analíticas

Haz clic en **Panel de control** desde la página del proyecto para ver:

- **Tarjetas resumidas** — Pruebas totales, tasa de éxito, ejecuciones totales, duración promedio
- **Gráfico de tendencias** — Barras apiladas de éxito/fallo diario durante 30 días
- **Pruebas inestables** — Pruebas clasificadas por puntuación de inestabilidad con puntos de resultados recientes
- **Salud de las pruebas** — Desglose de pruebas exitosas, fallidas y sin probar

## Acciones disponibles

| Acción | Descripción | Campos clave |
|--------|-------------|------------|
| **Navegar** | Ir a una URL | `url` |
| **Hacer clic** | Hacer clic en un elemento | `selector` |
| **Rellenar** | Escribir texto en un campo | `selector`, `value` |
| **Seleccionar** | Elegir una opción de menú desplegable | `selector`, `value` |
| **Marcar** | Marcar una casilla | `selector` |
| **Desmarcar** | Desmarcar una casilla | `selector` |
| **Pasar el ratón** | Pasar el ratón sobre un elemento | `selector` |
| **Pulsar tecla** | Pulsar una tecla del teclado | `key` |
| **Esperar** | Esperar por tiempo, selector o URL | `waitType`, `value` |
| **Captura de pantalla** | Capturar la página | `name`, `fullPage` |
| **Afirmar** | Verificar una condición | `assertType`, `selector`, `condition`, `value` |
| **Usar flujo** | Ejecutar un flujo reutilizable | `flowId` |
| **Si** | Iniciar bloque condicional | `condition` |
| **Si no** | Rama alternativa del bloque si | — |
| **Fin si** | Cerrar bloque condicional | — |
| **Bucle** | Iniciar bloque de bucle | `condition`, `maxIterations` |
| **Fin bucle** | Cerrar bloque de bucle | — |

### Tipos de afirmación

| Tipo | Qué verifica |
|------|----------------|
| `visible` | El elemento es visible en la página |
| `hidden` | El elemento no es visible |
| `text` | El contenido de texto del elemento coincide |
| `url` | La URL actual coincide |
| `title` | El título de la página coincide |
| `value` | El valor del campo de entrada coincide |

### Condiciones de afirmación

- **equals** — Coincidencia exacta
- **contains** — Coincidencia de subcadena
- **matches** — Coincidencia de expresión regular

## Flujo de control

### Si / Si no / Fin si

Envuelve pasos en bloques condicionales para ejecutarlos solo cuando se cumpla una condición:

```
Si (element-exists: "#login-button")
  → Hacer clic: #login-button
  → Rellenar: #username, "admin"
Si no
  → Hacer clic: #dashboard-link
Fin si
```

### Bucle / Fin bucle

Repite un bloque de pasos mientras se mantenga una condición:

```
Bucle (element-exists: ".next-page", max: 5)
  → Hacer clic: .next-page
  → Esperar: 1000ms
Fin bucle
```

### Tipos de condición

| Condición | Descripción | Campos |
|-----------|-------------|--------|
| `element-exists` | El elemento está presente en el DOM | `selector` |
| `element-not-exists` | El elemento no está presente | `selector` |
| `variable-equals` | La variable de entorno es igual al valor | `variable`, `value` |
| `variable-contains` | La variable de entorno contiene la subcadena | `variable`, `value` |
| `url-matches` | La URL actual coincide exactamente | `value` |
| `url-contains` | La URL actual contiene la subcadena | `value` |

## Configuración de prueba

Cada prueba tiene configuraciones accesibles desde el encabezado del constructor:

| Ajuste | Predeterminado | Descripción |
|---------|---------|-------------|
| Dispositivo | Personalizado | Emular un dispositivo (iPhone 15, iPad Pro, Galaxy S24, etc.): configura automáticamente el área de visualización, agente de usuario, toque y escala |
| Navegador | Chromium | `chromium`, `firefox` o `webkit` (seleccionado automáticamente cuando se elige un dispositivo) |
| Área de visualización | 1280×720 | Dimensiones de la ventana del navegador (sobreescritas por la selección de dispositivo) |
| Tiempo de espera | 30000ms | Tiempo de espera máximo por paso (1s–120s) |
| Retardo por paso | 0ms | Retardo antes de que se ejecute cada paso (0–10000ms) |
| Headless | true | Ejecutar sin ventana de navegador visible |
| Navegador real | false | Usar Chrome del sistema con anti-detección y cursor de ratón visible |
| Permisos | none | Permisos del navegador a conceder |
| Geolocalización | none | Coordenadas de latitud/longitud simuladas |

### Permisos del navegador

Concede permisos a nivel de navegador por prueba:

- Geolocalización
- Cámara
- Micrófono
- Portapapeles (lectura/escritura)
- Notificaciones

### Geolocalización simulada

Cuando se concede el permiso de geolocalización, puedes establecer coordenadas personalizadas (latitud, longitud) que devolverá `navigator.geolocation`.

## Modo navegador real

Algunos sitios web usan servicios de detección de bots (Cloudflare Turnstile, Akamai, etc.) que bloquean los navegadores automatizados. La opción **Navegador real** cambia del Chromium integrado de Playwright a tu Chrome instalado en el sistema.

| Método de detección | Predeterminado (Chromium) | Modo navegador real |
|------------------|--------------------|-------------------|
| Detección headless | Headless Chromium | Chrome real con interfaz |
| `navigator.webdriver` | `true` (detectado) | Parcheado a `false` |
| Huella digital del navegador | Build de Playwright Chromium | Binario real de Chrome |
| Banderas de automatización | Presentes | Desactivadas |
| Agente de usuario | Predeterminado de Playwright | Agente de usuario realista de Chrome |
| Cursor del ratón | No visible | Indicador de punto rojo con animación de clic |

**Cuándo usarlo:**
- **Desactivado (predeterminado)** — Para la mayoría de sitios. Más rápido, se ejecuta headless.
- **Activado** — Para sitios con Cloudflare, Akamai u otra protección contra bots. Se ejecuta con interfaz y un cursor de ratón rojo visible que sigue las interacciones.

Requiere Google Chrome instalado en la máquina del servidor.

## Emulación de dispositivos

Selecciona un dispositivo desde el menú desplegable en el constructor de pruebas para emular dispositivos reales. Cada perfil de dispositivo configura:

- **Área de visualización** — Dimensiones de pantalla específicas del dispositivo
- **Agente de usuario** — Cadena de navegador específica del dispositivo
- **Factor de escala del dispositivo** — Escalado Retina/HiDPI
- **Soporte táctil** — Habilita eventos táctiles para dispositivos móviles
- **Bandera móvil** — Activa comportamientos específicos de sitios web para móviles
- **Motor del navegador** — Selecciona automáticamente el motor correcto (p. ej., WebKit para iPhones)

### Dispositivos disponibles

| Categoría | Dispositivos |
|----------|---------|
| **Teléfonos** | iPhone 15 Pro Max, iPhone 15 Pro, iPhone 15, iPhone 14, iPhone SE (3ª gen), Galaxy S24, Galaxy A55, Pixel 7, Pixel 5 |
| **Tabletas** | iPad Pro 11, iPad (gen 11), iPad Mini, Galaxy Tab S9 |
| **Escritorio** | Desktop Chrome, Desktop Safari, Desktop Firefox, Desktop Chrome HiDPI |

Selecciona **Área de visualización personalizada** para usar ancho/alto manuales en lugar de un perfil de dispositivo.

**Nota:** El dispositivo se bloquea después de grabar. Cambiar el dispositivo en una prueba con pasos existentes muestra una advertencia, ya que los pasos grabados en un dispositivo (p. ej., menú hamburguesa móvil) pueden no funcionar en otro (p. ej., barra de navegación de escritorio).

## Estructura del proyecto

```
qa-studio/
├── apps/
│   ├── dashboard/                   # Frontend React (Vite + Tailwind)
│   │   └── src/
│   │       ├── components/
│   │       │   ├── ActionPalette.tsx       # Barra lateral de selector de tipo de acción
│   │       │   ├── BaselineManager.tsx     # Gestión de líneas base de regresión visual
│   │       │   ├── BatchRunProgress.tsx    # Rastreador de progreso de suite/lote
│   │       │   ├── ConfirmDialog.tsx       # Modal de confirmación reutilizable
│   │       │   ├── EnvironmentVariablesModal.tsx  # Editor de variables del proyecto
│   │       │   ├── Layout.tsx             # Caparazón de app con navegación lateral
│   │       │   ├── RecorderBar.tsx        # Controles de grabación de prueba
│   │       │   ├── RunDetailPanel.tsx     # Visor de detalles de una ejecución
│   │       │   ├── RunHistoryPanel.tsx    # Lista paginada de historial de ejecuciones
│   │       │   ├── SelectorInput.tsx      # Entrada de selector multimodo
│   │       │   ├── SortableStep.tsx       # Componente de paso de prueba arrastrable
│   │       │   ├── StepEditor.tsx         # Panel editor de propiedades de paso
│   │       │   ├── ErrorBoundary.tsx       # Límite de error de React
│   │       │   └── VisualDiffViewer.tsx   # Comparación de diferencias de captura
│   │       ├── pages/
│   │       │   ├── FlowEditorPage.tsx     # Editor de pasos de flujo reutilizable
│   │       │   ├── FlowsPage.tsx          # Lista y gestión de flujos
│   │       │   ├── ProjectDashboardPage.tsx  # Panel de analíticas
│   │       │   ├── ProjectsPage.tsx       # Lista de proyectos (página de inicio)
│   │       │   ├── TestBuilderPage.tsx    # Constructor de prueba con diseño de 3 paneles
│   │       │   └── TestsPage.tsx          # Lista de pruebas, suites, programaciones
│   │       └── lib/
│   │           └── api.ts                 # Cliente API (fetchApi + módulos de dominio)
│   │
│   └── server/                      # API Fastify + ejecutor Playwright
│       └── src/
│           ├── db/
│           │   ├── schema.ts              # Definiciones de tablas Drizzle ORM
│           │   └── index.ts               # Inicialización y migraciones de DB
│           ├── routes/
│           │   ├── analytics.ts           # Resumen, tendencias, detección de inestabilidad
│           │   ├── flows.ts               # CRUD de flujos reutilizables
│           │   ├── projects.ts            # CRUD de proyectos + exportar/importar
│           │   ├── recorder.ts            # Gestión de sesiones de grabación
│           │   ├── schedules.ts           # CRUD de programaciones cron + limpieza
│           │   ├── suites.ts              # CRUD de suites + ejecución por lotes
│           │   ├── tests.ts               # CRUD de pruebas + ejecución + historial
│           │   └── visual-regression.ts   # Líneas base, diferencias, aprobar/rechazar
│           ├── services/
│           │   ├── batch-runner.ts        # Ejecución paralela de pruebas (semáforo)
│           │   ├── cleanup.ts             # Limpieza de retención de datos antiguos
│           │   ├── recorder.ts            # Gestor de sesiones de grabación del navegador
│           │   ├── runner.ts              # Ejecutor de pruebas Playwright
│           │   ├── scheduler.ts           # Programación de trabajos cron
│           │   ├── variables.ts           # Motor de sustitución {{clave}}
│           │   └── visual-diff.ts         # Comparación de capturas pixelmatch
│           └── server.ts                  # Configuración app Fastify + registro de plugins
│
├── packages/
│   └── shared/                      # Tipos y utilidades TypeScript compartidas
│       └── src/
│           └── index.ts                   # Tipos, interfaces, ayudantes
│
└── data/                            # Creado automáticamente en tiempo de ejecución
    ├── qa-studio.db                       # Base de datos SQLite
    ├── screenshots/                       # Capturas de pasos y fallos
    ├── diffs/                             # Imágenes de diferencia de regresión visual
    └── videos/                            # Grabaciones en vídeo de ejecuciones
```

## Pila tecnológica

| Capa | Tecnología |
|-------|------------|
| Frontend | React 18, React Router 6, TanStack Query 5, Tailwind CSS |
| Arrastrar y soltar | @dnd-kit |
| Iconos | Lucide React |
| Backend | Fastify, validación Zod, WebSocket (@fastify/websocket) |
| Base de datos | SQLite vía better-sqlite3, Drizzle ORM |
| Motor de pruebas | Playwright (Chromium, Firefox, WebKit) |
| Diferencia visual | pixelmatch + pngjs |
| Programación | node-cron |
| Lenguaje | TypeScript (ESM en todo el proyecto) |
| Compilación | Vite (frontend), tsx (desarrollo servidor) |
| Monorepositorio | pnpm workspaces |

## Referencia de la API

### Proyectos

```
GET    /api/projects                         # Listar todos los proyectos
POST   /api/projects                         # Crear proyecto
GET    /api/projects/:id                     # Obtener proyecto
PUT    /api/projects/:id                     # Actualizar proyecto
DELETE /api/projects/:id                     # Eliminar proyecto
GET    /api/projects/:id/export              # Exportar proyecto (pruebas + flujos)
POST   /api/projects/:id/import             # Importar pruebas/flujos al proyecto
```

### Pruebas

```
GET    /api/projects/:projectId/tests        # Listar pruebas (con estado de última ejecución)
POST   /api/tests                            # Crear prueba
GET    /api/tests/:id                        # Obtener prueba
PUT    /api/tests/:id                        # Actualizar prueba
DELETE /api/tests/:id                        # Eliminar prueba
POST   /api/tests/:id/clone                  # Clonar prueba
POST   /api/tests/:id/run                    # Ejecutar prueba (transmisión SSE)
GET    /api/tests/:id/runs                   # Obtener historial de ejecuciones (paginado)
GET    /api/tests/:id/export                 # Exportar prueba como JSON
```

### Ejecuciones

```
GET    /api/runs/:id                         # Obtener detalles de ejecución
```

### Suites

```
GET    /api/projects/:projectId/suites       # Listar suites
POST   /api/suites                           # Crear suite
PUT    /api/suites/:id                       # Actualizar suite
DELETE /api/suites/:id                       # Eliminar suite
POST   /api/projects/:projectId/run-all      # Ejecutar todas las pruebas del proyecto (SSE)
POST   /api/suites/:id/run                   # Ejecutar pruebas de suite (SSE)
GET    /api/projects/:projectId/suite-runs   # Listar ejecuciones de suite (paginado)
GET    /api/suite-runs/:id                   # Obtener detalles de ejecución de suite
```

### Flujos

```
GET    /api/projects/:projectId/flows        # Listar flujos
POST   /api/flows                            # Crear flujo
GET    /api/flows/:id                        # Obtener flujo
PUT    /api/flows/:id                        # Actualizar flujo
DELETE /api/flows/:id                        # Eliminar flujo
```

### Regresión visual

```
GET    /api/tests/:testId/baselines          # Listar líneas base
POST   /api/tests/:testId/baselines/from-run/:runId  # Establecer líneas base desde ejecución
GET    /api/runs/:runId/diffs                # Obtener diferencias para una ejecución
POST   /api/diffs/:id/approve                # Aprobar diferencia (actualizar línea base)
POST   /api/diffs/:id/reject                # Rechazar diferencia
DELETE /api/baselines/:id                    # Eliminar línea base
```

### Analíticas

```
GET    /api/projects/:projectId/analytics/summary   # Métricas resumidas de pruebas
GET    /api/projects/:projectId/analytics/trends    # Tendencias diarias (?days=30)
GET    /api/projects/:projectId/analytics/flaky     # Detección de pruebas inestables
```

### Grabador

```
POST   /api/recorder/start                   # Iniciar sesión de grabación
POST   /api/recorder/stop                    # Detener sesión de grabación
GET    /api/recorder/ws                      # WebSocket para pasos grabados en vivo
```

### Programaciones

```
GET    /api/projects/:projectId/schedules    # Listar programaciones
POST   /api/schedules                        # Crear programación
PUT    /api/schedules/:id                    # Actualizar programación
DELETE /api/schedules/:id                    # Eliminar programación
```

### Admin

```
POST   /api/admin/cleanup                    # Disparar limpieza manual de datos
```

### Estado

```
GET    /api/health                           # Verificación de estado del servidor
```

## Esquema de base de datos

QA Studio utiliza SQLite con 9 tablas. Las eliminaciones en cascada están configuradas en todo el esquema.

**projects** — Contenedores de proyectos de prueba
- `id`, `name`, `baseUrl`, `description`, `variables` (JSON), `createdAt`, `updatedAt`

**tests** — Definiciones de prueba con pasos y configuración
- `id`, `projectId` (FK → projects), `name`, `description`, `config` (JSON), `steps` (JSON), `createdAt`, `updatedAt`

**runs** — Resultados de ejecución de pruebas
- `id`, `testId` (FK → tests), `status`, `durationMs`, `error`, `stepResults` (JSON), `screenshotPath`, `videoPath`, `tracePath`, `createdAt`, `completedAt`

**suites** — Colecciones de pruebas con nombre
- `id`, `projectId` (FK → projects), `name`, `testIds` (JSON), `createdAt`, `updatedAt`

**suiteRuns** — Resultados de ejecución de suites
- `id`, `suiteId`, `projectId`, `status`, `totalTests`, `passedTests`, `failedTests`, `runIds` (JSON), `durationMs`, `createdAt`, `completedAt`

**flows** — Secuencias de pasos reutilizables
- `id`, `projectId` (FK → projects), `name`, `description`, `steps` (JSON), `createdAt`, `updatedAt`

**baselines** — Capturas de pantalla de línea base para regresión visual
- `id`, `testId` (FK → tests), `stepId`, `screenshotPath`, `runId`, `createdAt`

**screenshotDiffs** — Resultados de comparación de regresión visual
- `id`, `runId` (FK → runs), `stepId`, `baselineId` (FK → baselines), `baselinePath`, `actualPath`, `diffPath`, `diffPercentage`, `status`, `threshold`, `createdAt`

**schedules** — Ejecución automatizada basada en cron
- `id`, `projectId` (FK → projects), `suiteId`, `name`, `cronExpression`, `enabled`, `lastRunAt`, `nextRunAt`, `lastRunStatus`, `createdAt`, `updatedAt`

## Desarrollo

### Servicios individuales

```bash
pnpm dev:server       # Solo servidor API (puerto 3001)
pnpm dev:dashboard    # Solo panel de control (puerto 5173)
```

### Base de datos

```bash
pnpm db:push          # Aplicar cambios de esquema a SQLite
pnpm db:studio        # Abrir Drizzle Studio (GUI de base de datos)
```

### Compilación

```bash
pnpm build            # Compilar todos los paquetes para producción
```

### Navegadores de Playwright

```bash
pnpm playwright:install   # Instalar/actualizar Chromium, Firefox, WebKit
```

## Variables de entorno

Crea un archivo `.env` en `apps/server/` (opcional — los valores predeterminados funcionan sin configuración):

```env
PORT=3001              # Puerto del servidor (predeterminado: 3001)
RETENTION_DAYS=30      # Días para conservar ejecuciones/activos antiguos (predeterminado: 30)
```

## Licencia

MIT

---

Desarrollado con Playwright, React y Fastify

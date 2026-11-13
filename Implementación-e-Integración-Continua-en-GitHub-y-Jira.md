[← Volver a Planificación y Gestión en Jira (Sección 14)](Gestión-y-Planificación-del-Proyecto-en-Jira-Software) | [Volver al Inicio (Home)](Home)

---

## 15. Implementación e Integración Continua en GitHub y Jira Software

En esta sección se documenta la fase de implementación e integración del proyecto **Subsonic Festival** (`UniExtremadura/proyecto-gps-26-27-ga05`) correspondiente al **Tercer Trabajo Práctico** de Gestión de Proyectos Software (GPS). El objetivo ha sido conectar de forma bidireccional la gestión ágil en **Jira Software (`GA05-GPS26`)** con el repositorio distribuido en **Git / GitHub**, aplicando el flujo de trabajo **GitFlow**, protección de ramas mediante **Pull Requests** con revisión por pares y trazabilidad automatizada mediante **Smart Commits** generados con apoyo de agentes de IA.

---

### 15.1. Integración de GitHub con Jira Software (`GitHub for Jira`)

Para enlazar automáticamente cada Historia de Usuario y subtarea técnica planificada en Jira con el código desarrollado en GitHub, el equipo configuró la aplicación oficial **GitHub for Jira**:

1. **Instalación y vinculación de la organización:** Desde *Aplicaciones -> Explorar más aplicaciones* en Jira Cloud se instaló **GitHub for Jira** y se solicitó la autorización de conexión con la organización **`UniExtremadura`**.
2. **Conexión con el repositorio del proyecto:** Una vez aprobada la solicitud, se vinculó el repositorio compartido **`UniExtremadura/proyecto-gps-26-27-ga05`**, completando la sincronización inicial del historial (*Backfill status: FINISHED*).
3. **Vinculación automática en el panel de Desarrollo:** Al incluir la clave única de cada incidencia de Jira (`SCRUM-XX`) en el nombre de las ramas, en los mensajes de *commit* y en los títulos de las *Pull Requests*, Jira muestra en tiempo real dentro de cada tarjeta todas las ramas abiertas, *commits* realizados, *Pull Requests* asociadas y horas imputadas.

---

<img width="1500" height="464" alt="Captura de pantalla 2026-11-13 223306" src="https://github.com/user-attachments/assets/2d4b2e49-f512-49e4-b220-fd197d728c1e" />

> *Figura 15.1: Instalación y activación de la extensión GitHub for Atlassian en Jira Cloud para su vinculación con la organización UniExtremadura.*

---

<img width="483" height="232" alt="image" src="https://github.com/user-attachments/assets/4ed469a9-75a3-47c8-a915-7cfa4f16fda6" />

> *Figura 15.2: Registro automático de comentario y transición a estado Finalizado en la incidencia SCRUM-103 (TK-017-2) generado mediante Smart Commit.*
---

### 15.2. Estrategia de Ramas (*GitFlow*) y Protección de Ramas

Siguiendo las directrices de la práctica y los acuerdos de calidad de nuestro *Definition of Done (DoD)*, el desarrollo se organizó bajo el modelo de ramificación **GitFlow**:

#### A) Estructura y ciclo de vida de las ramas
* **`main`:** Rama principal de producción. Almacena exclusivamente versiones estables e integradas tras validar el conjunto completo de funcionalidades.
* **`develop`:** Rama intermedia de integración continua donde convergen todas las funcionalidades completadas y revisadas a lo largo de las 6 iteraciones antes de pasar a `main`.
* **`feature/<US_TK_Descripcion>`:** Ramas independientes creadas a partir de `develop` para implementar cada requisito/subtarea de forma aislada sin interferir en el trabajo del resto del equipo (por ejemplo: `feature/US1_tk-001-3_Testing_Auth`, `feature/US13-TK-0013-1-sales-metric-api` o `feature/US15_tk-015-2_Stats_UI_and_Export`).

#### B) Protección de ramas y revisión por pares
Se activaron **reglas de protección (*Branch protection rules*)** en GitHub tanto en **`develop`** como en **`main`**:
* **Bloqueo de `push` directo:** Ningún miembro puede enviar *commits* directamente a `develop` ni a `main`.
* **Pull Requests obligatorias y aprobación cruzada:** Para fusionar cualquier rama `feature/` en `develop` (y posteriormente `develop` en `main`), es obligatorio abrir una **Pull Request**, resolver cualquier conflicto de fusión entre archivos compartidos (`app.js`, `extra_routes.py`, `controller.py`, `config.py`) y obtener **1 aprobación explícita (*Approve*)** para develop y **2 aprobaciones explícitas (*Approve*)** para main de otros integrante del grupo.
* **Limpieza de ramas:** Tras completarse el *merge* de cada Pull Request en `develop`, se elimina la rama `feature/` correspondiente tanto en remoto como en local.

---

<img width="592" height="118" alt="image" src="https://github.com/user-attachments/assets/5b27117f-f08f-4d51-8e11-1160f7645b85" />

> *Figura 15.3: Configuración de las reglas de protección de ramas (Branch protection rules) en GitHub para main y develop, exigiendo revisión por pares mediante Pull Request y aprobación explícita antes del merge.*

---

<img width="832" height="722" alt="image" src="https://github.com/user-attachments/assets/da812182-1997-42ba-8273-c2c693b55654" />

> *Figura 15.4: Trazabilidad del flujo de trabajo GitFlow en GitHub, evidenciando la integración de las ramas de funcionalidad (feature/) hacia develop mediante Pull Requests revisadas y la fusión final hacia main.*

---

### 15.3. Trazabilidad mediante *Smart Commits* y Agente IA

Para mantener sincronizado el progreso del código con Jira Software desde el IDE, el equipo utilizó la sintaxis de **Smart Commits** apoyándose en el agente `jira-smartcommit-generator.agent.md` bajo el formato `<ISSUE_KEY> #time <tiempo_dedicado> #comment <descripción_del_cambio> #<transición>`:

#### Funcionamiento y buenas prácticas aplicadas:
* **Identificación de tarea (`<ISSUE_KEY>`):** Cada commit comienza con la clave exacta de la incidencia en Jira (`SCRUM-XX`), vinculando el cambio al ticket correspondiente.
* **Registro de tiempo (`#time`):** Imputación directa de las horas dedicadas en la pestaña *Registro de trabajo (Work Log)* de Jira (ej. `#time 2h`, `#time 5h`, `#time 8h`).
* **Trazabilidad de cambios (`#comment`):** Publicación automática del resumen técnico del commit en los comentarios de la incidencia.
* **Transiciones de estado (`#resolve` / `#done` / `#listo`):** Actualización del estado de la tarjeta al completar la tarea, verificando previamente que el correo configurado en Git (`user.email`) coincida con el usuario de Atlassian.

#### Ejemplos reales de Smart Commits ejecutados:
| Rama de Trabajo | Ticket Jira | Mensaje de Smart Commit | Resultado en Jira |
| :--- | :---: | :--- | :--- |
| `feature/US1_tk-001-3_Testing_Auth` | `SCRUM-28` | `SCRUM-28 #time 2h #comment Añadidas pruebas unitarias de hash, fortaleza de contraseñas y JWT #resolve` | Vincula commit, imputa `2h` y registra pruebas de autenticación. |
| `feature/US13-TK-0013-1-sales-metric-api` | `SCRUM-82` | `SCRUM-82 #time 5h #comment Implementada API de métricas de ventas para proveedores #resolve` | Vincula commit, imputa `5h` y documenta la API de métricas. |
| `feature/US15_tk-015-2_Stats_UI_and_Export` | `SCRUM-105` | `SCRUM-105 #time 8h #comment Anadida vista de estadisticas de administrador con exportacion CSV #resolve` | Vincula commit, imputa `8h` y enlaza la PR #76 a la tarjeta. |

---

<img width="477" height="597" alt="image" src="https://github.com/user-attachments/assets/25c7c006-13ed-4c3c-bb95-0b8d49ff0a57" />

> *Figura 15.5: Registro automático en Jira Software del comentario técnico, imputación de tiempo y transición de estado generados mediante Smart Commit.*

---

### 15.4. Informes Individuales de Gestión por Miembro

Al inicio de cada iteración (`IT-001` a `IT-006`), cada integrante revisó las Historias de Usuario planificadas en `Planificacion_Subsonic_Festival.xlsx`, trasladó el detalle operativo a Jira Software y lideró la implementación, resolución de conflictos y revisión cruzada de sus tareas asignadas (totalizando las **198,0 horas técnicas** planificadas en las **37 subtareas `TK`**).

#### 15.4.1. Informe de Gestión — Javier García Espina (Product Owner | 34,0 h técnicas — 7 tareas)
* **Planificación y gestión en Jira:** Revisó al inicio de cada iteración las Historias de Usuario priorizadas desde la perspectiva de negocio (`US-002`, `US-004`, `US-009`, `US-013`, `US-015`, `US-016`), verificando que todas cumplieran el *Definition of Ready* y tuvieran sus criterios de aceptación definidos en Jira antes de iniciar su desarrollo.
* **Tareas lideradas e implementadas en ramas `feature/` con Smart Commits:**
  * **IT-001:** `TK-002-1` — *DB Roles Setup* (`3 h`): Configuración del esquema de roles en base de datos.
  * **IT-002:** `TK-004-1` — *Config OAuth Providers* (`3 h`): Alta y configuración de credenciales en Google/Apple; y `TK-004-4` — *Documentación OAuth* (`2 h`): Documentación de variables de entorno y arquitectura OAuth.
  * **IT-003:** `TK-009-1` — *Booking System API* (`8 h`): Lógica de validación de reservas de recintos para proveedores.
  * **IT-004:** `TK-013-1` — *Sales Metrics API* (`5 h`): Endpoints de agregación de pedidos e ingresos.
  * **IT-005:** `TK-016-1` — *WAF rules* (`5 h`): Middleware de bloqueo de IP por exceso de tráfico.
  * **IT-006:** `TK-015-1` — *Global Metrics API* (`8 h`): Consultas analíticas sobre ingresos globales de la plataforma.
* **Revisión por pares e integración:** Supervisó la validación funcional de las entregas en cada *Sprint Review* y participó en la revisión y aprobación de *Pull Requests* hacia `develop` (como la validación y paso a revisión de la PR #76).

#### 15.4.2. Informe de Gestión — Álvaro Martín Rodríguez (Tech Lead | 42,0 h técnicas — 6 tareas)
* **Planificación y gestión en Jira:** Definió la arquitectura técnica global (`backend/` en FastAPI y `frontend/` SPA modular), estableciendo las dependencias entre tareas (`is blocked by`) en Jira y coordinando los estándares de código antes de cada iteración.
* **Tareas lideradas e implementadas en ramas `feature/` con Smart Commits:**
  * **IT-001:** `TK-001-2` — *Frontend Auth form* (`3 h`): Maquetación y conexión de formularios de registro y login.
  * **IT-002:** `TK-006-2` — *Frontend Catalog UI* (`7 h`): Maquetación de la parrilla de festivales y buscador público.
  * **IT-003:** `TK-009-2` — *Supplier Booking UI* (`8 h`): Interfaz de selección y reserva de espacios para proveedores.
  * **IT-004:** `TK-011-2` — *Email Notifications* (`6 h`): Plantillas de correo y worker SMTP para alertas de stock.
  * **IT-005:** `TK-016-2` — *Input Sanitization* (`10 h`): Filtros contra XSS y parametrización frente a inyección SQL.
  * **IT-006:** `TK-007-2` — *Lazy Loading* (`8 h`): Minificación web y carga diferida de imágenes para optimizar el rendimiento.
* **Revisión por pares e integración:** Lideró la revisión arquitectónica de las *Pull Requests* del equipo, resolvió conflictos de integración en ficheros compartidos (`extra_routes.py`, `app.js`, `config.py`) y coordinó la integración final de `develop` en `main`.

#### 15.4.3. Informe de Gestión — Jaime Arias Rodríguez (Scrum Master | 31,0 h técnicas — 7 tareas)
* **Planificación y gestión en Jira:** Facilitó el arranque y cierre de cada iteración semanal (`IT-001` a `IT-006`) en Jira Software, coordinando las 25 ceremonias Scrum (`MGT-00` a `MGT-6-4`) y garantizando el cumplimiento del límite de WIP (máximo 2 tareas en progreso por integrante).
* **Tareas lideradas e implementadas en ramas `feature/` con Smart Commits:**
  * **IT-001:** `TK-002-3` — *Test Roles* (`3 h`): Verificación de accesos denegados y permitidos según el rol.
  * **IT-002:** `TK-004-2` — *Backend OAuth logic* (`3 h`): Callbacks y validación de tokens externos OAuth 2.0; y `TK-008-1` — *Event Mgmt API* (`4 h`): CRUD de eventos y tipologías de entradas para organizadores.
  * **IT-003:** `TK-014-1` — *Admin Mod API* (`5 h`): Endpoints de administración para suspensión de cuentas y eventos.
  * **IT-004:** `TK-003-1` — *Profile Update Sys* (`5 h`): API e interfaz de consulta y actualización de perfil de cliente.
  * **IT-005:** `TK-017-1` — *DB Keys mgmt* (`6 h`): Cifrado AES de campos sensibles en base de datos.
  * **IT-006:** `TK-012-2` — *History Panel UI* (`5 h`): Tabla de reservas pasadas en el panel del proveedor.
* **Revisión por pares e integración:** Gestionó la eliminación de bloqueos en la sincronización entre ramas Git y tickets de Jira, auditó el registro de actas y verificó la aprobación cruzada de las *Pull Requests* antes de cada cierre de sprint.

#### 15.4.4. Informe de Gestión — Manuel Carvajal Tarifa (DevOps / QA | 44,0 h técnicas — 8 tareas)
* **Planificación y gestión en Jira:** Lideró la integración de **GitHub for Jira**, la configuración de protección de ramas en GitHub y el traslado de los criterios de verificación y pruebas de calidad a cada tarjeta del tablero.
* **Tareas lideradas e implementadas en ramas `feature/` con Smart Commits:**
  * **IT-001:** `TK-001-3` — *Testing Auth* (`2 h`): Pruebas unitarias y de integración de hash, fortaleza de contraseñas y JWT.
  * **IT-002:** `TK-004-3` — *Frontend OAuth flow* (`5 h`): Botones sociales y flujo de redirección OAuth; y `TK-008-2` — *Event Dashboard UI* (`4 h`): Panel de gestión de eventos para el organizador.
  * **IT-003:** `TK-014-2` — *Admin Dashboard UI* (`9 h`): Vistas de tabla y moderación global para el administrador.
  * **IT-004:** `TK-010-2` — *Merch Catalog UI* (`7 h`): Vista pública de tienda e integración de merchandising; y `TK-013-2` — *Sales Reporting UI* (`5 h`): Gráficos y tablas de ventas en el panel de proveedor.
  * **IT-005:** `TK-005-2` — *Reset Form* (`4 h`): Flujo web y plantilla de correo para restablecimiento de contraseña.
  * **IT-006:** `TK-015-2` — *Stats UI & Export* (`8 h`): Vista de estadísticas de administrador con exportación a CSV.
* **Revisión por pares e integración:** Ejecutó el control de calidad (*QA Review*) sobre las *Pull Requests* abiertas en GitHub, comprobando la ejecución correcta de las pruebas antes de aprobar su fusión en `develop`.

#### 15.4.5. Informe de Gestión — Justo Cilleros Rodríguez (Developer | 47,0 h técnicas — 9 tareas)
* **Planificación y gestión en Jira:** Participó en el refinamiento técnico de cada iteración, estructurando las 5 Épicas (`EP-001` a `EP-005`) en Jira y desglosando las dependencias backend y de base de datos antes de abrir sus ramas de desarrollo.
* **Tareas lideradas e implementadas en ramas `feature/` con Smart Commits:**
  * **IT-001:** `TK-001-1` — *Backend API Auth* (`5 h`): Desarrollo de endpoints de registro y login; y `TK-002-2` — *Middleware Auth* (`5 h`): Lógica de validación de JWT y permisos por rol.
  * **IT-002:** `TK-006-1` — *Backend Catalog API* (`7 h`): Endpoint de búsqueda y filtrado de festivales.
  * **IT-004:** `TK-010-1` — *Merch CRUD API* (`7 h`): Gestión en base de datos de artículos de merchandising y stock; y `TK-011-1` — *Stock Logic* (`5 h`): Disparador y umbral mínimo de unidades para alertas.
  * **IT-005:** `TK-005-1` — *Reset Token API* (`4 h`): Generación de JWT único de recuperación de contraseña; y `TK-017-2` — *TLS/HTTPS* (`5 h`): Políticas CORS y cabeceras de seguridad HTTP.
  * **IT-006:** `TK-007-1` — *Redis Cache* (`5 h`): Caché de consultas del catálogo de festivales; y `TK-012-1` — *Booking Hist API* (`4 h`): Endpoint de registro histórico de participación por proveedor.
* **Revisión por pares e integración:** Realizó revisiones cruzadas de código (*Peer Review*) y aprobación de *Pull Requests* de sus compañeros (como la PR #69), además de resolver conflictos de fusión en módulos compartidos (`controller.py`, `extra_routes.py`, `app.js`) antes de integrar los cambios en `develop`.

---

### 15.5. Estado Final del Tablero Jira tras la Implementación

Tras completar la implementación de las 37 subtareas técnicas, aprobar todas las *Pull Requests* hacia `develop` y ejecutar la integración final en `main`, se verificó en Jira Software (`GA05-GPS26`) el cierre de las incidencias y la consolidación de horas registradas mediante *Smart Commits*.

<img width="1680" height="693" alt="image" src="https://github.com/user-attachments/assets/c876d2f8-5b39-469b-8e50-7f6f36db3631" />
<img width="1680" height="688" alt="image" src="https://github.com/user-attachments/assets/bcab4957-5612-46b2-8e5b-16198e83eb41" />
<img width="1677" height="685" alt="image" src="https://github.com/user-attachments/assets/fd8b13df-61e9-4f6b-8777-67fae87bd0c2" />
<img width="1681" height="692" alt="image" src="https://github.com/user-attachments/assets/35916e89-8150-4088-b421-0a63015afd49" />
<img width="1678" height="683" alt="image" src="https://github.com/user-attachments/assets/9d16f297-9bf5-40bd-be2e-81d899e87a5f" />
<img width="1677" height="690" alt="image" src="https://github.com/user-attachments/assets/594bc529-ea0d-4ecc-a650-f6af397c2018" />

📸 **[AÑADIR CAPTURA 15.5: Captura final del Tablero / Backlog / Resumen de Jira Software mostrando las tareas completadas en la columna final (`DONE` / `LISTO`) tras finalizar la implementación]**

---

[← Volver a Planificación y Gestión en Jira (Sección 14)](Gestión-y-Planificación-del-Proyecto-en-Jira-Software) | [Volver al Inicio (Home)](Home)
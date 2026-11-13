# Memoria del Proyecto (Marco del Proyecto)
 
## 1. Perfil de la Empresa
 
**Nombre:** Web Solutions SL.
 
**Misión corporativa:** Aplicar la transformación digital y soporte web para empresas de gestión de eventos y/o venta de entradas a actividades culturales.
 
**Contexto de la empresa y mercado:** Web Solutions SL opera en un mercado donde el sector cultural y de ocio demanda cada vez más autonomía tecnológica. Nuestro público objetivo son pequeñas y medianas empresas organizadoras de eventos, teatros, promotores de conciertos, festivales y entidades culturales que actualmente dependen de plataformas de venta de terceros (las cuales imponen altas comisiones) o que gestionan sus reservas de forma manual e ineficiente.
 
**Catálogo de servicios:**
- Desarrollo de plataformas de Ticketing a medida: Creación de sistemas web propios para la reserva y venta de entradas sin intermediarios.
- Sistemas de gestión de aforos y accesos: Soluciones de software para el control de asistencia, generación y validación de entradas digitales (códigos QR) y monitorización de recintos en tiempo real.
- Consultoría de transformación digital cultural: Asesoría técnica para modernizar los procesos internos de entidades promotoras de eventos.
- Mantenimiento y soporte técnico de alta disponibilidad: Monitorización y escalabilidad de servidores para asegurar que las plataformas web no colapsen ante picos de demanda masivos.
---
 
## 2. Visión del Producto (Subsonic Festival)
 
*Toda la especificación detallada se encuentra en los archivos `mission.md` y `goals.md` del repositorio.*
 
- **Propuesta de valor:** Proporcionar a los promotores independencia para crear y controlar sus eventos, y a los asistentes un proceso de compra continuo, rápido y fiable.
- **Alcance principal:** Recorrido esencial para la selección de entradas y confirmación de reserva ficticia, junto con un panel básico para que el organizador gestione el aforo.
---
 
## 3. Equipo de Trabajo y Costes
 
El desarrollo del proyecto se planifica para **6 semanas de ejecución real**, estructuradas en **3 Sprints** de 2 semanas cada uno, divididos a su vez en **2 iteraciones de 1 semana** por Sprint (lo que conforma un total de **6 iteraciones semanales**).
 
| Rol | Miembro | Coste/Hora | Justificación del coste |
|---|---|---|---|
| **Product Owner** | Javier García Espina | 35 €/hora | Perfil estratégico responsable de maximizar el valor y definir el alcance. Evita desarrollos innecesarios. |
| **Tech Lead** | Álvaro Martín Rodríguez | 35 €/hora | Máximo responsable de la arquitectura y viabilidad tecnológica. Mitiga riesgos y deuda técnica a largo plazo. |
| **Scrum Master** | Jaime Arias Rodríguez | 30 €/hora | Perfil centrado en la facilitación, protección del proceso y eliminación de bloqueos. |
| **DevOps / QA** | Manuel Carvajal Tarifa | 30 €/hora | Rol especializado en automatización y control de calidad. Su coste se justifica por el ahorro económico de detectar errores en fases tempranas. |
| **Developer** | Justo Cilleros Rodríguez | 25 €/hora | Fuerza base de desarrollo. Dedicación intensiva a la escritura de código apoyándose en las directrices técnicas. |
 
---
 
## 4. Team Charter (Acuerdos de Trabajo)
 
El equipo ha establecido los siguientes acuerdos de convivencia y trabajo:
 
- **Comunicación Asíncrona:** WhatsApp (coordinación diaria y avisos urgentes, respuesta < 12 horas) y Correo electrónico (comunicaciones externas formales, respuesta < 24 horas).
- **Comunicación Síncrona:** Reuniones presenciales o videoconferencias/llamadas grupales (Discord/Teams) para las ceremonias Scrum.
- **Reuniones y Horarios:** Mínimo una reunión semanal (miércoles 9:30h a 11:30h presencialmente) para discutir avances y planificar el trabajo.
- **Disponibilidad y Ausencias:** Asistencia obligatoria a todas las reuniones. Cualquier ausencia o indisponibilidad superior a 48 horas deberá notificarse con al menos 1 día de antelación.
- **Toma de Decisiones:** Decisiones sobre arquitectura o herramientas por mayoría simple, teniendo en cuenta a todos los miembros. Documentación obligatoria en la Wiki o en `constitution.md`.
- **Gestión de Conflictos:** Prioridad al éxito del proyecto por encima de las ideas individuales. Entorno agradable y colaborativo, bajo ningún concepto se permitirán faltas de respeto.
- **Acuerdos de Calidad y WIP:** Ningún miembro tendrá asignadas en progreso más de 2 tareas simultáneamente. Revisión de código/documentación garantizada por una persona ajena al autor.
- **Incumplimientos:** Si un miembro no da señales de vida durante 3 días sin justificar, el SM contactará por privado. Si el silencio persiste o las tareas críticas siguen sin entregarse, se notificará al profesor.
- **Señales de Alerta (Bloqueos):** Si un integrante no avanza durante un periodo de 24 horas, debe notificar "alerta de bloqueo" por WhatsApp para iniciar una sesión rápida de resolución colaborativa con el Tech Lead y el SM.
---
 
## 5. Metodología y Planificación de Capacidad (Estimación Inicial)
 
El equipo utilizará **Scrum** como marco de referencia, organizando el proyecto en **3 Sprints**, cada uno compuesto por **2 iteraciones de 1 semana** (totalizando **6 iteraciones semanales**, `IT-001` a `IT-006`).
 
Para analizar la viabilidad inicial, se ha **estimado** la capacidad teórica máxima (Horas-Esfuerzo Disponible) partiendo de la disponibilidad diaria de cada integrante, descontando el tiempo de otros proyectos (entre 1h y 1,5h), tiempo personal e imprevistos (entre 0,25h y 0,75h) y actividades de gestión administrativa (entre 0,25h y 1,25h) asociadas a cada rol.

Adicionalmente, **en el modelo de planificación operativo de ProjectLibre (`.pod`) se ha incluido explícitamente el tiempo correspondiente a las tareas de gestión y ceremonias Scrum** en las que participa todo el equipo de forma coordinada (Project Grooming, Sprint Grooming, Planning, Review y Retrospective), garantizando una trazabilidad total entre la carga teórica y el cronograma real (detallado en la Sección 12).

#### A) Capacidad Estimada para Tareas Técnicas
| Miembro (Rol) | Esfuerzo Diario Estimado (h) | Capacidad por Iteración (1 semana / 5 días) | Capacidad por Sprint (2 iteraciones) | Capacidad Total Estimada (6 iteraciones) |
|---|---|---|---|---|
| Javier (PO) | 1,0 h | 5,0 horas / iteración | 10,0 horas / sprint | 30,0 horas |
| Jaime (SM) | 1,0 h | 5,0 horas / iteración | 10,0 horas / sprint | 30,0 horas |
| Álvaro (TL) | 2,0 h | 10,0 horas / iteración | 20,0 horas / sprint | 60,0 horas |
| Manuel (QA) | 2,25 h | 11,25 horas / iteración | 22,5 horas / sprint | 67,5 horas |
| Justo (Dev) | 3,25 h | 16,25 horas / iteración | 32,5 horas / sprint | 97,5 horas |
| **TOTAL EQUIPO (Técnico Estimado)** | **9,5 h / día** | **47,5 h / iteración** | **95,0 h / sprint** | **285,0 HORAS ESTIMADAS** |

#### B) Capacidad y Esfuerzo Estimado para Tareas de Gestión
*Nota de estimación: Se estimaron inicialmente 12 horas por persona y Sprint dedicadas a tareas de gestión y ceremonias Scrum (6 horas por iteración, al haber 2 iteraciones por Sprint). Multiplicado por los 3 Sprints del proyecto, resulta en 36 horas de gestión estimadas por persona.*

| Miembro (Rol) | Gestión Estimada por Iteración (6 h) | Gestión Estimada por Sprint (12 h) | Gestión Total Estimada (x 3 Sprints = 36 h) |
|---|---|---|---|
| Javier (PO) | 6,0 h / iteración | 12,0 h / sprint | 36,0 horas |
| Jaime (SM) | 6,0 h / iteración | 12,0 h / sprint | 36,0 horas |
| Álvaro (TL) | 6,0 h / iteración | 12,0 h / sprint | 36,0 horas |
| Manuel (QA) | 6,0 h / iteración | 12,0 h / sprint | 36,0 horas |
| Justo (Dev) | 6,0 h / iteración | 12,0 h / sprint | 36,0 horas |
| **TOTAL EQUIPO (Gestión Estimada)** | **30,0 h / iteración** | **60,0 h / sprint** | **180,0 HORAS ESTIMADAS** |

#### C) Capacidad Teórica Global Estimada (Técnica + Gestión)
* **Capacidad Técnica Total Estimada:** 285,0 horas
* **Capacidad de Gestión Total Estimada:** 180,0 horas
* **CAPACIDAD TEÓRICA GLOBAL ESTIMADA DEL PROYECTO:** **465,0 HORAS TOTALES**
 
El presupuesto base teórico derivado de esta capacidad máxima estimada se recoge en la Sección 6, mientras que el esfuerzo y coste reales consolidados tras la programación detallada de tareas en ProjectLibre (**358,0 horas totales / 11.045,00 €**) se especifican en la Sección 12.
 
---

## 6. Presupuesto Base Estimado del Proyecto
 
A partir de la **capacidad teórica máxima estimada** en la sección anterior (combinando las 285,0 horas técnicas estimadas y las 180,0 horas de gestión estimadas, sumando un techo teórico de **465,0 horas**) y las tarifas asignadas a cada rol, el presupuesto base máximo estimado para el desarrollo de **Subsonic Festival** es el siguiente:
 
| Rol | Miembro | Horas Técnicas Estimadas (h) | Horas de Gestión Estimadas (h) | Horas Totales Estimadas | Tarifa | Coste Total Estimado |
|---|---|---|---|---|---|---|
| **Product Owner** | Javier García Espina | 30,0 h | 36,0 h | 66,0 h | 35 €/hora | 2.310,00 € |
| **Scrum Master** | Jaime Arias Rodríguez | 30,0 h | 36,0 h | 66,0 h | 30 €/hora | 1.980,00 € |
| **Tech Lead** | Álvaro Martín Rodríguez | 60,0 h | 36,0 h | 96,0 h | 35 €/hora | 3.360,00 € |
| **DevOps / QA** | Manuel Carvajal Tarifa | 67,5 h | 36,0 h | 103,5 h | 30 €/hora | 3.105,00 € |
| **Developer** | Justo Cilleros Rodríguez | 97,5 h | 36,0 h | 133,5 h | 25 €/hora | 3.337,50 € |
| **TOTAL TEÓRICO ESTIMADO** | | **285,0 h** | **180,0 h** | **465,0 h** | | **14.092,50 €** |

---
 
## 7. Catálogo y Especificación de Requisitos (Estimación Inicial)
 
Durante la fase de especificación del proyecto, el equipo ha estructurado, priorizado y **estimado inicialmente** el catálogo de requisitos, consolidando un total de **17 Historias de Usuario** agrupadas en **5 Épicas**.
 
### Resumen de la Estimación Inicial del Catálogo por Épica
 
*   **`EP-001` — Autenticación y Gestión de Usuarios y Roles (5 US | 54 h-p estimadas):** Gestión de acceso con correo/contraseña, OAuth 2.0, roles diferenciados (Guest, Cliente, Organizador, Proveedor, Admin), recuperación de credenciales y edición de perfil.
*   **`EP-002` — Catálogo, Búsqueda y Detalle de Eventos (2 US | 30 h-p estimadas):** Unificación de la búsqueda pública de festivales por filtros con la ficha de detalle (`US-006`), junto con la optimización de rendimiento de carga.
*   **`EP-003` — Gestión de Eventos y Venta de Entradas (1 US | 18 h-p estimada):** Publicación de festivales y tipologías de entradas por parte de los organizadores.
*   **`EP-004` — Servicios y Gestión para Proveedores (5 US | 60 h-p estimadas):** Reserva de espacios en recintos, venta de merchandising, alertas de stock bajo, historial de participación y reportes de ventas.
*   **`EP-005` — Administración, Analítica y Seguridad (4 US | 66 h-p estimadas):** Panel de supervisión global, dashboard analítico, protección contra inyecciones/rate-limiting y cifrado de datos sensibles.

### Alineación Inicial de Capacidad y Esfuerzo Técnico
 
*   **Esfuerzo Técnico Total Estimado (Catálogo):** **228 horas-persona (h-p)** repartidas a lo largo de las 6 iteraciones del proyecto (ajustadas posteriormente a **198,0 h-p** técnicas reales en la planificación operativa de ProjectLibre).
*   **Capacidad Técnica Total Estimada Disponible:** **285 horas-persona (h-p)** asociadas al equipo de 5 integrantes durante las 6 semanas de ejecución.
*   **Margen de Contingencia Inicial:** Se disponía de una reserva teórica de **57 h-p (20% del tiempo técnico)** para gestionar imprevistos, pruebas de integración y refactorización técnica.
---
 
## 8. Marcos de Calidad y Gobierno del Software
 
Para garantizar entregas consistentes y alineadas con el *Team Charter*, se han formalizado e integrado en el repositorio los siguientes acuerdos de calidad:
 
*   **Definition of Ready (DoR):** Filtro obligatorio que debe superar cualquier Historia de Usuario antes de entrar en una iteración. Exige identificación única, formato normalizado, criterios de aceptación verificables, estimación en h-p, prioridad MoSCoW, RNF identificados y no superar el **límite de WIP (máximo 2 tareas por persona)**.
    📄 *Ubicación en repo:* [`docs/quality/definition-of-ready.md`](../docs/quality/definition-of-ready.md)
*   **Definition of Done (DoD):** Criterios técnicos y de proceso para dar por finalizada una tarea. Exige código limpio, cumplimiento del 100% de los criterios de aceptación, ausencia de datos sensibles expuestos, apertura de Pull Request en GitHub, **revisión por pares (*Peer Review*)** y **aprobación explícita (*Approve*)** del Tech Lead (Álvaro) o DevOps/QA (Manuel) antes del *merge* a `main`.
    📄 *Ubicación en repo:* [`docs/quality/definition-of-done.md`](../docs/quality/definition-of-done.md)
---
 
## 9. Estructura y Trazabilidad del Repositorio
 
Toda la documentación técnica, planificación e implementación del código fuente del proyecto se encuentran centralizadas en las siguientes rutas oficiales del repositorio:
 
```text
proyecto-gps-26-27-ga05/
├── .github/
│   └── agents/                                         # Agentes IA de auditoría y Smart Commits
├── .specify/
│   └── memory/
│       └── constitution.md                             # Reglas del proyecto y gobierno
├── backend/                                            # API REST, lógica de negocio, seguridad y tests (FastAPI)
│   ├── src/
│   │   ├── controller/                                 # Endpoints y registro centralizado de routers
│   │   ├── model/                                      # Modelos de datos y esquemas
│   │   └── service/                                    # Servicios de autenticación, catálogo, proveedores y métricas
│   └── tests/                                          # Pruebas unitarias y de integración
├── docs/
│   ├── organization/
│   │   ├── Planificacion_Subsonic_Festival.xlsx        # Hoja maestra de planificación
│   │   ├── Subsonic_Festival-Planificacion_Sprints.pod # Diagrama de Gantt por Sprints e Iteraciones
│   │   ├── Subsonic_Festival-Planificacion_Sprints.xml # Código .xml de la planificación por Sprints
│   │   ├── Subsonic_Festival-Planificacion_Epicas.pod  # Diagrama de Gantt por Épicas
│   │   └── Subsonic_Festival-Planificacion_Epicas.xml  # Código .xml de la planificación por Épicas
│   └── quality/
│       ├── definition-of-ready.md                      # Criterios de entrada a desarrollo
│       └── definition-of-done.md                       # Criterios de aceptación y merge
├── frontend/                                           # Aplicación web SPA modular (HTML, CSS y JavaScript)
│   ├── css/                                            # Hojas de estilo de vistas y componentes
│   ├── js/                                             # Controladores de vistas, rutas y consumo de API
│   └── index.html                                      # Punto de entrada de la interfaz web
├── specs/
│   └── product/
│       ├── mission.md                                  # Misión, problema y propuesta de valor
│       ├── goals.md                                    # Objetivos, métricas, alcance y límites
│       ├── EP-001-autenticacion-y-roles/
│       │   └── spec.md                                 # Historias US-001 a US-005
│       ├── EP-002-catalogo-y-busqueda/
│       │   └── spec.md                                 # Historias US-006 y US-007
│       ├── EP-003-gestion-eventos-entradas/
│       │   └── spec.md                                 # Historia US-008
│       ├── EP-004-servicios-proveedores/
│       │   └── spec.md                                 # Historias US-009 a US-013
│       └── EP-005-administracion-y-seguridad/
│           └── spec.md                                 # Historias US-014 a US-017
├── .gitignore                                          # Exclusión de entornos virtuales, caché y archivos temporales
└── README.md                                           # Presentación del proyecto e integrantes del grupo GA05
```

---

## 10. Auditoría de Requisitos y Trazabilidad de IA
 
De acuerdo con las normativas del proyecto, el catálogo inicial de requisitos fue sometido a una revisión crítica utilizando agentes especializados de IA (`requirements-reviewer.agent.md`).
 
El equipo ha analizado el informe de evaluación (versión `v01`) generado por el agente y ha tomado las siguientes decisiones sobre los bloqueos y riesgos detectados, garantizando que la autoridad sobre el producto recae siempre en los miembros humanos del equipo:
 
| Agente e ID | Entrada (Snapshot) | Propuesta / Riesgo Detectado | Justificación de la IA y del Equipo | Decisión del Equipo |
| :--- | :--- | :--- | :--- | :--- |
| **requirements-reviewer (F01)** | `EP-001/spec.md` (US-001) | Aclarar la invalidación del token JWT en el servidor al hacer logout. | La invalidación solo en cliente genera ambigüedad y un posible riesgo de seguridad con sesiones reutilizadas. | **Aceptada** |
| **requirements-reviewer (F02)** | `EP-001/spec.md` (US-003)<br>`EP-003/spec.md` (US-009) | Añadir criterios de aceptación para fallos en la edición de perfil y reglas de publicación. | Faltan validaciones de error (ej. cambio de correo incorrecto) y roles autorizados para transiciones de estado. | **Aceptada** |
| **requirements-reviewer (F03)** | `EP-002/spec.md` (US-006, US-008) | Especificar entorno, herramienta y condiciones de medición para los RNF de tiempo de carga. | Sin definir el entorno de prueba, métricas como "<100 ms" o "LCP <2,0s" no son verificables. | **Aceptada** |
| **requirements-reviewer (F04)** | `EP-005/spec.md` (US-018) | Eliminar referencias a integraciones PCI-DSS y datos de pago reales. | Contradice el archivo `goals.md` y las exclusiones del proyecto, que exigen operar únicamente con datos ficticios. | **Aceptada** |
| **requirements-reviewer (F05)** | `EP-003/spec.md` (US-009)<br>`EP-004/spec.md` (US-012) | Localizar o eliminar dependencias no encontradas (US-002, US-011). | Las historias US-002 y US-011 sí existen en el backlog global del equipo, pero no se han documentado en Git por la limitación de detallar un máximo de 7 historias. | **Rechazada** |
| **requirements-reviewer (F06)** | Varias historias | Añadir límites de dominio incompletos (búsquedas vacías, aforo cero, umbrales). | Para no exceder el tamaño de la práctica, se detallarán únicamente los casos de error más críticos para el negocio. | **Aceptada con cambios** |
| **requirements-reviewer (F07)** | US-006, US-008, US-009, US-018 | Dividir las historias para cumplir con una mejor granularidad (heurística INVEST). | En lugar de crear más documentos `.md`, se granulará el trabajo dividiendo estas historias en tareas más pequeñas directamente en el Excel de planificación. | **Aceptada con cambios** |
| **requirements-reviewer (F08)** | US-006, US-012, US-018 | Confirmar el uso de integraciones externas supuestas (Redis, CDN, SMTP, TLS). | Se especificará en las restricciones de las historias si estos servicios son dependencias reales o simulaciones. | **Aceptada con cambios** |

---

## 11. Auditoría de la Planificación Inicial

Tras la revisión del catálogo de requisitos, la propuesta inicial de planificación del equipo (incluyendo la capacidad efectiva, la estimación de esfuerzo en horas-persona y la asignación a las distintas iteraciones) fue sometida a una segunda evaluación automatizada mediante el agente `initial-planning-reviewer.agent.md`.

Al igual que en la fase anterior, el equipo ha analizado detenidamente el informe de revisión (versión `v01`) generado por este agente. A continuación, se detallan las decisiones adoptadas frente a las sobrecargas de capacidad y las discrepancias detectadas, reafirmando que la estructuración definitiva de los Sprints e iteraciones y la viabilidad del proyecto son responsabilidad exclusiva del equipo humano:

| Agente e ID | Entrada (Snapshot) | Propuesta / Riesgo Detectado | Justificación de la IA y del Equipo | Decisión del Equipo |
| :--- | :--- | :--- | :--- | :--- |
| **initial-planning-reviewer (P01)** | Excel Planificación (US-001 a US-017) y Capacidad | Reevaluar la asignación de historias en la iteración IT-001 e IT-002. | Existe una sobrecarga crítica. IT-001 suma 122 h-p y IT-002 suma 66 h-p, superando con creces la capacidad técnica semanal del equipo (47,5 h-p por iteración). | **Aceptada** (Se redistribuirán las historias hacia las iteraciones posteriores para aplanar la curva de esfuerzo). |
| **initial-planning-reviewer (P02)** | Excel Planificación y `goals.md` | Aclarar la duración del horizonte del proyecto y el número de Sprints/Iteraciones. | Se declaran 6 semanas (285 horas técnicas estimadas), pero el catálogo inicial solo asignaba tareas a 3 bloques, lo que descuadraba el total. | **Aceptada con cambios** (Se ajusta la planificación a **3 Sprints de 2 semanas**, divididos en **6 iteraciones semanales**, `IT-001` a `IT-006`). |
| **initial-planning-reviewer (P03)** | Excel Planificación y archivos `spec.md` | Unificar y corregir las estimaciones y dependencias de US-008, US-009 y US-012. | Los datos de esfuerzo e iteraciones reflejados en el Excel de planificación no coinciden con los documentados previamente en sus respectivos archivos de especificación. | **Aceptada** (Se actualizarán los archivos de especificación para que coincidan exactamente con la fuente principal del Excel y ProjectLibre). |

---

## 12. Planificación Operativa del Proyecto (Hito 4 - ProjectLibre)

Para materializar la ejecución del proyecto **Subsonic Festival**, el equipo ha formalizado la programación detallada de actividades en la herramienta **ProjectLibre**, produciendo dos modelos de visualización complementarios e integrando la asignación real de recursos, ceremonias de gestión y costes.

### 12.1 Entregables de Planificación
Toda la planificación oficial del Hito 4 se encuentra publicada en el repositorio bajo la ruta `docs/organization/`:
1. **`Planificacion_Subsonic_Festival.xlsx`:** Hoja de cálculo maestra que contiene el catálogo de requisitos, la descomposición de las 17 Historias de Usuario en 37 Tareas técnicas (`TK`), las 25 actividades de gestión (`MGT`), los predecesores, la asignación de roles y la matriz de recursos.
2. **`Subsonic_Festival-Planificacion_Sprints.pod`:** Archivo oficial de ProjectLibre estructurado temporalmente en **3 Sprints**, divididos cada uno en **2 iteraciones de 1 semana** (**6 iteraciones en total: `IT-001` a `IT-006`**).
3. **`Subsonic_Festival-Planificacion_Epicas.pod`:** Archivo oficial de ProjectLibre estructurado funcionalmente por **Épicas (`EP-001` a `EP-005`)** junto con un bloque transversal de **Management**.

### 12.2 Consolidación de la Línea Base Real de Tiempo y Costes
Frente a la **Capacidad Teórica Máxima Estimada** en las Secciones 5 y 6 (**465,0 horas / 14.092,50 €**), la programación definitiva de tareas operativas obtenida en **ProjectLibre** consolida un total de **358,0 horas** repartidas en **62 tareas ejecutables** (37 tareas técnicas + 25 ceremonias de gestión Scrum):
- **Esfuerzo Total Real del Proyecto (ProjectLibre):** **358,0 horas-persona (h-p)**, desglosadas en:
  - **Desarrollo Técnico (17 Historias / 37 Tareas `TK`):** **198,0 h-p** (**6.085,00 €**).
  - **Gestión y Ceremonias Scrum (25 Actividades `MGT`):** **160,0 h-p** (**4.960,00 €**), correspondientes a *Project Grooming* inicial (10 h-p) más las 4 ceremonias de cada una de las 6 iteraciones (*Sprint Grooming* 10 h-p, *Sprint Planning* 5 h-p, *Sprint Review* 5 h-p y *Sprint Retrospective* 5 h-p = 25 h-p × 6 iteraciones = 150 h-p) con participación conjunta de los 5 miembros del equipo.
- **Coste Base Total Programado en ProjectLibre:** **11.045,00 €** *(si se aplica adicionalmente la reserva de riesgos del 15% contemplada en la hoja maestra Excel —`1.656,75 €`—, el presupuesto con contingencia asciende a `12.701,75 €`)*.
- **Margen respecto a la Estimación Teórica Máxima:** **107,0 horas / 3.047,50 €** por debajo del techo teórico estimado de 465,0 h / 14.092,50 €.
- **Calendario Real de Ejecución:** Inicio el **12 de octubre de 2026** a las **09:00 h** y finalización el **20 de noviembre de 2026** a las **12:45 h**, cubriendo exactamente las **6 semanas** planificadas.

### 12.3 Planificación por Sprints e Iteraciones (Vista Sprints)
El modelo estructurado por Sprints organiza el trabajo en **89 filas jerárquicas**, agrupando las **6 iteraciones semanales** dentro de **3 Sprints de 2 semanas**:

| Sprint / Iteración | Esfuerzo Técnico (h) | Esfuerzo Gestión (h) | Esfuerzo Total (h) | Presupuesto (€) | Historias / Actividades Desarrolladas | Fechas de Ejecución |
| :--- | :---: | :---: | :---: | :---: | :--- | :---: |
| **Preparación: Project Grooming** | — | 10,0 h | **10,0 h** | **310,00 €** | `MGT. Project grooming` inicial (equipo completo) | 12/10/26 (09:00–11:00) |
| **SPRINT 1 (Iteraciones 1 y 2)** | **56,0 h** | **50,0 h** | **106,0 h** | **3.235,00 €** | **Bloque Core y Autenticación (2 semanas)** | **12/10/26 – 27/10/26** |
| ↳ **IT-001: Configuración inicial y Arquitectura base** | 21,0 h | 25,0 h | 46,0 h | 1.385,00 € | `US-001` (TK-001-1..3), `US-002` (TK-002-1..3) + 4 MGT | 12/10/26 – 19/10/26 |
| ↳ **IT-002: Desarrollo de funcionalidades Core** | 35,0 h | 25,0 h | 60,0 h | 1.850,00 € | `US-004` (TK-004-1..4), `US-006` (TK-006-1..2), `US-008` (TK-008-1..2) + 4 MGT | 19/10/26 – 27/10/26 |
| **SPRINT 2 (Iteraciones 3 y 4)** | **70,0 h** | **50,0 h** | **120,0 h** | **3.725,00 €** | **Bloque MVP, Proveedores y UX (2 semanas)** | **27/10/26 – 09/11/26** |
| ↳ **IT-003: Integración y Producto Mínimo Viable (MVP)** | 30,0 h | 25,0 h | 55,0 h | 1.755,00 € | `US-009` (TK-009-1..2), `US-014` (TK-014-1..2) + 4 MGT | 27/10/26 – 02/11/26 |
| ↳ **IT-004: Expansión de características y UX** | 40,0 h | 25,0 h | 65,0 h | 1.970,00 € | `US-003`, `US-010`, `US-011`, `US-013` + 4 MGT | 02/11/26 – 09/11/26 |
| **SPRINT 3 (Iteraciones 5 y 6)** | **72,0 h** | **50,0 h** | **122,0 h** | **3.775,00 €** | **Bloque Seguridad, QA y Release (2 semanas)** | **09/11/26 – 20/11/26** |
| ↳ **IT-005: Pruebas integrales y Aseguramiento de Calidad (QA)** | 34,0 h | 25,0 h | 59,0 h | 1.825,00 € | `US-005` (TK-005-1..2), `US-016` (TK-016-1..2), `US-017` (TK-017-1..2) + 4 MGT | 09/11/26 – 16/11/26 |
| ↳ **IT-006: Estabilización, Documentación y Release** | 38,0 h | 25,0 h | 63,0 h | 1.950,00 € | `US-007` (TK-007-1..2), `US-012` (TK-012-1..2), `US-015` (TK-015-1..2) + 4 MGT | 16/11/26 – 20/11/26 |
| **TOTAL PROYECTO (PROJECTLIBRE)** | **198,0 h** | **160,0 h** | **358,0 h** | **11.045,00 €** | **17 Historias (37 Tareas TK) + 25 Actividades MGT** | **12/10/26 – 20/11/26** |

*(Nota: En todas las iteraciones el esfuerzo técnico semanal del equipo se mantiene por debajo del techo técnico estimado de 47,5 h-p/semana: 21 h, 35 h, 30 h, 40 h, 34 h y 38 h respectivamente).*

### 12.4 Planificación por Épicas Funcionales (Vista Épicas)
El segundo modelo reorganiza las **17 Historias de Usuario** bajo sus **5 Épicas** de negocio en **93 filas jerárquicas**, agrupando las **25 tareas de gestión Scrum** en un bloque transversal de `Management`:

| Épica / Bloque Funcional | Esfuerzo (h) | Presupuesto (€) | Alcance de Requisitos |
| :--- | :---: | :---: | :--- |
| **Management: Gestión y Ceremonias Scrum** | **160,0 h** | **4.960,00 €** | Project Grooming + Grooming, Planning, Review y Retrospective de las 6 iteraciones (25 tareas MGT) |
| **EP-001: Gestión de Usuarios y Seguridad** | **47,0 h** | **1.395,00 €** | `US-001`, `US-002`, `US-004`, `US-003`, `US-005` |
| **EP-002: Catálogo y Búsqueda de Festivales** | **27,0 h** | **825,00 €** | `US-006`, `US-007` |
| **EP-003: Publicación y Gestión de Eventos** | **8,0 h** | **240,00 €** | `US-008` |
| **EP-004: Proveedores, Recintos y Ventas** | **60,0 h** | **1.855,00 €** | `US-009`, `US-010`, `US-011`, `US-013`, `US-012` |
| **EP-005: Administración, Seguridad y Métricas** | **56,0 h** | **1.770,00 €** | `US-014`, `US-016`, `US-017`, `US-015` |
| **TOTAL PROYECTO (PROJECTLIBRE)** | **358,0 h** | **11.045,00 €** | **5 Épicas + Bloque de Gestión de Proyecto (358,0 h totales)** |

### 12.5 Trazabilidad Visual, Diagramas de Gantt y Recursos
A continuación se incluyen las capturas de pantalla de la planificación validada extraídas directamente de ProjectLibre:

#### Diagrama de Gantt por Sprints e Iteraciones (`Subsonic_Festival-Planificacion_Sprints.pod`)
<img width="1310" height="900" alt="CapturaDePantalla_Subsonic_Festival-Planificacion_Sprints" src="https://github.com/user-attachments/assets/34ca0999-b90d-4a94-81b7-1dfa4f711e5b" />


#### Diagrama de Gantt por Épicas (`Subsonic_Festival-Planificacion_Epicas.pod`)
<img width="1252" height="901" alt="CapturaDePantalla_Subsonic_Festival-Planificacion_Epicas" src="https://github.com/user-attachments/assets/add16559-4f76-44c9-a04b-0ac2e8596144" />


#### Asignación de Recursos
<img width="1852" height="172" alt="Captura de pantalla 2026-11-12 184236" src="https://github.com/user-attachments/assets/692ef5a6-a9e3-49c9-a994-2acc5d5ef3fd" />


#### Resumen de Carga Total (358,0 h)
| Miembro del Equipo | Rol | Tarifa (€/h) | Esfuerzo Técnico (h) | Esfuerzo Gestión (h) | Esfuerzo Total (h) | Coste Técnico (€) | Coste Gestión (€) | Coste Total (€) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Javier García Espina** | Product Owner | 35,00 € | 34,0 h | 32,0 h | **66,0 h** | 1.190,00 € | 1.120,00 € | **2.310,00 €** |
| **Álvaro Martín Rodríguez** | Tech Lead | 35,00 € | 42,0 h | 32,0 h | **74,0 h** | 1.470,00 € | 1.120,00 € | **2.590,00 €** |
| **Jaime Arias Rodríguez** | Scrum Master | 30,00 € | 31,0 h | 32,0 h | **63,0 h** | 930,00 € | 960,00 € | **1.890,00 €** |
| **Manuel Carvajal Tarifa** | DevOps / QA | 30,00 € | 44,0 h | 32,0 h | **76,0 h** | 1.320,00 € | 960,00 € | **2.280,00 €** |
| **Justo Cilleros Rodríguez** | Developer | 25,00 € | 47,0 h | 32,0 h | **79,0 h** | 1.175,00 € | 800,00 € | **1.975,00 €** |
| **TOTAL EQUIPO** | **5 Miembros** | **155,00 €/h (conjunta)** | **198,0 h** | **160,0 h** | **358,0 h** | **6.085,00 €** | **4.960,00 €** | **11.045,00 €** |

### 12.6 Carga de Trabajo Individual por Miembro del Equipo (Planificación por Sprints)
A continuación se muestra el desglose visual de la **carga de trabajo y uso de recursos** de cada integrante del equipo, donde se aprecia la distribución semanal real a lo largo de los **3 Sprints (6 iteraciones)**:

#### Carga de Trabajo — Javier García Espina (Product Owner | 66,0 h totales: 34,0 h técnicas + 32,0 h gestión)
<img width="1091" height="463" alt="Captura de pantalla 2026-11-12 195939" src="https://github.com/user-attachments/assets/68ef8de4-8579-47f7-b72f-b5c0342dbde9" />


#### Carga de Trabajo — Álvaro Martín Rodríguez (Tech Lead | 74,0 h totales: 42,0 h técnicas + 32,0 h gestión)
<img width="1092" height="465" alt="Captura de pantalla 2026-11-12 195946" src="https://github.com/user-attachments/assets/3da6dfed-6973-4fd5-89af-166f557da19f" />


#### Carga de Trabajo — Jaime Arias Rodríguez (Scrum Master | 63,0 h totales: 31,0 h técnicas + 32,0 h gestión)
<img width="1091" height="466" alt="Captura de pantalla 2026-11-12 195955" src="https://github.com/user-attachments/assets/aa12efa8-12ea-4493-bce3-7f679a385700" />


#### Carga de Trabajo — Manuel Carvajal Tarifa (DevOps / QA | 76,0 h totales: 44,0 h técnicas + 32,0 h gestión)
<img width="1092" height="468" alt="Captura de pantalla 2026-11-12 200000" src="https://github.com/user-attachments/assets/5a25d920-a571-4a79-a568-4541ab700c9e" />


#### Carga de Trabajo — Justo Cilleros Rodríguez (Developer | 79,0 h totales: 47,0 h técnicas + 32,0 h gestión)
<img width="1092" height="465" alt="Captura de pantalla 2026-11-12 200006" src="https://github.com/user-attachments/assets/e977ff9b-320b-4d06-998e-8feac4b57624" />

---

## 13. Actas de Reuniones del Proyecto — Subsonic Festival (Web Solutions SL - GA05)

Este documento recoge el registro cronológico oficial de las reuniones bisemanales de seguimiento, planificación, refinamiento técnico, implementación y retrospectiva celebradas por el equipo **GA05 (Web Solutions SL)** a lo largo de las **7 semanas** de duración del proyecto de desarrollo para las Prácticas 1, 2 y 3 de Gestión de Proyectos Software (GPS).

Siguiendo el protocolo del *Team Charter*, el equipo mantiene una cadencia fija de **dos sesiones de trabajo semanales**:
- **Sesión Ordinaria 1 (Planificación, Análisis y Desarrollo):** Miércoles de 09:30 h a 11:30 h (2 horas).
- **Sesión Ordinaria 2 (Revisión, Auditoría y Consolidación):** Fines de semana (Viernes, Sábados o Domingos) de 10:00 h a 12:00 h (2 horas).

---

## Índice General de Actas (7 Semanas / 14 Sesiones)

| Semana | Código | Fecha | Día y Horario | Objetivo Principal de la Sesión |
| :---: | :---: | :---: | :--- | :--- |
| **Semana 1** | **ACTA-01** | 30/09/2026 | Miércoles (09:30 – 11:30) | Constitución de Web Solutions SL, Roles, Tarifas, Capacidad y *Team Charter*. |
| **Semana 1** | **ACTA-02** | 03/10/2026 | Sábado (10:00 – 12:00) | Estrategia de Producto (`constitution.md`, `mission.md`, `goals.md`) y Calidad (`DoR`/`DoD`). |
| **Semana 2** | **ACTA-03** | 07/10/2026 | Miércoles (09:30 – 11:30) | Definición del *Product Backlog* (5 Épicas, 17 US) y Auditoría `requirements-report-v01.md`. |
| **Semana 2** | **ACTA-04** | 09/10/2026 | Viernes (10:00 – 12:00) | Refinamiento de `spec.md` (`F01`–`F08`) y Auditoría `initial-planning-review-v01.md`. |
| **Semana 3** | **ACTA-05** | 14/10/2026 | Miércoles (09:30 – 11:30) | Recheck `requirements-report-v02.md` y Replanificación equilibrada en 3 Sprints / 6 Iteraciones (`Excel`). |
| **Semana 3** | **ACTA-06** | 16/10/2026 | Viernes (10:00 – 12:00) | Cronogramas en ProjectLibre (`.pod`), Tareas `MGT` y Auditoría `planning-audit-v01.md`. |
| **Semana 4** | **ACTA-07** | 21/10/2026 | Miércoles (09:30 – 11:30) | Inicio Práctica 2: Creación de Organización y Proyecto `GA05-GPS26` en Jira y Reparto. |
| **Semana 4** | **ACTA-08** | 25/10/2026 | Domingo (10:00 – 12:00) | Volcado de Backlog en Jira, Enlaces de Precedencia, Ramas Git / *Smart Commits* e Informes. |
| **Semana 5** | **ACTA-09** | 28/10/2026 | Miércoles (09:30 – 11:30) | Revisión de Feedback Docente (Entrega 1): Ajuste de Calendarios, Ceremonias (`160 h`) y Costes en `.pod`. |
| **Semana 5** | **ACTA-10** | 31/10/2026 | Sábado (10:00 – 12:00) | Revisión de Feedback Docente (Entrega 2): Subtareas en `IT-002`–`IT-006`, Etiquetas y `MGT` en Jira. |
| **Semana 6** | **ACTA-11** | 04/11/2026 | Miércoles (09:30 – 11:30) | Consolidación de Gráficas de Carga, Informes de Jira, Cierre en **358,0 h / 11.045,00 €** e Inicio de *Smart Commits*. |
| **Semana 6** | **ACTA-12** | 07/11/2026 | Sábado (10:00 – 12:00) | Auditoría Final del Repositorio, Validación de Enlaces de Wiki, Preparación de Entrega y *Commits* de Implementación. |
| **Semana 7** | **ACTA-13** | 11/11/2026 | Miércoles (09:30 – 11:30) | Implementación bajo Flujo *GitFlow*, *Smart Commits* y Protección de Ramas (`develop` / `main`). |
| **Semana 7** | **ACTA-14** | 13/11/2026 | Viernes (10:00 – 12:00) | Revisión Cruzada de *Pull Requests*, Integración `develop` ➔ `main`, Informes Individuales y Entrega Final. |

---

## SEMANA 1

### ACTA-01: Constitución de Web Solutions SL, Roles, Capacidad y Team Charter
- **Fecha:** Miércoles, 30 de septiembre de 2026 | **Horario:** 09:30 – 11:30 (2 h) | **Modalidad:** Presencial (Lab EPCC)
- **Asistentes:** 100% del equipo (Javier García, Jaime Arias, Álvaro Martín, Manuel Carvajal, Justo Cilleros).
- **Desarrollo:** Constitución formal del grupo `GA05` como **Web Solutions SL**. Asignación de tarifas ($35\text{ €/h}$ PO/TL, $30\text{ €/h}$ SM/QA, $25\text{ €/h}$ Dev). Se estima una capacidad técnica efectiva del equipo de **$47,5\text{ h-p/semana}$** (techo técnico estimado de $285,0\text{ h-p}$ en 6 semanas, más $180,0\text{ h-p}$ estimadas de gestión = $465,0\text{ h-p}$ teóricas máximas). Se aprueba el *Team Charter* con comunicación vía Discord/WhatsApp y el establecimiento de dos reuniones semanales fijas.
- **Tareas Asignadas:** Redactar perfil de empresa y roles en la Wiki (Responsable: Jaime Arias).

### ACTA-02: Estrategia de Producto, Constitución y Puertas de Calidad DoR/DoD
- **Fecha:** Sábado, 3 de octubre de 2026 | **Horario:** 10:00 – 12:00 (2 h) | **Modalidad:** Online (Discord)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Redacción y aprobación de `.specify/memory/constitution.md` (principios inviolables: trazabilidad, MVP, datos sintéticos obligatorios sin información real). Aprobación de `specs/product/mission.md` y `specs/product/goals.md` (fijando los objetivos `G-01` a `G-03` y las exclusiones de pagos y facturas reales `EX-01`–`EX-03`). Redacción y validación de `definition-of-ready.md` y `definition-of-done.md`.
- **Tareas Asignadas:** Consolidar los ficheros Markdown fundacionales en el repositorio Git (Responsable: Javier García).

---

## SEMANA 2

### ACTA-03: Definición del Product Backlog y Primera Auditoría de Requisitos `v01`
- **Fecha:** Miércoles, 7 de octubre de 2026 | **Horario:** 09:30 – 11:30 (2 h) | **Modalidad:** Presencial (Lab EPCC)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Estructuración del *Product Backlog* en 5 Épicas (`EP-001` a `EP-005`) y 17 Historias de Usuario (`US-001` a `US-017`) con una estimación inicial de desarrollo de 228 h-p. Ejecución del agente `requirements-reviewer` que genera `docs/quality/requirements-report-v01.md` (`NEEDS_REFINEMENT`, con hallazgos `F01`–`F08`).
- **Tareas Asignadas:** Aplicar mejoras en los archivos `spec.md` para mitigar las incidencias detectadas por la IA (Responsables: Álvaro Martín y Justo Cilleros).

### ACTA-04: Refinamiento de Especificaciones y Auditoría de Planificación `v01`
- **Fecha:** Viernes, 9 de octubre de 2026 | **Horario:** 10:00 – 12:00 (2 h) | **Modalidad:** Online (Discord)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Análisis detallado del primer borrador de planificación y ejecución del agente `initial-planning-reviewer` (`docs/project/reviews/initial-planning/initial-planning-review-v01.md`). Se detecta una sobrecarga crítica en `IT-001` (122 h-p frente a las 47,5 h-p de capacidad semanal) y desfases de numeración de historias. Se acuerda estructurar el proyecto en **3 Sprints de 2 semanas**, divididos cada uno en **2 iteraciones de 1 semana** (**6 iteraciones semanales en total: `IT-001` a `IT-006`**).
- **Tareas Asignadas:** Reestructurar el Excel canónico de planificación y alinear los identificadores de los `spec.md` (Responsables: Javier García y Jaime Arias).

---

## SEMANA 3

### ACTA-05: Recheck de Requisitos `v02` y Replanificación Equilibrada en 3 Sprints (6 Iteraciones)
- **Fecha:** Miércoles, 14 de octubre de 2026 | **Horario:** 09:30 – 11:30 (2 h) | **Modalidad:** Presencial (Lab EPCC)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Ejecución del recheck de requisitos (`docs/quality/requirements-report-v02.md`), certificando la resolución de `F01` (revocación JWT) y mejoras parciales en rendimiento y seguridad. Aprobación definitiva de la distribución de trabajo en `docs/organization/Planificacion_Subsonic_Festival.xlsx` repartiendo las 17 historias de usuario de forma equilibrada en **3 Sprints (6 iteraciones semanales)** para que ninguna iteración supere el techo técnico de 47,5 h-p.
- **Tareas Asignadas:** Consolidar el libro Excel en la rama principal del repositorio (Responsable: Javier García).

### ACTA-06: Cronogramas en ProjectLibre, Tareas de Gestión `MGT` y Auditoría de Planificación
- **Fecha:** Viernes, 16 de octubre de 2026 | **Horario:** 10:00 – 12:00 (2 h) | **Modalidad:** Online (Discord)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Creación y exportación de los ficheros de ProjectLibre (`Subsonic_Festival-Planificacion_Sprints.pod` y `Subsonic_Festival-Planificacion_Epicas.pod`). Incorporación inicial de las tareas de gestión Scrum (`MGT`) en los 3 Sprints (6 iteraciones) y ejecución del agente `planning-auditor` (`docs/quality/planning-audit-v01.md`).
- **Tareas Asignadas:** Preparar el entorno para el inicio de la Práctica 2 en Jira (Responsables: Todos los miembros).

---

## SEMANA 4

### ACTA-07: Configuración de Jira Software (`GA05-GPS26`) y Reparto de Requisitos
- **Fecha:** Miércoles, 21 de octubre de 2026 | **Horario:** 09:30 – 11:30 (2 h) | **Modalidad:** Presencial (Lab EPCC)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Creación de la organización `GA05-GPS26` y el proyecto Scrum *Team-managed* en Jira Software. Configuración de los estados del tablero (`TO DO`, `IN PROGRESS`, `IN REVIEW`, `DONE`), creación de las 5 Épicas (`EP-001` a `EP-005`) y los **3 Sprints / 6 Iteraciones (`IT-001` a `IT-006`)**. Asignación nominal del reparto de introducción de requisitos por miembro (Javier, Jaime, Álvaro, Manuel y Justo).
- **Tareas Asignadas:** Dar de alta las épicas, historias y subtareas `TK` asignadas en Jira (Responsables: Todos los miembros).

### ACTA-08: Volcado de Backlog en Jira, Predecesores y Estrategia de Ramas Git
- **Fecha:** Domingo, 25 de octubre de 2026 | **Horario:** 10:00 – 12:00 (2 h) | **Modalidad:** Online (Discord)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Verificación del volcado completo en Jira, configuración de los enlaces de dependencia (*is blocked by*) según el flujo del Excel, asignación de etiquetas (`Must`/`Should`/`Could` y categorías técnicas) y establecimiento del flujo operativo de ramas (`feature/TK-xxx`) y *Smart Commits* (`TK-001-1 #comment ... #time 5h #done`) para la fase de desarrollo.
- **Tareas Asignadas:** Revisar la consistencia de los tickets creados en Jira y extraer las primeras capturas de informes (Responsables: Javier García y Manuel Carvajal).

---

## SEMANA 5

### ACTA-09: Revisión del Feedback Docente (Entrega 1) y Ajuste de ProjectLibre
- **Fecha:** Miércoles, 28 de octubre de 2026 | **Horario:** 09:30 – 11:30 (2 h) | **Modalidad:** Presencial (Lab EPCC)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Análisis de las observaciones del profesor sobre la Entrega 1 (duración de iteraciones en ProjectLibre por calendarios por defecto, ceremonias de Scrum no asignadas a todo el equipo y coherencia de costes). Se ajustan los calendarios de recursos en ProjectLibre para que el proyecto abarque correctamente las **6 semanas completas** (del 12/10/2026 al 20/11/2026) y se programan las **25 ceremonias `MGT`** con la participación de los 5 integrantes (**160,0 h** de gestión + **198,0 h** técnicas = **358,0 h totales** y **11.045,00 €**).
- **Tareas Asignadas:** Actualizar los archivos `.pod`, `.xml`, la hoja Excel maestra y la matriz de costes en el repositorio (Responsable: Jaime Arias).

### ACTA-10: Revisión del Feedback Docente (Entrega 2) y Estructura en Jira
- **Fecha:** Sábado, 31 de octubre de 2026 | **Horario:** 10:00 – 12:00 (2 h) | **Modalidad:** Online (Discord)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Análisis del feedback de la Entrega 2 de Jira (necesidad de reflejar subtareas en `IT-002` a `IT-006` debido a la limitación de Jira de un solo `Assignee` por tarjeta, uso de etiquetas, descripciones completas con `spec.md` e inclusión de tareas de gestión `MGT`). Se acuerda dividir las historias compartidas en subtareas técnicas individuales (`TK`) y dar de alta las tareas `MGT` en las 6 iteraciones.
- **Tareas Asignadas:** Modificar las tarjetas en Jira y actualizar las tablas de asignación en la Wiki (Responsables: Todos los miembros).

---

## SEMANA 6

### ACTA-11: Consolidación de Gráficas de Carga, Informes de Jira, Cierre de Tareas e Inicio de Implementación
- **Fecha:** Miércoles, 4 de noviembre de 2026 | **Horario:** 09:30 – 11:30 (2 h) | **Modalidad:** Presencial (Lab EPCC)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Verificación final de los informes de ProjectLibre y Jira Software, comprobando que la carga técnica semanal de cada iteración se mantiene por debajo del techo de 47,5 h-p y que el proyecto consolidado suma exactamente **358,0 horas totales** (**198,0 h** técnicas + **160,0 h** de gestión) con un coste base de **11.045,00 €**. Generación de capturas de los diagramas de Gantt y de la carga de trabajo individual por miembro e inserción en la Sección 12 de la Wiki. Adicionalmente, durante esta semana se inicia también la fase de **implementación del proyecto**, configurando la integración **GitHub for Jira** y añadiendo los primeros *commits* de desarrollo vinculados a las tareas de Jira mediante *Smart Commits* (`<ISSUE_KEY> #time ... #comment ...`) sobre ramas independientes.
- **Tareas Asignadas:** Revisar la redacción final de las secciones 12.3, 12.4, 12.5 y 12.6 de la Wiki (Responsables: Javier García y Jaime Arias) y avanzar en la codificación de los primeros requisitos asignados realizando *Smart Commits* (Responsables: Todos los miembros).

### ACTA-12: Auditoría Final del Repositorio, Validación de Enlaces, Preparación de Entrega y *Commits* de Implementación
- **Fecha:** Sábado, 7 de noviembre de 2026 | **Horario:** 10:00 – 12:00 (2 h) | **Modalidad:** Online (Discord)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Revisión integral de los entregables: comprobación de enlaces públicos al proyecto de Jira (`GA05-GPS26`), verificación de la estructura del repositorio en GitHub (`proyecto-gps-26-27-ga05`), revisión de actas, informes de auditoría con agentes y archivos de planificación. Cierre formal de la documentación de la Práctica 2. Asimismo, se continúa avanzando en la **implementación del código** durante esta semana, incorporando nuevos *commits* en ramas de funcionalidad (`feature/`) y registrando el tiempo dedicado y los avances directamente en Jira mediante *Smart Commits*.
- **Tareas Asignadas:** Marcar la tarea como entregada enviando los enlaces definitivos de Git y Jira (Responsable: Jaime Arias - Scrum Master) y proseguir con el desarrollo de las Historias de Usuario en ramas separadas (Responsables: Todos los miembros).

---

## SEMANA 7

### ACTA-13: Desarrollo bajo Flujo *GitFlow*, *Smart Commits* y Protección de Ramas (`develop` / `main`)
- **Fecha:** Miércoles, 11 de noviembre de 2026 | **Horario:** 09:30 – 11:30 (2 h) | **Modalidad:** Presencial (Lab EPCC)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Ejecución intensiva de la fase de **implementación e integración del proyecto (Práctica 3)** siguiendo el flujo de trabajo **GitFlow** sobre el repositorio compartido `UniExtremadura/proyecto-gps-26-27-ga05`. Cada integrante desarrolla sus requisitos asignados (Historias de Usuario / tareas) en ramas independientes (`feature/<ISSUE_KEY>`). Para garantizar la trazabilidad completa entre el IDE, GitHub y Jira Software, se emplea el agente `jira-smartcommit-generator` para estructurar los mensajes de *Smart Commit*, registrando automáticamente el tiempo invertido (`#time`), documentando cada avance (`#comment`) y actualizando el estado de las incidencias al finalizar (`#resolve` / `#done`). De forma adicional, se configuran reglas de protección en las ramas `develop` y `main` para que toda integración desde ramas de funcionalidad se realice mediante *Pull Request* aprobada por al menos otro miembro del equipo, gestionando la resolución de conflictos de fusión antes del *merge*.
- **Tareas Asignadas:** Completar la codificación de los requisitos pendientes con *Smart Commits*, abrir las *Pull Requests* hacia `develop` y elaborar los informes individuales de gestión dentro de cada equipo liderado (Responsables: Todos los miembros).

### ACTA-14: Revisión Cruzada de *Pull Requests*, Integración `develop` ➔ `main` y Entrega Final (Práctica 3)
- **Fecha:** Viernes, 13 de noviembre de 2026 | **Horario:** 10:00 – 12:00 (2 h) | **Modalidad:** Online (Discord)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Revisión por pares (*Peer Review*) y aprobación de las últimas *Pull Requests* abiertas hacia la rama `develop`. Tras verificar la integración correcta de todos los módulos implementados y comprobar en Jira la vinculación de las ramas, *Smart Commits* y *Pull Requests* en cada tarjeta, se ejecuta la fusión final de la rama `develop` en la rama principal `main`. Se incorporan en la Wiki los informes individuales de cada miembro detallando la gestión realizada dentro de su respectivo equipo liderado y se valida la entrega final de la Práctica 3 el 13 de noviembre de 2026.
- **Tareas Asignadas:** Completar el *merge* definitivo de `develop` a `main` tras la aprobación cruzada y registrar la entrega de la Práctica 3 en la plataforma docente (Responsables: Álvaro Martín y Jaime Arias).

---

[Continuar a la Sección 14: Gestión y Planificación del Proyecto en Jira Software →](Gestión-y-Planificación-del-Proyecto-en-Jira-Software)
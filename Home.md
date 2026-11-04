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
 
El desarrollo del proyecto se calculará para **6 semanas de ejecución real** (3 releases de 2 semanas).
 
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
 
## 5. Metodología y Planificación de Capacidad
 
El equipo utilizará **Scrum** como marco de referencia, trabajando con **iteraciones (Sprints) de 1 semana** que comenzarán los miércoles.
 
Para planificar la viabilidad, se ha calculado la capacidad real (Horas-Esfuerzo Disponible) partiendo de la disponibilidad diaria de cada integrante, descontando el tiempo de otros proyectos (entre 1h y 1.5h), tiempo personal e imprevistos (entre 0.25h y 0.75h) y actividades de gestión administrativa (entre 0.25h y 1.25h) asociadas a cada rol:
 
| Miembro (Rol) | Esfuerzo Diario (h) | Capacidad Sprint (1 sem) | Capacidad Total (6 sem) |
|---|---|---|---|
| Javier (PO) | 1h | 5h | 30h |
| Jaime (SM) | 1h | 5h | 30h |
| Álvaro (TL) | 2h | 10h | 60h |
| Manuel (QA) | 2.25h | 11.25h | 67.5h |
| Justo (Dev) | 3.25h | 16.25h | 97.5h |
| **TOTAL EQUIPO** | **9.5h / día** | **47.5h / sprint** | **285 HORAS TOTALES** |
 
El coste económico total del proyecto se derivará de estas 285 horas productivas totales multiplicadas por las tarifas de cada rol, lo cual conformará la línea base económica en los siguientes hitos.
 
---
 
## 6. Presupuesto Base del Proyecto
 
A partir de la capacidad total estimada (285 horas para las 6 semanas de ejecución real) y las tarifas asignadas a cada rol, el presupuesto base de ejecución para el desarrollo de **Subsonic Festival** es el siguiente:
 
| Rol | Miembro | Horas Totales | Tarifa | Coste Total |
|---|---|---|---|---|
| **Product Owner** | Javier García Espina | 30,0 h | 35 €/hora | 1.050,00 € |
| **Scrum Master** | Jaime Arias Rodríguez | 30,0 h | 30 €/hora | 900,00 € |
| **Tech Lead** | Álvaro Martín Rodríguez | 60,0 h | 35 €/hora | 2.100,00 € |
| **DevOps / QA** | Manuel Carvajal Tarifa | 67,5 h | 30 €/hora | 2.025,00 € |
| **Developer** | Justo Cilleros Rodríguez | 97,5 h | 25 €/hora | 2.437,50 € |
| **TOTAL PROYECTO** | | **285,0 h** | | **8.512,50 €** |
 
---
 
## 7. Catálogo y Especificación de Requisitos
 
Durante la fase de especificación del proyecto, el equipo ha estructurado, priorizado y estimado el catálogo de requisitos, consolidando un total de **17 Historias de Usuario** agrupadas en **5 Épicas**.
 
### Resumen del Catálogo por Épica
 
*   **`EP-001` — Autenticación y Gestión de Usuarios y Roles (5 US | 54 h-p):** Gestión de acceso con correo/contraseña, OAuth 2.0, roles diferenciados (Guest, Cliente, Organizador, Proveedor, Admin), recuperación de credenciales y edición de perfil.
*   **`EP-002` — Catálogo, Búsqueda y Detalle de Eventos (2 US | 30 h-p):** Unificación de la búsqueda pública de festivales por filtros con la ficha de detalle (`US-006`), junto con la optimización de rendimiento de carga.
*   **`EP-003` — Gestión de Eventos y Venta de Entradas (1 US | 18 h-p):** Publicación de festivales y tipologías de entradas por parte de los organizadores.
*   **`EP-004` — Servicios y Gestión para Proveedores (5 US | 60 h-p):** Reserva de espacios en recintos, venta de merchandising, alertas de stock bajo, historial de participación y reportes de ventas.
*   **`EP-005` — Administración, Analítica y Seguridad (4 US | 66 h-p):** Panel de supervisión global, dashboard analítico, protección contra inyecciones/rate-limiting y cifrado de datos sensibles.
### Alineación de Capacidad y Esfuerzo
 
*   **Esfuerzo Total Planificado:** **228 horas-persona (h-p)** repartidas en los Sprints del proyecto.
*   **Capacidad Total Disponible:** **285 horas-persona (h-p)** asociadas al equipo de 5 integrantes durante la ejecución del proyecto.
*   **Margen de Contingencia:** Se dispone de una reserva de **57 h-p (20% del tiempo)** para gestionar imprevistos, pruebas de integración y refactorización técnica.
---
 
## 8. Marcos de Calidad y Gobierno del Software
 
Para garantizar entregas consistentes y alineadas con el *Team Charter*, se han formalizado e integrado en el repositorio los siguientes acuerdos de calidad:
 
*   **Definition of Ready (DoR):** Filtro obligatorio que debe superar cualquier Historia de Usuario antes de entrar a un Sprint. Exige identificación única, formato normalizado, criterios de aceptación verificables, estimación en h-p, prioridad MoSCoW, RNF identificados y no superar el **límite de WIP (máximo 2 tareas por persona)**.
    📄 *Ubicación en repo:* [`docs/quality/definition-of-ready.md`](../docs/quality/definition-of-ready.md)
*   **Definition of Done (DoD):** Criterios técnicos y de proceso para dar por finalizada una tarea. Exige código limpio, cumplimiento del 100% de los criterios de aceptación, ausencia de datos sensibles expuestos, apertura de Pull Request en GitHub, **revisión por pares (*Peer Review*)** y **aprobación explícita (*Approve*)** del Tech Lead (Álvaro) o DevOps/QA (Manuel) antes del *merge* a `main`.
    📄 *Ubicación en repo:* [`docs/quality/definition-of-done.md`](../docs/quality/definition-of-done.md)
---
 
## 9. Estructura y Trazabilidad del Repositorio
 
Toda la documentación técnica y archivos de planificación del proyecto se encuentran centralizados en las siguientes rutas oficiales del repositorio:
 
```text
proyecto-gps-26-27-ga05/
├── .specify/
│   └── memory/
│       └── constitution.md             # Reglas del proyecto y gobierno
├── docs/
│   ├── organization/
│   │   ├── Planificacion_Subsonic_Festival.xlsx  # Hoja maestra de planificación
│   │   ├── Planificacion_Sprints.pod             # Diagrama de Gantt por Iteraciones
│   │   └── Planificacion_Epicas.pod              # Diagrama de Gantt por Épicas
│   └── quality/
│       ├── definition-of-ready.md      # Criterios de entrada a desarrollo
│       └── definition-of-done.md       # Criterios de aceptación y merge
└── specs/
    └── product/
        ├── mission.md                  # Misión, problema y propuesta de valor
        ├── goals.md                    # Objetivos, métricas, alcance y límites
        ├── EP-001-autenticacion-y-roles/
        │   └── spec.md                 # Historias US-001 a US-005
        ├── EP-002-catalogo-y-busqueda/
        │   └── spec.md                 # Historias US-006 y US-007
        ├── EP-003-gestion-eventos-entradas/
        │   └── spec.md                 # Historia US-008
        ├── EP-004-servicios-proveedores/
        │   └── spec.md                 # Historias US-009 a US-013
        └── EP-005-administracion-y-seguridad/
            └── spec.md                 # Historias US-014 a US-017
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

## 11. Auditoría de la Planificación Inicial

Tras la revisión del catálogo de requisitos, la propuesta de planificación del equipo (incluyendo la capacidad efectiva, la estimación de esfuerzo en horas-persona y la asignación a las distintas iteraciones) fue sometida a una segunda evaluación automatizada mediante el agente `initial-planning-reviewer.agent.md`.

Al igual que en la fase anterior, el equipo ha analizado detenidamente el informe de revisión (versión `v01`) generado por este agente. A continuación, se detallan las decisiones adoptadas frente a las sobrecargas de capacidad y las discrepancias detectadas, reafirmando que la estructuración definitiva de los Sprints y la viabilidad del proyecto son responsabilidad exclusiva del equipo humano:

| Agente e ID | Entrada (Snapshot) | Propuesta / Riesgo Detectado | Justificación de la IA y del Equipo | Decisión del Equipo |
| :--- | :--- | :--- | :--- | :--- |
| **initial-planning-reviewer (P01)** | Excel Planificación (US-001 a US-017) y Capacidad | Reevaluar la asignación de historias en la iteración IT-001 e IT-002. | Existe una sobrecarga crítica. IT-001 suma 122 h-p y IT-002 suma 66 h-p, superando con creces la capacidad efectiva máxima del equipo (47,5 h-p por Sprint). | **Aceptada** (Se redistribuirán las historias hacia los Sprints posteriores para aplanar la curva de esfuerzo). |
| **initial-planning-reviewer (P02)** | Excel Planificación y `goals.md` | Aclarar la duración del horizonte del proyecto y el número de Sprints. | Se declaran 6 semanas (285 horas totales), pero el catálogo solo asigna tareas a 3 iteraciones (IT-001, IT-002 e IT-003), lo que descuadra el total. | **Aceptada con cambios** (Se ajustará el Excel para reflejar la distribución en los 6 Sprints o adaptar la duración de cada iteración). |
| **initial-planning-reviewer (P03)** | Excel Planificación y archivos `spec.md` | Unificar y corregir las estimaciones y dependencias de US-008, US-009 y US-012. | Los datos de esfuerzo e iteraciones reflejados en el Excel de planificación no coinciden con los documentados previamente en sus respectivos archivos de especificación. | **Aceptada** (Se actualizarán los archivos de especificación para que coincidan exactamente con la fuente principal del Excel). |

---

## 12. Planificación Operativa del Proyecto (Hito 4 - ProjectLibre)

Para materializar la ejecución del proyecto **Subsonic Festival**, el equipo ha formalizado la programación de actividades en la herramienta **ProjectLibre**, produciendo dos modelos de visualización complementarios e integrando la asignación de recursos y costes reales.

### 12.1 Entregables de Planificación
Toda la planificación oficial del Hito 4 se encuentra publicada en el repositorio local bajo la ruta `docs/`:
1. **`Planificacion_Subsonic_Festival.xlsx`:** Hoja de cálculo maestra que contiene el catálogo de requisitos, la descomposición de Historias de Usuario en Tareas (`TK`), la asignación de roles y la matriz de capacidad.
2. **`Subsonic_Festival-Planificacion_Sprints.pod`:** Archivo oficial de ProjectLibre estructurado temporalmente en **6 Iteraciones (Sprints `IT-001` a `IT-006`)** de 1 semana de duración.
3. **`Subsonic_Festival-Planificacion_Epicas.pod`:** Archivo oficial de ProjectLibre estructurado funcionalmente por **Épicas (`EP-001` a `EP-005`)** junto con un bloque de **Management**.

### 12.2 Consolidación de la Línea Base de Tiempo y Costes
Mientras que las Secciones 5 y 6 aprueban la **Capacidad Teórica Máxima y Presupuesto Base de Ejecución** (**285,0 horas / 8.512,50 €**), la programación detallada de tareas operativas en ProjectLibre consolida las actividades concretas asignadas al equipo:
- **Esfuerzo Programado en Cronograma:** **276 horas** (228 h-p de desarrollo técnico + 48 h-p de ceremonias de gestión Scrum).
- **Coste Programado en Cronograma:** **8.200,00 €**.
- **Reserva de Contingencia Económica Disponible:** **9,0 horas / 312,50 €** no asignadas a tareas fijas, manteniendo el colchón financiero dentro de la envolvente presupuestaria aprobada.
- **Calendario Real de Ejecución:** Inicio el **14 de octubre de 2026** a las 8:00 h y finalización el **3 de noviembre de 2026** a las 13:00 h (**14,5 días laborables** de trabajo continuo).
- **Ausencia de Sobreasignación:** Todos los miembros del equipo disponen de asignaciones dentro de sus umbrales de trabajo diario.

### 12.3 Planificación por Iteraciones (Vista Sprints)
El modelo estructurado por Sprints organiza el trabajo en 52 filas jerárquicas garantizando que cada iteración cuenta con sus ceremonias de *Sprint Planning & Grooming* (4 h), *Sprint Review* (2 h) y *Sprint Retrospective* (2 h):

| Sprint / Iteración | Esfuerzo (h) | Presupuesto (€) | Historias / Tareas Desarrolladas | Fechas de Ejecución |
| :--- | :---: | :---: | :--- | :---: |
| **IT-001: Autenticación y Usuarios** | 48 h | 1.420,00 € | US-001 (TK-001-1..3), US-002 (TK-002-1..3), US-004 (TK-004-1..4) | 14/10/26 – 19/10/26 |
| **IT-002: Descubrimiento y Publicación** | 40 h | 1.165,00 € | US-006 (Catálogo/Búsqueda), US-008 (Publicación Eventos) | 19/10/26 – 21/10/26 |
| **IT-003: Recintos y Administración** | 42 h | 1.225,00 € | US-009 (Reserva Recintos), US-014 (Gestión Global Admin) | 21/10/26 – 23/10/26 |
| **IT-004: Merchandising y Perfil** | 50 h | 1.420,00 € | US-010 (Venta Merch), US-011 (Alertas Stock), US-013 (Ventas), US-003 (Perfil) | 23/10/26 – 28/10/26 |
| **IT-005: Ciberseguridad y Cuenta** | 48 h | 1.480,00 € | US-016 (Inyecciones/Rate-limit), US-017 (Encriptación), US-005 (Reset Password) | 28/10/26 – 30/10/26 |
| **IT-006: Rendimiento y Analítica** | 48 h | 1.490,00 € | US-007 (Carga Veloz), US-015 (Dashboard Analítico), US-012 (Historial Festivales) | 30/10/26 – 03/11/26 |
| **TOTAL CRONOGRAMA** | **276 h** | **8.200,00 €** | **17 Historias / 24 Tareas + 18 Ceremonias Scrum** | **14/10/26 – 03/11/26** |

### 12.4 Planificación por Épicas Funcionales (Vista Épicas)
El segundo modelo reorganiza las Historias de Usuario bajo sus correspondientes Épicas de negocio, extrayendo las tareas de gestión Scrum hacia un bloque general de `Management`:

| Épica / Bloque Funcional | Esfuerzo (h) | Presupuesto (€) | Alcance de Requisitos |
| :--- | :---: | :---: | :--- |
| **Management: Gestión y Scrum** | 48 h | 1.500,00 € | Reuniones de Planning, Review y Retrospective de los 6 Sprints |
| **EP-001: Autenticación y Usuarios** | 54 h | 1.540,00 € | US-001, US-002, US-004, US-003, US-005 |
| **EP-002: Descubrimiento y Catálogo** | 30 h | 940,00 € | US-006, US-007 |
| **EP-003: Eventos y Entradas** | 18 h | 495,00 € | US-008 |
| **EP-004: Servicios para Proveedores** | 60 h | 1.740,00 € | US-009, US-010, US-011, US-012, US-013 |
| **EP-005: Administración y Seguridad** | 66 h | 1.985,00 € | US-014, US-015, US-016, US-017 |
| **TOTAL CRONOGRAMA** | **276 h** | **8.200,00 €** | **5 Épicas + Bloque de Gestión de Proyecto** |

### 12.5 Trazabilidad Visual y Diagramas de Gantt
A continuación se incluyen las capturas de pantalla de la planificación validada extraídas directamente de ProjectLibre:

#### Diagrama de Gantt por Sprints (`Subsonic_Festival-Planificacion_Sprints.pod`)
<img width="1310" height="900" alt="CapturaDePantalla_Subsonic_Festival-Planificacion_Sprints" src="https://github.com/user-attachments/assets/34ca0999-b90d-4a94-81b7-1dfa4f711e5b" />


#### Diagrama de Gantt por Épicas (`Subsonic_Festival-Planificacion_Epicas.pod`)
<img width="1252" height="901" alt="CapturaDePantalla_Subsonic_Festival-Planificacion_Epicas" src="https://github.com/user-attachments/assets/add16559-4f76-44c9-a04b-0ac2e8596144" />


#### Asignación de Recursos y Ausencia de Sobreasignación
<img width="1491" height="161" alt="Captura DePantalla_Subsonic_Festival-Recursos" src="https://github.com/user-attachments/assets/8b133e89-144c-4775-9840-b069c9f3fe5a" />

---

## 13. Actas de Reuniones del Proyecto — Subsonic Festival (Web Solutions SL - GA05)

Este documento recoge el registro cronológico oficial de las reuniones bisemanales de seguimiento, planificación, refinamiento técnico y retrospectiva celebradas por el equipo **GA05 (Web Solutions SL)** a lo largo de las **6 semanas** de duración del proyecto de desarrollo para la Práctica 1 y Práctica 2 de Gestión de Proyectos Software (GPS).

Siguiendo el protocolo del *Team Charter*, el equipo mantiene una cadencia fija de **dos sesiones de trabajo semanales**:
- **Sesión Ordinaria 1 (Planificación, Análisis y Desarrollo):** Miércoles de 09:30 h a 11:30 h (2 horas).
- **Sesión Ordinaria 2 (Revisión, Auditoría y Consolidación):** Fines de semana (Viernes, Sábados o Domingos) de 10:00 h a 12:00 h (2 horas).

---

## Índice General de Actas (6 Semanas / 12 Sesiones)

| Semana | Código | Fecha | Día y Horario | Objetivo Principal de la Sesión |
| :---: | :---: | :---: | :--- | :--- |
| **Semana 1** | **ACTA-01** | 30/09/2026 | Miércoles (09:30 – 11:30) | Constitución de Web Solutions SL, Roles, Tarifas, Capacidad y *Team Charter*. |
| **Semana 1** | **ACTA-02** | 03/10/2026 | Sábado (10:00 – 12:00) | Estrategia de Producto (`constitution.md`, `mission.md`, `goals.md`) y Calidad (`DoR`/`DoD`). |
| **Semana 2** | **ACTA-03** | 07/10/2026 | Miércoles (09:30 – 11:30) | Definición del *Product Backlog* (5 Épicas, 17 US) y Auditoría `requirements-report-v01.md`. |
| **Semana 2** | **ACTA-04** | 09/10/2026 | Viernes (10:00 – 12:00) | Refinamiento de `spec.md` (`F01`–`F08`) y Auditoría `initial-planning-review-v01.md`. |
| **Semana 3** | **ACTA-05** | 14/10/2026 | Miércoles (09:30 – 11:30) | Recheck `requirements-report-v02.md` y Replanificación equilibrada en 6 Sprints (`Excel`). |
| **Semana 3** | **ACTA-06** | 16/10/2026 | Viernes (10:00 – 12:00) | Cronogramas en ProjectLibre (`.pod`), Tareas `MGT` y Auditoría `planning-audit-v01.md`. |
| **Semana 4** | **ACTA-07** | 21/10/2026 | Miércoles (09:30 – 11:30) | Inicio Práctica 2: Creación de Organización y Proyecto `GA05-GPS26` en Jira y Reparto. |
| **Semana 4** | **ACTA-08** | 25/10/2026 | Domingo (10:00 – 12:00) | Volcado de Backlog en Jira, Enlaces de Precedencia, Ramas Git / *Smart Commits* e Informes. |
| **Semana 5** | **ACTA-09** | 28/10/2026 | Miércoles (09:30 – 11:30) | Revisión de Feedback Docente (Entrega 1): Ajuste de Calendarios, Reuniones y Costes en `.pod`. |
| **Semana 5** | **ACTA-10** | 31/10/2026 | Sábado (10:00 – 12:00) | Revisión de Feedback Docente (Entrega 2): Subtareas en `IT-002`–`IT-006`, Etiquetas y `MGT` en Jira. |
| **Semana 6** | **ACTA-11** | 04/11/2026 | Miércoles (09:30 – 11:30) | Consolidación de Gráficas de Carga, Informes de Jira y Cierre de Tareas de Cierre. |
| **Semana 6** | **ACTA-12** | 07/11/2026 | Sábado (10:00 – 12:00) | Auditoría Final del Repositorio, Validación de Enlaces de Wiki y Preparación de Entrega. |

---

## SEMANA 1

### ACTA-01: Constitución de Web Solutions SL, Roles, Capacidad y Team Charter
- **Fecha:** Miércoles, 30 de septiembre de 2026 | **Horario:** 09:30 – 11:30 (2 h) | **Modalidad:** Presencial (Lab EPCC)
- **Asistentes:** 100% del equipo (Javier García, Jaime Arias, Álvaro Martín, Manuel Carvajal, Justo Cilleros).
- **Desarrollo:** Constitución formal del grupo `GA05` como **Web Solutions SL**. Asignación de tarifas ($35\text{ €/h}$ PO/TL, $30\text{ €/h}$ SM/QA, $25\text{ €/h}$ Dev). Se calcula una capacidad efectiva del equipo de **$47,5\text{ h-p/semana}$** (techo global de $285\text{ h-p}$ en 6 semanas). Se aprueba el *Team Charter* con comunicación vía Discord/WhatsApp y el establecimiento de dos reuniones semanales fijas.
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
- **Desarrollo:** Estructuración del *Product Backlog* en 5 Épicas (`EP-001` a `EP-005`) y 17 Historias de Usuario (`US-001` a `US-017`) con un esfuerzo de desarrollo de 228 h-p. Ejecución del agente `requirements-reviewer` que genera `docs/quality/requirements-report-v01.md` (`NEEDS_REFINEMENT`, con hallazgos `F01`–`F08`).
- **Tareas Asignadas:** Aplicar mejoras en los archivos `spec.md` para mitigar las incidencias detectadas por la IA (Responsables: Álvaro Martín y Justo Cilleros).

### ACTA-04: Refinamiento de Especificaciones y Auditoría de Planificación `v01`
- **Fecha:** Viernes, 9 de octubre de 2026 | **Horario:** 10:00 – 12:00 (2 h) | **Modalidad:** Online (Discord)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Análisis detallado del primer borrador de planificación y ejecución del agente `initial-planning-reviewer` (`docs/project/reviews/initial-planning/initial-planning-review-v01.md`). Se detecta una sobrecarga crítica en `IT-001` (122 h-p frente a las 47,5 h-p de capacidad semanal) y desfases de numeración de historias. Se acuerda migrar de 3 iteraciones a **6 Sprints semanales (`IT-001` a `IT-006`)**.
- **Tareas Asignadas:** Reestructurar el Excel canónico de planificación y alinear los identificadores de los `spec.md` (Responsables: Javier García y Jaime Arias).

---

## SEMANA 3

### ACTA-05: Recheck de Requisitos `v02` y Replanificación Equilibrada en 6 Sprints
- **Fecha:** Miércoles, 14 de octubre de 2026 | **Horario:** 09:30 – 11:30 (2 h) | **Modalidad:** Presencial (Lab EPCC)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Ejecución del recheck de requisitos (`docs/quality/requirements-report-v02.md`), certificando la resolución de `F01` (revocación JWT) y mejoras parciales en rendimiento y seguridad. Aprobación definitiva de la distribución de trabajo en `docs/plan-subsonic-festival.xlsx` repartiendo las 17 historias de usuario de forma equilibrada en 6 Sprints para que ninguna iteración supere las 47,5 h-p.
- **Tareas Asignadas:** Consolidar el libro Excel en la rama principal del repositorio (Responsable: Javier García).

### ACTA-06: Cronogramas en ProjectLibre, Tareas de Gestión `MGT` y Auditoría de Planificación
- **Fecha:** Viernes, 16 de octubre de 2026 | **Horario:** 10:00 – 12:00 (2 h) | **Modalidad:** Online (Discord)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Creación y exportación de los ficheros de ProjectLibre (`Subsonic_Festival-Planificacion_Sprints.pod` y `Epicas.pod`). Incorporación de las **48 h de gestión Scrum (`MGT`)** distribuidas en los 6 Sprints (4 h de *Planning & Grooming* y 2 h de *Retrospective* facilitadas por Jaime Arias, más 2 h de *Sprint Review* lideradas por Javier García). Ejecución del agente `planning-auditor` (`docs/quality/planning-audit-v01.md`).
- **Tareas Asignadas:** Preparar el entorno para el inicio de la Práctica 2 en Jira (Responsables: Todos los miembros).

---

## SEMANA 4

### ACTA-07: Configuración de Jira Software (`GA05-GPS26`) y Reparto de Requisitos
- **Fecha:** Miércoles, 21 de octubre de 2026 | **Horario:** 09:30 – 11:30 (2 h) | **Modalidad:** Presencial (Lab EPCC)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Creación de la organización `GA05-GPS26` y el proyecto Scrum *Team-managed* en Jira Software. Configuración de los estados del tablero (`TO DO`, `IN PROGRESS`, `IN REVIEW`, `DONE`), creación de las 5 Épicas (`EP-001` a `EP-005`) y los 6 Sprints (`IT-001` a `IT-006`). Asignación nominal del reparto de introducción de requisitos por miembro (Javier, Jaime, Álvaro, Manuel y Justo).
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
- **Desarrollo:** Análisis de las observaciones del profesor sobre la Entrega 1 (duración errónea de sprints en ProjectLibre por calendarios por defecto, ceremonias de Scrum no asignadas a todo el equipo y coherencia de costes). Se ajustan los calendarios de recursos en ProjectLibre para que el proyecto abarque correctamente las 6 semanas completas y se programan las ceremonias con la participación de los 5 integrantes.
- **Tareas Asignadas:** Actualizar el archivo `.pod` y la matriz de costes en el repositorio (Responsable: Jaime Arias).

### ACTA-10: Revisión del Feedback Docente (Entrega 2) y Estructura en Jira
- **Fecha:** Sábado, 31 de octubre de 2026 | **Horario:** 10:00 – 12:00 (2 h) | **Modalidad:** Online (Discord)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Análisis del feedback de la Entrega 2 de Jira (necesidad de reflejar subtareas en `IT-002` a `IT-006` debido a la limitación de Jira de un solo `Assignee` por tarjeta, uso de etiquetas, descripciones completas con `spec.md` e inclusión de tareas de gestión `MGT`). Se acuerda dividir las historias compartidas en subtareas técnicas individuales y dar de alta las tareas `MGT` en los 6 Sprints.
- **Tareas Asignadas:** Modificar las tarjetas en Jira y actualizar las tablas de asignación en la Wiki (Responsables: Todos los miembros).

---

## SEMANA 6

### ACTA-11: Consolidación de Gráficas de Carga, Informes de Jira y Cierre de Tareas
- **Fecha:** Miércoles, 4 de noviembre de 2026 | **Horario:** 09:30 – 11:30 (2 h) | **Modalidad:** Presencial (Lab EPCC)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Verificación final de los informes de Jira Software, comprobando que la carga horaria semanal de cada iteración se mantiene por debajo del techo de 47,5 h-p y que los costes totales ascienden exactamente a **8.200,00 €** (276 h totales). Generación de capturas de los informes de carga de trabajo por miembro e inserción en el informe de la Wiki.
- **Tareas Asignadas:** Revisar la redacción final de las secciones 12.3 y 12.4 de la Wiki (Responsables: Javier García y Jaime Arias).

### ACTA-12: Auditoría Final del Repositorio, Validación de Enlaces y Preparación de Entrega
- **Fecha:** Sábado, 7 de noviembre de 2026 | **Horario:** 10:00 – 12:00 (2 h) | **Modalidad:** Online (Discord)
- **Asistentes:** 100% del equipo.
- **Desarrollo:** Revisión integral de los entregables: comprobación de enlaces públicos al proyecto de Jira (`GA05-GPS26`), verificación de la estructura del repositorio en GitHub (`proyecto-gps-26-27-ga05`), revisión de actas, informes de auditoría con agentes y archivos de planificación. Cierre formal de la documentación de la Práctica 2.
- **Tareas Asignadas:** Marcar la tarea como entregada enviando los enlaces definitivos de Git y Jira (Responsable: Jaime Arias - Scrum Master).

### ➡️ Siguiente Paso
👉 **[Continuar a la Sección 14: Gestión y Planificación del Proyecto en Jira Software ➔](Gestión-y-Planificación-del-Proyecto-en-Jira-Software)**

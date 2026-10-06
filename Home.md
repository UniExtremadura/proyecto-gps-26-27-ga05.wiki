# Memoria del Proyecto (Marco del Proyecto)

## 1. Perfil de la Empresa
**Nombre:** Web Solutions SL.
**Misión corporativa:** Aplicar la transformación digital y soporte web para empresas de gestión de eventos y/o venta de entradas a actividades culturales.
**Contexto de la empresa y mercado:** Web Solutions SL opera en un mercado donde el sector cultural y de ocio demanda cada vez más autonomía tecnológica. Nuestro público objetivo son pequeñas y medianas empresas organizadoras de eventos, teatros, promotores de conciertos, festivales y entidades culturales que actualmente dependen de plataformas de venta de terceros (las cuales imponen altas comisiones) o que gestionan sus reservas de forma manual e ineficiente.
**Catálogo de servicios:**
* Desarrollo de plataformas de Ticketing a medida: Creación de sistemas web propios para la reserva y venta de entradas sin intermediarios.
* Sistemas de gestión de aforos y accesos: Soluciones de software para el control de asistencia, generación y validación de entradas digitales (códigos QR) y monitorización de recintos en tiempo real.
* Consultoría de transformación digital cultural: Asesoría técnica para modernizar los procesos internos de entidades promotoras de eventos.
* Mantenimiento y soporte técnico de alta disponibilidad: Monitorización y escalabilidad de servidores para asegurar que las plataformas web no colapsen ante picos de demanda masivos.

---

## 2. Visión del Producto (Subsonic Festival)
*Toda la especificación detallada se encuentra en los archivos `mission.md` y `goals.md` del repositorio.*
* **Propuesta de valor:** Proporcionar a los promotores independencia para crear y controlar sus eventos, y a los asistentes un proceso de compra continuo, rápido y fiable.
* **Alcance principal:** Recorrido esencial para la selección de entradas y confirmación de reserva ficticia, junto con un panel básico para que el organizador gestione el aforo.

---

## 3. Equipo de Trabajo y Costes
El desarrollo del proyecto se calculará para **6 semanas de ejecución real** (3 releases de 2 semanas). 

| Rol | Miembro | Coste/Hora | Justificación del coste |
|---|---|---|---|
| **Product Owner** | Javier García Espina | 35 €/hora | Perfil estratégico responsable de maximizar el valor y definir el alcance. Evita desarrollos innecesarios.|
| **Tech Lead** | Álvaro Martín Rodríguez | 35 €/hora | Máximo responsable de la arquitectura y viabilidad tecnológica. Mitiga riesgos y deuda técnica a largo plazo.|
| **Scrum Master** | Jaime Arias Rodríguez | 30 €/hora | Perfil centrado en la facilitación, protección del proceso y eliminación de bloqueos.|
| **DevOps / QA** | Manuel Carvajal Tarifa | 30 €/hora | Rol especializado en automatización y control de calidad. Su coste se justifica por el ahorro económico de detectar errores en fases tempranas.|
| **Developer** | Justo Cilleros Rodríguez | 25 €/hora | Fuerza base de desarrollo. Dedicación intensiva a la escritura de código apoyándose en las directrices técnicas.|

---

## 4. Team Charter (Acuerdos de Trabajo)
El equipo ha establecido los siguientes acuerdos de convivencia y trabajo:

* **Comunicación Asíncrona:** WhatsApp (coordinación diaria y avisos urgentes, respuesta < 12 horas) y Correo electrónico (comunicaciones externas formales, respuesta < 24 horas).
* **Comunicación Síncrona:** Reuniones presenciales o videoconferencias/llamadas grupales (Discord/Teams) para las ceremonias Scrum.
* **Reuniones y Horarios:** Mínimo una reunión semanal (miércoles 9:30h a 11:30h presencialmente) para discutir avances y planificar el trabajo.
* **Disponibilidad y Ausencias:** Asistencia obligatoria a todas las reuniones. Cualquier ausencia o indisponibilidad superior a 48 horas deberá notificarse con al menos 1 día de antelación.
* **Toma de Decisiones:** Decisiones sobre arquitectura o herramientas por mayoría simple, teniendo en cuenta a todos los miembros. Documentación obligatoria en la Wiki o en `constitution.md`.
* **Gestión de Conflictos:** Prioridad al éxito del proyecto por encima de las ideas individuales. Entorno agradable y colaborativo, bajo ningún concepto se permitirán faltas de respeto.
* **Acuerdos de Calidad y WIP:** Ningún miembro tendrá asignadas en progreso más de 2 tareas simultáneamente. Revisión de código/documentación garantizada por una persona ajena al autor.
* **Incumplimientos:** Si un miembro no da señales de vida durante 3 días sin justificar, el SM contactará por privado. Si el silencio persiste o las tareas críticas siguen sin entregarse, se notificará al profesor.
* **Señales de Alerta (Bloqueos):** Si un integrante no avanza durante un periodo de 24 horas, debe notificar "alerta de bloqueo" por WhatsApp para iniciar una sesión rápida de resolución colaborativa con el Tech Lead y el SM.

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

Toda la documentación técnica del proyecto se encuentra centralizada en las siguientes rutas oficiales del repositorio:

```text
proyecto-gps-26-27-ga05/
├── .specify/
│   └── memory/
│       └── constitution.md             # Reglas del proyecto y gobierno
├── docs/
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
# Memoria del Proyecto (Marco del Proyecto)

## 1. Perfil de la Empresa
**Nombre:** Web Solutions SL. <br>
**Misión corporativa:** Aplicar la transformación digital y soporte web para empresas de gestión de eventos y/o venta de entradas a actividades culturales. <br>
**Contexto de la empresa y mercado:** Operamos en un mercado donde el sector cultural demanda autonomía tecnológica. Nuestro público objetivo son pequeñas y medianas empresas organizadoras de eventos, teatros y promotores que actualmente dependen de plataformas de terceros (con altas comisiones) o gestionan reservas manualmente. <br>
**Catálogo de servicios:**
* Desarrollo de plataformas de Ticketing a medida y sin intermediarios.
* Sistemas de gestión de aforos y accesos (entradas digitales y validación QR).
* Consultoría de transformación digital cultural.
* Mantenimiento y soporte técnico de alta disponibilidad ante picos de demanda.

## 2. Visión del Producto (Subsonic Festival)
*Toda la especificación detallada se encuentra en los archivos `mission.md` y `goals.md` del repositorio.*
* **Propuesta de valor:** Proporcionar a los promotores independencia para crear y controlar sus eventos, y a los asistentes un proceso de compra continuo, rápido y fiable.
* **Alcance principal:** Recorrido esencial para la selección de entradas y confirmación de reserva ficticia, junto con un panel básico para que el organizador gestione el aforo.

## 3. Equipo de Trabajo y Costes
El desarrollo del proyecto se calculará para **6 semanas de ejecución real** (3 releases de 2 semanas). 

| Rol | Miembro | Coste/Hora | Justificación del coste |
|---|---|---|---|
| **Product Owner** | Javier García | 35 €/h | Perfil estratégico responsable de maximizar el valor y definir el alcance. Evita desarrollos innecesarios. |
| **Tech Lead** | Álvaro Martín | 35 €/h | Máximo responsable de la arquitectura y viabilidad tecnológica. Mitiga riesgos y deuda técnica. |
| **Scrum Master** | Jaime Arias | 30 €/h | Perfil centrado en la facilitación, protección del proceso y eliminación de bloqueos del equipo. |
| **DevOps / QA** | Manuel Carvajal | 30 €/h | Rol especializado en automatización y control de calidad. Reduce el trabajo manual del resto. |
| **Developer** | Justo Cilleros | 25 €/h | Fuerza base de desarrollo. Dedicación intensiva a la escritura de código apoyándose en las directrices. |

## 4. Team Charter (Acuerdos de Trabajo)
El equipo ha establecido los siguientes acuerdos de convivencia y trabajo:

* **Comunicación Asíncrona:** WhatsApp (coordinación diaria/urgente, respuesta < 12h) y Correo electrónico (envío de documentos, respuesta < 24h).
* **Comunicación Síncrona:** Reuniones presenciales o videollamadas (Discord/Teams) para ceremonias Scrum.
* **Reuniones y Horarios:** Mínimo una reunión semanal presencial (miércoles 9:30h - 11:30h) para seguimiento de tareas y planificación.
* **Disponibilidad y Ausencias:** Asistencia obligatoria. Las ausencias (>48h de inactividad) deben notificarse con al menos 1 día de antelación.
* **Toma de Decisiones:** Mayoría simple valorando las ideas de todos. Obligatorio documentar decisiones técnicas clave en la Wiki o en `constitution.md`.
* **Gestión de Conflictos:** Prioridad al éxito del proyecto por encima de individualidades. Entorno de respeto mutuo sin tolerar faltas de respeto.
* **Acuerdos de Calidad y WIP:** Máximo 2 tareas en progreso (WIP) por persona simultáneamente. El código/documentación debe ser revisado por una persona ajena al autor (Pull Requests).
* **Incumplimientos:** Si un miembro está inactivo 3 días sin justificar, el SM intervendrá. Si persiste, se notificará al profesor.
* **Señales de Alerta (Bloqueos):** Si no hay avance en 24h, es obligatorio notificar "alerta de bloqueo". El SM y el Tech Lead organizarán una sesión rápida de desbloqueo colaborativo.

## 5. Metodología y Planificación de Capacidad
El equipo utilizará **Scrum** como marco de referencia, trabajando con **iteraciones (Sprints) de 1 semana** que comenzarán los miércoles. 

Para planificar la viabilidad, se ha calculado la capacidad real (Horas-Esfuerzo Disponible) teniendo en cuenta una dedicación base de 4 horas diarias, descontando el tiempo de otras asignaturas, tiempo personal (15%) y actividades de gestión asociadas a cada rol:

| Miembro (Rol) | Esfuerzo Diario (h) | Capacidad Sprint (1 sem) | Capacidad Total (6 sem) |
|---|---|---|---|
| Javier (PO) | 1,0 h | 5,0 h | 30,0 h |
| Jaime (SM) | 1,0 h | 5,0 h | 30,0 h |
| Álvaro (TL) | 1,25 h | 6,25 h | 37,5 h |
| Manuel (QA) | 1,5 h | 7,5 h | 45,0 h |
| Justo (Dev) | 1,75 h | 8,75 h | 52,5 h |
| **TOTAL EQUIPO** | **6,5 h / día** | **32,5 horas / sprint** | **195 HORAS TOTALES** |

El coste económico total del proyecto se derivará de estas 195 horas estimadas multiplicadas por las tarifas de cada rol, lo cual conformará la línea base económica en los siguientes hitos.

## 6. Presupuesto Base del Proyecto
A partir de la capacidad total estimada (195 horas para las 6 semanas de desarrollo) y las tarifas asignadas a cada rol, el presupuesto base de ejecución para el desarrollo de **Subsonic Festival** es el siguiente:

| Rol | Miembro | Horas Totales | Tarifa | Coste Total |
|---|---|---|---|---|
| **Product Owner** | Javier García | 30,0 h | 35 €/h | 1.050,00 € |
| **Scrum Master** | Jaime Arias | 30,0 h | 30 €/h | 900,00 € |
| **Tech Lead** | Álvaro Martín | 37,5 h | 35 €/h | 1.312,50 € |
| **DevOps / QA** | Manuel Carvajal | 45,0 h | 30 €/h | 1.350,00 € |
| **Developer** | Justo Cilleros | 52,5 h | 25 €/h | 1.312,50 € |
| **TOTAL PROYECTO** | | **195,0 h** | | **5.925,00 €** |
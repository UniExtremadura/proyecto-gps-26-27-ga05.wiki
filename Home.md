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

## 2. Visión del Producto (Subsonic Festival)
*Toda la especificación detallada se encuentra en los archivos `mission.md` y `goals.md` del repositorio.*
* **Propuesta de valor:** Proporcionar a los promotores independencia para crear y controlar sus eventos, y a los asistentes un proceso de compra continuo, rápido y fiable.
* **Alcance principal:** Recorrido esencial para la selección de entradas y confirmación de reserva ficticia, junto con un panel básico para que el organizador gestione el aforo.

## 3. Equipo de Trabajo y Costes
El desarrollo del proyecto se calculará para **6 semanas de ejecución real** (3 releases de 2 semanas). 

| Rol | Miembro | Coste/Hora | Justificación del coste |
|---|---|---|---|
| **Product Owner** | Javier García Espina | 35 €/hora | Perfil estratégico responsable de maximizar el valor y definir el alcance. Evita desarrollos innecesarios.|
| **Tech Lead** | Álvaro Martín Rodríguez | 35 €/hora | Máximo responsable de la arquitectura y viabilidad tecnológica. Mitiga riesgos y deuda técnica a largo plazo.|
| **Scrum Master** | Jaime Arias Rodríguez | 30 €/hora | Perfil centrado en la facilitación, protección del proceso y eliminación de bloqueos.|
| **DevOps / QA** | Manuel Carvajal Tarifa | 30 €/hora | Rol especializado en automatización y control de calidad. Su coste se justifica por el ahorro económico de detectar errores en fases tempranas.|
| **Developer** | Justo Cilleros Rodríguez | 25 €/hora | Fuerza base de desarrollo. Dedicación intensiva a la escritura de código apoyándose en las directrices técnicas.|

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
[← Volver a la Memoria Principal (Home)](Home)

---

## 13. Gestión y Planificación del Proyecto en Jira Software

### 13.1. Proceso de Configuración Seguido
Para trasladar la planificación de **Subsonic Festival** a Jira Software, el equipo ha seguido el siguiente flujo de trabajo:
1. **Creación de Organización y Proyecto:** Se creó la organización `GA05-GPS26` bajo la licencia *Jira Software Free* y se configuró el proyecto `GA05-GPS26` empleando la plantilla **Scrum** en modalidad **Gestionado por el equipo** (*Team-managed*).
2. **Gestión de Usuarios y Permisos:** Se invitó a los 5 integrantes de Web Solutions SL asignándoles el rol de **Administrador** para permitir la creación de sprints, épicas, versiones y enlaces de dependencia.
3. **Activación de Módulos y Flujo de Trabajo:** En el apartado de *Funciones*, se habilitaron las vistas de **Cronograma**, **Backlog**, **Tablero**, **Versiones** e **Informes**, además de la **Estimación en tiempo** (en horas). El tablero se estructuró en cuatro columnas alineadas con nuestro *Definition of Done*: `TO DO`, `IN PROGRESS`, `IN REVIEW` y `DONE`.
4. **Estructuración de Épicas, Versiones y Sprints:** Se registraron las 5 Épicas (`EP-001` a `EP-005`), las 3 *Releases* del producto (`v1.0`, `v2.0` y `v3.0`) y los 6 Sprints semanales (`IT-001` a `IT-006`).

### 13.2. Reparto de Introducción de Requisitos en Jira
Para garantizar la trazabilidad con `docs/plan-subsonic-festival.xlsx` y la participación equitativa de todo el equipo en la herramienta, se acordó la siguiente distribución de responsabilidad para dar de alta y documentar los requisitos, subtareas y enlaces de precedencia en Jira:

| Miembro del Equipo | Rol | Épica Creada | Historias de Usuario Introducidas (`US`) | Subtareas `IT-001` (`TK` / `MGT`) Introducidas y Ejecutadas | Carga US Documentada | Carga Asignada en `IT-001` |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **Javier García Espina** | Product Owner | `EP-001` | `US-001`, `US-004`, `US-015` (3 US) | `TK-004-1` (1 TK) | 42 h-p | **3 h-p** (de 5,00 h disp.) |
| **Jaime Arias Rodríguez** | Scrum Master | `EP-002` | `US-002`, `US-003`, `US-005` (3 US) | `TK-004-4` (1 TK) y ceremonias `MGT` | 28 h-p (+ 48 h `MGT`) | **3 h-p** (de 5,00 h disp.) |
| **Álvaro Martín Rodríguez** | Tech Lead | `EP-003` | `US-006`, `US-007`, `US-009`, `US-017` (4 US) | `TK-001-2`, `TK-002-1` (2 TK) | 58 h-p | **7 h-p** (de 10,00 h disp.) |
| **Manuel Carvajal Tarifa** | DevOps / QA | `EP-005` | `US-008`, `US-014`, `US-016` (3 US) | `TK-001-3`, `TK-002-3`, `TK-004-3` (3 TK) | 56 h-p | **11 h-p** (de 11,25 h disp.) |
| **Justo Cilleros Rodríguez** | Developer | `EP-004` | `US-010`, `US-011`, `US-012`, `US-013` (4 US) | `TK-001-1`, `TK-002-2`, `TK-004-2` (3 TK) | 44 h-p | **16 h-p** (de 16,25 h disp.) |
| **TOTAL EQUIPO** | **5 Miembros** | **5 Épicas** | **17 Historias de Usuario** | **10 Subtareas Técnicas (`TK`)** | **228 h-p** | **40 h-p** (de 47,50 h disp.) |

Cada elemento fue documentado incluyendo su código único, descripción en formato de historia de usuario, criterios de aceptación, etiquetas (`Must`/`Should`/`Could` y tipo), estimación en horas y enlaces de bloqueo (*is blocked by*) según el mapa de predecesores.

### 13.3. Análisis de la Asignación de Tareas y Carga mediante Informes de Jira

Una vez volcada la planificación completa (228 h-p de desarrollo distribuidas en 6 iteraciones y 48 h de ceremonias de gestión Scrum), se analizó la distribución del trabajo por sprint y por integrante a través de las vistas de resumen e informes de Jira:

* **Distribución por Iteración (Sprints) y Release:**
  * **Release 1 (v1.0 — 72 h-p | 2.130,00 €):** IT-001 con 40 h-p (US-001, US-002, US-004 desglosadas en 10 subtareas TK) e IT-002 con 32 h-p (US-006, US-008).
  * **Release 2 (v2.0 — 76 h-p | 2.280,00 €):** IT-003 con 34 h-p (US-009, US-014) e IT-004 con 42 h-p (US-010, US-011, US-013, US-003).
  * **Release 3 (v3.0 — 80 h-p | 2.400,00 €):** IT-005 con 40 h-p (US-016, US-017, US-005) e IT-006 con 40 h-p (US-007, US-015, US-012).

---

<img width="810" height="314" alt="image" src="https://github.com/user-attachments/assets/2a08485c-5b05-49c2-a4d4-e8dd95c9a16e" />
<img width="808" height="697" alt="image" src="https://github.com/user-attachments/assets/70d85989-08a4-42df-b0b0-9f1d3a91004c" />


> *Figura 13.1: Vista del Cronograma (Roadmap) de Jira mostrando la alineación de las 5 Épicas y las Historias de Usuario a lo largo de los 6 Sprints del proyecto GA05-GPS26.*

---

<img width="1622" height="665" alt="image" src="https://github.com/user-attachments/assets/ee6ea987-b55e-483b-b2c4-f422417f458b" />
<img width="1620" height="713" alt="image" src="https://github.com/user-attachments/assets/1f0efd0f-86f3-44f8-bfbd-2e42545a747d" />
<img width="1621" height="707" alt="image" src="https://github.com/user-attachments/assets/6fdc6e39-1ae8-4f0e-9827-c33b3ccca04b" />


> *Figura 13.2: Estructura del Backlog global en Jira con la distribución de las 17 Historias de Usuario y 37 Subtareas Técnicas en las iteraciones IT-001 a IT-006.*

---

* **Distribución Acumulada por Integrante (Desarrollo vs. Capacidad Total de 6 Semanas):**
  * **Justo Cilleros (Developer):** 95 h asignadas sobre 97,5 h de capacidad disponible (97,4% de ocupación técnica). En el Sprint 1 asume 16 h (TK-001-1, TK-002-2, TK-004-2) frente a su límite semanal de 16,25 h.
  * **Manuel Carvajal (DevOps/QA):** 63 h asignadas sobre 67,5 h disponibles (93,3% de ocupación). En el Sprint 1 asume 11 h (TK-001-3, TK-002-3, TK-004-3) frente a su límite de 11,25 h.
  * **Álvaro Martín (Tech Lead):** 56 h asignadas sobre 60 h disponibles (93,3% de ocupación). En el Sprint 1 asume 7 h (TK-001-2, TK-002-1) frente a su límite de 10 h.
  * **Javier García (Product Owner):** 11 h en tareas de configuración y analítica (TK-004-1, US-015) más 12 h en revisiones de Sprint (Sprint Review), sumando 23 h sobre 30 h disponibles.
  * **Jaime Arias (Scrum Master):** 3 h en documentación (TK-004-4) más 36 h en facilitación de Sprint Planning y Retrospectives, adaptadas a su rol de gestión del proceso.

---

<img width="791" height="753" alt="image" src="https://github.com/user-attachments/assets/c36dcb15-f2b1-410c-bccc-a9801c63dd0e" />

> *Figura 13.3: Panel de Resumen de Jira mostrando el volumen total de actividades (85), el desglose por tipo/prioridad y el reparto porcentual de carga de trabajo por miembro.*

---

### 13.4. Informe del proyecto y el equipo

<img width="758" height="855" alt="image" src="https://github.com/user-attachments/assets/912654c6-7070-4152-a383-148d4b25d6ab" />

> *Figura 13.4: Informe de Resumen del proyecto y el equipo de Jira, mostrando el total de las actividades creadas y asignaciones a los miembros del equipo.*
---

### 13.5. Conclusiones
1. **Control visual de dependencias:** El uso de enlaces de tipo *is blocked by* en Jira permite detectar inmediatamente cuellos de botella críticos en la iteración `IT-001`, donde `US-001` y `US-002` actúan como habilitadores arquitectónicos del resto del catálogo.
2. **Prevención de sobreasignaciones:** Los indicadores de horas por Sprint en el Backlog de Jira confirman que ninguna de las 6 iteraciones supera el techo de 47,5 h-p semanales del equipo, manteniendo un margen de contingencia global de 57 h-p para imprevistos o corrección de errores.
3. **Alineación entre roles y carga:** Los informes de asignación evidencian una separación clara entre los perfiles con mayor dedicación al código y pruebas (Developer, QA y Tech Lead) y los perfiles centrados en gobierno, priorización y ceremonias ágiles (Product Owner y Scrum Master).
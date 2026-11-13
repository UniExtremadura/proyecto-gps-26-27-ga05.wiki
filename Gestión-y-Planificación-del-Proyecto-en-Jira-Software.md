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

#### IT-001

| Miembro del Equipo           | Rol            | Épica Creada                                     | Historias de Usuario Introducidas (`US`)                                                        | `TK` / `MGT` asignadas en `IT-001`                | Carga US Documentada | Carga Asignada en `IT-001` |
| :--------------------------- | :------------- | :----------------------------------------------- | :---------------------------------------------------------------------------------------------- | :------------------------------------------------ | :------------------: | :------------------------: |
| **Javier García Espina**     | Product Owner  | —                                                | `US-001`, `US-015` (2 US)                                                                       | `TK-002-1` (3 h)                                  |        26 h-p        |         **3 h-p**          |
| **Jaime Arias Rodríguez**    | Scrum Master   | —                                                | `US-017` (1 US)                                                                                 | `MGT-1-1`, `MGT-1-2`, `MGT-1-3`, `MGT-1-4` (25 h) |        12 h-p        |         **25 h-p**         |
| **Álvaro Martín Rodríguez**  | Tech Lead      | `EP-MGT`                                         | `US-003`, `US-006`, `US-009`, `US-011`, `US-012` (5 US)                                         | `TK-001-2` (3 h)                                  |        55 h-p        |         **3 h-p**          |
| **Manuel Carvajal Tarifa**   | DevOps / QA    | —                                                | `US-002`, `US-004`, `US-005`, `US-007`, `US-008`, `US-010`, `US-013`, `US-014`, `US-016` (9 US) | `TK-001-3` (2 h), `TK-002-3` (4 h)                |       109 h-p        |         **6 h-p**          |
| **Justo Cilleros Rodríguez** | Developer      | `EP-001`, `EP-002`, `EP-003`, `EP-004`, `EP-005` | — (0 US)                                                                                        | `TK-001-1` (5 h), `TK-002-2` (6 h)                |        0 h-p         |         **11 h-p**         |
| **TOTAL EQUIPO**             | **5 Miembros** | **6 Épicas**                                     | **17 US**                                                                                       | **6 TK + 4 MGT = 10 ítems**                       |     **202 h-p**      |         **48 h-p**         |

---

#### IT-002

| Miembro del Equipo | Rol | Épica Creada | Historias de Usuario Introducidas (`US`) | `TK` / `MGT` asignadas en `IT-002` | Carga US Documentada | Carga Asignada en `IT-002` |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **Javier García Espina** | Product Owner | — | `US-001`, `US-015` (2 US) | `TK-004-4` (2 h), `TK-004-1` (3 h) | 26 h-p | **5 h-p** |
| **Jaime Arias Rodríguez** | Scrum Master | — | `US-017` (1 US) | `TK-008-1` (4 h), `TK-004-2` (3 h), `MGT-2-1..4` (25 h) | 12 h-p | **32 h-p** |
| **Álvaro Martín Rodríguez** | Tech Lead | `EP-MGT` | `US-003`, `US-006`, `US-009`, `US-011`, `US-012` (5 US) | `TK-006-2` (7 h) | 55 h-p | **7 h-p** |
| **Manuel Carvajal Tarifa** | DevOps / QA | — | `US-002`, `US-004`, `US-005`, `US-007`, `US-008`, `US-010`, `US-013`, `US-014`, `US-016` (9 US) | `TK-008-2` (9 h), `TK-004-3` (5 h) | 109 h-p | **14 h-p** |
| **Justo Cilleros Rodríguez** | Developer | `EP-001`, `EP-002`, `EP-003`, `EP-004`, `EP-005` | — (0 US) | `TK-006-1` (7 h) | 0 h-p | **7 h-p** |
| **TOTAL EQUIPO** | **5 Miembros** | **6 Épicas** | **17 US** | **8 TK + 4 MGT = 12 ítems** | **202 h-p** | **65 h-p** |

---

#### IT-003

| Miembro del Equipo | Rol | Épica Creada | Historias de Usuario Introducidas (`US`) | `TK` / `MGT` asignadas en `IT-003` | Carga US Documentada | Carga Asignada en `IT-003` |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **Javier García Espina** | Product Owner | — | `US-001`, `US-015` (2 US) | `TK-009-1` (8 h) | 26 h-p | **8 h-p** |
| **Jaime Arias Rodríguez** | Scrum Master | — | `US-017` (1 US) | `TK-014-1` (5 h), `MGT-3-1..4` (25 h) | 12 h-p | **30 h-p** |
| **Álvaro Martín Rodríguez** | Tech Lead | `EP-MGT` | `US-003`, `US-006`, `US-009`, `US-011`, `US-012` (5 US) | `TK-009-2` (8 h) | 55 h-p | **8 h-p** |
| **Manuel Carvajal Tarifa** | DevOps / QA | — | `US-002`, `US-004`, `US-005`, `US-007`, `US-008`, `US-010`, `US-013`, `US-014`, `US-016` (9 US) | `TK-014-2` (9 h) | 109 h-p | **9 h-p** |
| **Justo Cilleros Rodríguez** | Developer | `EP-001`, `EP-002`, `EP-003`, `EP-004`, `EP-005` | — (0 US) | — | 0 h-p | **0 h-p** |
| **TOTAL EQUIPO** | **5 Miembros** | **6 Épicas** | **17 US** | **4 TK + 4 MGT = 8 ítems** | **202 h-p** | **55 h-p** |

---

#### IT-004

| Miembro del Equipo | Rol | Épica Creada | Historias de Usuario Introducidas (`US`) | `TK` / `MGT` asignadas en `IT-004` | Carga US Documentada | Carga Asignada en `IT-004` |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **Javier García Espina** | Product Owner | — | `US-001`, `US-015` (2 US) | `TK-013-1` (5 h) | 26 h-p | **5 h-p** |
| **Jaime Arias Rodríguez** | Scrum Master | — | `US-017` (1 US) | `TK-003-1` (5 h), `MGT-4-1..4` (25 h) | 12 h-p | **30 h-p** |
| **Álvaro Martín Rodríguez** | Tech Lead | `EP-MGT` | `US-003`, `US-006`, `US-009`, `US-011`, `US-012` (5 US) | `TK-011-2` (6 h) | 55 h-p | **6 h-p** |
| **Manuel Carvajal Tarifa** | DevOps / QA | — | `US-002`, `US-004`, `US-005`, `US-007`, `US-008`, `US-010`, `US-013`, `US-014`, `US-016` (9 US) | `TK-013-2` (5 h), `TK-010-2` (7 h) | 109 h-p | **12 h-p** |
| **Justo Cilleros Rodríguez** | Developer | `EP-001`, `EP-002`, `EP-003`, `EP-004`, `EP-005` | — (0 US) | `TK-011-1` (5 h), `TK-010-1` (7 h) | 0 h-p | **12 h-p** |
| **TOTAL EQUIPO** | **5 Miembros** | **6 Épicas** | **17 US** | **7 TK + 4 MGT = 11 ítems** | **202 h-p** | **65 h-p** |

---

#### IT-005

| Miembro del Equipo | Rol | Épica Creada | Historias de Usuario Introducidas (`US`) | `TK` / `MGT` asignadas en `IT-005` | Carga US Documentada | Carga Asignada en `IT-005` |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **Javier García Espina** | Product Owner | — | `US-001`, `US-015` (2 US) | `TK-016-1` (5 h) | 26 h-p | **5 h-p** |
| **Jaime Arias Rodríguez** | Scrum Master | — | `US-017` (1 US) | `TK-017-1` (6 h), `MGT-5-1..4` (25 h) | 12 h-p | **31 h-p** |
| **Álvaro Martín Rodríguez** | Tech Lead | `EP-MGT` | `US-003`, `US-006`, `US-009`, `US-011`, `US-012` (5 US) | `TK-016-2` (10 h) | 55 h-p | **10 h-p** |
| **Manuel Carvajal Tarifa** | DevOps / QA | — | `US-002`, `US-004`, `US-005`, `US-007`, `US-008`, `US-010`, `US-013`, `US-014`, `US-016` (9 US) | `TK-005-2` (4 h) | 109 h-p | **4 h-p** |
| **Justo Cilleros Rodríguez** | Developer | `EP-001`, `EP-002`, `EP-003`, `EP-004`, `EP-005` | — (0 US) | `TK-017-2` (6 h), `TK-005-1` (4 h) | 0 h-p | **10 h-p** |
| **TOTAL EQUIPO** | **5 Miembros** | **6 Épicas** | **17 US** | **6 TK + 4 MGT = 10 ítems** | **202 h-p** | **60 h-p** |

---

#### IT-006

| Miembro del Equipo | Rol | Épica Creada | Historias de Usuario Introducidas (`US`) | `TK` / `MGT` asignadas en `IT-006` | Carga US Documentada | Carga Asignada en `IT-006` |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **Javier García Espina** | Product Owner | — | `US-001`, `US-015` (2 US) | `TK-015-1` (8 h) | 26 h-p | **8 h-p** |
| **Jaime Arias Rodríguez** | Scrum Master | — | `US-017` (1 US) | `TK-012-2` (5 h), `MGT-6-1..4` (25 h) | 12 h-p | **30 h-p** |
| **Álvaro Martín Rodríguez** | Tech Lead | `EP-MGT` | `US-003`, `US-006`, `US-009`, `US-011`, `US-012` (5 US) | `TK-007-2` (8 h) | 55 h-p | **8 h-p** |
| **Manuel Carvajal Tarifa** | DevOps / QA | — | `US-002`, `US-004`, `US-005`, `US-007`, `US-008`, `US-010`, `US-013`, `US-014`, `US-016` (9 US) | `TK-015-2` (8 h) | 109 h-p | **8 h-p** |
| **Justo Cilleros Rodríguez** | Developer | `EP-001`, `EP-002`, `EP-003`, `EP-004`, `EP-005` | — (0 US) | `TK-012-1` (4 h), `TK-007-1` (5 h) | 0 h-p | **9 h-p** |
| **TOTAL EQUIPO** | **5 Miembros** | **6 Épicas** | **17 US** | **6 TK + 4 MGT = 10 ítems** | **202 h-p** | **63 h-p** |

---

#### Resumen de carga asignada por iteración

| Iteración | Javier | Jaime | Álvaro | Manuel | Justo | Total |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **IT-001** | 3 h | 25 h | 3 h | 6 h | 11 h | **48 h** |
| **IT-002** | 5 h | 32 h | 7 h | 14 h | 7 h | **65 h** |
| **IT-003** | 8 h | 30 h | 8 h | 9 h | 0 h | **55 h** |
| **IT-004** | 5 h | 30 h | 6 h | 12 h | 12 h | **65 h** |
| **IT-005** | 5 h | 31 h | 10 h | 4 h | 10 h | **60 h** |
| **IT-006** | 8 h | 30 h | 8 h | 8 h | 9 h | **63 h** |
| **TOTAL** | **34 h** | **178 h** | **42 h** | **53 h** | **49 h** | **356 h** |

> Nota: del total de **356 h-p**, **206 h-p** corresponden a `TK` y **150 h-p** a ceremonias `MGT` (25 h-p × 6 iteraciones). La carga US documentada global es **202 h-p** y no varía por iteración.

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
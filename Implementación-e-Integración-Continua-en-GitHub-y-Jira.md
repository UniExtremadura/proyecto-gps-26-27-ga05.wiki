[← Volver a Planificación y Gestión en Jira (Sección 14)](Gestión-y-Planificación-del-Proyecto-en-Jira-Software) | [Volver al Inicio (Home)](Home)

---

## 15. Implementación e Integración Continua en GitHub y Jira Software

En esta sección se documenta la fase de implementación e integración del proyecto **Subsonic Festival** (`UniExtremadura/proyecto-gps-26-27-ga05`) correspondiente al **Tercer Trabajo Práctico** de Gestión de Proyectos Software (GPS). El objetivo ha sido conectar de forma bidireccional la gestión ágil en **Jira Software (`GA05-GPS26`)** con el repositorio distribuido en **Git / GitHub**, aplicando el flujo de trabajo **GitFlow**, protección de ramas mediante **Pull Requests** con revisión por pares y trazabilidad automatizada mediante **Smart Commits** generados con apoyo de agentes de IA.

---

### 15.1. Integración de GitHub con Jira Software (`GitHub for Jira`)

Para enlazar automáticamente cada Historia de Usuario y subtarea técnica planificada en Jira con el código desarrollado en GitHub, el equipo configuró la aplicación oficial **GitHub for Jira**:

1. **Instalación y vinculación de la organización:** Desde *Aplicaciones $\rightarrow$ Explorar más aplicaciones* en Jira Cloud se instaló **GitHub for Jira** y se solicitó la autorización de conexión con la organización **`UniExtremadura`**.
2. **Conexión con el repositorio del proyecto:** Una vez aprobada la solicitud, se vinculó el repositorio compartido **`UniExtremadura/proyecto-gps-26-27-ga05`**, completando la sincronización inicial del historial (*Backfill status: FINISHED*).
3. **Vinculación automática en el panel de Desarrollo:** Al incluir la clave única de cada incidencia de Jira (`SCRUM-XX`) en el nombre de las ramas, en los mensajes de *commit* y en los títulos de las *Pull Requests*, Jira muestra en tiempo real dentro de cada tarjeta todas las ramas abiertas, *commits* realizados, *Pull Requests* asociadas y horas imputadas.

📸 **[AÑADIR CAPTURA 15.1.A: Pantalla de configuración de `GitHub for Jira` mostrando la organización `UniExtremadura` y el repositorio `proyecto-gps-26-27-ga05` conectado en estado `FINISHED`]**

📸 **[AÑADIR CAPTURA 15.1.B: Vista detallada de una incidencia en Jira (`SCRUM-XX`) donde se vea el panel lateral de `Desarrollo` con sus ramas, commits, Pull Requests y tiempo registrado]**

---

### 15.2. Estrategia de Ramas (*GitFlow*) y Protección de Ramas

Siguiendo las directrices de la práctica y los acuerdos de calidad de nuestro *Definition of Done (DoD)*, el desarrollo se organizó bajo el modelo de ramificación **GitFlow**:

#### A) Estructura y ciclo de vida de las ramas
* **`main`:** Rama principal de producción. Almacena exclusivamente versiones estables e integradas tras validar el conjunto completo de funcionalidades.
* **`develop`:** Rama intermedia de integración continua donde convergen todas las funcionalidades completadas y revisadas a lo largo de las 6 iteraciones antes de pasar a `main`.
* **`feature/<US_TK_Descripcion>`:** Ramas independientes creadas a partir de `develop` para implementar cada requisito/subtarea de forma aislada sin interferir en el trabajo del resto del equipo (por ejemplo: `feature/US1_tk-001-3_Testing_Auth`, `feature/US13-TK-0013-1-sales-metric-api` o `feature/US15_tk-015-2_Stats_UI_and_Export`).

#### B) Protección de ramas y revisión por pares (Punto Opcional)
Se activaron **reglas de protección (*Branch protection rules*)** en GitHub tanto en **`develop`** como en **`main`**:
* **Bloqueo de `push` directo:** Ningún miembro puede enviar *commits* directamente a `develop` ni a `main`.
* **Pull Requests obligatorias y aprobación cruzada:** Para fusionar cualquier rama `feature/` en `develop` (y posteriormente `develop` en `main`), es obligatorio abrir una **Pull Request**, resolver cualquier conflicto de fusión entre archivos compartidos (`app.js`, `extra_routes.py`, `controller.py`, `config.py`) y obtener al menos **1 aprobación explícita (*Approve*)** de otro integrante del grupo.
* **Limpieza de ramas:** Tras completarse el *merge* de cada Pull Request en `develop`, se elimina la rama `feature/` correspondiente tanto en remoto como en local.

📸 **[AÑADIR CAPTURA 15.2.A: Configuración en GitHub (`Settings -> Branches`) mostrando las reglas de protección activas en `main` y `develop` exigiendo Pull Request y aprobación antes del merge]**

📸 **[AÑADIR CAPTURA 15.2.B: Pestaña `Pull requests` de GitHub (con filtro `Closed`/`Merged`) o gráfico de red en `Insights -> Network` mostrando las ramas integradas en `develop` y la fusión final en `main`]**

---
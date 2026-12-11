# Práctica 5. Monitorización con Grafana Cloud

[← Volver a Implementación e Integración Continua en GitHub y Jira](Implementación-e-Integración-Continua-en-GitHub-y-Jira) | [Volver al Inicio (Home)](Home)

Esta página documenta la **Práctica 5** del proyecto *Subsonic Festival* (`UniExtremadura/proyecto-gps-26-27-ga05`): la incorporación de observabilidad al backend mediante **OpenTelemetry**, el envío de métricas por **OTLP** a **Grafana Cloud** y la construcción de un dashboard de cuatro gráficas sobre el Prometheus gestionado del stack `earnestcreek2310`.

---

## 1. Objetivo y arquitectura

### 1.1 Objetivo

El backend de Subsonic Festival ya disponía de *logging* de aplicación, pero no de métricas cuantitativas que permitiesen responder a preguntas operativas: *¿cuánto tráfico soporta la API?, ¿qué latencia perciben los clientes?, ¿qué porcentaje de peticiones falla y con qué código?*.

El objetivo de la práctica ha sido **instrumentar el backend sin reescribir su lógica de negocio** y explotar las tres señales doradas (*tráfico*, *latencia* y *errores*) en un dashboard operativo alojado en Grafana Cloud, accesible para todo el equipo y publicable sin credenciales.

| Objetivo específico | Resultado |
| :--- | :--- |
| Instrumentar la API FastAPI de forma no invasiva | Instrumentación automática de ASGI/HTTP con OpenTelemetry, sin cambios en los controladores |
| Exportar telemetría a un backend gestionado | Exportador OTLP apuntando al *gateway* de Grafana Cloud |
| Visualizar el estado del servicio | Dashboard *Monitorización Backend - Grupo GA05* con 4 gráficas |
| Compartir el resultado con el equipo y el profesorado | Dashboard público + exportación del JSON versionada en el repositorio |

### 1.2 Flujo de datos

```mermaid
flowchart LR
    A["Tráfico de prueba<br/>HTTP"] --> B["Backend FastAPI<br/>uvicorn :8000"]
    B -->|"OpenTelemetry<br/>instrumentación ASGI/HTTP"| C["Exportador OTLP<br/>http/protobuf"]
    C -->|"HTTPS<br/>Authorization: Basic"| D["Grafana Cloud<br/>OTLP gateway"]
    D --> E["Prometheus gestionado<br/>datasource grafanacloud-prom"]
    E --> F["Dashboard<br/>Monitorización Backend - Grupo GA05"]
```

| Etapa | Tecnología | Función |
| :--- | :--- | :--- |
| Aplicación | FastAPI + Uvicorn (`backend/src`) | Genera las peticiones y respuestas HTTP que se van a medir |
| Instrumentación | SDK de OpenTelemetry + `opentelemetry-instrumentation-fastapi` | Captura duración, ruta y código de estado de cada petición |
| Transporte | Exportador OTLP (`http/protobuf`) sobre HTTPS | Serializa y autentica la telemetría contra el *gateway* |
| Ingesta | Grafana Cloud (stack `earnestcreek2310`) | Valida el token, convierte OTLP a series temporales y las almacena |
| Almacenamiento | Datasource `grafanacloud-prom` | Prometheus gestionado con retención y consulta PromQL |
| Visualización | Dashboard *Monitorización Backend - Grupo GA05* | Cuatro paneles que consumen PromQL sobre `grafanacloud-prom` |

### 1.3 Convenciones semánticas aprovechadas

Al instrumentar automáticamente la aplicación ASGI, OpenTelemetry genera la métrica estable `http_server_request_duration_seconds`, que se materializa como histograma y expone las series `_count`, `_sum` y `_bucket`. Las etiquetas relevantes para las consultas son:

| Etiqueta | Significado | Ejemplo |
| :--- | :--- | :--- |
| `job` | Nombre del servicio emisor (`OTEL_SERVICE_NAME`) | `gps-ga05-backend` |
| `http_route` | Ruta de la aplicación que atendió la petición | `/api/health`, `/api/auth/login` |
| `http_response_status_code` | Código HTTP devuelto | `200`, `401`, `500` |
| `le` | Límite superior de cada *bucket* del histograma | `0.005`, `0.1`, `+Inf` |

Todas las gráficas del dashboard filtran por `job="gps-ga05-backend"`, de modo que el dashboard puede convivir con otras métricas del stack sin contaminarse.

---

## 2. Creación del stack y equipo

### 2.1 Datos del stack

Se creó un stack gratuito de Grafana Cloud y se aprovisionó automáticamente su Prometheus gestionado:

| Elemento | Valor |
| :--- | :--- |
| Nombre del stack | `earnestcreek2310` |
| URL de acceso | <https://earnestcreek2310.grafana.net> |
| Endpoint OTLP (clúster `eu-west-8`) | `https://otlp-gateway-prod-eu-west-8.aws-eu-west-3-0.grafana.net/otlp` |
| Datasource de métricas | `grafanacloud-prom` (Prometheus gestionado) |
| Nombre del servicio (`service.name`) | `gps-ga05-backend` |
| Dashboard | *Monitorización Backend - Grupo GA05* |

El *endpoint* OTLP y el token de ingesta son los dos datos que se obtienen en **Grafana Cloud → Stack → Configure → OpenTelemetry**, y son los que se inyectan en el backend en el apartado 3.

### 2.2 Gestión de usuarios y permisos

El stack es único para el grupo, por lo que la gestión de acceso se resolvió con la organización de Grafana Cloud:

1. **Invitación de los cinco integrantes** desde *Administration → Users and access → Invite user*, cada uno con su cuenta personal (correo institucional `@alumnos.unex.es`).
2. **Asignación de roles**: tres integrantes con rol **Admin** y dos con rol **Editor**, según la tabla siguiente.
3. **Criterio de mínimo privilegio**: el rol **Admin** se reservó a quienes debían administrar el stack y los tokens de ingesta (DevOps/QA y los perfiles de gobierno del producto); el rol **Editor** cubre con holgura la edición del dashboard y las consultas en *Explore*, sin exponer la gestión de credenciales.
4. **Carpetas y Teams**: no se creó un *Team* ni una carpeta con permisos propios, ya que el stack contiene un único dashboard compartido y el control de acceso a nivel de organización era suficiente; para el acceso externo se usó la publicación pública del apartado 6.

| Miembro | Rol en el proyecto | Usuario en Grafana Cloud | Rol en el stack |
| :--- | :--- | :--- | :--- |
| Manuel Carvajal Tarifa | DevOps / QA | `mcarvajatz` | **Admin** |
| Javier García Espina | Product Owner | `jgarciahtb` | **Admin** |
| Justo Cilleros Rodríguez | Developer | `jcilleror` | **Admin** |
| Álvaro Martín Rodríguez | Tech Lead | `amartinzwc` | **Editor** |
| Jaime Arias Rodríguez | Scrum Master | `jaimearias2` | **Editor** |

<!-- FIGURA 5.1 — Insertar aquí la captura de Administration → Users and access del stack earnestcreek2310
![Figura 5.1 — Usuarios y roles del stack earnestcreek2310](PEGAR_URL_CAPTURA_USUARIOS)

> *Figura 5.1: Gestión de usuarios y permisos del stack en Grafana Cloud (Administration → Users and access).*
-->

---

## 3. Configuración e instrumentación

### 3.1 Dependencias

La instrumentación es **automática (zero-code)**: no fue necesario modificar los controladores ni los servicios del backend, ya que las cuatro gráficas se alimentan exclusivamente de las métricas que produce la instrumentación de ASGI/HTTP. Se añadieron al entorno virtual las siguientes dependencias:

```bash
pip install opentelemetry-distro opentelemetry-exporter-otlp
opentelemetry-bootstrap -a install
```

`opentelemetry-distro` aporta el lanzador `opentelemetry-instrument` y `opentelemetry-bootstrap` detecta los paquetes instalados (FastAPI, `httpx`, `pymongo`…) e instala sus respectivas instrumentaciones.

### 3.2 Variables de entorno

Las variables se exportan en la sesión de shell antes de lanzar el proceso. El valor de autorización se sustituye aquí por `<TOKEN>`:

```bash
# Observabilidad — Grafana Cloud (OTLP)
OTEL_SERVICE_NAME=gps-ga05-backend
OTEL_EXPORTER_OTLP_ENDPOINT=https://otlp-gateway-prod-eu-west-8.aws-eu-west-3-0.grafana.net/otlp
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_EXPORTER_OTLP_HEADERS=Authorization=Basic <TOKEN>
OTEL_RESOURCE_ATTRIBUTES=service.namespace=gps-ga05,deployment.environment=local
OTEL_METRICS_EXPORTER=otlp
OTEL_TRACES_EXPORTER=otlp
OTEL_LOGS_EXPORTER=none
```

| Variable | Valor | Para qué sirve |
| :--- | :--- | :--- |
| `OTEL_SERVICE_NAME` | `gps-ga05-backend` | Origen del valor de la etiqueta `job` que filtran todas las consultas |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `https://otlp-gateway-prod-eu-west-8.aws-eu-west-3-0.grafana.net/otlp` | *Gateway* de ingesta del stack |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | `http/protobuf` | Protocolo de transporte usado por el exportador |
| `OTEL_EXPORTER_OTLP_HEADERS` | `Authorization=Basic <TOKEN>` | Credencial de ingesta; `<TOKEN>` es el par `instanceID:API_TOKEN` codificado en Base64 |
| `OTEL_RESOURCE_ATTRIBUTES` | `service.namespace=gps-ga05,deployment.environment=local` | Atributos de recurso que enriquecen las series |
| `OTEL_METRICS_EXPORTER` / `OTEL_TRACES_EXPORTER` | `otlp` | Activan el envío de métricas y trazas |
| `OTEL_LOGS_EXPORTER` | `none` | Desactiva el envío de logs (no se usan en esta práctica) |

> **Nota técnica:** estas variables deben existir en el entorno **antes** de que arranque el lanzador de OpenTelemetry. Dejarlas solo en `backend/.env` no es suficiente, porque el SDK se inicializa al arrancar el proceso, antes de que la aplicación cargue el fichero `.env`; por eso se exportan en la terminal. El token nunca se versiona: `.env` está incluido en `.gitignore` y en esta página aparece siempre como `<TOKEN>`.

### 3.3 Comandos de arranque

Secuencia completa utilizada en Windows (PowerShell):

```powershell
# 1. Entorno virtual y dependencias del proyecto
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r backend/requirements.txt

# 2. Dependencias de observabilidad
pip install opentelemetry-distro opentelemetry-exporter-otlp
opentelemetry-bootstrap -a install

# 3. MongoDB en Docker
docker compose up -d

# 4. Variables de entorno del backend y de OpenTelemetry
$env:HOST = "0.0.0.0"
$env:PORT = "8000"
$env:RELOAD = "False"
$env:OTEL_SERVICE_NAME = "gps-ga05-backend"
$env:OTEL_EXPORTER_OTLP_ENDPOINT = "https://otlp-gateway-prod-eu-west-8.aws-eu-west-3-0.grafana.net/otlp"
$env:OTEL_EXPORTER_OTLP_PROTOCOL = "http/protobuf"
$env:OTEL_EXPORTER_OTLP_HEADERS = "Authorization=Basic <TOKEN>"
$env:OTEL_RESOURCE_ATTRIBUTES = "service.namespace=gps-ga05,deployment.environment=local"
$env:OTEL_METRICS_EXPORTER = "otlp"
$env:OTEL_TRACES_EXPORTER = "otlp"
$env:OTEL_LOGS_EXPORTER = "none"

# 5. Arranque instrumentado del backend
opentelemetry-instrument python backend/src/main.py
```

`<RELOAD=False>` es deliberado: con el recargado activo Uvicorn crea un proceso hijo y el SDK puede inicializarse dos veces, duplicando el envío de series. El lanzador `opentelemetry-instrument` actúa como envoltorio, inicializa el SDK, registra la instrumentación de FastAPI y arranca la aplicación tal cual, que sigue sirviendo la SPA y la documentación en `http://localhost:8000/` y `http://localhost:8000/docs`.

Como alternativa cuando se quiere fijar el *host* y el puerto en la propia línea de comandos:

```powershell
cd backend/src
opentelemetry-instrument uvicorn controller.controller:app --host 0.0.0.0 --port 8000
```

---

## 4. Generación de tráfico de prueba

Las métricas solo existen si hay peticiones, y las gráficas temporales necesitan **una ventana con carga sostenida** para no mostrar valores inestables. Se siguió este procedimiento:

1. **Tráfico de calentamiento:** una ronda corta de peticiones a `/api/health` para verificar que el exportador alcanzaba Grafana Cloud antes de generar carga real.
2. **Carga sostenida:** un bucle de peticiones HTTP repetidas contra los *endpoints* principales del backend durante varios minutos, para que el panel de peticiones/s y el *gauge* de latencia p95 tuvieran muestras suficientes.
3. **Tráfico de error deliberado:** peticiones con credenciales inválidas y a rutas inexistentes, para que la tasa de errores y el reparto por código de estado dejasen de estar a cero y fuesen interpretables.
4. **Captura del dashboard** con el rango temporal ajustado a la ventana de la prueba y la auto-recarga de 10 s del dashboard.

Script empleado (PowerShell, `curl.exe` en bucle secuencial):

```powershell
# 300 iteraciones x 5 peticiones = 1.500 peticiones (~6 req/s durante unos 4 minutos)
$base = "http://127.0.0.1:8000"
$ok   = '{"email":"cliente.demo@subsonicfest.com","password":"Cliente123!"}'
$bad  = '{"email":"cliente.demo@subsonicfest.com","password":"incorrecta"}'

1..300 | ForEach-Object {
    curl.exe -s -o NUL "$base/"                                                          # 200 (SPA)
    curl.exe -s -o NUL "$base/api/health"                                                # 200
    curl.exe -s -o NUL "$base/api/catalog/events?page=1"                                 # 200 (lectura en MongoDB)
    curl.exe -s -o NUL -X POST "$base/api/auth/login" -H "Content-Type: application/json" -d $ok    # 200
    curl.exe -s -o NUL -X POST "$base/api/auth/login" -H "Content-Type: application/json" -d $bad  # 401
    curl.exe -s -o NUL "$base/api/no-existe"                                             # 404
}
```

Durante la prueba se ejecutó además una comprobación manual con `curl.exe -i` sobre los mismos *endpoints* para confirmar los códigos devueltos antes de fiarse del panel 4.

Endpoints ejercitados:

| Endpoint | Propósito en la prueba | Código esperado |
| :--- | :--- | :--- |
| `/` | Servir la SPA | `200` |
| `/api/health` | Comprobar disponibilidad del backend | `200` |
| `/api/catalog/events` | Tráfico de lectura del catálogo sobre MongoDB | `200` |
| `/api/auth/login` | Autenticación correcta e incorrecta | `200` / `401` |
| `/api/no-existe` | Alimentar el reparto de errores | `404` |

---

## 5. Descripción de los paneles

El dashboard *Monitorización Backend - Grupo GA05* (identificador interno `mccf2cw`) tiene como rango por defecto las últimas 24 horas con auto-recarga cada 10 s, y un panel de texto de cabecera que identifica el grupo y el componente monitorizado. Las cuatro gráficas consultan el datasource `grafanacloud-prom`.

| # | Panel | Tipo de visualización | Unidad | Consulta (resumen) |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Peticiones/s por endpoint | Series temporales | `reqps` | `rate()` del contador agrupado por `http_route` |
| 2 | Latencia p95 | *Gauge* | `s` | `histogram_quantile(0.95, …)` sobre los *buckets* |
| 3 | Tasa de errores | *Stat* | `percent` | Cociente de `rate()` de 4xx/5xx entre el total |
| 4 | Peticiones por código de estado | Diagrama de sectores | recuento | `increase()` agrupado por `http_response_status_code` |

<!-- FIGURA 5.2 — Insertar aquí la captura de la vista general del dashboard con tráfico real
![Figura 5.2 — Vista general del dashboard con tráfico real](PEGAR_URL_CAPTURA_DASHBOARD_COMPLETO)

> *Figura 5.2: Vista general del dashboard con las cuatro gráficas alimentadas con tráfico real.*
-->

### 5.1 Peticiones/s por endpoint

- **Qué mide:** el ritmo de peticiones HTTP atendidas por el backend, desglosado por ruta de la aplicación.
- **Visualización:** series temporales (`timeseries`), unidad `requests/sec (reqps)`, una línea por ruta con leyenda `{{http_route}}` y umbral de color verde desde 0 y rojo a partir de 80 req/s.
- **Consulta PromQL:**

```promql
sum by (http_route) (rate(http_server_request_duration_seconds_count{job="gps-ga05-backend"}[$__rate_interval]))
```

- **Interpretación:** `http_server_request_duration_seconds_count` es un contador monótono, por lo que `rate()` lo convierte en peticiones por segundo; `$__rate_interval` ajusta la ventana al ancho del panel para que la tasa sea estable y no quede por debajo del intervalo de *scrape*. El `sum by (http_route)` colapsa las dimensiones de instancia y método y deja una serie por ruta: la ruta con la línea más alta es la que concentra la carga y, por tanto, la candidata a caché u optimización. Una línea plana a cero significa ausencia de tráfico en esa ruta, no un fallo del panel; el color rojo solo aparecería por encima de 80 req/s, umbral fijado como aviso de saturación.
- **Captura:**

<!-- FIGURA 5.3 — Insertar captura del panel «Peticiones/s por endpoint»
![Figura 5.3 — Panel «Peticiones/s por endpoint» con tráfico real](PEGAR_URL_CAPTURA_PANEL_1)

> *Figura 5.3: Peticiones por segundo desglosadas por ruta.*
-->

### 5.2 Latencia p95

- **Qué mide:** el percentil 95 de la duración de las peticiones HTTP, es decir, el tiempo por debajo del cual se han resuelto el 95 % de las peticiones del intervalo.
- **Visualización:** *gauge* con el último valor no nulo, unidad `s` y tres tramos de color: verde por debajo de 0,2 s, ámbar entre 0,2 s y 0,5 s, y rojo a partir de 0,5 s.
- **Consulta PromQL:**

```promql
histogram_quantile(0.95, sum by (le) (rate(http_server_request_duration_seconds_bucket{job="gps-ga05-backend"}[$__rate_interval])))
```

- **Interpretación:** `histogram_quantile()` interpola el cuantil a partir de los *buckets* acumulados del histograma, agregados por `le` para obtener el valor global del servicio. Un valor en verde indica que el 95 % de las peticiones se resuelve en menos de 200 ms, lo que para una API sobre MongoDB local es el comportamiento esperado; el paso a ámbar anticipa degradación y el rojo señala que alguna operación (consultas pesadas, cifrado de campos, arranque en frío) está dominando la distribución. Al agregar únicamente por `le` el indicador es global y no distingue rutas; con poco tráfico el cuantil es inestable porque pocos *buckets* acumulan muestras.
- **Captura:**

<!-- FIGURA 5.4 — Insertar captura del panel «Latencia p95»
![Figura 5.4 — Panel «Latencia p95» con tráfico real](PEGAR_URL_CAPTURA_PANEL_2)

> *Figura 5.4: Percentil 95 de latencia del backend.*
-->

### 5.3 Tasa de errores

- **Qué mide:** el porcentaje de respuestas `4xx` y `5xx` sobre el total de peticiones en los últimos cinco minutos.
- **Visualización:** *stat* con el último valor no nulo, unidad `percent`, color de fondo por umbral (verde hasta 5 %, rojo a partir de 5 %) y *sparkline* del histórico reciente.
- **Consulta PromQL:**

```promql
100 * sum(rate(http_server_request_duration_seconds_count{job="gps-ga05-backend", http_response_status_code=~"4..|5.."}[5m])) / sum(rate(http_server_request_duration_seconds_count{job="gps-ga05-backend"}[5m]))
```

- **Interpretación:** el numerador cuenta las peticiones fallidas y el denominador todas las peticiones; el cociente se multiplica por 100 para expresarlo en porcentaje. La ventana fija de `[5m]` suaviza los picos y evita que una única petición errónea dispare el indicador. Un valor de 0 % significa que todas las respuestas fueron `2xx`/`3xx`; a partir del 5 % el panel se pinta en rojo y obliga a revisar el reparto por código de estado del panel 4 para distinguir errores de cliente (`401` por credenciales inválidas en las pruebas) de fallos reales del servidor (`5xx`). Si no hay tráfico, la división no tiene datos y el panel muestra *No data*, comportamiento esperado y no un fallo de la consulta.
- **Captura:**

<!-- FIGURA 5.5 — Insertar captura del panel «Tasa de errores»
![Figura 5.5 — Panel «Tasa de errores» con tráfico real](PEGAR_URL_CAPTURA_PANEL_3)

> *Figura 5.5: Porcentaje de respuestas 4xx/5xx sobre el total.*
-->

### 5.4 Peticiones por código de estado

- **Qué mide:** el reparto del número total de peticiones por código de respuesta HTTP dentro del rango temporal seleccionado.
- **Visualización:** diagrama de sectores (`piechart`), una porción por código con leyenda `{{http_response_status_code}}`, ordenado de mayor a menor y sin unidad (se muestra el recuento de peticiones).
- **Consulta PromQL:**

```promql
sum by (http_response_status_code) (increase(http_server_request_duration_seconds_count{job="gps-ga05-backend"}[$__range]))
```

- **Interpretación:** `increase()` estima cuánto ha crecido el contador a lo largo de todo el rango visible (`$__range`), no por segundo, de modo que el panel responde a «cuántas peticiones de cada tipo ha habido en esta ventana». La porción dominante debe ser `200`: es el tráfico correcto. Las porciones de `4xx` reflejan errores de cliente —en la prueba, los `401` provocados deliberadamente al autenticar con credenciales inválidas y los `404` de rutas inexistentes— y una porción de `5xx`, por pequeña que sea, indica un fallo del propio backend. Como el total depende del rango elegido, comparar dos capturas exige usar la misma ventana temporal.
- **Captura:**

<!-- FIGURA 5.6 — Insertar captura del panel «Peticiones por código de estado»
![Figura 5.6 — Panel «Peticiones por código de estado» con tráfico real](PEGAR_URL_CAPTURA_PANEL_4)

> *Figura 5.6: Distribución de peticiones por código de estado.*
-->

> **Nota sobre la exportación:** el dashboard se versiona en `monitoring/dashboard.json` con el formato de exportación v2 de Grafana (`dashboard.grafana.app/v2`), por lo que se importa desde *Dashboards → New → Import* pegando el JSON y seleccionando el datasource `grafanacloud-prom`.

---

## 6. Enlaces de acceso

| Recurso | URL |
| :--- | :--- |
| Dashboard público (sin credenciales) | <https://earnestcreek2310.grafana.net/public-dashboards/9453e6af942e4df0a52af9b5745b9490> |
| Dashboard en el stack (requiere cuenta del grupo) | <https://earnestcreek2310.grafana.net> |
| Definición del dashboard en el repositorio | <https://github.com/UniExtremadura/proyecto-gps-26-27-ga05/blob/develop/monitoring/dashboard.json> |
| Repositorio del proyecto | <https://github.com/UniExtremadura/proyecto-gps-26-27-ga05> |

El enlace público se generó con la función *Public dashboards* de Grafana Cloud, que publica una vista de solo lectura del dashboard y respeta su rango temporal y su auto-recarga. Al ser una publicación independiente de la organización, cualquier persona con el enlace puede consultar las gráficas sin pertenecer al stack.

---

## 7. Problemas encontrados y reparto de tareas

### 7.1 Incidencias técnicas y soluciones

| # | Incidencia | Causa | Solución aplicada |
| :---: | :--- | :--- | :--- |
| 1 | El arranque instrumentado fallaba en Windows cuando la ruta del proyecto contenía espacios | El envoltorio de `opentelemetry-instrument` y la resolución del ejecutable del entorno virtual no interpretaban correctamente una ruta sin comillas | Se ejecutó el arranque desde una ruta sin espacios y con la ruta entre comillas cuando fue necesario, invocando el ejecutable del entorno virtual de forma explícita |
| 2 | El backend no era accesible al conectarse mediante `localhost` | El servicio escuchaba en una interfaz concreta y la resolución de `localhost` podía resolverse a IPv6 (`::1`) en lugar de a IPv4 | Se fijó la escucha en todas las interfaces (`HOST=0.0.0.0` / `--host 0.0.0.0`) y se usó `127.0.0.1` de forma explícita en las comprobaciones y en el script de tráfico |

Ambas incidencias se detectaron durante la puesta en marcha del backend instrumentado y se resolvieron antes de generar las capturas definitivas.

### 7.2 Reparto de tareas

| Miembro | Rol | Aportación a la Práctica 5 |
| :--- | :--- | :--- |
| Manuel Carvajal Tarifa | DevOps / QA | Creación del stack y gestión de usuarios y permisos; configuración del *endpoint* y del token OTLP; instrumentación del backend y exportación de `monitoring/dashboard.json`; publicación pública del dashboard |
| Álvaro Martín Rodríguez | Tech Lead | Definición de las cuatro señales a monitorizar y redacción de las consultas PromQL; criterio de agregación por `le` y por `http_route`; fijación de los umbrales de latencia y de error del dashboard |
| Justo Cilleros Rodríguez | Developer | Puesta a punto del arranque instrumentado en Windows: resolución del problema de rutas con espacios y de la escucha en `0.0.0.0`; verificación de las rutas reales del backend y de los códigos de estado que aparecen en el panel de reparto |
| Javier García Espina | Product Owner | Definición de los criterios de aceptación de la práctica y de la interpretación esperada de cada panel; revisión de la redacción y de los enlaces de la documentación |
| Jaime Arias Rodríguez | Scrum Master | Generación del tráfico de prueba y coordinación de la ventana de medición; captura del dashboard; publicación de la página en la wiki y enlace desde el *Home* |

---

[← Volver a Implementación e Integración Continua en GitHub y Jira](Implementación-e-Integración-Continua-en-GitHub-y-Jira) | [Volver al Inicio (Home)](Home)
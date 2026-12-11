[← Volver a 15. Implementación e Integración Continua](Implementación-e-Integración-Continua-en-GitHub-y-Jira) | [Volver al Inicio (Home)](Home)

Esta sección documenta la incorporación de observabilidad en tiempo real al proyecto *Subsonic Festival* (`UniExtremadura/proyecto-gps-26-27-ga05`): la instrumentación automática del backend mediante **OpenTelemetry**, el envío de telemetría por **OTLP** a **Grafana Cloud** y la construcción de un dashboard operativo con cuatro visualizaciones distintas sobre el Prometheus/Mimir gestionado del stack `earnestcreek2310`.

---

## 16.1 Objetivo y arquitectura

### 16.1.1 Objetivo

El backend de *Subsonic Festival* ya disponía de *logging* de aplicación, pero carecía de métricas cuantitativas en tiempo de ejecución que permitiesen evaluar su comportamiento operativo: *¿cuánto tráfico soporta la API?, ¿qué latencia perciben los clientes?, ¿qué porcentaje de peticiones falla y con qué código HTTP?*.

El objetivo de esta fase ha sido **instrumentar el backend sin modificar su lógica de negocio** (instrumentación *zero-code*) y explotar las tres señales doradas (*tráfico*, *latencia* y *errores*) en un dashboard en tiempo real alojado en Grafana Cloud, accesible para todo el equipo y publicado mediante una URL pública sin credenciales.

| Objetivo específico | Resultado |
| :--- | :--- |
| Instrumentar la API FastAPI de forma no invasiva | Instrumentación automática ASGI/HTTP con OpenTelemetry, sin cambios en controladores ni servicios |
| Exportar telemetría a un backend gestionado | Exportador OTLP (`http/protobuf`) apuntando al *gateway* de Grafana Cloud |
| Visualizar el estado del servicio en tiempo real | Dashboard *Monitorización Backend - Grupo GA05* con 4 visualizaciones de distinto tipo |
| Compartir y versionar la solución | URL pública accesible sin sesión + definición JSON exportada en `monitoring/dashboard.json` |

### 16.1.2 Arquitectura y flujo de datos

```mermaid
flowchart LR
    A["Tráfico HTTP<br/>(scripts de carga / curl)"] --> B["Backend FastAPI<br/>uvicorn :8000"]
    B -->|"OpenTelemetry<br/>instrumentación ASGI/HTTP"| C["Exportador OTLP<br/>(http/protobuf)"]
    C -->|"HTTPS<br/>Authorization: Basic%20..."| D["Grafana Cloud<br/>OTLP Gateway"]
    D --> E["Almacenamiento gestionado<br/>Mimir (métricas) · Tempo (trazas) · Loki (logs)"]
    E --> F["Dashboard Público<br/>Monitorización Backend - Grupo GA05"]
```

| Etapa | Tecnología | Función |
| :--- | :--- | :--- |
| Aplicación | FastAPI + Uvicorn (`backend/src`) | Atiende las peticiones HTTP y genera los eventos de ejecución |
| Instrumentación | `opentelemetry-distro` + `opentelemetry-instrumentation-fastapi` | Captura automáticamente duración, ruta (`http_route`) y código de estado (`http_response_status_code`) |
| Transporte | Exportador OTLP (`http/protobuf`) sobre HTTPS | Serializa y autentica las métricas, trazas y logs hacia Grafana Cloud cada 10 s |
| Ingesta | Grafana Cloud (stack `earnestcreek2310`) | Valida el token de acceso y enruta cada señal a su motor de almacenamiento |
| Almacenamiento | Datasource `grafanacloud-prom` (Mimir / Prometheus) | Almacena las series temporales con retención de 14 días y permite consultas PromQL |
| Visualización | Dashboard *Monitorización Backend - Grupo GA05* | Cuatro paneles de distinto tipo que consultan `grafanacloud-prom` en tiempo real |

### 16.1.3 Convenciones semánticas utilizadas

Al activar `OTEL_SEMCONV_STABILITY_OPT_IN=http`, la instrumentación automática de Python publica la métrica estable `http_server_request_duration_seconds` como histograma, exponiendo las series `_count`, `_sum` y `_bucket`. Las etiquetas empleadas en las consultas PromQL son:

| Etiqueta | Significado | Ejemplo |
| :--- | :--- | :--- |
| `job` | Nombre del servicio emisor (`OTEL_SERVICE_NAME`) | `gps-ga05-backend` |
| `http_route` | Ruta de la aplicación que atendió la petición | `/api/health`, `/docs` |
| `http_response_status_code` | Código HTTP devuelto al cliente | `200`, `401`, `404` |
| `le` | Límite superior de cada *bucket* del histograma | `0.005`, `0.1`, `+Inf` |

Todas las consultas del dashboard filtran explícitamente por `job="gps-ga05-backend"` (sin variables de plantilla, ya que los dashboards públicos de Grafana no las soportan).

---

## 16.2 Creación del stack y gestión de usuarios

### 16.2.1 Datos del stack de Grafana Cloud

Se creó un stack gratuito en la región europea de Grafana Cloud (`eu-west-8` / `aws-eu-west-3-0`) con su fuente de métricas gestionada:

| Elemento | Valor |
| :--- | :--- |
| Nombre del stack | `earnestcreek2310` |
| Instance ID | `1948108` |
| URL de la instancia | <https://earnestcreek2310.grafana.net> |
| Endpoint OTLP | `https://otlp-gateway-prod-eu-west-8.aws-eu-west-3-0.grafana.net/otlp` |
| Datasource de métricas | `grafanacloud-prom` |
| Identificador del servicio (`OTEL_SERVICE_NAME`) | `gps-ga05-backend` |
| Dashboard | *Monitorización Backend - Grupo GA05* |

El *endpoint* OTLP, el *Instance ID* (`1948108`) y el token de escritura (`stack-1948108-otlp-write`, con permisos `metrics:write`, `logs:write` y `traces:write`) se generaron desde **Grafana Cloud → Manage Stack → OpenTelemetry → Configure**.

<img width="886" height="447" alt="image" src="https://github.com/user-attachments/assets/47ddba13-81d6-4027-a108-ab2c08df7120" />

> *Figura 16.1: Panel de gestión del stack `earnestcreek2310` con los servicios Grafana, Prometheus, Loki, Tempo y OpenTelemetry activos.*

<img width="886" height="449" alt="image" src="https://github.com/user-attachments/assets/e6742d14-a649-46e0-b697-f94668f258c4" />

> *Figura 16.2: Identificador de instancia (`1948108`) y configuración de conexión OTLP.*

### 16.2.2 Gestión de usuarios y permisos del grupo

El stack es compartido por todo el equipo y se configuró aplicando el principio de mínimo privilegio:

1. **Invitación de los cinco miembros** desde *Administration → Users and access → Invite user* mediante sus correos institucionales (`@alumnos.unex.es`).
2. **Asignación de roles**: tres integrantes con rol **Admin** (encargados de administrar el stack, las políticas de acceso y los tokens OTLP) y dos integrantes con rol **Editor** (con permisos completos para crear/editar paneles y consultar métricas en *Explore*, sin acceso a la gestión de credenciales).
3. **Acceso externo**: para la evaluación externa se habilitó la publicación pública del dashboard (apartado 16.6), evitando tener que crear cuentas adicionales.

| Miembro | Rol en el proyecto | Usuario en Grafana Cloud | Rol en el stack |
| :--- | :--- | :--- | :--- |
| Manuel Carvajal Tarifa | DevOps / QA | `mcarvajatz` | **Admin** |
| Javier García Espina | Product Owner | `jgarciahtb` | **Admin** |
| Justo Cilleros Rodríguez | Developer | `jcilleror` | **Admin** |
| Álvaro Martín Rodríguez | Tech Lead | `amartinzwc` | **Editor** |
| Jaime Arias Rodríguez | Scrum Master | `jaimearias2` | **Editor** |

<img width="886" height="445" alt="image" src="https://github.com/user-attachments/assets/9375bbb9-9d6c-460e-bc04-33855c91f197" />

> *Figura 16.3: Gestión de políticas de acceso (`stack-1948108-otlp-write`) con permisos de escritura para métricas, logs y trazas.*

---

## 16.3 Configuración e instrumentación

### 16.3.1 Dependencias instaladas

La instrumentación se realizó sin modificar el código fuente del backend (`backend/src`), instalando en el entorno virtual del proyecto la distribución estándar de OpenTelemetry y su exportador OTLP:

```bash
pip install opentelemetry-distro opentelemetry-exporter-otlp
opentelemetry-bootstrap -a install
```

`opentelemetry-distro` proporciona el comando envoltorio `opentelemetry-instrument`, mientras que `opentelemetry-bootstrap -a install` inspecciona el entorno e instala automáticamente las instrumentaciones compatibles con FastAPI, Starlette, ASGI y las librerías HTTP del proyecto.

### 16.3.2 Variables de entorno (`backend/.env`)

Las credenciales y parámetros de exportación se guardaron fuera del control de versiones en el archivo `backend/.env` (ignorado en `.gitignore`), sustituyendo aquí la cadena Base64 de `instanceID:API_TOKEN` por `<TOKEN>`:

```env
OTEL_SERVICE_NAME=gps-ga05-backend
OTEL_RESOURCE_ATTRIBUTES=deployment.environment.name=practica,service.version=1.0.0
OTEL_EXPORTER_OTLP_ENDPOINT=https://otlp-gateway-prod-eu-west-8.aws-eu-west-3-0.grafana.net/otlp
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_EXPORTER_OTLP_HEADERS=Authorization=Basic%20<TOKEN>
OTEL_METRICS_EXPORTER=otlp
OTEL_TRACES_EXPORTER=otlp
OTEL_LOGS_EXPORTER=otlp
OTEL_METRIC_EXPORT_INTERVAL=10000
OTEL_SEMCONV_STABILITY_OPT_IN=http
```

| Variable | Valor | Función |
| :--- | :--- | :--- |
| `OTEL_SERVICE_NAME` | `gps-ga05-backend` | Define la etiqueta `job` que identifica al microservicio en Prometheus |
| `OTEL_RESOURCE_ATTRIBUTES` | `deployment.environment.name=practica,service.version=1.0.0` | Añade metadatos de entorno y versión a la telemetría |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `https://otlp-gateway-prod-eu-west-8.aws-eu-west-3-0.grafana.net/otlp` | *Gateway* OTLP del stack en Grafana Cloud |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | `http/protobuf` | Fuerza el transporte HTTP/Protobuf frente a gRPC |
| `OTEL_EXPORTER_OTLP_HEADERS` | `Authorization=Basic%20<TOKEN>` | Cabecera de autenticación; Python exige `%20` en lugar de espacio en blanco |
| `OTEL_METRICS_EXPORTER` / `TRACES` / `LOGS` | `otlp` | Activan el envío de métricas, trazas y logs por OTLP |
| `OTEL_METRIC_EXPORT_INTERVAL` | `10000` | Reduce el intervalo de envío de 60 s a 10 s para visualizar cambios en tiempo real |
| `OTEL_SEMCONV_STABILITY_OPT_IN` | `http` | Normaliza los nombres de métricas HTTP al estándar `http_server_request_duration_seconds_*` |

> **Seguridad de credenciales:** el token nunca se sube al repositorio ni a la Wiki. Si fuese necesario desplegar con Docker (`docker-compose.yml`), se inyectaría mediante la directiva `env_file: ./backend/.env` sin incluir secretos en el `Dockerfile`.

### 16.3.3 Arranque del componente instrumentado

En Windows (PowerShell), dado que la ruta local del proyecto contenía espacios que interferían con el envoltorio `opentelemetry-instrument`, se montó una unidad virtual temporal (`Z:`), se cargaron las variables de `backend/.env` en el proceso y se lanzó Uvicorn instrumentado:

```powershell
# 1. Mapear ruta sin espacios y activar el entorno virtual
subst Z: "C:\ruta\al\repositorio\proyecto-gps-26-27-ga05"
Z:
.\venv\Scripts\Activate.ps1

# 2. Cargar variables de entorno desde backend/.env en la sesión actual
cd backend
Get-Content .env | ForEach-Object {
    if ($_ -match '^([^#=]+)=(.*)$') {
        [Environment]::SetEnvironmentVariable($matches[1], $matches[2], 'Process')
    }
}
$env:OTEL_PYTHON_LOGGING_AUTO_INSTRUMENTATION_ENABLED = "true"

# 3. Arrancar el servidor FastAPI instrumentado (sin --reload para no duplicar procesos)
opentelemetry-instrument uvicorn src.main:app --host 0.0.0.0 --port 8000
```

Arrancar sin `--reload` (`RELOAD=False`) es necesario para evitar que Uvicorn lance un proceso hijo sin instrumentar o duplique la inicialización del SDK de OpenTelemetry.

---

## 16.4 Generación de tráfico de prueba

Para alimentar las gráficas con actividad real y observar tanto peticiones exitosas (`200 OK`) como errores controlados (`401` y `404`), se combinaron dos baterías de carga desde PowerShell contra `http://127.0.0.1:8000` / `http://localhost:8000`:

1. **Batería funcional sobre los endpoints de la API (`curl.exe`):** 300 iteraciones secuenciales (\~1.500 peticiones durante unos 4 minutos) ejercitando la carga de la SPA (`/`), el *healthcheck* (`/api/health`), la consulta paginada del catálogo sobre MongoDB (`/api/catalog/events?page=1`), el inicio de sesión con credenciales válidas e inválidas (`/api/auth/login`) y una ruta inexistente (`/api/no-existe`).
2. **Batería de verificación continua previa al cierre (`Invoke-WebRequest`):** bucle continuo durante 3 minutos alternando peticiones válidas a `/docs` y `/openapi.json` (`200 OK`) con peticiones a `/ruta-inexistente` (`404 Not Found`) para validar la actualización en tiempo real del dashboard y estabilizar la tasa de errores.

```powershell
# Script 1: Carga funcional sobre endpoints de Subsonic Festival
$base = "http://127.0.0.1:8000"
$ok   = '{"email":"cliente.demo@subsonicfest.com","password":"Cliente123!"}'
$bad  = '{"email":"cliente.demo@subsonicfest.com","password":"incorrecta"}'

1..300 | ForEach-Object {
    curl.exe -s -o NUL "$base/"
    curl.exe -s -o NUL "$base/api/health"
    curl.exe -s -o NUL "$base/api/catalog/events?page=1"
    curl.exe -s -o NUL -X POST "$base/api/auth/login" -H "Content-Type: application/json" -d $ok
    curl.exe -s -o NUL -X POST "$base/api/auth/login" -H "Content-Type: application/json" -d $bad
    curl.exe -s -o NUL "$base/api/no-existe"
}
```

```powershell
# Script 2: Verificación continua de salud y documentación OpenAPI
while ($true) {
    try { Invoke-WebRequest -Uri "http://localhost:8000/docs" -UseBasicParsing | Out-Null } catch {}
    try { Invoke-WebRequest -Uri "http://localhost:8000/openapi.json" -UseBasicParsing | Out-Null } catch {}
    try { Invoke-WebRequest -Uri "http://localhost:8000/docs" -UseBasicParsing | Out-Null } catch {}
    try { Invoke-WebRequest -Uri "http://localhost:8000/ruta-inexistente" -UseBasicParsing | Out-Null } catch {}
    Start-Sleep -Milliseconds 300
}
```

| Endpoint ejercitado | Propósito en la prueba | Código HTTP esperado |
| :--- | :--- | :--- |
| `/` | Servir la aplicación web (SPA) | `200` |
| `/api/health` | Comprobar disponibilidad del servicio | `200` |
| `/api/catalog/events` | Medir latencia de lectura del catálogo en MongoDB | `200` |
| `/docs` y `/openapi.json` | Generar tráfico sostenido sobre la documentación interactiva | `200` |
| `/api/auth/login` | Simular autenticación válida e inválida | `200` / `401` |
| `/api/no-existe` y `/ruta-inexistente` | Generar respuestas `4xx` para verificar la tasa de errores | `404` |

---

## 16.5 Dashboard: paneles y análisis de métricas

El dashboard **Monitorización Backend - Grupo GA05** (UID `mccf2cw`) incluye un panel informativo de cabecera (*GPS - Grupo GA05 — Componente monitorizado: Backend FastAPI (`gps-ga05-backend`)*) y **cuatro visualizaciones de tipos distintos** conectadas a `grafanacloud-prom`. Se guardó con el rango temporal por defecto en **Last 7 days** y refresco automático de **10 s**.

| \# | Panel | Tipo de visualización | Unidad | Qué representa |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Peticiones/s por endpoint | *Time series* | `reqps` | Ritmo de peticiones por segundo desglosado por `http_route` |
| 2 | Latencia p95 | *Gauge* | `ms` / `s` | Percentil 95 del tiempo de respuesta global del backend |
| 3 | Tasa de errores | *Stat* | `percent` | Porcentaje de respuestas `4xx` y `5xx` en los últimos 5 minutos |
| 4 | Peticiones por código de estado | *Pie chart* | recuento | Distribución acumulada de códigos HTTP en el rango visible |

<img width="886" height="450" alt="image" src="https://github.com/user-attachments/assets/4fb18208-d821-4d35-88ad-d967dce314d2" />

> *Figura 16.4: Vista general del dashboard con las cuatro visualizaciones alimentadas con tráfico real en el rango de 7 días.*

<img width="886" height="449" alt="image" src="https://github.com/user-attachments/assets/0023cfcd-2265-436c-bb06-c1ceb848cc5a" />

> *Figura 16.5: Configuración del guardado del dashboard fijando el rango temporal por defecto para garantizar la visibilidad permanente de los datos.*

### 16.5.1 Peticiones/s por endpoint

* **Qué mide:** la tasa de llegada de peticiones HTTP atendidas por el backend, desglosada por ruta de la aplicación.
* **Tipo de visualización y ajustes:** *Time series*, unidad `requests/sec (reqps)`, leyenda `{{http_route}}` y umbral de alerta en rojo a partir de `80 req/s`.
* **Consulta PromQL:**

```promql
sum by (http_route) (rate(http_server_request_duration_seconds_count{job="gps-ga05-backend"}[$__rate_interval]))
```

* **Interpretación:** `rate()` calcula el incremento por segundo del contador monótono `http_server_request_duration_seconds_count` ajustando la ventana automáticamente mediante `$__rate_interval`, y `sum by (http_route)` separa una serie por cada ruta (`/api/health`, `/docs`, etc.). Permite identificar qué endpoints concentran mayor demanda y detectar caídas bruscas de tráfico o picos anómalos. En la ejecución registrada se observan picos de hasta \~`0.05 req/s` sobre las rutas consultadas.

### 16.5.2 Latencia p95

* **Qué mide:** el percentil 95 de la duración de las peticiones HTTP, es decir, el umbral de tiempo por debajo del cual se resuelve el 95 % de las solicitudes.
* **Tipo de visualización y ajustes:** *Gauge*, unidad de tiempo (`s` con escalado automático a `ms`), umbrales en verde (`< 200 ms`), ámbar (`200 ms – 500 ms`) y rojo (`> 500 ms`).
* **Consulta PromQL:**

```promql
histogram_quantile(0.95, sum by (le) (rate(http_server_request_duration_seconds_bucket{job="gps-ga05-backend"}[$__rate_interval])))
```

* **Interpretación:** `histogram_quantile(0.95, ...)` interpola el percentil 95 agregando previamente los *buckets* por la etiqueta `le`. Mientras la aguja permanezca en la zona verde, la experiencia de usuario es fluida; el paso a ámbar o rojo advierte de cuellos de botella en consultas a base de datos o bloqueo de hilos. Durante las pruebas el servicio mantuvo una latencia p95 de **`4.93 ms`**, muy por debajo del umbral de `200 ms`.

### 16.5.3 Tasa de errores

* **Qué mide:** el porcentaje de respuestas HTTP erróneas (`4xx` y `5xx`) respecto al total de peticiones recibidas en una ventana móvil de 5 minutos.
* **Tipo de visualización y ajustes:** *Stat*, unidad `percent (0-100)`, fondo verde por debajo del `5 %` y rojo a partir del `5 %`.
* **Consulta PromQL:**

```promql
100 * sum(rate(http_server_request_duration_seconds_count{job="gps-ga05-backend", http_response_status_code=~"4..|5.."}[5m])) / sum(rate(http_server_request_duration_seconds_count{job="gps-ga05-backend"}[5m]))
```

* **Interpretación:** divide la tasa de peticiones con código `4xx` o `5xx` entre la tasa total de peticiones y multiplica por 100. Un valor del **`0 %`** (en verde) confirma que las peticiones recientes se resolvieron correctamente (`2xx`), mientras que un repunte por encima del `5 %` (en rojo) señala fallos de validación (`4xx`) o errores internos del servidor (`5xx`) que requieren inspección en el panel de códigos de estado.

### 16.5.4 Peticiones por código de estado

* **Qué mide:** el volumen acumulado de peticiones agrupadas según el código de respuesta HTTP devuelto dentro del rango temporal seleccionado (`$__range`).
* **Tipo de visualización y ajustes:** *Pie chart* (gráfico circular), consulta de tipo *Instant*, leyenda `{{http_response_status_code}}`.
* **Consulta PromQL:**

```promql
sum by (http_response_status_code) (increase(http_server_request_duration_seconds_count{job="gps-ga05-backend"}[$__range]))
```

* **Interpretación:** `increase(...[$__range])` calcula el número total de peticiones acumuladas en toda la ventana temporal activa del dashboard, agrupadas por código de estado. Permite comprobar de un vistazo la proporción entre respuestas exitosas (`200`, en verde) y errores de cliente (`404`, en amarillo) provocados durante las pruebas de rutas inexistentes, descartando la presencia de errores de servidor (`5xx`).

---

## 16.6 Enlaces públicos y exportación del Dashboard

El dashboard se publicó mediante la funcionalidad **Share externally (Public dashboards)** de Grafana Cloud, verificando en una ventana de incógnito sin sesión iniciada que las cuatro visualizaciones cargan datos reales sin errores. Asimismo, su definición se exportó en formato JSON y se versionó en el repositorio del grupo para permitir su importación en cualquier instancia (`Dashboards → New → Import`).

| Recurso | Enlace |
| :--- | :--- |
| **URL pública del Dashboard** (sin inicio de sesión) | <https://earnestcreek2310.grafana.net/public-dashboards/9453e6af942e4df0a52af9b5745b9490> |
| **Dashboard en Grafana Cloud** (acceso miembros del grupo) | <https://earnestcreek2310.grafana.net/d/mccf2cw/monitorizacion-backend-grupo-ga05> |
| **Definición JSON exportada en el repositorio** | <https://github.com/UniExtremadura/proyecto-gps-26-27-ga05/blob/develop/monitoring/dashboard.json> |
| **Repositorio del proyecto** | <https://github.com/UniExtremadura/proyecto-gps-26-27-ga05> |

---

## 16.7 Problemas encontrados y reparto de tareas

### 16.7.1 Problemas encontrados y soluciones aplicadas

| \# | Problema detectado | Causa | Solución aplicada |
| :---: | :--- | :--- | :--- |
| 1 | Error `Got unexpected extra arguments` al lanzar `opentelemetry-instrument uvicorn` en Windows | La ruta local del proyecto contenía espacios (`Gestion de Proyectos Software (GPS)`) y el lanzador partía la ruta del ejecutable del entorno virtual | Se creó una unidad virtual temporal sin espacios mediante `subst Z:` y se ejecutó el arranque desde `Z:\backend` |
| 2 | Error de autenticación (`401 Unauthorized`) al exportar telemetría desde Python | El exportador OTLP HTTP de Python requiere codificar el espacio tras `Basic` como `%20` en `OTEL_EXPORTER_OTLP_HEADERS` | Se configuró la cabecera como `Authorization=Basic%20<TOKEN>` sin comillas en `backend/.env` |
| 3 | Peticiones locales desde PowerShell no alcanzaban el servidor | Diferencias en la resolución de `localhost` (IPv6 `::1` frente a IPv4 `127.0.0.1`) | Se arrancó Uvicorn escuchando en todas las interfaces (`--host 0.0.0.0`) y se dirigieron las pruebas a `127.0.0.1:8000` / `localhost:8000` |
| 4 | El enlace público mostraba *No data* al abrirlo fuera de la ventana inmediata de prueba | El rango por defecto estaba fijado en `Last 15 minutes` / `Last 24 hours` | Se amplió el selector a `Last 7 days` y se guardó marcando la casilla **Update default time range** |

### 16.7.2 Reparto de tareas entre los miembros

| Miembro | Rol | Tareas realizadas en esta fase |
| :--- | :--- | :--- |
| Manuel Carvajal Tarifa | DevOps / QA | Creación del stack `earnestcreek2310` y gestión de usuarios/roles; generación del token OTLP; exportación de `monitoring/dashboard.json` y configuración del enlace público |
| Álvaro Martín Rodríguez | Tech Lead | Diseño de las cuatro visualizaciones distintas, redacción de las consultas PromQL y definición de unidades y umbrales |
| Justo Cilleros Rodríguez | Developer | Configuración de `backend/.env` y resolución de incidencias de arranque instrumentado en Windows (`subst Z:`, `Basic%20`, `--host 0.0.0.0`); generación de tráfico de verificación |
| Javier García Espina | Product Owner | Definición de los criterios de aceptación, revisión de la redacción técnica y validación de los enlaces de documentación |
| Jaime Arias Rodríguez | Scrum Master | Ejecución de pruebas de carga funcional, coordinación de la ventana de medición, capturas del dashboard y estructuración en la Wiki |

---

[← Volver a 15. Implementación e Integración Continua](Implementación-e-Integración-Continua-en-GitHub-y-Jira) | [Volver al Inicio (Home)](Home)
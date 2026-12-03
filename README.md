# DeviceMetricsCloud

Plataforma web para el **monitoreo de sensores IoT** en tiempo real. Recibe lecturas de dispositivos a través de **MQTT**, las almacena, las muestra en un dashboard con gráficas y envía **alertas push (Firebase Cloud Messaging)** cuando un valor sale de los umbrales configurados.

Incluye además una **API REST** (autenticada con Sanctum) pensada para ser consumida por una aplicación móvil.

---

## Características

- 📡 **Ingesta por MQTT**: un proceso suscriptor escucha el tópico configurado y despacha cada lectura a una cola.
- 🗂️ **Organización jerárquica**: Regiones → Ubicaciones → Sensores → Lecturas.
- 🧪 **Tipos de sensor**:
  - `distancia`: convierte la distancia medida en porcentaje de llenado (útil para tanques/cisternas) usando `min_value` y `max_value` del sensor.
  - `flujo`: guarda el valor tal cual.
- ⏱️ **Intervalo de guardado configurable** por sensor (`interval_reading`), para no saturar la base de datos.
- 🚨 **Alertas** por umbral mínimo/máximo, enviadas como notificación push a los usuarios mediante Firebase.
- 📊 **Dashboard** con Livewire que muestra las lecturas del día por ubicación y sensor.
- 🔐 **Autenticación** con Laravel Jetstream (incluye 2FA) para la web y tokens Sanctum para la API.
- 👥 **Roles de usuario** y asignación de usuarios por región.
- 🐳 **Docker** listo para desarrollo y producción (Nginx + PHP-FPM + Supervisor).

## Stack

| Capa | Tecnología |
|------|-----------|
| Backend | PHP 8.2, Laravel 11 |
| Frontend | Livewire 3, Jetstream, Tailwind CSS, Vite |
| Base de datos | MySQL 8 (SQLite opcional en local) |
| Mensajería IoT | MQTT (`php-mqtt/client`) |
| Colas | Laravel Queue (driver `database`) |
| Notificaciones | Firebase Cloud Messaging (`kreait/laravel-firebase`) |
| Tiempo real | Pusher / Laravel Echo |
| Infraestructura | Docker, Nginx, Supervisor |

## Arquitectura

```
┌────────────┐   MQTT    ┌──────────────────────┐   dispatch   ┌──────────────────────┐
│ Dispositivo├──────────►│ app:mqtt-subscriber  ├─────────────►│ ProcessMqttReading   │
│  (sensor)  │  JSON     │ (comando Artisan)    │    (cola)    │ (Job)                │
└────────────┘           └──────────────────────┘              └─────────┬────────────┘
                                                                          │
                                               ┌──────────────────────────┼───────────────────┐
                                               ▼                          ▼                   │
                                        Tabla readings      SendSensorAlertNotification       │
                                               │              (cola "notifications")          │
                                               ▼                          │                   │
                                  Dashboard web / API REST          Firebase FCM ──► App móvil
```

### Formato del mensaje MQTT

Los dispositivos deben publicar un JSON con esta estructura:

```json
{
  "sensor_id": 1,
  "value": 42.5,
  "tipo": "distancia"
}
```

`tipo` puede ser `distancia` o `flujo`.

---

## Requisitos

- PHP 8.2+ y Composer
- Node.js 18+ y npm
- MySQL 8 (o SQLite)
- Un broker MQTT accesible (por ejemplo Mosquitto, EMQX o HiveMQ)
- Un proyecto de Firebase con una cuenta de servicio (para las notificaciones push)
- *(Opcional)* Docker y Docker Compose

## Instalación local

```bash
git clone https://github.com/<tu-usuario>/DeviceMetricsCloud.git
cd DeviceMetricsCloud

composer install
npm install

cp .env.example .env
php artisan key:generate
```

Configura el `.env` (ver la sección siguiente), luego:

```bash
php artisan migrate --seed
npm run build        # o "npm run dev" durante el desarrollo
php artisan serve
```

En terminales separadas, levanta el suscriptor MQTT y los workers de cola:

```bash
php artisan app:mqtt-subscriber
php artisan queue:work --queue=notifications,default
```

## Variables de entorno

Además de las variables estándar de Laravel (`APP_*`, `DB_*`, etc.), el proyecto necesita:

```dotenv
# Base de datos
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=devicemetrics
DB_USERNAME=
DB_PASSWORD=

# Colas
QUEUE_CONNECTION=database

# MQTT
MQTT_HOST=127.0.0.1
MQTT_PORT=1883
MQTT_USER=
MQTT_PASSWORD=
MQTT_CLIENT_ID=laravel_backend
MQTT_TOPIC=edificio/#

# Firebase (ruta al JSON de la cuenta de servicio)
FIREBASE_CREDENTIALS=storage/app/firebase/service-account.json

# Broadcasting (Pusher)
BROADCAST_CONNECTION=pusher
PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_APP_CLUSTER=
```

> ⚠️ **Credenciales de Firebase**: coloca el archivo `service-account.json` en `storage/app/firebase/`. Esta carpeta está excluida de Git; **nunca subas este archivo ni tu `.env` al repositorio**.

## Docker

### Desarrollo

```bash
docker compose up -d --build
docker compose exec app php artisan migrate --seed
```

| Servicio | URL |
|----------|-----|
| Aplicación | http://localhost:8000 |
| Vite (HMR) | http://localhost:5173 |
| phpMyAdmin | http://localhost:8080 |
| MySQL | localhost:3306 |

Dentro del contenedor, **Supervisor** se encarga de mantener en ejecución:

- `php-fpm` y `nginx`
- `php artisan app:mqtt-subscriber`
- `php artisan queue:work` (cola `default` y cola `notifications`)

### Producción

```bash
docker compose -f docker-compose.prod.yml up -d --build
```

Utiliza `Dockerfile.prod` y las configuraciones de `docker/nginx`, `docker/supervisor` y `docker/scripts`.

---

## API REST

Todas las rutas tienen el prefijo `/api`. Excepto `register` y `login`, requieren el header:

```
Authorization: Bearer <token>
```

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/register` | Registro de usuario |
| POST | `/login` | Inicio de sesión (devuelve token) |
| GET | `/logout` | Cierra la sesión actual |
| GET | `/user` | Usuario autenticado |
| GET | `/users` | Listado de usuarios |
| POST | `/user/fcm-token` | Guarda el token FCM del dispositivo móvil |
| GET | `/regiones` | Listado de regiones |
| GET | `/regiones/{id}` | Detalle de una región |
| POST | `/region` | Crear región |
| GET | `/locations` | Listado de ubicaciones |
| GET | `/locations/{id}` | Detalle de una ubicación |
| POST | `/locations` | Crear ubicación |
| POST | `/sensors` | Crear sensor |
| GET | `/sensors/{id}` | Sensores / detalle |
| GET | `/sensors/{id}/show` | Detalle de sensor por ID |
| POST | `/sensors/{id}/update` | Actualizar sensor |
| POST | `/sensors/{id}/history` | Historial de lecturas |
| POST | `/search/sensor` | Buscar sensor por nombre |
| GET | `/sensor-types` | Tipos de sensor |
| POST | `/readings` | Registrar una lectura manualmente |
| GET | `/notifications/sensor/{id}` | Notificaciones de un sensor |

## Estructura del proyecto

```
app/
├── Console/Commands/MqttSubscriber.php   # Suscriptor MQTT (app:mqtt-subscriber)
├── Jobs/
│   ├── ProcessMqttReading.php            # Guarda lecturas y evalúa umbrales
│   └── SendSensorAlertNotification.php   # Envía la notificación push
├── Livewire/DeviceDashboard.php          # Dashboard de sensores
├── Http/Controllers/                     # Controladores de la API
└── Models/                               # Region, Location, Sensor, SensorType, Reading, ...
config/mqtt.php                           # Configuración del broker MQTT
docker/                                   # Configuración de producción
```

## Tests

```bash
php artisan test
```

## Licencia

Este proyecto se distribuye bajo la licencia [MIT](https://opensource.org/licenses/MIT).

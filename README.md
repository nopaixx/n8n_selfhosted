# n8n Self-Hosted

> Despliegue local de [n8n](https://n8n.io) — plataforma de automatización de workflows — con Docker Compose y PostgreSQL.

```
                ┌──────────┐     ┌──────────────┐
  :5678         │   n8n    │────▶│ PostgreSQL 16 │
  HTTP ────────▶│  latest  │     │    Alpine     │
                └──────────┘     └──────────────┘
                     │
              ┌──────┴──────┐
              │  Webhooks   │
              │  Cron Jobs  │
              │  API REST   │
              └─────────────┘
```

---

## Requisitos

| Software | Versión mínima |
|----------|---------------|
| Docker Engine | 24+ |
| Docker Compose | v2+ (plugin) |

## Instalación rápida

```bash
git clone <repo-url> && cd n8n_selfhosted

# Configurar variables de entorno
cp .env.example .env
# Editar .env y cambiar POSTGRES_PASSWORD
```

## Comandos

```bash
# Levantar
DOCKER_API_VERSION=1.43 docker compose up -d

# Logs en tiempo real
DOCKER_API_VERSION=1.43 docker compose logs -f n8n

# Parar
DOCKER_API_VERSION=1.43 docker compose down

# Reiniciar n8n
DOCKER_API_VERSION=1.43 docker compose restart n8n

# Actualizar a última versión
DOCKER_API_VERSION=1.43 docker compose pull && DOCKER_API_VERSION=1.43 docker compose up -d

# Backup de la base de datos
DOCKER_API_VERSION=1.43 docker compose exec postgres pg_dump -U n8n n8n > backup.sql
```

> `DOCKER_API_VERSION=1.43` es necesario porque Docker Compose v5 es más nuevo que Docker Engine 24.

Una vez levantado, acceder a **http://localhost:5678** y crear la cuenta de admin.

---

## Workflows

Los workflows se exportan como JSON en `workflows/` para versionarlos con git.

### Demo: Webhook + HTTP Request + Python

**`workflows/demo-webhook-http-python.json`**

Workflow de demostración que combina las tres capacidades principales de n8n:

```
  POST /webhook/demo-test
          │
          ▼
    ┌───────────┐     ┌────────────────┐     ┌─────────────┐
    │  Webhook  │────▶│  HTTP Request  │────▶│ Python Code │──▶ Response
    │  (POST)   │     │ jsonplaceholder│     │  Procesado  │
    └───────────┘     └────────────────┘     └─────────────┘
```

| Nodo | Qué hace |
|------|----------|
| **Webhook** | Recibe POST en `/webhook/demo-test` con `{"nombre": "..."}` |
| **HTTP Request** | Consulta API pública JSONPlaceholder (`/users/1`) |
| **Python Code** | Procesa los datos y genera la respuesta final |

**Probar:**

```bash
curl -X POST http://localhost:5678/webhook/demo-test \
  -H "Content-Type: application/json" \
  -d '{"nombre": "Angel"}'
```

**Respuesta:**

```json
{
  "saludo": "Hola Angel!",
  "mensaje": "Demo con Webhook + HTTP + Python",
  "procesado_con": "Python en n8n"
}
```

---

## Importar workflows

**Desde la UI:** Menu → Import from file → seleccionar el JSON.

**Desde la API:**

```bash
# Generar API key en http://localhost:5678/settings/api
curl -X POST http://localhost:5678/api/v1/workflows \
  -H "X-N8N-API-KEY: <tu-api-key>" \
  -H "Content-Type: application/json" \
  -d @workflows/demo-webhook-http-python.json
```

> **Importante:** Después de importar vía API, hay que hacer toggle off/on del workflow desde la UI para que los webhooks se registren.

---

## Estructura del proyecto

```
n8n_selfhosted/
├── docker-compose.yml    # Servicios: n8n + PostgreSQL
├── .env.example          # Template de variables de entorno
├── .env                  # Variables de entorno (no versionado)
├── .gitignore
├── workflows/
│   └── demo-webhook-http-python.json
└── README.md
```

# MedPortal — Deploy e Infraestructura

Repositorio de orquestación con **Docker Compose** para desplegar **MedPortal** (SQL Server, API backend en .NET y frontend React/Vite servido por Nginx). Está pensado para funcionar con el mismo `docker-compose.yml` tanto en una **VM local (red Wi-Fi)** como posteriormente en la **nube**, cambiando únicamente `.env` y `./certs`.

> Los repositorios de `backend` y `frontend` viven por separado y están ignorados en `.gitignore`.

## Arquitectura

```mermaid
flowchart LR
  Client["Navegador (LAN / Internet)"] -->|":80 / :443"| FE["frontend (Nginx)"]
  subgraph frontend_net
    FE -->|":8080 /api"| BE["backend (.NET 10)"]
  end
  subgraph backend_net ["backend_net (internal: true)"]
    BE -->|":1433"| DB["db (SQL Server 2022)"]
  end
```

### Servicios, redes y límites

| Servicio | Imagen / Build | Redes | Puertos al host | Límite RAM / Swap | PIDs | Healthcheck |
| --- | --- | --- | --- | --- | --- | --- |
| `db` | `mcr.microsoft.com/mssql/server:2022-CU28-GDR1-ubuntu-22.04` | `backend_net` (`internal: true`) | Ninguno | `2g` (`MSSQL_Memory_Limit_MB=1024`) | `512` | `sqlcmd` (`SQLCMDPASSWORD`, cada `30s`) |
| `backend` | `${BACKEND_BUILD_CONTEXT:-./backend}` | `frontend_net`, `backend_net` | Ninguno | `384m` | `256` | TCP `127.0.0.1:8080` (cada `30s`) |
| `frontend` | `${FRONTEND_BUILD_CONTEXT:-./frontend}` | `frontend_net` | `80:80`, `443:443` | `128m` | `128` | `curl -fsSk https://127.0.0.1/` (cada `30s`) |

### Hardening aplicado

- **Tag fijo** en SQL Server (sin `:latest`) para garantizar despliegues reproducibles entre la VM y la nube.
- **Aislamiento de red:** `backend_net` tiene `internal: true`, por lo que `frontend` no accede a `db` y `db` no tiene salida a internet.
- **Mínima exposición:** solo `frontend` publica `80`/`443`; `backend` y `db` no se exponen al host ni a la LAN.
- **Contenedores endurecidos:** `restart: unless-stopped`, `security_opt: no-new-privileges:true` en los 3 servicios y `cap_drop: ALL` en `backend`.
- **Credenciales fuera de línea de comandos:** el healthcheck de `db` usa `SQLCMDPASSWORD` en lugar de `-P`.
- **Logs acotados:** rotación `json-file` (`max-size: 10m`, `max-file: 3`) en los 3 servicios para evitar llenar el disco.
- **Certificados en solo lectura:** `./certs:/etc/nginx/certs:ro`.
- **Volúmenes persistentes:** `sql_data` (base de datos) y `backend_logs` (`/app/Logs`).

## Requisitos y estructura esperada

En la VM o servidor de la nube, el directorio `medportal-deploy` debe contener:

```text
medportal-deploy/
├── backend/                  # Repo medportal-api clonado (ignorado en Git)
├── frontend/                 # Repo medportal-web clonado (ignorado en Git)
├── certs/                    # fullchain.pem y privkey.pem (ignorado en Git)
│   ├── fullchain.pem
│   └── privkey.pem
├── .env                      # Variables reales (ignorado en Git)
├── .env.example
├── docker-compose.yml
├── AGENTS.md
└── README.md
```

## Variables de entorno

Copiá `.env.example` a `.env` y completá las variables (nunca subas `.env` a Git):

| Variable | Requerida | Descripción |
| --- | --- | --- |
| `DB_PASSWORD` | Sí (`:?`) | Contraseña de `sa` usada por `db` y `backend`. |
| `ALLOWED_HOSTS` | Sí (`:?`) | Host(s) permitidos por ASP.NET Core (ej. IP de la VM en Wi-Fi o dominio en la nube). |
| `FRONTEND_URL` | Sí (`:?`) | Origen permitido por CORS (`https://<IP_VM_O_DOMINIO>`). |
| `ADMIN_PASSWORD` | Sí (`:?`) | Contraseña del usuario administrador inicial de la API. |
| `JWT_KEY` | Sí (`:?`) | Clave secreta para firmar JWT (mínimo 32 caracteres). |
| `JWT_AUDIENCE` | No | Audiencia JWT (por defecto `Dsw2026Tpi.Client`). |
| `BACKEND_BUILD_CONTEXT` | No | Ruta al contexto de build del backend (por defecto `./backend`). |
| `FRONTEND_BUILD_CONTEXT` | No | Ruta al contexto de build del frontend (por defecto `./frontend`). |

## Despliegue

## Despliegue

### 1. Clonar los repositorios (primera vez)

Cloná `medportal-deploy` y, dentro de esa carpeta, los repositorios `backend` y `frontend` respetando esos nombres:

```bash
git clone <URL_MEDPORTAL_DEPLOY> medportal-deploy
cd medportal-deploy
git clone <https://github.com/xaviercaceres-dot/medportal-api> backend
git clone <https://github.com/xaviercaceres-dot/medportal-web> frontend

### 2. Preparar `.env` y certificados

- **En la VM (Wi-Fi local):** definí `ALLOWED_HOSTS` y `FRONTEND_URL` con la IP local de la VM (p. ej. `https://<IP_VM>`) y colocá los certificados autofirmados (`fullchain.pem` y `privkey.pem`) en `./certs/`.
- **En la nube:** actualizá `ALLOWED_HOSTS` y `FRONTEND_URL` al dominio real y reemplazá `./certs/` con certificados emitidos por una CA (p. ej. Let's Encrypt).

### 3. Validar y levantar

```bash
docker compose config --quiet
docker compose up -d --build
docker compose ps
```

Verificá que `db`, `backend` y `frontend` queden en estado `healthy`. Para diagnosticar problemas:

```bash
docker compose logs -f --tail=100
```

## Seguridad operativa

- **Firewall de la VM / nube:** habilitar únicamente entrada en `80` y `443` (nunca `1433` ni `8080`).
- **Secretos:** `.env`, `.env.*` (salvo `.env.example`) y `certs/` están excluidos en `.gitignore`.
- **Acciones destructivas:** evitar ejecutar `docker compose down -v` (borra `sql_data` y `backend_logs`) o `docker system prune -a` sin respaldo/confirmación previa.
- **Git:** revisar `git diff` antes de cada commit y nunca usar `git push --force`.

## Reglas del repositorio

Las pautas de trabajo, optimización, hardening y seguridad operativa para este repositorio están documentadas en [AGENTS.md](AGENTS.md).

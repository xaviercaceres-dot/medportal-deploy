# AGENTS.md — Deploy e Infraestructura (Sistema de Turnos)

## 1. Flujo de trabajo obligatorio

- **Plan primero, comandos después:** Antes de editar `Dockerfile`, `docker-compose.yml`, archivos `.env.example` o scripts, explicá qué archivos vas a tocar, qué servicios/puertos/redes se afectan y qué comandos pensás ejecutar. Esperá mi confirmación.
- **Explicación orientada a defensa:** Al terminar, resumí en máximo 5 líneas qué se configuró, por qué se eligió esa opción y 2 preguntas rápidas para defender la arquitectura de despliegue.
- **Control de versiones:** Recordame revisar `git diff` antes de hacer commit y nunca hacer `git push --force`.

## 2. Docker y Optimización (8 GB de RAM)

- **Imágenes livianas:** Usar _multi-stage builds_ e imágenes base `slim` o `alpine` con tags de versión fijos (evitar `:latest` en producción).
- **`.dockerignore` obligatorio:** Excluir `bin/`, `obj/`, `node_modules/`, `.git/` y archivos `.env` del contexto de build.
- **Bajo consumo local:** Limitar servicios a los estrictamente necesarios para levantar backend, frontend y base de datos. No proponer stacks locales pesados de monitoreo o SIEM (como Wazuh completo) que saturen la RAM o el disco.

## 3. Hardening y Redes

- **Usuario no root:** Configurar siempre un usuario sin privilegios (`USER`) dentro de los `Dockerfile`.
- **Mínima exposición:** Usar redes internas de Docker para la comunicación entre API y base de datos. Publicar hacia el host (`ports`) únicamente lo necesario; no exponer el puerto de la base de datos en entornos productivos.
- **Sin privilegios excesivos:** Prohibido usar `privileged: true` o montar `/var/run/docker.sock` sin justificación explícita.
- **Healthchecks y reinicios:** Incluir `healthcheck` y política de reinicio (`unless-stopped`) en servicios críticos.

## 4. Secretos y Seguridad Operativa

- **Cero secretos en Git:** Nunca escribir contraseñas, cadenas de conexión, claves JWT ni credenciales externas dentro de `docker-compose.yml` o `Dockerfile`. Usar variables inyectadas desde `.env` (ignorado en `.gitignore`) y mantener `.env.example` solo con nombres de variables sin valores reales.
- **Confirmación antes de acciones destructivas:** Prohibido ejecutar `docker system prune -a`, `docker compose down -v`, borrado de volúmenes, cambios de firewall/red o despliegues sin mostrar el comando exacto y pedir confirmación previa.

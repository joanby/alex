# Cambios de 2026 (rama `update-2026`)

Alex es el proyecto de la Semana 3 (Días 3 a 5) y la Semana 4 de «Ingeniería de IA y MLOps en Producción». En diciembre de 2026 lo hemos revisado desde cero para ver qué se ha roto desde la grabación (diciembre de 2025 y enero de 2026). La regla ha sido tocar lo mínimo: los vídeos no se regraban, así que el código tiene que seguir pareciéndose a lo que ves en pantalla.

## Versiones con las que se ha verificado

| Qué | Versión |
|---|---|
| Ingesta (desde `uv.lock`) | Python 3.13 |
| Imagen del researcher | `python:3.13-slim` (3.13.18), Node 20.20.2, Playwright 1.65.2 (Chromium `chromium-1255`), `@playwright/mcp` 0.0.86 |
| Langfuse (desde `uv.lock` de los agentes) | 3.3.4 |
| Frontend (desde `package-lock.json`) | Next.js 15.5.9, React 19.1.0, `@clerk/nextjs` 6.32.0 |
| Terraform | 1.14.2, provider `aws` 5.100.0 (el que fija el repo) |
| uv | 0.9.14 |

## 1. El `curl` de prueba de la ingesta enviaba el campo equivocado

**Qué pasaba.** Al terminar `terraform apply` en `terraform/3_ingestion`, la salida te propone un `curl` con `{"content": …}`. La Lambda espera `text`, así que devolvía `400 {"error": "Falta el campo requerido: text"}`. La Guía 3 ya usaba `text`; el que estaba mal era el `outputs.tf`.

**Qué cambia.** `terraform/3_ingestion/outputs.tf`: `"content"` → `"text"`.

**Cómo se ha comprobado.** Llamando al handler de `backend/ingest/ingest_s3vectors.py` con los dos cuerpos: con `content`, 400; con `text`, pasa la validación (y falla después al llamar a SageMaker, porque la prueba se hizo sin credenciales). `terraform validate` sigue dando *Success*.

## 2. El researcher no encontraba Chrome

**Qué pasaba.** `backend/researcher/mcp_servers.py` busca el Chrome que instala Playwright en `chromium-*/chrome-linux/chrome`. Desde Playwright 1.57, en Linux x64 la carpeta se llama `chrome-linux64`, así que la búsqueda no encuentra nada y se usa una ruta de reserva (`chromium-1187/…`) que tampoco existe. El servidor MCP de Playwright arranca, pero cada `browser_navigate` falla con `Failed to launch chromium because executable doesn't exist`.

**Qué cambia.** El patrón pasa a `chromium-*/chrome-linux*/chrome`, que encuentra las dos carpetas.

**Cómo se ha comprobado.** Construyendo la imagen Docker del researcher y lanzando dentro el servidor MCP tal como lo crea el curso: con el patrón viejo, `browser_navigate` a `https://example.com` da el error de arriba; con el nuevo, carga la página («Example Domain»).

## 3. App Runner y el acceso a modelos de Bedrock: avisos

- **App Runner ya no admite clientes nuevos.** `guides/4_researcher.md` lleva al principio un aviso con el anuncio oficial de AWS y la alternativa que recomienda (Amazon ECS Express Mode). No hemos migrado el Terraform: el vídeo es de App Runner y quien ya lo tenía puede seguir usándolo.
- **«Model access».** En el Paso 0 de la misma guía, un aviso: en las regiones comerciales ya no hay solicitud que enviar, Bedrock activa los modelos con el primer uso (enlace a la documentación oficial).

## 4. Guías que no cuadraban con el código

- `guides/4_researcher.md` y `guides/architecture.md`: el programador no llama a `/research/auto`, sino a `POST /research` con un cuerpo vacío (`backend/scheduler/lambda_function.py`).
- `guides/3_ingest.md`: la nota de limpieza decía que `terraform destroy` borraba también el endpoint de SageMaker. Desde `terraform/3_ingestion` no: ese endpoint es de la Guía 2 y se destruye desde `terraform/2_sagemaker`.
- `guides/6_agents.md`: el agente Retirement no usa herramientas (`tools = []`), el que guarda el resultado es el handler; y el script para mirar los trabajos se llama `check_job_details.py`, no `check_jobs.py`.
- `guides/2_sagemaker.md`: la orden de métricas de CloudWatch usa `date -d`, que no existe en macOS («illegal option -- d»). Se añade la variante de macOS con `date -v-1H`.
- `backend/researcher/server.py`: un comentario decía `us-west-2` donde el código usa `us-east-1`.

## 5. Enlaces rotos

- `guides/7_frontend.md`: «Continúa con la Guía 8» apuntaba a `8_observability.md`, que no existe; ahora a `8_enterprise.md`.
- `frontend/README.md`: `nextjs.org/learn-pages-router` (404) → `nextjs.org/learn/pages-router`.

Se comprobaron con `curl` todos los enlaces del repositorio. Los que no dan 200 son ejemplos, raíces de APIs o consolas que piden sesión.

## 6. `gpt-4.1-mini` se apaga el 14 de enero de 2027 (9 de diciembre de 2026)

**Qué pasaba.** Según la tabla «Upcoming deprecations» de la [página de retiradas de OpenAI](https://developers.openai.com/api/docs/deprecations), consultada el 9 de diciembre de 2026, `gpt-4.1-mini` se apaga el **14 de enero de 2027** y su sustituto recomendado es `gpt-6-luna`. Lo usa `backend/researcher/test_local.py`, la prueba local del researcher (el researcher desplegado va por Bedrock y no cambia).

**Qué cambia.** `backend/researcher/test_local.py`: `model="gpt-4.1-mini"` → `model="gpt-6-luna"`.

`gpt-6-luna` es un modelo de razonamiento. Según [su ficha](https://developers.openai.com/api/docs/models/gpt-6-luna), por Chat Completions solo admite *function calling* con `reasoning_effort` en `none`, pero el Agents SDK va por la Responses API, que admite herramientas con este modelo. En `openai-agents` 0.2.11 (la de `uv.lock`), los ajustes por defecto solo cambian si el modelo por defecto es un `gpt-5`; con un modelo explícito, `ModelSettings` deja `temperature` y `top_p` en `None` y no los envía.

**Cómo se ha comprobado.** Con el entorno de `uv.lock` (`openai` 1.106.1, `openai-agents` 0.2.11), `test_local.py` importa, y el mismo agente (sin el servidor MCP de Playwright, con la herramienta `ingest_financial_document`) contra un servidor falso local: la petición va a `/v1/responses` con `model: "gpt-6-luna"`, la herramienta y sin `temperature` ni `top_p`. **No se ha probado con una llamada real a OpenAI**, porque no tenemos clave.

## Lo que hemos revisado y no hace falta tocar

- **Langfuse.** La versión 5 quitó `start_as_current_span`, que usa el juez del Reporter. El repo fija Langfuse 3.3.4 en `uv.lock`, y `package_docker.py` empaqueta exactamente esa versión (`uv export`), que sí lo tiene. **Si actualizas Langfuse por tu cuenta** (`uv add langfuse` o `uv lock --upgrade`), ese código deja de funcionar.
- **Frontend.** `npm install` + `npm run build` funcionan tal cual con el `package-lock.json` del repo.
- **Terraform.** Los siete directorios pasan `terraform validate` con los providers que fija el repo (`7_frontend` necesita antes el zip de la API, como en la guía).
- **Los `.terraform.tfstate.lock.info` que están en el repo** no bloquean nada: comprobado con un `apply` local junto a uno de ellos.

## Lo que puede verse distinto al vídeo

- El patrón de búsqueda de Chrome en `mcp_servers.py` (`chrome-linux*` en lugar de `chrome-linux`) y un comentario encima.
- La salida de `terraform apply` en la Guía 3 propone el `curl` con `text`.
- `test_local.py` usa `gpt-6-luna` en lugar de `gpt-4.1-mini`.

## Lo que no se ha ejecutado

- Nada que necesite cuenta o claves: ningún `terraform apply`, ni App Runner, Lambda, Aurora, SQS, Bedrock, SageMaker, Clerk de verdad ni Langfuse.
- El researcher completo (agente + Bedrock + ingesta): solo se ha probado el navegador del servidor MCP dentro de su imagen.

## Lo que sigue roto o pendiente

- **App Runner** no funciona en cuentas nuevas de AWS: el Paso 3 de la Guía 4 no se puede completar con cuenta nueva.
- Permisos de Bedrock en la Guía 6: con un perfil de inferencia `us.`, la política IAM tiene que permitir el modelo en todas las regiones del perfil. El Terraform del repo solo lo permite en `bedrock_region` y deja comentada la alternativa `Resource = ["*"]`, que es a lo que llega el vídeo cambiándolo a mano. No lo hemos cambiado porque no se puede comprobar sin AWS.
- En local, `backend/researcher/server.py` importa `tools.py` antes de `load_dotenv()`, así que `ALEX_API_ENDPOINT` y `ALEX_API_KEY` del `.env` no llegan a la herramienta. En App Runner no pasa (las variables las pone Terraform), y la guía no ejecuta el researcher en local.
- `polygon.io` es ahora Massive y el paquete `polygon-api-client` ya no se actualiza. No se ha probado sin clave.
- La imagen del researcher instala Node 20, que ya no tiene soporte. La imagen se sigue construyendo bien.

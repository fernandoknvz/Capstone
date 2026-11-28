# Evidencias de sistema

| Elemento | Ubicación |
|---|---|
| Aplicación (código fuente) | [Aplicacion/alloxentric-real-time-agent](Aplicacion/alloxentric-real-time-agent/README.md) |
| Base de datos y persistencia | [PERSISTENCIA.md](Base%20de%20datos%20y%20persistencia/PERSISTENCIA.md): la aplicación **no utiliza base de datos** |

## Trazabilidad de la versión

| Dato | Valor |
|---|---|
| Repositorio de origen | `fernandoknvz/alloxentric-real-time-agent` (privado) |
| Rama oficial | `main` |
| Commit | `5e59a1dcb8e35bb9d5ab134e50f886a3cf18da80` (fusión del PR #23, 20-nov-2026) |
| Árbol Git | `1d3128f97f60b3af73ab8cbefb7f453d8a092806` |
| Método de copia | `git archive` del commit, sin historial ni directorio `.git`; 104 archivos sin modificaciones |
| Integración continua de ese commit | Ejecución 44760496457 de GitHub Actions, exitosa: 231 pruebas de Python y 94 de la web |

Las pruebas no se volvieron a ejecutar sobre esta copia; el resultado citado es el de la integración continua del mismo commit. El archivo `.github/workflows/ci.yml` se incluye como evidencia, pero GitHub no lo ejecuta desde esta subcarpeta.

**No incluido:** el PR #18 del repositorio técnico (proveedores LLM adicionales, STT seleccionable y mejoras de latencia) sigue abierto y no está integrado en `main`.

## Componentes

Las rutas son relativas a la carpeta de la aplicación.

| Componente | Ruta |
|---|---|
| Agente conversacional y orquestación (LiveKit Agents) | `src/alloxentric_real_time_agent/agent.py` y `pipeline.py` |
| Reconocimiento de voz (Google Chirp 3) | `src/alloxentric_real_time_agent/stt.py` |
| LLM (Gemini o DeepSeek) | `src/alloxentric_real_time_agent/llm_gemini.py` y `llm.py` |
| Síntesis de voz (ElevenLabs) | `src/alloxentric_real_time_agent/tts.py` y `voice_warmup.py` |
| Escenarios conversacionales | `src/alloxentric_real_time_agent/personas.py` |
| Métricas de latencia | `src/alloxentric_real_time_agent/metrics.py` |
| Frontend (Next.js) | `web-demo/app/` y `web-demo/components/` |
| Backend (funciones serverless) | `web-demo/netlify/`, `web-demo/vercel-functions/` y `web-demo/lib/server/` |
| Pruebas | `tests/` y `web-demo/tests/` |
| Dependencias | `pyproject.toml`, `uv.lock`, `web-demo/package.json`, `web-demo/pnpm-lock.yaml` |
| Configuración de ejemplo (sin credenciales) | `.env.example` y `web-demo/.env.example` |
| Scripts de verificación de proveedores | `scripts/` |

## Instalación y ejecución

Seguir el [README de la aplicación](Aplicacion/alloxentric-real-time-agent/README.md) (Python 3.12 y `uv`) y el [README de la web](Aplicacion/alloxentric-real-time-agent/web-demo/README.md) (Node 24 y `pnpm`). Una conversación real requiere credenciales propias de LiveKit, Google Cloud, ElevenLabs y del proveedor LLM elegido; no se incluyen en la entrega.

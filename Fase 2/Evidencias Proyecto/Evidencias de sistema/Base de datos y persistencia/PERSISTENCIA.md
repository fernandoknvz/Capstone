# Base de datos y persistencia

Auditoría del código fuente del commit `5e59a1dcb8e35bb9d5ab134e50f886a3cf18da80`.

## Resultado

**La aplicación no utiliza base de datos.** Por eso no se entregan esquema, migraciones, scripts de inicialización ni datos de ejemplo: no existen en el proyecto. D01 v1.2 (sección 10.5) declara lo mismo para su corte `77ff85c`.

> El requisito académico de «aplicación + base de datos» queda **sujeto a validación del profesor**. No se creó una base de datos solo para cumplirlo formalmente.

## Cómo se verificó

- Búsqueda en el código (sin contar los archivos de bloqueo) de MySQL, PostgreSQL, SQLite, MongoDB, Redis, bases vectoriales (Pinecone, Chroma, Qdrant, Weaviate, FAISS, pgvector), Supabase, Firebase, DynamoDB, Prisma, Drizzle, SQLAlchemy, TypeORM, Mongoose, IndexedDB y almacenamiento de Netlify o Vercel. Las únicas coincidencias de almacenamiento corresponden a `localStorage`.
- Revisión de las dependencias declaradas (`pyproject.toml`, `web-demo/package.json`) y del archivo de bloqueo de Python (`uv.lock`): no hay controladores ni ORM de bases de datos.
- No hay archivos `.sql`, `.db`, `.sqlite` o `.csv`, ni esquemas o migraciones versionados.
- Revisión de las escrituras de datos: la única persistencia de conversaciones hecha por la aplicación es `localStorage`.

LiveKit y WebRTC transportan audio y datos en tiempo real; **no son una base de datos**.

## Dónde vive cada dato

| Dato | Dónde se gestiona | Duración | Código |
|---|---|---|---|
| Historial de conversaciones (texto) | `localStorage` del navegador, clave `alloxentric-demo-history-v1` | Hasta que el usuario lo borre o se eliminen los datos del navegador | `web-demo/lib/history.ts` |
| Contexto de la conversación en curso | Memoria del worker (`AgentSession` de LiveKit Agents) | La sesión activa | `src/alloxentric_real_time_agent/pipeline.py` |
| Sesión de acceso a la web | Token JWT firmado (HS256) en la cookie `__Host-alloxentric-demo` (`HttpOnly`, `Secure`, `SameSite=Strict`); no hay tabla de sesiones | Configurable; el ejemplo usa 1800 s | `web-demo/lib/server/session.ts` |
| Acceso a la sala de voz | Token de LiveKit emitido por el servidor, con el escenario elegido en los metadatos del despacho | Configurable; el ejemplo usa 300 s | `web-demo/lib/server/livekit.ts` |
| Métricas de latencia y uso | Log del worker, con contenido JSON; la aplicación no las guarda en un almacén de datos | Depende de dónde se capture el log | `src/alloxentric_real_time_agent/metrics.py` |
| Escenarios y guiones | Definidos en el código | Versionados con la aplicación | `src/alloxentric_real_time_agent/personas.py` y `web-demo/lib/personas.ts` |
| Configuración y secretos | Variables de entorno; solo se versionan plantillas `.env.example` | Según el entorno | `src/alloxentric_real_time_agent/config.py` y `web-demo/lib/server/config.ts` |

## Historial en el navegador

Cada registro contiene `id`, `personaId`, `startedAt` y una lista de mensajes (`id`, `role`, `text`, `timestamp`). Se conservan como máximo 30 conversaciones, 400 mensajes por conversación y 2000 caracteres por mensaje. El usuario puede descargar una conversación como `.txt` o borrar el historial. La aplicación no envía este historial a un servidor y no se comparte entre navegadores o dispositivos.

No requiere instalación, restauración ni configuración.

## Flujo de datos durante una conversación

```
Navegador (micrófono) → LiveKit → Worker del agente
Worker → STT (Google Chirp 3) → LLM (Gemini o DeepSeek) → TTS (ElevenLabs)
Worker → LiveKit → Navegador (audio y transcripción → localStorage)
```

La sesión del agente se inicia con `record=False` (`agent.py`), que desactiva la grabación de la sesión en LiveKit. El audio y el texto sí pasan por servicios externos; sus políticas de retención **no se auditaron**.

## Limitaciones

No hay persistencia en servidor: no existen historial centralizado, cuentas de usuario, agenda, CRM ni registro de operaciones. Los agendamientos, pagos o reclamos de los escenarios son simulaciones conversacionales.

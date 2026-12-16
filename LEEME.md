# Qué contiene esta carpeta

Un agente de IA completo (API + chat web), listo para subir a Git y desplegar en Railway.
Usa FastAPI (servidor), LangGraph/LangChain (agente) y Groq (modelo de lenguaje).

## Archivos de despliegue (lo que importa para la demo)

| Archivo | Qué hace |
|---|---|
| `Procfile` | Le dice a Railway cómo arrancar el servidor (`uvicorn main:app`). |
| `railway.toml` | Configuración de Railway: comando de inicio y `/health` como chequeo de que el servicio vive. |
| `requirements.txt` | Lista de librerías de Python que Railway instala al construir. |
| `.gitignore` | Archivos que Git no debe subir (`.env`, `.venv`, `__pycache__`). |
| `.env.example` | Plantilla de las variables de entorno. En Railway se cargan en el panel **Variables**. |
| `DEMO_TERMINAL.md` | Guía corta de los comandos de Git y Railway. |

## Código del agente

| Archivo | Qué hace |
|---|---|
| `main.py` | Punto de entrada: crea el servidor, registra las rutas y sirve la página de chat en `/`. |
| `s6_llm_factory.py` | Crea el modelo de lenguaje (Groq u Ollama) según las variables de entorno. |

### `routes/` — los endpoints de la API
| Archivo | Qué hace |
|---|---|
| `chat.py` | `POST /chat`: conversación con memoria por sesión. `DELETE`: borra la memoria. |
| `agent.py` | `POST /agent`: tareas específicas que necesitan más contexto. |
| `health.py` | `GET /health`: indica que el servicio está vivo (lo usa Railway). |

### `models/`
| Archivo | Qué hace |
|---|---|
| `schemas.py` | Define qué datos entran y salen de la API (validación y documentación en `/docs`). |

### `core/` — el cerebro del agente
| Archivo | Qué hace |
|---|---|
| `graph.py` | Coordinador (LangGraph): lee la pregunta y elige el camino: conversación, documentos, análisis o reporte. |
| `agent_core.py` | Arma el agente completo: memoria, herramientas, RAG y equipo de agentes. |
| `tools.py` | Herramientas: calculadora, fecha y hora, clima, búsqueda en documentos y análisis de ventas. |
| `rag.py` | Busca respuestas dentro de los documentos de `data/documentos/`. |
| `structured.py` | Formulario fijo (Pydantic) para que el reporte salga siempre con el mismo formato. |

## Otras carpetas
| Carpeta | Contenido |
|---|---|
| `frontend/index.html` | La página de chat que ve el usuario. |
| `data/documentos/` | 5 PDF y un CSV de ventas que el agente consulta. |

## Secretos
La clave `GROQ_API_KEY` nunca va en un archivo que se suba a Git. Se pone en el panel **Variables** de Railway.

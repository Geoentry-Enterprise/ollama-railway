# ollama-railway

Imagen Docker de [Ollama](https://ollama.com) con el modelo `llama3.2:1b` descargado durante el build.
Sirve como proveedor de IA para `geoentry-rest` (`AI_PROVIDER=ollama`).

## Requisitos de memoria
Un modelo de 1B necesita alrededor de **2 GB de RAM**. En los planes gratuitos de Railway el contenedor
suele morir por falta de memoria al cargarlo: el *build* termina bien y el fallo aparece al arrancar.

## Alternativas (sin alojar un modelo)
`geoentry-rest` también acepta cualquier API compatible con OpenAI (Groq, OpenRouter, Gemini…):

```
AI_PROVIDER=openai
AI_API_URL=https://api.groq.com/openai/v1/chat/completions
AI_API_KEY=...            # solo en las variables del servicio, nunca en git
AI_MODEL_NAME=llama-3.1-8b-instant
```
Es lo más estable si no tienes un servidor con RAM suficiente. Revisa los límites vigentes de cada proveedor.

## Uso con este Dockerfile
1. Servicio en Railway con **≥ 2 GB**, sin dominio público (red privada).
2. En el REST: `OLLAMA_URL=http://<servicio>.railway.internal:11434/api/generate` y `OLLAMA_MODEL_NAME=llama3.2:1b`.

## Limitaciones conocidas
- El `RUN nohup … ollama serve & sleep 5 && ollama pull …` es frágil: si el servidor tarda más de 5 s en
  arrancar, la descarga del modelo falla. Reintenta el build o aumenta la espera.
- `FROM ollama/ollama:latest` no fija versión: conviene fijar una etiqueta para builds reproducibles.
- Un modelo de 1B puede devolver JSON mal formado o IDs inventados; el REST valida la respuesta y descarta lo inválido.

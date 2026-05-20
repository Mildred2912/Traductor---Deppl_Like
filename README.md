🧠 Agente Inteligente Traductor (DeepL Like)
📌 Descripción

Este proyecto implementa un agente inteligente basado en modelos de lenguaje (LLM) capaz de realizar múltiples tareas relacionadas con el procesamiento de texto.

El sistema simula el funcionamiento de herramientas como DeepL, permitiendo:

🌍 Traducción automática de texto
✨ Mejora de redacción
🔎 Detección de idioma

El agente utiliza un modelo local ejecutado con Ollama, lo que permite trabajar sin depender de servicios externos.

🎯 Objetivo
Desarrollar un agente inteligente que:

Tome decisiones según la tarea solicitada
Procese lenguaje natural
Integre backend + interfaz gráfica
Sea modular y escalable

🧠 Arquitectura del Agente
El sistema está basado en un agente con múltiples habilidades:

🔹 Habilidades
| Tarea       | Descripción                 |
| ----------- | --------------------------- |
| `translate` | Traduce texto a otro idioma |
| `improve`   | Mejora redacción y claridad |
| `detect`    | Detecta el idioma del texto |

🔹 Router Inteligente
El método:
act(task_type, data)
Permite que el agente decida automáticamente qué acción ejecutar según la solicitud del usuario.

🏗️ Estructura del Proyecto
Traductor-Deepl-Like/
│
├── src/
│   └── deepl_like/
│       ├── __init__.py
│       ├── agent.py
│       ├── llm_model.py
│
├── ui/
│   └── app.py
│
├── main.py
├── requirements.txt
├── README.md
└── .gitignore

⚙️ Tecnologías Utilizadas
Python
FastAPI (Backend API)
Streamlit (Interfaz gráfica)
Ollama (LLM local)
Requests

🚀 Instalación y Ejecución
1️⃣ Crear entorno virtual
python -m venv venv
2️⃣ Activar entorno
venv\Scripts\activate
3️⃣ Instalar dependencias
pip install -r requirements.txt

▶️ Ejecución del Proyecto
🔹 Backend (FastAPI)
uvicorn main:app --reload
Acceder a:
🔹 Interfaz (Streamlit)
streamlit run ui/app.py

🤖 Funcionamiento del Modelo
El sistema utiliza:
Modelo: phi3
Servido mediante Ollama en:
http://localhost:11434

📡 Endpoint Principal
POST /translate
Ejemplo:
{
  "text": "Hola mundo"
}
Respuesta:
{
  "translation": "Hello world"
}

🧪 Ejemplo de Uso

El usuario escribe un texto en la interfaz y selecciona:
Traducir
Mejorar
Detectar idioma
El agente procesa la solicitud y devuelve el resultado en tiempo real.
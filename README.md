# 🚀 PolicyFlow Lite – Asistente de Políticas con RAG para Telegram

![License](https://img.shields.io/badge/license-MIT-green)
![n8n](https://img.shields.io/badge/n8n-workflow-orange)
![RAG](https://img.shields.io/badge/Arquitectura-RAG-blue)
![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-purple)
![Qdrant](https://img.shields.io/badge/VectorDB-Qdrant-red)
![MongoDB](https://img.shields.io/badge/Database-MongoDB-darkgreen)
![Telegram](https://img.shields.io/badge/Interface-Telegram-2CA5E0)
![Status](https://img.shields.io/badge/status-prototipo%20funcional-success)

---

## 🧾 Descripción

**PolicyFlow Lite** es un asistente inteligente basado en **RAG (Retrieval-Augmented Generation)** que permite consultar políticas internas empresariales mediante lenguaje natural desde Telegram.

El sistema indexa documentos de Recursos Humanos, recupera información semánticamente y genera respuestas estructuradas mostrando evidencia documental. Además, incorpora memoria conversacional persistente y respuestas garantizadas para consultas críticas.

---

## ✨ Características principales

- 💬 Consultas en lenguaje natural vía Telegram
- 🧠 Búsqueda semántica mediante RAG
- 📚 Respuestas con evidencia y fragmentos fuente
- 🗂 Memoria conversacional persistente (MongoDB)
- 🛟 Respuestas críticas garantizadas
- ⚙️ Automatización completa con n8n
- 📑 Respuestas estructuradas y consistentes

---

## 🏗 Arquitectura

Usuario (Telegram)
│
▼
Telegram Trigger (n8n)
│
▼
AI Agent
├── Qdrant (Vector Search)
├── MongoDB (Memoria)
└── System Prompt (Reglas + Fallback)
│
▼
Respuesta estructurada
│
▼
Telegram Bot


---

## 🧠 Funcionamiento

### 1️⃣ Indexación del documento

El flujo de entrenamiento realiza:

- División del texto en fragmentos:
  - **400 caracteres**
  - **120 caracteres de overlap**
- Generación de embeddings con Gemini
- Almacenamiento en Qdrant (`examenIA2-id`)

---

### 2️⃣ Procesamiento de consultas

Cuando un usuario envía un mensaje:

1. Telegram recibe el mensaje.
2. Se extraen datos del usuario (`nombre`, `chat.id`, `texto`).
3. Se recupera contexto desde Qdrant.
4. Se carga memoria conversacional desde MongoDB.
5. El AI Agent genera la respuesta final.

---

### 3️⃣ Respuesta estructurada

Cada respuesta incluye:

- ✅ Título  
- ✅ Descripción  
- ✅ Condiciones  
- ✅ Referencia  
- ✅ Fragmentos utilizados  

---

## 🛟 Fallback crítico

El sistema garantiza respuestas para preguntas esenciales incluso si falla el RAG:

- Política de **Trabajo Remoto**
- **Días de Permiso**
- **Ausencia Justificada**

---

## ⚙️ Parámetros clave

| Parámetro | Valor |
|---|---|
| Chunk size | 400 caracteres |
| Overlap | 120 caracteres |
| Modelo embeddings | `models/gemini-embedding-001` |
| Colección Qdrant | `examenIA2-id` |
| Recuperación | retrieve-as-tool |
| topK | 100 |
| Memoria | `pruebasn8n.history-n8n` |

---

## 🧰 Stack tecnológico

- **n8n** — Orquestación de workflows
- **Google Gemini** — Embeddings y generación
- **Qdrant** — Base vectorial
- **MongoDB** — Memoria conversacional
- **Telegram Bot API** — Interfaz de usuario
- **Arquitectura RAG**

---

## 📂 Estructura del proyecto

PolicyFlow-Lite/
│
├── Workflow/
│ └── IA2 PolicyFlow Lite.json
│
├── prompts/
│ └── scriptEntrenamiento.txt
│
├── docs/
│ └── politica.pdf
│
└── README.md


---

## 🚀 Instalación

### 1️⃣ Importar workflow en n8n

Workflow → Import → IA2 PolicyFlow Lite.json


---

### 2️⃣ Configurar credenciales

Configurar las siguientes integraciones:

- Google Gemini API
- Qdrant
- Telegram Bot API
- MongoDB

---

### 3️⃣ Indexar documento

1. Abrir trigger **docentrenador**
2. Subir archivo PDF o TXT
3. Ejecutar flujo de indexación

---

### 4️⃣ Activar el bot

- Activar trigger de Telegram
- Enviar preguntas al bot
- Recibir respuestas estructuradas automáticamente

---

## 🔄 Flujo de consulta

Mensaje Telegram
↓
telegramTrigger
↓
Extracción de campos
↓
AI Agent
├─ Recuperación Qdrant
└─ Memoria MongoDB
↓
Respuesta estructurada
↓
Mensaje Telegram


---

## ✅ Casos de uso

- Asistentes de RRHH
- Bases de conocimiento internas
- Bots corporativos
- Sistemas de cumplimiento normativo
- Prototipos SaaS con RAG

---

## 📌 Estado del proyecto

- ✅ Prototipo funcional
- ✅ Memoria persistente
- ✅ Recuperación semántica activa
- ✅ Respuestas críticas garantizadas
- ✅ Integración Telegram operativa

---

## 🔮 Mejoras futuras

- Panel web administrativo
- Multi-documento y multi-área
- Control de roles
- Métricas de uso
- Despliegue con Docker

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas:

1. Fork del repositorio
2. Crear rama feature
3. Abrir Pull Request

---

## 📄 Licencia

MIT License — libre uso y modificación.

---

## 👨‍💻 Autor

**Jorge Andrés Cristancho Olarte**  
Ingeniero Electrónico | Desarrollador de Software

---

## ⭐ Apoya el proyecto

Si este proyecto te resulta útil, considera darle una ⭐ al repositorio.
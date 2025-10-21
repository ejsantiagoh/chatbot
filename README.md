# 🤖 Chatbot de Análisis de Sentimientos con Gemini

Este proyecto implementa un **analizador de sentimientos interactivo** usando la API de **Google Gemini**.  
El chatbot interpreta mensajes en lenguaje natural y devuelve una clasificación emocional numérica (de `-1` a `1`), la cual se transforma en una respuesta visual con colores en la terminal.

---

## 🧠 Características principales

- Utiliza el modelo **Gemini 2.5 Flash** de Google.
- Analiza sentimientos y devuelve un valor numérico según el contexto del mensaje:
  - `-1` → Muy negativo  
  - `0` → Neutral  
  - `1` → Muy positivo
- Convierte el resultado en una etiqueta visual (por colores ANSI):
  - 🔴 Negativo  
  - 🟡 Neutral  
  - 🟢 Positivo
- Funciona de forma interactiva en consola, aceptando mensajes uno tras otro.

---

## ⚙️ Requisitos

- Python **3.11 o superior**
- Librerías:
  ```bash
  pip install google-generativeai python-dotenv

# 🔑 Configuración del entorno

- Crea un archivo .env en la raíz del proyecto:
GEMINI_API_KEY=tu_api_key_de_gemini

- Guarda la clave de tu cuenta de Google AI Studio.

- Asegúrate de no subir el archivo .env a ningún repositorio público.

# 🚀 Ejecución

Ejecuta el chatbot:
python chatbotGEMINI.py

Escribe cualquier mensaje:
Dígame algo: hoy fue un gran día
Positivo

Dígame algo: perdí mi trabajo
Muy Negativo

Para salir, presiona Ctrl + C o Ctrl + Z según tu sistema operativo

🧩 Estructura del código

- Sentimiento → Clase que define el nombre y color del sentimiento.

- AnalizadorDeSentimientos → Contiene los rangos de polaridad y devuelve el sentimiento correspondiente.

- model → Instancia del modelo de Gemini (gemini-2.5-flash).

- system_rol → Prompt que instruye al modelo para responder únicamente con valores numéricos.

# 🎨 Rango de clasificación

| Rango Numérico | Clasificación | Color ANSI |
| -------------- | ------------- | ---------- |
| -1.0 a -0.6    | Muy Negativo  | 🔴 (31)    |
| -0.6 a -0.3    | Negativo      | 🔴 (31)    |
| -0.3 a -0.1    | Algo Negativo | 🔴 (31)    |
| -0.1 a  0.1    | Neutral       | 🟡 (33)    |
| 0.1 a  0.4     | Algo Positivo | 🟢 (32)    |
| 0.4 a  0.9     | Positivo      | 🟢 (32)    |
| 0.9 a  1.0     | Muy Positivo  | 🟢 (32)    |

# ⚠️ Notas

- Los mensajes de advertencia como ALTS creds ignored son normales: indican que no estás ejecutando en Google Cloud y no afectan el funcionamiento.

Gemini debe devolver siempre un número. Si la respuesta no es numérica, se mostrará el mensaje:

Respuesta inválida del modelo: <texto>

# 📁 Estructura del proyecto
chatbotGEMINI/
│
├── chatbotGEMINI.py     # Script principal del chatbot
├── .env                 # Contiene la API key de Gemini
├── .gitignore           # Archivos ignorados
└── README.md            # Este archivo

# 🧑‍💻 Autor
- Eimer Jesús Santiago Hernández
- Desarrollador de software 
— Aprendiendo IA y modelos de lenguaje.

# 🏁 Licencia

- Este proyecto se distribuye bajo la licencia MIT, por lo que puedes usarlo, modificarlo y compartirlo libremente, siempre que cites al autor original.


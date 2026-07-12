Agente IA Generativa

Script en Python que se conecta con modelos LLM (OpenAI) para generar respuestas a partir de un prompt de sistema y un prompt de usuario. Sirve como base para experimentar con distintos modelos de OpenAI y comparar sus respuestas.

🚀 Descripción

Este proyecto configura un cliente de OpenAI para enviar mensajes con un rol de sistema y un rol de usuario, y obtener la respuesta generada por el modelo. Está pensado como punto de partida para prácticas y cursos de integración con LLMs.

📋 Requisitos previos


Python 3.9 o superior
Una cuenta de OpenAI con una API Key activa


⚙️ Instalación

1. Clona el repositorio

bashgit clone https://github.com/tu-usuario/agente-ai-generativa.git
cd agente-ai-generativa

2. Crea un entorno virtual (recomendado)

bashpython -m venv venv

Actívalo:


Windows (Git Bash / MINGW64):


bash  source venv/Scripts/activate


Linux / Mac:


bash  source venv/bin/activate

3. Instala las dependencias

bashpip install openai python-dotenv


Si más adelante descomentas las líneas de Anthropic o Google Generative AI, instala también:

bashpip install anthropic google-generativeai



4. Configura las variables de entorno

Crea un archivo .env en la raíz del proyecto (al mismo nivel que el script):

bashtouch .env

Agrega tu API Key dentro del archivo .env:

OPENAI_API_KEY=tu_api_key_aqui

⚠️ Importante: nunca subas el archivo .env a GitHub. Asegúrate de tener un .gitignore con esta línea:

.env

▶️ Uso

Ejecuta el script:

bashpython agente.py

Si todo está bien configurado, verás en consola:

es hora de programar con chatgpt

seguido de la respuesta generada por el modelo.

🧠 ¿Qué hace el script?


Carga las variables de entorno desde .env usando python-dotenv.
Verifica que la API Key de OpenAI esté disponible.
Inicializa el cliente de OpenAI.
Define un mensaje de sistema (system_message) que le da contexto al modelo sobre su rol.
Define un prompt de usuario (user_prompt) con la solicitud específica.
Envía ambos mensajes al modelo y muestra la respuesta generada.


📁 Estructura del proyecto

agente-ai-generativa/
│
├── agente.py        # Script principal
├── .env              # Variables de entorno (no se sube a GitHub)
├── .gitignore
└── README.md

🔒 Notas de seguridad


No compartas ni subas tu OPENAI_API_KEY a ningún repositorio público.
Revisa siempre tu archivo .gitignore antes de hacer git add ..


🛠️ Próximas mejoras


Integrar soporte para Anthropic (Claude) y Google Generative AI (actualmente comentado en el código).
Agregar manejo de errores para llamadas fallidas a la API.
Parametrizar el modelo y la temperatura desde variables de entorno o argumentos de línea de comandos.


📄 Licencia

Este proyecto es de uso libre para fines educativos.

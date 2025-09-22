instagram-bot/
│── main.py                      # Punto de entrada principal del bot
│── .env                         # Variables de entorno (usuario, pass, API keys)
│── requirements.txt              # Dependencias (selenium, openai, python-dotenv, etc.)
│
├── core/                         # Funciones principales de la lógica del bot
│   ├── auth.py                   # Login y configuración de sesión
│   ├── posts.py                  # Publicaciones programadas (posts, historias)
│   ├── comments.py               # Manejo de comentarios (leer, responder)
│   ├── dms.py                    # Respuestas automáticas en mensajes directos
│   ├── monitor.py                # Monitoreo de métricas y actividad
│   └── utils.py                  # Funciones comunes (logs, sleeps, validaciones)
│
├── ai/                           # Inteligencia artificial
│   └── responder.py              # Generador de respuestas con IA (OpenAI u otro modelo)
│
├── drivers/                      # Configuración del navegador
│   └── browser.py                # Inicialización de Selenium WebDriver
│
└── logs/                         # Carpeta para registros del bot
    ├── activity.log              # Registro de actividad general
    └── errors.log                # Registro de errores

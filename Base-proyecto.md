## Estructura de carpetas del proyecto

```{pseudo}
instagram-bot/
│── main.py               # Punto de entrada del bot
│── .env                  # Variables de entorno (credenciales, API keys)
│── requirements.txt       # Dependencias del proyecto
│
├── core/                 # Lógica principal del bot
│   ├── auth.py           # Autenticación y login
│   ├── posts.py          # Publicaciones programadas
│   ├── comments.py       # Manejo de comentarios
│   ├── dms.py            # Respuestas a mensajes directos
│   ├── monitor.py        # Monitoreo de métricas
│   └── utils.py          # Utilidades y soporte
│
├── ai/                   # Inteligencia artificial
│   └── responder.py      # Generador de respuestas con IA
│
├── drivers/              # Configuración del navegador
│   └── browser.py        # Inicialización de Selenium WebDriver
│
└── logs/                 # Registros del bot
    ├── activity.log      # Log de actividad general
    └── errors.log        # Log de errores
```
----

# Para hacer un chatbot
<img width="518" height="617" alt="Captura de pantalla 2025-09-23 180641" src="https://github.com/user-attachments/assets/573706dd-42e4-4680-9e7a-1534d06a7318" />


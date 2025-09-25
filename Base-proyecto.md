## Estructura de carpetas del proyecto

```{pseudo}
instagram-bot/
│── main.py                  # Punto de entrada, inicia Flask y webhook
│── .env                     # Credenciales (tokens, app secret, verify token)
│── requirements.txt
│
├── core/
│   ├── auth.py              # Manejo de tokens y autenticación con Meta
│   ├── posts.py             # Publicaciones programadas con Graph API
│   ├── comments.py          # Manejo de comentarios automáticos
│   ├── dms.py               # Respuesta automática a mensajes directos
│   ├── monitor.py           # Monitoreo de métricas (Insights)
│   ├── utils.py             # Funciones de soporte
│   └── webhook.py           # Punto de entrada para Webhooks (Flask)
│
├── ai/
│   └── responder.py         # Generador de respuestas con IA (opcional)
│
└── logs/
    ├── activity.log         # Registro de actividad
    └── errors.log           # Registro de errores

```
----





# 📸 Instagram Bot Community Manager

Este proyecto es un **bot de Instagram** hecho con **Django** que funciona como **community manager automatizado**, con las siguientes funciones principales:

- ✅ **Automatización**
  - Publicación programada de posts e historias.
  - Reacciones automáticas a comentarios.
  - Respuesta automática a mensajes directos (DMs).

- 📊 **Monitoreo**
  - Seguimiento de métricas de interacción (likes, comentarios, compartidos).
  - Seguimiento de seguidores ganados/perdidos.
  - Reportes en un dashboard web.

---

## 📂 Estructura del proyecto

```plaintext
instagram_bot/                
│── manage.py                 ← Comandos Django
│── requirements.txt          ← Dependencias
│── .env                      ← Variables sensibles (tokens, claves)
│── db.sqlite3                ← Base de datos local
│
│── instagram_bot/            ← Configuración global del proyecto
│   ├── settings.py           ← Configuración (DB, API, apps)
│   ├── urls.py               ← Rutas principales
│   ├── asgi.py / wsgi.py     ← Despliegue
│
│── automation/               ← Automatización (acciones)
│   ├── models.py             ← Modelos: posts programados, auto-replies
│   ├── views.py              ← Endpoints para automatización
│   ├── services.py           ← Conexión con Instagram Graph API
│   └── urls.py               ← Rutas propias de automatización
│
│── monitoring/               ← Monitoreo (métricas)
│   ├── models.py             ← Modelos: métricas, followers, DMs
│   ├── views.py              ← Endpoints de métricas
│   ├── services.py           ← Lógica para consultar métricas en API
│   └── urls.py               ← Rutas propias de monitoreo
│
│── templates/                ← Interfaz web
│   ├── base.html             ← Plantilla base del dashboard
│   └── chat.html             ← Ejemplo (historial/respuestas)
│
└── static/                   ← Archivos estáticos
    └── css/style.css         ← Estilos del dashboard


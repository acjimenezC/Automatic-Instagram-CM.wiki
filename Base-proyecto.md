## Estructura de carpetas del proyecto

```{pseudo}
instagram_bot/                
│── manage.py
│── requirements.txt
│── instagram_bot/            
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
│── automation/               # Automatización con Graph API
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── services.py           # Aquí usas requests a la API de Instagram
│
│── monitoring/               # Monitoreo de métricas
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── services.py
│
│── templates/                
│   └── base.html
│
│── static/                   
│   └── css/
│       └── style.css


```
----
```{pseudo}
instagram_bot/                          ← Proyecto Django
│
├── manage.py                           ← Comandos Django
├── requirements.txt                    ← Dependencias
│
├── instagram_bot/                      ← Configuración global
│   ├── settings.py   → Configuración del proyecto
│   ├── urls.py       → Rutas principales
│   ├── asgi.py       → Despliegue tiempo real
│   └── wsgi.py       → Despliegue tradicional
│
├── automation/                         ← Automatización (acciones)
│   ├── models.py     → Posts programados, reglas auto-reply
│   ├── views.py      → Endpoints web para automatizar
│   ├── services.py   → Conexión a Instagram Graph API
│   └── urls.py       → Rutas de automatización
│
├── monitoring/                         ← Monitoreo (métricas)
│   ├── models.py     → Métricas de engagement y DMs
│   ├── views.py      → Dashboard/reportes
│   ├── services.py   → Trae estadísticas desde API
│   └── urls.py       → Rutas de monitoreo
│
├── templates/                          ← Interfaz web
│   └── base.html     → Plantilla base del dashboard
│
└── static/                             ← Recursos estáticos
    └── css/style.css → Estilos del dashboard

```



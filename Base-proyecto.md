## Estructura de carpetas del proyecto

```{pseudo}
instagram_bot/                # Proyecto Django
│── manage.py
│── instagram_bot/            # Configuración del proyecto
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
│── automation/               # App 1: Lógica del bot (automatización con Selenium)
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── tasks.py              # Publicaciones programadas, DM automáticos, comentarios
│   └── selenium_driver.py    # Configuración Selenium
│
│── monitoring/               # App 2: Monitoreo y estadísticas de la cuenta
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py             # Guarda actividad, métricas
│   ├── views.py
│   ├── urls.py
│   └── services.py           # Lógica de análisis y métricas
│
│── templates/                # Plantillas HTML si decides hacer panel admin
│── static/                   # Archivos estáticos (CSS, JS)
│── requirements.txt          # Dependencias

```
----





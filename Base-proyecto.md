# 📸 Instagram Bot Loomy Community Manager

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
instagram_bot_loomy               
│── manage.py                 ← Comandos Django
│── requirements.txt          ← Dependencias
│── .env                      ← Variables sensibles (tokens, claves)
│── db.sqlite3                ← Base de datos local
│
│── instagram_loomy           ← Configuración global del proyecto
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

```



# 📌 Estructura del Proyecto

El proyecto sigue la arquitectura de **Django**, separando las responsabilidades en diferentes directorios y archivos para mantener el código modular y escalable.

## 📂 Archivos y Carpetas Principales

### 1. `manage.py`
- Script principal para interactuar con el proyecto.
- Permite correr el servidor, hacer migraciones y ejecutar comandos administrativos de Django.

---

### 2. 📂 `instagram_loomy` (configuración del proyecto)
Contiene la configuración global del proyecto Django.

- **`__init__.py`** → Marca la carpeta como un módulo de Python.  
- **`settings.py`** → Configuración global (base de datos, apps instaladas, middlewares, templates, variables de entorno cargadas desde `.env`).  
- **`urls.py`** → Define las rutas principales del proyecto, redirigiendo a las apps.  
- **`wsgi.py`** → Configuración para despliegue en servidores WSGI (ej: Gunicorn).  
- **`asgi.py`** → Configuración para despliegue en servidores ASGI (ej: para WebSockets).  

---

### 3. 📂 `automation` (lógica de automatización del bot)
Aquí vive la lógica del **bot de Instagram**.

- **`__init__.py`** → Inicializa el módulo.  
- **`admin.py`** → Registra modelos en el panel de administración de Django.  
- **`apps.py`** → Configuración de la aplicación en Django.  
- **`models.py`** → Define las tablas de la base de datos relacionadas con el bot (ej: usuarios, logs de mensajes, interacciones).  
- **`services.py`** → Contiene la lógica principal del bot (ej: conectarse con la API de Instagram, responder comentarios/mensajes).  
- **`urls.py`** → Define las rutas específicas de esta aplicación.  
- **`views.py`** → Controladores que procesan solicitudes HTTP y llaman a `services.py` para ejecutar la lógica.  

---

### 4. 📂 `monitoring`
Podría manejar métricas, logs o dashboards para ver la actividad del bot.

---

### 5. 📂 `templates`
Contiene las **vistas HTML** que renderiza Django.

- **`base.html`** → Plantilla base (estructura principal: header, footer, estilos).  
- **`chat.html`** → Vista específica para mostrar el chat o interacciones del bot.  

---

### 6. 📂 `static`
Carpeta para archivos estáticos (CSS, JS, imágenes).  

---

### 7. Archivos adicionales
- **`.env`** → Archivo oculto con variables de entorno (API keys, secretos, credenciales).  
- **`db.sqlite3`** → Base de datos por defecto en Django.  
- **`requirements.txt`** → Lista de dependencias del proyecto (Django, librerías de la API de Instagram, etc).  

---

# 🔄 Flujo de la Lógica

1. **Usuario** interactúa con el bot (ejemplo: deja un comentario en Instagram).  
2. **`services.py`** en `automation` procesa la acción (ej: buscar comentario, responder).  
3. Si es necesario guardar información → **`models.py`** la almacena en la base de datos.  
4. El sistema puede mostrar métricas en **`monitoring`**.  
5. Para vistas web:
   - Django busca las rutas en **`urls.py`** (del proyecto y de la app).  
   - Llama a la función correspondiente en **`views.py`**.  
   - Renderiza un HTML de **`templates/`**.  
6. **Configuración global** (credenciales, base de datos, rutas de estáticos) está en `settings.py`, que usa variables del **`.env`**.  

---

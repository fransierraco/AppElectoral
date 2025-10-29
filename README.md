🗳️ Software de Preconteo Electoral

Sistema web diseñado para el registro, verificación y consolidación de resultados electorales durante la fase de preconteo.
Permite la carga de actas, validación de datos, control de mesas y reportes en tiempo real, garantizando transparencia y trazabilidad en cada etapa del proceso electoral.

🚀 Tecnologías principales

Vue 3 (Composition API + Script Setup)

Vite (Entorno de desarrollo rápido y optimizado)

Pinia (Gestión de estado reactiva)

Axios (Conexión con el backend vía API REST)

Vue Router 4 (Navegación SPA)

Tailwind CSS o Bootstrap 5 (según configuración del proyecto)

ESLint + Prettier (Estandarización de código)

🧩 Arquitectura funcional

Frontend (este proyecto):

Interfaz web para la digitación de votos y validación por jurados.

Panel de control para administradores y veedores.

Reportes de avance y validaciones cruzadas.

Backend (API REST):

Procesamiento de datos y consolidación de resultados.

Gestión de usuarios, roles y sesiones.

Registro de logs y auditorías.

💻 Requisitos previos

Node.js v18+

npm v9+ o yarn v1.22+

VS Code con extensión oficial Vue (Volar)

(Desactiva Vetur para evitar conflictos.)
⚙️ Instalación y configuración

Clonar el repositorio:

git clone https://github.com/usuario/preconteo-electoral.git
cd preconteo-electoral


Instalar dependencias:

npm install


Crear el archivo de entorno:

cp .env.example .env


Edita las variables del entorno según la URL del backend o configuración del servidor:

VITE_API_URL=https://api.preconteo.gov/api
VITE_APP_NAME="Preconteo Electoral"


Ejecutar en modo desarrollo:

npm run dev


Compilar para producción:

npm run build


Servir el proyecto compilado (opcional):

npm run preview

🧠 Estructura del proyecto
preconteo-electoral/
├── public/              # Recursos estáticos
├── src/
│   ├── assets/          # Imágenes, íconos, etc.
│   ├── components/      # Componentes reutilizables
│   ├── layouts/         # Estructuras generales (navbar, sidebar)
│   ├── pages/           # Vistas del sistema (Login, Dashboard, Resultados)
│   ├── router/          # Definición de rutas
│   ├── stores/          # Pinia (estado global)
│   ├── services/        # Conexión API (Axios)
│   ├── utils/           # Funciones auxiliares
│   ├── App.vue
│   └── main.js
├── .env.example
├── package.json
├── vite.config.js
└── README.md

🔐 Roles y accesos
Rol	Función principal
Administrador Electoral	Gestión de usuarios y supervisión general.
Digitador de Mesa	Registro de resultados de votación.
Auditor / Veedor	Validación y monitoreo en tiempo real.
Soporte Técnico	Mantenimiento y control de calidad.
🧾 Scripts útiles
Comando	Descripción
npm run dev	Compila y recarga en caliente para desarrollo.
npm run build	Genera la versión optimizada para producción.
npm run preview	Inicia un servidor local para revisar el build.
npm run lint	Ejecuta análisis de estilo y formato de código.
🧰 Herramientas recomendadas

Vue Devtools

Postman
 o Insomnia
 para probar el backend.

GitHub Projects
 o Trello
 para gestión ágil.

📊 Estado del proyecto

🧱 Versión actual: 1.0.0
🧩 Fase: Implementación y pruebas funcionales
🔄 Próximos hitos:

Módulo de validación cruzada

Panel de resultados gráficos

Exportación de reportes en PDF y Excel

👥 Créditos

Desarrollado por:
Equipo de Innovación Electoral 🇨🇴
Líder Técnico: Francisco Sierra
Framework: Vue 3 + Vite
Año: 2025
ILLUMINATTE – Sistema de Punto de Venta para Componentes Electrónicos

Proyecto Desarrollo Web Profesional – Ingeniería en Desarrollo y Gestión de Software
Universidad Tecnológica de Durango
Grupo: 9° "A"
Docente: Ing. Pedro Said Vara Chacón
Integrantes: González Espino Marco Antonio, Rivas García Gregorio, Rosales García Matías Manuel, Walkup Nevárez Cristopher Fano

Repositorio: https://github.com/VedicInvader/proyecto-dwp
Aplicación desplegada: https://illuminatte.freedev.app/
📋 Descripción del proyecto

ILLUMINATTE es una aplicación web integral para la gestión de un punto de venta de componentes electrónicos. Permite administrar autenticación de usuarios, catálogo de componentes, inventario, clientes, ventas y reportes. Está construida con una arquitectura de microservicios usando Spring Boot, MySQL, RabbitMQ y un frontend en JavaScript y CSS. Incluye autenticación con JWT, validación de datos, Dockerización completa, pruebas automatizadas, pipeline CI/CD y despliegue en la nube.
✨ Características principales

    Autenticación y autorización con JWT.

    Registro de usuarios administradores.

    CRUD de componentes electrónicos y tipos de componentes.

    Búsqueda de componentes por valor, nombre y encapsulado.

    Gestión de inventario: existencias, stock mínimo y descuento automático al vender.

    Registro de clientes.

    Procesamiento de ventas con detalle de productos.

    Generación de reportes de ventas.

    Frontend responsivo con tema claro/oscuro.

    API Gateway como punto único de entrada.

    Integración con API externa (especificar cuál).

    Comunicación asíncrona entre microservicios mediante RabbitMQ.

🏗️ Arquitectura

El sistema sigue una arquitectura de microservicios. El frontend se comunica únicamente con el API Gateway, que redirige cada solicitud al microservicio correspondiente. Los servicios comparten una base de datos MySQL y se comunican mediante REST y RabbitMQ.
text

Frontend (JavaScript + CSS)
        │
        ▼
   API Gateway (Spring Boot)
        │
        ├── auth-service (8081)
        ├── catalog-service (8082)
        ├── inventory-service (8083)
        ├── sales-service (8084)
        ├── customers-service (8085)
        └── reports-service (8086)
        │
        ▼
   MySQL + RabbitMQ

Diagrama de arquitectura: [Enlace al diagrama o imagen en el repositorio]

Justificación de la arquitectura: [Enlace a la sección del documento de Drive o resumen breve]
🛠️ Tecnologías utilizadas
Capa	Tecnología
Frontend	HTML5, CSS3, JavaScript (Vanilla)
Backend	Java 17, Spring Boot, Spring Security, Spring Data JPA
API Gateway	Spring Cloud Gateway
Base de datos	MySQL 8
Mensajería	RabbitMQ
Autenticación	JWT (JSON Web Tokens)
Contenedores	Docker, Docker Compose
CI/CD	GitHub Actions
Despliegue	Freedev (frontend y backend)
📁 Estructura del repositorio
text

proyecto-dwp/
├── iluminatte/
│   ├── frontend/
│   │   ├── img/
│   │   ├── js/
│   │   ├── index.html
│   │   └── styles.css
│   └── microservices/
│       ├── api-gateway/
│       ├── auth-service/
│       ├── catalog-service/
│       ├── inventory-service/
│       ├── sales-service/
│       ├── customers-service/
│       ├── reports-service/
│       └── docker-compose.yml
├── .env.example
├── endpoints.txt
└── README.md

🚀 Cómo ejecutar el proyecto
Requisitos previos

    Docker y Docker Compose instalados.

    Git.

    (Opcional) Java 17 y Maven si se ejecutan los servicios sin Docker.

1. Clonar el repositorio
bash

git clone https://github.com/VedicInvader/proyecto-dwp.git
cd proyecto-dwp

2. Configurar variables de entorno

Copia el archivo de ejemplo y edita los valores:
bash

cp .env.example .env

Variables requeridas:
Variable	Descripción
JWT_SECRET	Clave secreta para firmar los tokens JWT
DB_USERNAME	Usuario de MySQL
DB_PASSWORD	Contraseña de MySQL
3. Levantar la aplicación con Docker Compose
bash

cd iluminatte/microservices
docker compose up --build

Esto levanta:

    RabbitMQ en localhost:5672 (consola en localhost:15672).

    API Gateway en localhost:8080.

    Microservicios en los puertos 8081 a 8086.

    Base de datos MySQL (debes tenerla corriendo en 172.17.0.1:3306 o ajustar la URL en docker-compose.yml).

4. Abrir el frontend

Abre iluminatte/frontend/index.html en tu navegador o sírvelo con un servidor local:
bash

cd iluminatte/frontend
python -m http.server 3000

Luego visita http://localhost:3000.
5. Acceder a la aplicación desplegada

URL de producción: https://illuminatte.freedev.app/
🔐 Seguridad implementada

    Autenticación con JWT: Los endpoints protegidos requieren el header Authorization: Bearer <token>.

    Contraseñas hasheadas: Se utiliza BCrypt para almacenar contraseñas.

    Validación de datos: DTOs con Bean Validation en los microservicios.

    Variables sensibles: JWT_SECRET, DB_USERNAME y DB_PASSWORD se gestionan mediante variables de entorno (.env), nunca en el código.

    HTTPS: El despliegue en Freedev utiliza HTTPS.

    Roles: [Especificar si hay roles adicionales, por ejemplo, ADMIN].

Evidencias de seguridad: [Enlace a capturas en el documento de Drive]
📡 Endpoints principales de la API

La documentación completa de endpoints está en endpoints.txt. Los principales son:
Método	Endpoint	Servicio	Función
POST	/auth/register	auth-service	Registrar usuario
POST	/auth/login	auth-service	Iniciar sesión
GET	/componentes	catalog-service	Listar componentes
POST	/ventas	sales-service	Registrar venta
GET	/inventario	inventory-service	Consultar inventario
GET	/clientes	customers-service	Listar clientes
GET	/reports/ventas	reports-service	Reporte de ventas

Colección de Postman: [Enlace a la colección o capturas]

Swagger/OpenAPI: [Enlace si está disponible]
🧪 Pruebas automatizadas

El proyecto incluye pruebas unitarias y de integración con JUnit 5 y Spring Boot Test (o Mockito). Para ejecutarlas:
bash

cd iluminatte/microservices
mvn test

Evidencia de ejecución: [Captura de mvn test en el documento de Drive o carpeta /docs/evidencias/]
🔄 Pipeline CI/CD

El repositorio utiliza GitHub Actions para ejecutar automáticamente las pruebas en cada push a las ramas main y develop.

Archivo de workflow: .github/workflows/ci.yml
Estado del pipeline: [Badge de GitHub Actions o captura]
🌐 Despliegue

    Frontend: Desplegado en Freedev.

    Backend/API Gateway: Desplegado en [Freedev / otro servicio].

    Base de datos: MySQL gestionada en el entorno de producción.

    Variables de entorno: Configuradas en el panel de Freedev (no expuestas en el repositorio).

Evidencias de despliegue: [Capturas en el documento de Drive]
📖 Manual de usuario breve

    Iniciar sesión: Ingresa con tu usuario y contraseña en la pantalla de login.

    Dashboard: Visualiza un resumen general del sistema.

    Productos: Administra el catálogo de componentes electrónicos.

    Inventario: Consulta existencias y stock mínimo; el sistema descuenta automáticamente al vender.

    Clientes: Registra y consulta clientes.

    Ventas: Registra una venta seleccionando cliente, método de pago y componentes.

    Reportes: Consulta el historial y resumen de ventas.

    Cerrar sesión: Usa el botón de logout en la barra de navegación.

Manual de usuario completo: [Enlace al documento de Drive o PDF]
📚 Documentación adicional

    Plan de desarrollo y arquitectura: [Enlace al documento de Drive]

    Manual de instalación: [Enlace al documento de Drive]

    Evidencias de pruebas y despliegue: [Enlace a la carpeta /docs/evidencias/ o al documento de Drive]

    Repositorio: https://github.com/VedicInvader/proyecto-dwp

🤝 Contribución

    Crea una rama desde develop: git checkout -b feature/nueva-funcionalidad.

    Realiza tus cambios y haz commit: git commit -m "Agrega nueva funcionalidad".

    Sube la rama: git push origin feature/nueva-funcionalidad.

    Abre un Pull Request hacia develop.

📄 Licencia

Proyecto académico desarrollado para la Universidad Tecnológica de Durango. Uso educativo.
📞 Contacto

Para dudas o aclaraciones sobre el proyecto, contactar al equipo en: [correo o usuario de GitHub].
text


---

## Observaciones para que el README quede completo

Este README cubre lo que el profesor pidió, pero para que sea 100% funcional como evidencia, asegúrate de:

1. **Reemplazar los enlaces entre corchetes** `[...]` con los enlaces reales a tu documento de Drive, capturas o carpetas del repositorio.
2. **Agregar capturas de pantalla** del frontend, de Postman, de la base de datos y de Docker en una carpeta `/docs/evidencias/` y enlazarlas.
3. **Incluir el archivo `.github/workflows/ci.yml`** si ya tienes el pipeline configurado.
4. **Agregar una sección de integración con API externa** si ya la implementaron (por ejemplo, tipo de cambio, correo, etc.).
5. **Verificar que las URLs de despliegue** (frontend y backend) estén correctas y funcionando.

Con este README, el repositorio deja de ser solo código y se convierte en una **carta de presentación completa** del proyecto, alineada con todos los requerimientos del tercer parcial.

# Trading Project

Proyecto desarrollado durante un Bootcamp de .NET con el objetivo de construir, paso a paso, una aplicación de trading aplicando arquitectura limpia, patrones de diseño y buenas prácticas habituales en aplicaciones backend y web.

La solución permite consultar y mantener información de acciones, persistirla en una base de datos y exponerla mediante una API. Además, incluye un cliente web desde el que el usuario puede consultar e interactuar con esos datos.

El proyecto comenzó como un ejercicio sencillo de consola en el que se creaba manualmente una acción ficticia. A medida que avanzó la formación, se fueron incorporando nuevas capas, patrones, herramientas de infraestructura, seguridad, persistencia, observabilidad y despliegue con Docker.

> **Objetivo principal:** utilizar una aplicación de trading como caso práctico para aprender a diseñar una solución .NET modular, mantenible y preparada para crecer.

---

## ¿Qué incluye la solución?

La solución está formada principalmente por dos aplicaciones:

### `Trading.Web.Api`

API encargada de:

- Obtener y mantener actualizados los datos de las acciones.
- Persistir la información en MySQL.
- Exponer endpoints REST para el cliente.
- Aplicar validaciones, mapeos y manejo global de errores.
- Ejecutar health checks sobre los servicios utilizados.
- Centralizar el acceso a datos mediante Repository y Unit of Work.

### `Trading.App.Client`

Aplicación ASP.NET Core MVC encargada de:

- Mostrar al usuario la información obtenida desde la API.
- Consumir los endpoints de `Trading.Web.Api`.
- Presentar listados paginados y vistas Razor.
- Actuar como interfaz de usuario de la solución.

### Flujo general

```text
Usuario
  ↓
Trading.App.Client (MVC)
  ↓ HTTP
Trading.Web.Api
  ↓
Application / Domain
  ↓
Repositories + Unit of Work
  ↓
MySQL
```

---

## Arquitectura

El proyecto utiliza una arquitectura por capas inspirada en **Domain-Driven Design (DDD)** y separación de responsabilidades.

La idea principal es que la lógica de negocio permanezca desacoplada de detalles externos como la base de datos, la API, el logging o los mecanismos de comunicación.

De forma simplificada:

- **Domain**: entidades, reglas de negocio, eventos e interfaces del dominio.
- **Application**: casos de uso, servicios de aplicación, DTOs, mapeos y coordinación de operaciones.
- **Infrastructure**: persistencia, repositorios, Unit of Work, servicios externos y componentes transversales.
- **Presentation / API**: controladores, endpoints y entrada/salida HTTP.

<img style="padding:10px" src="./Docs/architecture.png" alt="Arquitectura del proyecto" width="600"/>

### Repository + Unit of Work

El acceso a datos se abstrae mediante repositorios y un Unit of Work para coordinar operaciones y transacciones sobre un mismo contexto.

<img style="padding:10px" src="./Docs/custom-repo-versus-db-context.png" alt="Repository y Unit of Work" width="700"/>

---

## Tech Stack

### `Trading.Web.Api`

- ASP.NET Core 5.0
- ASP.NET Web API
- Entity Framework Core
- MySQL
- AutoMapper
- Swagger / OpenAPI
- FluentValidation
- HttpClient
- LINQ
- Health Checks
- Docker / Docker Compose

### Patrones y principios utilizados

- Repository Pattern
- Unit of Work
- Dependency Injection
- Middleware
- Singleton
- Scoped / Transient lifetimes
- Separación por capas
- Principios SOLID

### Seguridad y robustez

- CORS
- Protección frente a XSS
- Eliminación de headers innecesarios
- Validación con FluentValidation
- Manejo global de excepciones
- Response wrapper

### `Trading.App.Client`

- ASP.NET Core 5.0
- ASP.NET Core MVC
- Razor Views
- AutoMapper
- Serilog
- LINQ
- Paginación
- Docker / Docker Compose

---

## Requisitos previos

Para ejecutar el proyecto en local se necesita:

- Visual Studio 2022 con soporte para .NET 5.0.
- MySQL Workbench 8.0.
- Docker Desktop.
- Una instancia o base de datos MySQL accesible desde la aplicación.

> Parte de la configuración y del stack pertenece al contexto original del Bootcamp, por lo que algunos servicios externos o versiones pueden requerir adaptación si se ejecuta el proyecto actualmente.

---

## Instalación

Se recomienda configurar primero la API para que el cliente pueda disponer de los datos necesarios.

1. Configurar la API siguiendo [`Trading.Web.Api/README.md`](/TradingApp/README.md).
2. Configurar el cliente siguiendo [`Trading.Web.Api.Client/README.md`](/TradingAppClient/README.md).
3. Revisar las cadenas de conexión y variables de configuración.
4. Levantar la solución con Docker Compose.

---

## Configuración de MySQL

Crear una conexión a MySQL y actualizar la configuración correspondiente en `appsettings.json`.

Ejemplo de cadena de conexión:

```text
Server=(servidor);Database=(base_de_datos);uid=(usuario);Password=(contraseña)
```

Los valores utilizados en MySQL, `docker-compose.yml` y `appsettings.json` deben ser coherentes entre sí.

<img style="padding:10px" src="./Docs/7.jpg" alt="Configuración de MySQL" width="600"/>

---

## Ejecución con Docker Compose

Desde el directorio en el que se encuentra `docker-compose.yml`:

```bash
docker-compose build
docker-compose up
```

Docker levantará los contenedores de la solución y sus dependencias.

<img style="padding:10px" src="./Docs/2.jpg" alt="Contenedores Docker" width="600"/>

### Servicios locales

| Servicio | URL |
|---|---|
| Cliente MVC | `http://localhost:7001` |
| Swagger / Web API | `http://localhost:7000/swagger/index.html` |
| Health Checks | `http://localhost:7000/dashboard` |

<img style="padding:10px" src="./Docs/8.jpg" alt="Health checks" width="1000"/>

---

## Roadmap / TODO

### Pendiente

- [ ] **Microservices + API Gateway** — separar responsabilidades en servicios independientes, definir contratos, comunicación, despliegue y routing centralizado.
- [ ] **Authentication API with CQRS** — incorporar autenticación/autorización y separar comandos/consultas, incluyendo handlers, validaciones y seguridad.
- [ ] **RabbitMQ** — integrar mensajería asíncrona, productores, consumidores, configuración, reintentos y manejo de errores.
- [ ] **Task scheduling & Queues** — ejecutar trabajos en segundo plano y coordinar tareas programadas o diferidas.
- [ ] **Unit Testing** — crear una estrategia de pruebas para dominio, aplicación, repositorios y controladores, incluyendo mocks y casos límite.
- [ ] **File storage: Upload/Download** — gestionar subida, descarga, validación, almacenamiento y seguridad de archivos.
- [ ] **Logging** — definir logging estructurado, niveles, correlación y trazabilidad entre capas.
- [ ] **Serilog + Gmail** — completar la integración de Serilog con notificaciones o envío de logs por correo.
- [ ] **Environment variables** — mover secretos y valores dependientes del entorno fuera del código/configuración estática.
- [ ] **API Versioning** — aplicar versionado de endpoints de forma consistente en runtime y mantener compatibilidad entre versiones.

### Implementado

- [x] Transaction / Unit of Work
- [x] Validation / FluentValidation
- [x] Response wrapper
- [x] XSS protection
- [x] Async / Await
- [x] REST
- [x] Mapping / AutoMapper
- [x] Remove headers
- [x] API Specification / Swagger
- [x] Middleware
- [x] CORS
- [x] Pagination
- [x] Error handling / Global exception handling
- [x] Health Checks
- [x] Common helpers and constants
- [x] Docker
- [x] Scoped over Transient where appropriate
- [x] Use of `abstract` where appropriate
- [x] Use of `IQueryable`, `IEnumerable` and `IList` interfaces
- [x] Migrations / Scaffold
- [x] API Versioning with Swagger
- [x] Kestrel
- [x] Bulk Insert / Bulk Update

---

## Capturas y documentación visual

El repositorio incluye diagramas y capturas que muestran:

- Dependencias entre proyectos.
- Arquitectura por capas.
- Flujo de comandos y eventos.
- Uso de Repository y Unit of Work.
- Contenedores Docker.
- Swagger.
- Health Checks.

Estas imágenes se encuentran en la carpeta `Docs`.

---

## Referencias

- [.NET Framework](https://docs.microsoft.com/es-es/dotnet/framework/get-started/)
- [Dependency Injection en ASP.NET Core](https://docs.microsoft.com/es-es/aspnet/core/fundamentals/dependency-injection?view=aspnetcore-6.0)
- [Middleware en ASP.NET Core](https://docs.microsoft.com/es-es/aspnet/core/fundamentals/middleware/?view=aspnetcore-6.0)
- [Configuración en ASP.NET Core](https://docs.microsoft.com/es-es/aspnet/core/fundamentals/configuration/?view=aspnetcore-6.0)
- [Routing en ASP.NET Core](https://docs.microsoft.com/es-es/aspnet/core/fundamentals/routing?view=aspnetcore-6.0)
- [Manejo de errores en ASP.NET Core](https://docs.microsoft.com/es-es/aspnet/core/fundamentals/error-handling?view=aspnetcore-6.0)
- [HttpClient / HTTP Requests](https://docs.microsoft.com/es-es/aspnet/core/fundamentals/http-requests?view=aspnetcore-6.0)

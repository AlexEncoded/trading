# Trading.Web.Api

API REST desarrollada con **ASP.NET Core** para centralizar, persistir y exponer información de mercado relacionada con acciones. El proyecto aplica una arquitectura por capas, patrones como **Repository** y **Unit of Work**, persistencia con **Entity Framework Core + MySQL**, validación con **FluentValidation** y mapeo de objetos con **AutoMapper**.

> El objetivo principal es mantener la información de acciones sincronizada, disponible y preparada para ser consumida por aplicaciones cliente.

---

## Contenido

- [Arquitectura](#arquitectura)
- [Stack tecnológico](#stack-tecnológico)
- [Características principales](#características-principales)
- [Requisitos](#requisitos)
- [Instalación y ejecución local](#instalación-y-ejecución-local)
- [Configuración de MySQL](#configuración-de-mysql)
- [Flujo de arranque](#flujo-de-arranque)
- [Docker](#docker)
- [Ejemplos de uso](#ejemplos-de-uso)
- [Validación y mapeo](#validación-y-mapeo)
- [Documentación adicional](#documentación-adicional)

---

## Arquitectura

El proyecto está organizado siguiendo una separación clara de responsabilidades entre presentación, aplicación, dominio e infraestructura.

<p align="center">
  <img src="./Docs/component Diagram.jpg" alt="Diagrama de componentes de Trading.Web.Api" width="760" />
</p>

### Capas principales

| Capa | Responsabilidad |
|---|---|
| **TradingApp.Web.Api** | Endpoints, controladores, middleware y configuración HTTP. |
| **TradingApp.Web.Dto** | Objetos de transferencia utilizados por la API. |
| **TradingApp.Services** | Casos de uso y servicios de aplicación. |
| **TradingApp.Entities** | Entidades y modelos de dominio. |
| **TradingApp.Infrastructure.Repository** | Implementación del patrón Repository. |
| **TradingApp.Infrastructure.Persistence** | Coordinación de persistencia y Unit of Work. |
| **TradingApp.Infrastructure.Data.Model** | Modelos y acceso a datos. |

### Repository + Unit of Work

La capa de persistencia abstrae el acceso a datos mediante repositorios y utiliza **Unit of Work** para coordinar cambios y confirmar una operación de forma consistente.

<p align="center">
  <img src="./Docs/custom-repo-versus-db-context.png" alt="Repository y Unit of Work" width="760" />
</p>

### Dependencias del proyecto

<p align="center">
  <img src="./Docs/dependencies.jpg" alt="Dependencias de proyecto y paquetes" width="900" />
</p>

<p align="center">
  <img src="./Docs/project-dependencies.jpg" alt="Relaciones entre proyectos" width="760" />
</p>

---

## Stack tecnológico

- **ASP.NET Core / .NET 5**
- **Entity Framework Core**
- **MySQL**
- **Docker / Docker Compose**
- **AutoMapper**
- **FluentValidation**
- **Swagger / OpenAPI**
- **Dependency Injection**
- **Repository Pattern**
- **Unit of Work**

---

## Características principales

- API REST para consulta y gestión de información de acciones.
- Persistencia en MySQL mediante Entity Framework Core.
- Creación y actualización del esquema mediante migraciones Code First.
- Sincronización de información con una API pública de mercado.
- Inserciones masivas para optimizar la carga inicial de datos.
- Soporte para respuestas paginadas.
- Validación de modelos mediante FluentValidation.
- Mapeo entre DTOs, entidades y modelos mediante AutoMapper.
- CORS habilitado para permitir consumidores desde distintos orígenes.
- Health checks para supervisar la conectividad con MySQL.
- Contenerización mediante Docker.

---

## Requisitos

Antes de ejecutar el proyecto, asegúrate de disponer de:

- **Visual Studio 2022** o un entorno compatible con .NET 5.
- **.NET 5 SDK**.
- **MySQL Server**.
- **MySQL Workbench 8.0 CE** — opcional, recomendado para administración visual.
- **Docker Desktop** — necesario si deseas ejecutar la solución mediante contenedores.

---

## Instalación y ejecución local

### 1. Clonar el repositorio

```bash
git clone <URL_DEL_REPOSITORIO>
cd <DIRECTORIO_DEL_PROYECTO>
```

### 2. Restaurar dependencias

Desde Visual Studio puedes ejecutar **Build Solution**. También puedes hacerlo desde terminal:

```bash
dotnet restore
dotnet build
```

### 3. Configurar la conexión a MySQL

Actualiza la cadena de conexión correspondiente en `appsettings.json`.

Con usuario y contraseña:

```text
Server=<SERVIDOR>;Database=<BASE_DE_DATOS>;Uid=<USUARIO>;Password=<CONTRASEÑA>;
```

Sin credenciales explícitas:

```text
Server=<SERVIDOR>;Database=<BASE_DE_DATOS>;
```

Ejemplo local habitual:

```text
Server=127.0.0.1;Port=3306;Database=db;Uid=root;Password=<CONTRASEÑA>;
```

### 4. Ejecutar la API

```bash
dotnet run
```

Una vez iniciada, consulta Swagger para revisar y probar los endpoints disponibles.

---

## Configuración de MySQL

Ejemplo de una conexión local desde MySQL Workbench:

<p align="center">
  <img src="./Docs/7.jpg" alt="Configuración local de MySQL" width="760" />
</p>

El proyecto utiliza MySQL como almacenamiento principal y prepara la base de datos durante el proceso de inicialización cuando corresponde.

---

## Flujo de arranque

Al iniciar `Trading.Web.Api`, la aplicación realiza las tareas necesarias para dejar el servicio operativo:

1. Lee la configuración de conexión a MySQL.
2. Comprueba la disponibilidad y el estado de la base de datos.
3. Si la base de datos todavía no está preparada, aplica las migraciones necesarias.
4. Realiza la carga inicial de acciones mediante inserciones masivas.
5. Si ya existen datos, valida o sincroniza la información con la fuente externa.
6. Levanta la Web API y deja disponibles los endpoints HTTP.

<p align="center">
  <img src="./Docs/flowchart.png" alt="Flujo de procesamiento de la aplicación" width="1000" />
</p>

---

## Docker

El proyecto puede ejecutarse mediante Docker, facilitando la creación de un entorno reproducible para la API y MySQL.

<p align="center">
  <img src="./Docs/overview.png" alt="Arquitectura de contenedores" width="520" />
</p>

### Comandos habituales

```bash
docker compose build
docker compose up -d
```

Para detener los servicios:

```bash
docker compose down
```

> Verifica los puertos y variables de entorno definidos en los archivos de configuración del proyecto antes de levantar los contenedores.

---

## Ejemplos de uso

### Paginación

La API expone endpoints paginados para devolver grandes volúmenes de información de forma eficiente.

Ejemplo:

```http
GET /api/stock/Paged?PageNumber=2&PageSize=3
```

Respuesta simplificada:

```json
{
  "pageNumber": 2,
  "pageSize": 3,
  "totalPages": 4116,
  "totalRecords": 12346,
  "data": [
    {
      "name": "Goldman Sachs Physical Gold ETF",
      "ticket": "AAAU"
    },
    {
      "name": "Ares Acquisition Corporation - Class A",
      "ticket": "AAC"
    },
    {
      "name": "Ares Acquisition Corporation - Units (1 Ord Share Class A & 1/5 War)",
      "ticket": "AAC-U"
    }
  ]
}
```

<p align="center">
  <img src="./Docs/8.jpg" alt="Respuesta paginada desde Swagger" width="900" />
</p>

---

## Validación y mapeo

### FluentValidation

Los DTOs se validan antes de ejecutar la lógica de negocio.

```csharp
public class PortfolioStockDtoValidator : AbstractValidator<PortfolioStockDTO>
{
    public PortfolioStockDtoValidator()
    {
        RuleFor(model => model.Amount)
            .NotEmpty();
    }
}
```

<p align="center">
  <img src="./Docs/23.jpg" alt="Ejemplo de FluentValidation" width="760" />
</p>

### AutoMapper

AutoMapper simplifica la conversión entre DTOs, entidades de persistencia y modelos de dominio.

```csharp
private static MapperConfiguration GetMapperConfiguration()
{
    return new MapperConfiguration(mapperConfiguration =>
    {
        mapperConfiguration
            .CreateMap<StockDTO, StockEntity>()
            .ReverseMap();

        mapperConfiguration
            .CreateMap<StockEntity, Stock>()
            .ReverseMap();
    });
}
```

### Bulk Insert

Para la carga masiva de acciones se procesan los registros por bloques antes de confirmar la transacción.

```csharp
for (int i = 0; i < stocks.Count; i += insertSize)
{
    var stocksToInsert = stocks.GetRange(
        i,
        Math.Min(insertSize, stocks.Count - i));

    await _stockRepository.BulkInsert(
        _mapper.Map<ICollection<Stock>>(stocksToInsert));
}

_unitOfWork.Commit();
```

### CORS

```csharp
services.AddCors(options =>
{
    options.AddPolicy(name: _policyName, builder =>
    {
        builder
            .AllowAnyOrigin()
            .AllowAnyHeader()
            .AllowAnyMethod();
    });
});
```

---

## Health Checks

La solución incluye comprobaciones de salud para verificar el estado de servicios dependientes, como MySQL.

<p align="center">
  <img src="./Docs/55.jpg" alt="Panel de Health Checks" width="900" />
</p>

---

## Vista general de Clean Architecture

La estructura del proyecto busca mantener las reglas de negocio desacopladas de los detalles de infraestructura.

<p align="center">
  <img src="./Docs/architecture.png" alt="Arquitectura por capas" width="760" />
</p>

---

## Documentación adicional

Recursos útiles para profundizar en las tecnologías y patrones utilizados:

- [.NET Framework / .NET](https://learn.microsoft.com/dotnet/)
- [Dependency Injection en ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/dependency-injection)
- [Middleware en ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/middleware/)
- [Configuración en ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/configuration/)
- [Enrutamiento en ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/routing)
- [Manejo de errores en ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/error-handling)
- [HttpClient / solicitudes HTTP](https://learn.microsoft.com/aspnet/core/fundamentals/http-requests)

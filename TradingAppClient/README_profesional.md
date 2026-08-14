# Trading.App.Cliente

Aplicación cliente para la plataforma **Trading.App**, desarrollada con **ASP.NET Core / .NET 5**, que permite consultar información bursátil, visualizar precios, gestionar una cartera de inversión y realizar operaciones sobre acciones mediante la integración con **Trading.Web.Api**.

---

## 📌 Descripción

**Trading.App.Cliente** actúa como capa de presentación de la solución Trading.App. La aplicación consume los servicios expuestos por **Trading.Web.Api** y presenta la información al usuario mediante una interfaz web.

Entre sus principales funcionalidades se incluyen:

- Consulta de acciones disponibles.
- Visualización de precios e información bursátil.
- Gestión del portfolio personal.
- Compra y seguimiento de acciones.
- Consumo de información paginada desde la API.
- Mapeo entre DTOs y ViewModels mediante **AutoMapper**.
- Configuración del endpoint de la API mediante `appsettings.json`.
- Despliegue mediante **Docker**.

---

## 🏗️ Arquitectura

La aplicación está organizada en diferentes capas con responsabilidades claramente separadas:

- **TradingApp.Web.Website**  
  Capa de presentación y punto de entrada de la aplicación web.

- **TradingAppClient.Common.Dto**  
  Contiene los objetos utilizados para transferir información entre la API y el cliente.

- **TradingApp.Client.Business.Logic**  
  Encapsula la lógica necesaria para consumir y procesar los datos procedentes de la API.

- **Trading.Web.Api**  
  Servicio externo encargado de proporcionar la información utilizada por el cliente.

### Diagrama de componentes

<p align="center">
  <img src="./Docs/cliente.jpg" alt="Diagrama de componentes de Trading.App.Cliente" width="600"/>
</p>

---

## 🛠️ Tecnologías utilizadas

- **.NET 5**
- **ASP.NET Core**
- **C#**
- **AutoMapper**
- **Docker**
- **Docker Compose**
- **Heroku**
- **REST API**
- **JSON / HTTP**

---

## ✅ Requisitos previos

Antes de ejecutar el proyecto es necesario disponer de:

- **Visual Studio 2022** con soporte para .NET.
- **.NET 5 SDK**.
- **Docker Desktop**, si se desea ejecutar o desplegar la aplicación mediante contenedores.
- Acceso a una instancia funcional de **Trading.Web.Api**.

> **Nota:** .NET 5 se encuentra fuera de soporte oficial. Para un proyecto en mantenimiento activo, se recomienda valorar una migración a una versión LTS de .NET.

---

## 🚀 Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone <URL_DEL_REPOSITORIO>
cd Trading.App.Cliente
```

### 2. Abrir la solución

Abrir el archivo de solución (`.sln`) con **Visual Studio 2022**.

### 3. Restaurar dependencias y compilar

Desde Visual Studio:

1. Hacer clic derecho sobre la solución.
2. Seleccionar **Build Solution**.

También puede utilizarse la CLI de .NET:

```bash
dotnet restore
dotnet build
```

La compilación permite verificar que todas las dependencias se han restaurado correctamente y que el proyecto no contiene errores de compilación.

### 4. Configurar la API

La aplicación consume información desde **Trading.Web.Api**.

La dirección de la API debe configurarse en:

```text
appsettings.json
```

Ejemplo conceptual:

```json
{
  "ApiSettings": {
    "BaseUrl": "https://URL-DE-LA-API"
  }
}
```

> El nombre exacto de la propiedad puede variar según la implementación actual del proyecto.

### 5. Ejecutar la aplicación

Desde Visual Studio, seleccionar el proyecto web como proyecto de inicio y ejecutar la aplicación.

También puede utilizarse:

```bash
dotnet run
```

---

## 💻 Funcionamiento

Los controladores encargados de acciones y portfolio consumen la información proporcionada por **Trading.Web.Api**.

Los resultados pueden solicitarse de forma paginada y posteriormente son transformados en modelos de vista antes de mostrarse en la interfaz.

### Vista de acciones

<p align="center">
  <img src="./Docs/88.jpg" alt="Listado de acciones en Trading.App.Cliente" width="700"/>
</p>

---

## ✨ Características principales

### Paginación

El cliente permite solicitar resultados paginados a la API indicando, entre otros parámetros, el número de página y el número de elementos por página.

```csharp
public async Task<PagedResponseDto<IEnumerable<StockDTO>>> GetAll(
    PaginationFilterDto paginationFilter)
{
    var httpResponse =
        await _httpClient.GetFromJsonAsync<PagedResponseDto<IEnumerable<StockDTO>>>(
            $"/api/Stock/Paged?pageNumber={paginationFilter.PageNumber}" +
            $"&pageSize={paginationFilter.PageSize}");

    return httpResponse;
}
```

### Mapeo con AutoMapper

**AutoMapper** se utiliza para transformar los DTO recibidos desde la API en modelos utilizados por la interfaz.

```csharp
private static MapperConfiguration GetMapperConfiguration()
{
    return new MapperConfiguration(mapperConfiguration =>
    {
        mapperConfiguration
            .CreateMap<StockDTO, StockViewModel>()
            .ReverseMap();
    });
}
```

### Seguridad de cabeceras

La aplicación deshabilita la cabecera del servidor de Kestrel para reducir la exposición de información innecesaria sobre la infraestructura.

```csharp
public static IHostBuilder CreateHostBuilder(string[] args) =>
    Host.CreateDefaultBuilder(args)
        .ConfigureWebHostDefaults(webBuilder =>
        {
            webBuilder.UseStartup<Startup>();
            webBuilder.UseKestrel(options =>
                options.AddServerHeader = false);
        });
```

---

## 🐳 Despliegue con Docker

El proyecto puede empaquetarse mediante Docker utilizando el `Dockerfile` incluido en la aplicación.

Ejemplo:

```bash
docker build -t trading-app-cliente .
docker run -p 8080:80 trading-app-cliente
```

> Los puertos pueden variar según la configuración del proyecto.

---

## 📦 Despliegue en Heroku

El proyecto original contempla un despliegue basado en contenedores mediante **Heroku Container Registry**.

### 1. Autenticarse en Heroku

```bash
heroku login
```

### 2. Autenticarse en el registro de contenedores

```bash
heroku container:login
```

### 3. Construir y publicar la imagen

```bash
heroku container:push web --app <NOMBRE_APP>
```

### 4. Liberar la nueva versión

```bash
heroku container:release web --app <NOMBRE_APP>
```

Después del despliegue, comprobar que la configuración de `appsettings.json` o las variables de entorno utilizadas por la aplicación apuntan correctamente a **Trading.Web.Api**.

<p align="center">
  <img src="./Docs/99.jpg" alt="Trading.App.Cliente desplegado" width="800"/>
</p>

---

## 📂 Estructura general

```text
Trading.App.Cliente
├── TradingApp.Web.Website
├── TradingAppClient.Common.Dto
├── TradingApp.Client.Business.Logic
├── Docs
│   ├── cliente.jpg
│   ├── 88.jpg
│   └── 99.jpg
├── Dockerfile
└── README.md
```

> La estructura mostrada representa los principales componentes descritos en el proyecto y puede variar ligeramente respecto a la versión actual del repositorio.

---

## 🔗 Documentación de referencia

- [.NET](https://learn.microsoft.com/dotnet/)
- [Inyección de dependencias en ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/dependency-injection)
- [Middleware en ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/middleware/)
- [Configuración en ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/configuration/)
- [Enrutamiento en ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/routing)
- [Gestión de errores en ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/error-handling)
- [HTTP requests en ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/http-requests)

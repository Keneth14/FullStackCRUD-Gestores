# Full-Stack CRUD — React JS + ASP.NET Core + SQL Server

Proyecto Full-Stack que implementa un CRUD de "Gestores de Base de Datos" mediante una API REST en **ASP.NET Core** (con Entity Framework y SQL Server) y un cliente en **React JS** (Hooks, Axios, Bootstrap/Reactstrap y ventanas modales).

## Estructura del repositorio

```
FullStackCRUD-Gestores/
├── backend/
│   ├── apiGestores.sln
│   └── apiGestores/          → API REST (ASP.NET Core 3.1 + EF Core + SQL Server)
└── frontend/
    └── crudaspreact/         → Cliente (React 16 + Axios + Reactstrap + Bootstrap)
```

## 1. Backend — apiGestores (API REST)

**Requisitos:** .NET Core 3.1 SDK, SQL Server (o LocalDB), Visual Studio 2019+ (opcional).

1. Abrir `backend/apiGestores.sln` en Visual Studio, o ubicarse en `backend/apiGestores` desde una terminal.
2. Ajustar la cadena de conexión en `appsettings.json` (clave `ConnectionStrings:Conexion`) con los datos de tu instancia de SQL Server.
3. Aplicar las migraciones / crear la base de datos:
   ```bash
   dotnet restore
   dotnet ef database update
   ```
   (si no tienes la herramienta: `dotnet tool install --global dotnet-ef`)
4. Ejecutar la API:
   ```bash
   dotnet run
   ```
5. La API quedará disponible en `https://localhost:44303/api/gestores` (GET, POST, PUT, DELETE). Si el puerto cambia, actualízalo también en `frontend/crudaspreact/src/App.js` (constante `baseUrl`).

## 2. Frontend — crudaspreact (React)

**Requisitos:** Node.js y npm.

1. Ubicarse en `frontend/crudaspreact`.
2. Instalar dependencias:
   ```bash
   npm install
   ```
3. Ejecutar la aplicación:
   ```bash
   npm start
   ```
4. Abrir `http://localhost:3000`. La app consumirá automáticamente la API del backend (asegúrate de que esté corriendo primero).

## Endpoints de la API

| Método | Ruta                  | Descripción                  |
|--------|-----------------------|-------------------------------|
| GET    | /api/gestores         | Lista todos los gestores      |
| GET    | /api/gestores/{id}    | Obtiene un gestor por id      |
| POST   | /api/gestores         | Crea un nuevo gestor          |
| PUT    | /api/gestores/{id}    | Actualiza un gestor existente |
| DELETE | /api/gestores/{id}    | Elimina un gestor             |

## Tecnologías

- ASP.NET Core 3.1, Entity Framework Core 3.1.7, SQL Server
- React 16.13.1, Axios, Bootstrap 4.5.2, Reactstrap 8.5.1

## Autor

Keneth — Ingeniería en Sistemas de Información. Trabajo individual.

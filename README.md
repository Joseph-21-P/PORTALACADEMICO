# Portal Académico - Examen Parcial

**URLs del Proyecto:**
* **GitHub:** https://github.com/Joseph-21-P/PC2-PORTALACADEMICO
* **Render:** https://pc2-portalacademico.onrender.com

## Descripción
Este es un portal web interno para gestionar cursos, estudiantes y matrículas, desarrollado con ASP.NET Core MVC 8, Entity Framework Core (SQLite), Identity para autenticación y Redis para gestión de caché y sesiones.

## Ejecución Local
1. Clonar el repositorio:
   ```bash
   git clone https://github.com/Joseph-21-P/PC2-PORTALACADEMICO.git
   ```
2. Ejecutar `dotnet restore`
3. Ejecutar `dotnet ef database update`
4. Ejecutar `dotnet run`

## Usuarios de Prueba
Credenciales de demo disponibles a pedido.

## Variables de Entorno en Render
Para que el despliegue funcione correctamente, se configuraron las siguientes variables:
* `ASPNETCORE_ENVIRONMENT` = Production
* `ASPNETCORE_URLS` = http://0.0.0.0:${PORT}
* `ConnectionStrings__DefaultConnection` = DataSource=app.db
* `Redis__ConnectionString` = cadena de conexión de Redis
* `Seed__Password` = contraseña del usuario de demo
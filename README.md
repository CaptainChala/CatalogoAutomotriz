# Catálogo Automotriz

Aplicación web para gestionar el catálogo de vehículos de una automotora: listado paginado, ficha técnica de cada vehículo y mantenedor con fotos, con acceso por login y roles.

> Proyecto desarrollado como **prueba técnica**, con alcance acotado (ver [Limitaciones](#limitaciones)).

## Qué permite hacer

| Rol | Puede |
|---|---|
| `USER` | Iniciar sesión, ver el listado (10 por página), abrir la ficha técnica de un vehículo y ver su foto |
| `ADMIN` | Todo lo anterior, más **crear, editar y eliminar** vehículos y subir o cambiar su foto |

Cada vehículo tiene: código, marca, modelo, año, precio, estado, tipo de bencina, transmisión, kilometraje e imagen. Los campos obligatorios se validan en el servidor (Bean Validation) y el formulario muestra los errores.

## Tecnologías

| Capa | Stack |
|---|---|
| Lenguaje y framework | Java 17, Spring Boot 2.7 (Web MVC, Data JPA, Validation) |
| Vistas | Thymeleaf (con `thymeleaf-extras-springsecurity5`) y Bootstrap |
| Seguridad | Spring Security: login con formulario, contraseñas con BCrypt, `@Secured("ROLE_ADMIN")` en las operaciones de escritura |
| Base de datos | MySQL 8 (JPA/Hibernate con `ddl-auto=update`) |
| Build | Maven (incluye el wrapper `mvnw`) |

## Estructura

```
src/main/java/com/automotriz/catalogo/
  config/        SecurityConfig (usuarios y reglas de acceso), MvcConfig
  controllers/   Login, listado/formulario/ficha de productos, errores, descarga de imágenes
  models/        entidad Producto, DAO (JPA), servicios y servicio de subida de archivos
  util/paginator paginador de las vistas
src/main/resources/
  templates/     vistas Thymeleaf (login, productos, errores)
  static/        CSS, logos y fotos de ejemplo (images/vehiculos)
```

## Cómo ejecutarlo

Requisitos: JDK 17 o superior y MySQL 8.

1. Crea la base de datos (las tablas las crea Hibernate al iniciar):

   ```sql
   CREATE DATABASE catalogo CHARACTER SET utf8mb4;
   ```

2. Define las variables de entorno (tabla siguiente). Ejemplo en Linux/macOS:

   ```bash
   export DB_USERNAME=mi-usuario DB_PASSWORD=mi-clave
   export APP_USER_USERNAME=usuario APP_USER_PASSWORD=otra-clave
   export APP_ADMIN_USERNAME=admin APP_ADMIN_PASSWORD=una-clave-distinta
   ```

   En PowerShell: `$env:DB_USERNAME = "mi-usuario"` (y así con cada una). En un IDE, como variables de entorno de la configuración de ejecución.

3. Desde la raíz del proyecto:

   ```bash
   ./mvnw spring-boot:run        # en Windows: mvnw.cmd spring-boot:run
   ```

4. Abre <http://localhost:8000> e inicia sesión con alguno de los dos usuarios que definiste.

### Variables de entorno

| Variable | Para qué | Obligatoria |
|---|---|---|
| `DB_URL` | URL JDBC de MySQL | No (por defecto `jdbc:mysql://localhost/catalogo`) |
| `DB_USERNAME`, `DB_PASSWORD` | Credenciales de la base de datos | Sí |
| `APP_USER_USERNAME`, `APP_USER_PASSWORD` | Usuario con rol `USER` | Sí |
| `APP_ADMIN_USERNAME`, `APP_ADMIN_PASSWORD` | Usuario con roles `ADMIN` y `USER` | Sí |

Ninguna credencial está escrita en el código ni en `application.properties`. En `.env.example` está la lista de nombres.

### Prueba rápida sin MySQL

Para ver la aplicación sin instalar MySQL se puede usar H2 en memoria (los datos se pierden al detenerla):

```bash
export DB_URL=jdbc:h2:mem:catalogo DB_USERNAME=sa DB_PASSWORD=sa
# más las cuatro variables APP_*
./mvnw spring-boot:run -Dspring-boot.run.arguments="--spring.datasource.driver-class-name=org.h2.Driver --spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.H2Dialect"
```

## Rutas principales

| Ruta | Descripción |
|---|---|
| `/login` | Formulario de acceso |
| `/productos/list?page=0` | Listado paginado |
| `/productos/view/{id}` | Ficha técnica |
| `/productos/form`, `/productos/form/{id}` | Alta y edición (guardar requiere `ADMIN`) |
| `/productos/delete/{id}` | Eliminación (requiere `ADMIN`) |

## Tests

Solo existe la prueba `contextLoads`, que levanta el contexto de Spring y por lo tanto necesita MySQL y las variables de entorno definidas:

```bash
./mvnw test
```

## Limitaciones

Es una prueba técnica; para llevarla a producción habría que resolver:

- **Usuarios en memoria:** los dos usuarios se crean al iniciar desde variables de entorno; no hay tabla de usuarios ni registro.
- **CSRF desactivado** y cabeceras de frame deshabilitadas: quedaron de una configuración pensada para la consola H2 y no deberían ir así en producción.
- **Fotos dentro del árbol de código:** se guardan en `src/main/resources/static/images/vehiculos` (ruta relativa a la carpeta desde donde se ejecuta), no en un almacenamiento externo.
- Cobertura de pruebas mínima.

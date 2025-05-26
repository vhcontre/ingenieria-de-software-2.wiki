```mermaid
classDiagram
    class Usuario {
        +int id
        +string username
        +string email
        +string hashed_password
        +bool is_active
    }
    class Rol {
        +int id
        +string nombre
    }
    class UsuarioRol {
        +int usuario_id
        +int rol_id
    }
    class Producto {
        +int id
        +string nombre
        +string sku
        +string descripcion
    }
    class Deposito {
        +int id
        +string nombre
        +string ubicacion
    }
    class Movimiento {
        +int id
        +int producto_id
        +int deposito_origen_id
        +int deposito_destino_id
        +int cantidad
        +datetime fecha
        +string tipo
    }

    Usuario "1" -- "*" UsuarioRol : tiene
    Rol "1" -- "*" UsuarioRol : tiene

    Producto "1" -- "*" Movimiento : relacionado
    Deposito "1" -- "*" Movimiento : origen
    Deposito "1" -- "*" Movimiento : destino

```
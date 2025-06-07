## Diagrama de Clases:
> <img width="584" alt="image" src="https://github.com/user-attachments/assets/c640910e-96d8-41c6-82b2-1af46f3c272d" />

### * Explicación de Clases (models):
> Usuario.py:
* Atributos (id_usuario, nombre_usuario, email_usuario, contrasenia_usuario, fecha_registro, activo, rol)
* Métodos (login, cambiar_contrasenia, activar, desactivar, mostrar_info).

> Rol.py: 
* Atributos (id_rol, nombre_rol) 
* Métodos (__init__, mostrar_rol).

### Explicación de Lógica de Negocio(service):
> auth.py: Autenticación, registro, inicio de sesión.
> usuario_service.py: CRUD de usuarios (para el administrador).

### Explicación de Interfaz (interface):
> menu_admin.py: Menú para administradores.
> menu_usuario.py: Menú para usuarios estándar.

### Punto de Entrada (main.py):
> Menú principal


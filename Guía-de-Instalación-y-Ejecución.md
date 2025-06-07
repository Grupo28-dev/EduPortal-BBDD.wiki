## * Requisitos Previos:
> Python (versión específica si aplica, ej. Python 3.9+)
> Un editor de código (VS Code, etc.)

## * Clonar el Repositorio:
> git clone https://github.com/Grupo28-dev/EduPortal.git

## * Estructura de Carpetas: 
<img width="164" alt="estructura-proyecto" src="https://github.com/user-attachments/assets/f20c99a0-09cb-4dfa-80e6-635e793cac86" />

### ## Carpeta login
* Adentro va:   
> Carpeta Interfaz → va a tener menú según el rol
> menu_admin.py → aca va estar el menu para solo administrador 
> menu_usuario.py → aca va a estar el menu para usuarios comunes 

* Carpeta services → va a contener la lógica del negocio y autenticación
> auth.py → va a contener autenticacion: login, registro 
> usuario_service.py → aca va a estar el CRUD(solo para el administrador) 

* Carpeta models → aca van las clases del sistema
> usuario.py → aca va la clase Usuario 
> rol.py → aca va la clase Rol 

* A la misma altura de la carpeta login, vamos a poner:
> main.py → este es el punto de entrada de nuestro proyecto 
> README.py → la documentacion 

### Ejecución del Programa:
> cd EduPortal


***
Notas Importantes (Sin Persistencia): Reitera que los datos se pierden al cerrar el programa, ya que la base de datos se simula en memoria.
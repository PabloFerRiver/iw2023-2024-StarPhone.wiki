# Bienvenido a StarPhone
*  Proyecto de la asignatura Ingeniería Web dirigida por Iván Ruíz 
* Nuestro repositorio se llama iw2023-2024-StarPhone
* El título de nuestro proyecto es StarPhone!
* A su derecha puedes encontrar el enlace directo a la documentación del proyecto.
***
## Configurar la aplicación
- Abra application.properties y modifique las siguientes propiedades del servidor de base de datos (por ejemplo MySQL):

- spring.datasource.url
- spring.datasource.username
- spring.datasource.password
-Abre application.properties y modifica las siguientes propiedades del servidor de correo (por ejemplo, Gmail):

- spring.mail.host
- puerto.spring.mail
- nombre.de.usuario.spring.mail
- spring.mail.contraseña
- Si utilizas Google SMTP necesitas generar una contraseña para la aplicación. Para ello, ve a la configuración de tu cuenta > Seguridad > Cómo acceder a Google > Verificación en dos pasos > Contraseñas de la aplicación.
***
## Ejecutar la aplicación
- El proyecto es un proyecto Maven estándar. Para ejecutarlo desde la línea de comandos, escribe mvnw (Windows) o ./mvnw (Mac y Linux) y, a continuación, abre http://localhost:8080/ en tu navegador.

- También puede importar el proyecto a su IDE de elección como lo haría con cualquier proyecto de Maven. Lea más sobre [cómo importar proyectos Vaadin a diferentes IDEs](https://vaadin.com/docs/latest/guide/step-by-step/importing) ( Eclipse, IntelliJ IDEA, NetBeans, y VS Code).
***
## Despliegue en producción
- Para crear un build de producción, llame a mvnw clean package -Pproduction (Windows), o ./mvnw clean package -Pproduction (Mac & Linux). Esto creará un archivo JAR con todas las dependencias y recursos front-end, listo para ser desplegado. El archivo se encuentra en la carpeta de destino una vez finalizada la compilación.

- Una vez creado el archivo JAR, puede ejecutarlo mediante java -jar target/iw2023-2024-StarPhone-1.0.0.jar.

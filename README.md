# ChileCombatRec
Repositorio Github para el proyecto final de la asignatura CAPSTONE.
# Descripción
ChileCombatRec es un sistema web el cual está destinado para las escuelas o clubes deportivos que imparten deportes de combate, en este sistema las escuelas podrán registrarse y a su vez usarlo para registrar a sus coach y estudiantes, esta información de coaches y estudiantes será para uso exclusivo de la escuela que los registra, no podrán ser vistos por escuelas externas, los coach tendrán cuentas personales vinculadas a la escuela y podrán registrar estudiantes y actualizar sus registros, al momento de registrar un estudiante si este ya tiene experiencia o combates anteriores independiente de su disciplina deberán ser registrados, al momento de estar siendo registrados, habrá una opción para ingresar su record de manera rápida. 
Cada escuela tendrá una serie de credenciales exclusivas que representará el “administrador” de la escuela con la que posteriormente podrá borrar si así desea los datos de la escuela o hacer todo tipo de cambios, este administrador tendrá la facultad de designar coaches los cuales tendrán la facultad para leer, registrar, actualizar y eliminar estudiantes de la escuela correspondiente.
Se pedirá el rut de los coach encargados de la escuela y de los estudiantes pero no se mostrará posteriormente a otras escuelas al momento de utilizar la opción de ofrecer combates.
El sistema desde la vista de coaches tendrá una opción para buscar oponentes para el estudiante deseado en donde buscará estudiantes de otras escuelas sin mostrar datos sensibles y dará la información de contacto de la escuela del estudiante.

# Tecnologías utilizadas
Frontend: React <br>
Backend: Node.js <br>
Lenguaje de programación: TypeScript (Frontend), Javascript (Backend) <br>
Motor de base de datos: MySQL <br>

# Instrucciones para ejecutar el proyecto

Requisitos: Docker Desktop

- En caso de no tener Docker desktop, descargar Docker desktop desde la pagina oficial de docker y instalarlo con sus configuraciones recomendadas.
- Descargar este repositorio, abrir la carpeta raíz del proyecto (Carpeta llamada "src"), a los archivos llamados .env.example que se encuentran en la carpeta raíz y en la carpeta backend cambiarle los nombres a solo ".env", es decir, eliminar el ".example" del nombre.
- Abrir cmd en la carpeta raíz (Carpeta llamada "src") y copiar y ejecutar el siguiente codigo: docker compose up --build


# Integrantes del proyecto

Javier González: Desarrollador Backend <br>
Benjamín Quintanilla: Desarrollador FrontEnd <br>

# Metodología de trabajo del equipo

Metodología ágil SCRUM

# Arquitectura de la solución

Sistema web Modelo-Vista-Controlador (MVC).

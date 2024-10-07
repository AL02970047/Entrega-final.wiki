### Acerca de
Esta aplicación es un sistema de administración de citas médicas que permite a los administradores gestionar la información de doctores, pacientes y citas. Proporciona una interfaz de línea de comandos donde se pueden agregar nuevos doctores y pacientes, crear citas y consultar citas existentes. La aplicación almacena todos los datos en archivos CSV, facilitando el acceso y la persistencia de la información.



Welcome to the Entrega-final wiki!
![Diagrama Evidencia-1](https://github.com/user-attachments/assets/25f6a770-a2a0-4f0e-b5d8-3c6b8f9ecc86)

### Descripción de Clases
App

Propósito: Clase principal que ejecuta la aplicación y gestiona el menú de opciones.
Métodos:
main(String[] args): Método de entrada que inicializa la aplicación, verifica los archivos y permite al usuario interactuar con el sistema.
Doctor

Propósito: Representa a un doctor en el sistema.
Variables:
idDoctor: Identificador único del doctor.
nombre: Nombre del doctor.
especialidad: Especialidad médica del doctor.
Métodos:
altaDoctor(Scanner scanner): Método estático que permite ingresar los datos de un nuevo doctor.
guardarDoctor(): Guarda la información del doctor en un archivo CSV.
getIdDoctor(): Retorna el ID del doctor.
Paciente

Propósito: Representa a un paciente en el sistema.
Variables:
idPaciente: Identificador único del paciente.
nombre: Nombre del paciente.
Métodos:
altaPaciente(Scanner scanner): Método estático que permite ingresar los datos de un nuevo paciente.
guardarPaciente(): Guarda la información del paciente en un archivo CSV.
getIdPaciente(): Retorna el ID del paciente.
Cita

Propósito: Representa una cita médica entre un doctor y un paciente.
Variables:
idCita: Identificador único de la cita.
fecha: Fecha de la cita.
hora: Hora de la cita.
motivo: Motivo de la cita.
doctor: Objeto Doctor relacionado con la cita.
paciente: Objeto Paciente relacionado con la cita.
Métodos:
crearCita(Scanner scanner): Método estático que permite crear una nueva cita.
guardarCita(): Guarda la información de la cita en un archivo CSV.
consultarCitas(): Muestra todas las citas almacenadas.
buscarDoctorPorId(String idDoctor): Busca un doctor por su ID en el archivo CSV.
buscarPacientePorId(String idPaciente): Busca un paciente por su ID en el archivo CSV.
Administrador

Propósito: Maneja la verificación de las credenciales del administrador.
Métodos:
verificarCredenciales(Scanner scanner): Verifica las credenciales del usuario ingresadas.
ValidacionArchivos

Propósito: Se encarga de verificar la existencia de archivos necesarios y crear los que no existen.
Métodos:
verificarArchivos(): Verifica la existencia de archivos de doctores, pacientes y citas.
verificarYCrearArchivo(String rutaArchivo): Crea un archivo si no existe.

Welcome to the PROYECTO-FINAL wiki!

**Seccion 1. Acerca de**: El programa crea citas para pacientes con diferentes funcionalidades que se identifican de acuerdo a la información básica de doctores con su información ya guardada y de esta forma el paciente dependiendo del tipo de cita que solicita elije a un doctor de acuerdo a su especialidad. Para entrar a un este programa se debe tener un usuario administrador. 

**Seccion 2. Proyecto**: 



DIAGRAMA DE FLUJO

![image](https://github.com/user-attachments/assets/7e41f385-50b3-464b-a0cb-bea21db54b26)






DIAGRAMA DE CLASES
 
![image](https://github.com/user-attachments/assets/1a2a4be5-6f79-4ab8-ad34-b1ebf928817b)
********




	



Pseudocódigo 

// Función Inicio () 
Escribe “solicitar usuario y contraseña”
Si ID == Administrador y contraseña es correcto escribir “inicio exitoso”
Llamar a Menú 
Si no aparece un mensaje de “Error”
// Función Menú ()
Escribir “Selecciona una opción”
1.- Alta Dr. 
2.- Alta Paciente
3.- Citas
4.- Salir

Si opción = a 1 entonces llamar Alta Dr. ()
Si no si opción es = a 2 entonces llamar Alta Paciente ()
Si no si opción es = a 3 entonces llamar Citas ()
Si no si opción es = a 4 entonces Salir ()

// Función ALTA DR. 
Escribe “Ingrese ID del Dr.”
Leer IDDr.
Escribe “Ingrese el Nombre del Dr.” 
Leer NombredelDr. 
Escribe “Especialidad del Dr.”
Leer Especialidad del Dr. 
// Verificar Dr. Guardado
Si ID Es = a IDDr.
Entonces escribir “ Dr, Existente” 
Lamar a menú ()
Salir 
// Registro Dr. 
Nuevo Dr. Crear Dr. (IDDr.,NombredelDr.,Especialidad del Dr.)
Agregar Doctor nuevo a Dr. Guardado
Escribir “ Dr. Registrado exitosamente” 
Llamar a Menú ()
// Función Alta Paciente ()
Escribir “Ingrese ID paciente”
Leer IDPaciente
Escribir “Ingrese nombre completo del paciente” 
Leer NombrePaciente
// Verificar Paciente Guardado 
Si Paciente Existente es = a Paciente Guardado
Escribir “ El paciente ya está registrado”
Llamar Menú ()
Salir
// Registro Paciente 
PacienteNuevo = Crear paciente (IDPaciente, nombrepaciente)
Agregar paciente nuevo a Paciente Guardado
Escribir “Paciente registrado exitosamente”
Llamar a Menú ()
Salir 
// Función Crear Citas 
Escribir “Ingrese el ID de la cita” 
Leer IDCita
Escribir “Ingrese feche y hora de la cita”
Leer Fechahora
Escribir “Ingrese el motivo de la cita” 
Leer Motivo 

Escribir “Seccione el Dr. de la Cita”
Para cada Dr. en lista Dr, Guardado hacer
Escribir ID, “IDDr.” “Nombre”, Dr. nombre 
Salir 
Leer IDDr.seleccionado 
Escribe “ seleccione el paciente de la cita”
Para cada paciente en paciente guardado hacer
Escribir “ID:” IDPaciente, “nombre”, nombrepaciente
Salir
Leer IDPacienteseleccionado

// Función buscar Dr. y Paciente por sus IDs 
Dr.selecionado = a buscar Dr. en IDDr.seleccionado en Dr. Guardado
Pasienteseleccionado = a buscar IDPaciente en Paciente Guardado
// Función Crear y Registrar la Cita 
Citanueva = a Registro Citas ( IDCita, fechahora, motivo, Dr.seleccionado, Pacienteseleccionado)
Agregar citaNueva a ListaCitas
Escribir “Cita creada exitosamente”.
Llamar Menú ()
Salir 
// Iniciar el proceso 
Llamar a login ()
Fin.




**Seccion 3. Guias**: Utilizando Intellij se generó un archivo FAT JAR que contiene no solo tu código compilado si no también todas las dependencias necesarias para que la aplicación se ejecute de manera autónoma. Una vez creado el FAT JAR puedes ejecutarlo directamente desde la línea de comandos ejecutando la siguiente instrucción: 

java -jar path/a/tu-aplicacion.jar



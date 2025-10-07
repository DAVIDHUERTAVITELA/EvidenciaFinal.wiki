## Proyecto

### Diagrama de flujo

<img width="1053" height="1732" alt="AvanceEvidencia-Pagina-2 drawio" src="https://github.com/user-attachments/assets/8c6ea132-5183-42d8-a816-b837b301e786" />


---
### Descripción de las clases

A continuación se describen las clases que componen el proyecto y su función dentro del sistema:

<img width="3840" height="3331" alt="DIAG DE CLASES" src="https://github.com/user-attachments/assets/c5256a5b-fa99-41b9-8216-5f4ecd56f0f7" />

---
I. Clase Doctor

**Propósito:**

Representa a un doctor del consultorio, con sus datos básicos y especialidad.

**Atributos:**

- String id → Identificador único del doctor.
- String nombre → Nombre completo del doctor.
- String especialidad → Especialidad médica.

**Métodos principales:**

- getId(), getNombre(), getEspecialidad() → Devuelven los valores de los atributos.
- toCSV() → Devuelve una representación del objeto en formato CSV.
- toString() → Representación legible del doctor.

---
II. Clase Paciente

**Propósito:**

Representa a un paciente registrado en el sistema.

**Atributos:**

- String id → Identificador único.
- String nombre → Nombre completo del paciente.

**Métodos principales:**

- getId(), getNombre() → Devuelven los valores de los atributos.
- toCSV() → Devuelve el formato CSV para guardar en archivo.
- toString() → Devuelve una cadena legible con la información del paciente.

---
III. Clase Cita

**Propósito:**

Almacena los datos de una cita médica y su relación con un doctor y un paciente.

**Atributos:**

- String id → Identificador único.
- String fechaHora → Fecha y hora programada de la cita.
- String motivo → Motivo o razón de la cita.
- Doctor doctor → Doctor asignado.
- Paciente paciente → Paciente asociado.

**Métodos principales:**

- getId(), getFechaHora(), getMotivo() → Devuelven los valores de los atributos.
- toCSV() → Representación en formato CSV para persistencia.
- toString() → Devuelve una descripción legible con todos los detalles de la cita.


***

IV. Clase Usuario

**Propósito:**

Representa a un usuario autorizado para acceder al sistema.

**Atributos:**

- String id → Identificador de usuario.
- String password → Contraseña del usuario.
- boolean esAdmin → Indica si el usuario tiene privilegios de administrador.

**Métodos principales:**

- getId(), esAdmin() → Devuelven el identificador y el tipo de usuario.
- validarPassword(String clave) → Verifica si la contraseña es correcta.
- toCSV() → Devuelve la información en formato CSV.
- toString() → Representación legible del usuario.

---
***El usuario por defecto con privilegios administrativos es:***

Para ejecutar el programa:
```bash
Usuario: Admin
Contraseña: 0000
```

---
V. Clase Main

***Propósito:***

Clase principal que contiene el menú de interacción, gestiona la carga/guardado de archivos, y controla toda la lógica del sistema.

**Responsabilidades:**

- Cargar y guardar datos en archivos CSV.
- Validar credenciales de acceso.
- Mostrar los menús interactivos del sistema.
- Delegar la creación, visualización y eliminación de doctores, pacientes, citas y usuarios a las demás clases.

**Métodos destacados:**

- cargarDatos() → Carga la información desde los archivos CSV.
- guardarDatos() → Guarda la información actualizada.
- iniciarSesion() → Control de acceso al sistema.
- menuPrincipal() → Muestra y gestiona las opciones del usuario autenticado.
- crearDoctor(), eliminarDoctor(), mostrarDoctores() → Operaciones sobre doctores.
- crearPaciente(), eliminarPaciente(), mostrarPacientes() → Operaciones sobre pacientes.
- crearCita(), eliminarCita(), mostrarCitas() → Operaciones sobre citas.
- crearUsuario(), eliminarUsuario(), mostrarUsuarios() → Operaciones exclusivas del Admin.
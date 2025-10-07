## Guías

---
### Configuración del entorno

1. Instala Java JDK 17 o superior.

2. Abre IntelliJ IDEA y selecciona File → Open..., elige la carpeta del proyecto.

3. Verifica que la estructura sea:
```css
EvidenciaFinal/
├── src/
├── db/
├── .gitignore
└── README.md
```

4. Si los archivos CSV no existen en la carpeta db/, el sistema los generará automáticamente.

---
### Ejecución del programa

1. En IntelliJ, abre la clase Main.java.

2. Haz clic derecho y selecciona Run 'Main.main()'.

3. El programa pedirá tu usuario y contraseña para iniciar sesión.

- Usuario administrador por defecto:
```bash
Usuario: Admin
Contraseña: 0000
```

4. Usa las opciones del menú para crear, eliminar o listar doctores, pacientes, citas o usuarios.

---
### Crear un JAR ejecutable (FAT JAR)

Para generar un archivo FAT JAR portable:

1. En IntelliJ IDEA, ve a:
```arduino
File → Project Structure → Artifacts
```

2. Selecciona:
```css
+ → JAR → From modules with dependencies
```

3. Elige la clase principal: Main.

4. Marca la opción:
```css
Extract to the target JAR
```

5. Guarda los cambios y selecciona:
```nginx
Build → Build Artifacts → Build
```

6. El archivo se generará en:
```bash
out/artifacts/SistemaCitas_FAT/SistemaCitas_FAT.jar
```

Para ejecutar el programa:
```bash
java -jar SistemaCitas_FAT.jar
```

---
## Notas adicionales

- Los datos se almacenan en formato CSV en la carpeta db/.
- Si los archivos son eliminados, el programa los recreará automáticamente.
- Solo el usuario Admin puede crear o eliminar otros usuarios.
- Si ocurre un error durante la ejecución, el programa mostrará un mensaje sin detenerse.
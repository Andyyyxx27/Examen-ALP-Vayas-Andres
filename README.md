# SISTEMA AULALOGIC
### Sistema de Gestión Académica

## 1. Datos del estudiante

- **Estudiante:** Andrés Gabriel Vayas Masache
- **Curso:** 1ero B Software
- **Asignatura:** Algoritmos y Lógica de Programación
- **Docente:** Ing. José Rubén Caiza Caizabuano
- **Variante asignada:** D
- **Promedio mínimo de aprobación:** 14/20

## 2. Descripción del proyecto

El proyecto consiste en desarrollar un sistema de gestión académica mediante el lenguaje de programación Java, que permita registrar, consultar, procesar y almacenar información de estudiantes y sus respectivas calificaciones.

El sistema funciona mediante un menú interactivo por consola y permite generar reportes académicos.

## 3. Requisitos funcionales

- **RF01:** Registro de estudiantes.
- **RF02:** Procesamiento de calificaciones.
- **RF03:** Consulta de estudiantes.
- **RF04:** Generación de reportes académicos.
- **RF05:** Persistencia de información mediante archivos de texto.

## 4. Funcionalidades del sistema

1. Registrar estudiantes.
2. Listar estudiantes registrados.
3. Buscar estudiantes.
4. Generar reportes académicos.
5. Guardar registros.
6. Salir del sistema.

## 5. Variante asignada

**Variante D:**

El promedio mínimo para aprobar es de 14 puntos sobre 20.

- Promedio igual o superior a 14: APROBADO.
- Promedio inferior a 14: REPROBADO.

## 6. Tecnologías utilizadas

- Lenguaje de programación: Java.
- Entorno de desarrollo: Visual Studio Code.
- Almacenamiento: Archivos de texto (.txt).

## 7. Estructura del proyecto

```text
Examen-ALP-AulaLogic/
│
├── README.md
├── ejecutar.ps1
├── ejecutar.bat
│
├── src/
│   ├── Main.java
│   ├── Estudiante.java
│   ├── GestionAcademica.java
│   └── GestorArchivos.java
│
├── datos/
│   └── estudiantes.txt
│
├── docs/
│   ├── Analisis.md
│   └── CasosDePrueba.md
│
└── evidencias/
    └── Ejecucion.png
```

## 8. Instrucciones de ejecución

**Requisitos previos:**
- Tener instalado Java JDK.
- Tener instalado Visual Studio Code (opcional).

**Pasos para ejecutar:**

1. Abrir la carpeta del proyecto en Visual Studio Code.
2. Abrir una terminal.
3. Compilar los archivos Java:

```powershell
javac -encoding UTF-8 -d out src\Main.java src\Estudiante.java src\GestionAcademica.java src\GestorArchivos.java
```

4. Ejecutar el programa:

```powershell
java -cp out Main
```

## 9. Persistencia de datos

El sistema utiliza el archivo `datos/estudiantes.txt` para guardar y recuperar la información de los estudiantes, permitiendo conservar los registros después de cerrar el programa.

## 10. Evidencias

Las evidencias de ejecución del sistema se encuentran en la carpeta `evidencias`.

## 11. Conclusión

El desarrollo del sistema AulaLogic permite aplicar los conocimientos de programación en Java, manejo de archivos, estructuras de control, validaciones y procesamiento de información académica.

**Proyecto desarrollado como parte del examen de Algoritmos y Lógica de Programación.**

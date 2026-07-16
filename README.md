# Pokémon Gen 3 Decompilation Randomizer (2023)

[ [English](#english-version) | [Español](#versión-en-español) ]
[📸 Screenshots](#-screenshots)
---

<a name="english-version"></a>
## English Version
# Pokémon Gen 3 Decompilation Randomizer (2023)

A desktop randomizer developed in Java specifically designed to interface natively with third-generation decompilation projects: **pokeemerald**, **pokeruby**, and **pokefirered**.

Unlike traditional randomizers that modify the binary ROM directly, this tool parses and rewrites C source files and data structures within the decompiled repositories before compilation. This approach ensures full compatibility and a clean final build.

> **Development Note:** This project was designed and completed locally in 2023. It has been uploaded to this repository in its final stable state for preservation and portfolio exhibition.

---

## 🛠️ Tech Stack & Architecture
* **Language:** Java 17+
* **Graphical User Interface:** Swing (Java GUI) for intuitive configuration of randomization options.
* **File Manipulation:** Native Java I/O streams for parsing and overwriting configuration files (.c, .h, .json).

---

## 🚀 Key Features
* **Multi-Project Compatibility:** Out-of-the-box support for `pokeemerald`, `pokeruby`, and `pokefirered` directory structures.
* **Logical Randomization:** Randomization algorithms applied to:
  * Wild encounters (respecting rates and map zones).
  * Trainer and Gym Leader rosters.
  * Overworld items and Poké Mart inventories.
  * Pokémon movesets, types, and base stats.
* **Build Preservation:** Syntactically safe source code rewriting, ensuring the GBA compiler (`arm-none-eabi-gcc`) builds the modified ROM without compilation errors or memory misalignment.

---

## 📦 Project Structure

The randomizer's backend is built on a structured file processing pipeline:
* **UI/View (`src/my/javaapplication2`):** Intuitive interface to configure seed variables and randomization options.
* **Parsing Engine:** Custom readers/writers that locate specific C arrays (such as `gWildMonHeaders` or `gTrainers`) to inject randomized data.

---

## 💻 How to Run and Use

### Prerequisites
1. A cloned repository of an official decompilation project (`pokeemerald`, `pokeruby`, or `pokefirered`).
2. Java Runtime Environment (JRE) 8 or higher installed on your system.

### Instructions
1. Download the compiled `.jar` file from the [Releases](https://github.com/kevinmc37/Pokeemerald-Pokeruby-and-Pokefirered-Randomizer-2023-/releases) section (or compile the source code yourself).
2. Launch the application and select the root directory of your decompilation project.
3. Choose your preferred randomization settings.
4. Click **Randomize** to patch the source files.
5. Open your decompilation terminal and run `make` as usual to compile your new custom ROM.

---

<a name="versión-en-español"></a>
## Versión en Español
# Pokémon Gen 3 Decompilation Randomizer (2023)

Un randomizer de escritorio desarrollado en Java diseñado específicamente para interactuar de forma nativa con los proyectos de decompilación de tercera generación: **pokeemerald**, **pokeruby** y **pokefirered**. 

A diferencia de los randomizers tradicionales que modifican la ROM binaria directamente, esta herramienta procesa y modifica directamente los archivos de código fuente en C y las estructuras de datos de las decompilaciones antes de su compilación, garantizando una total compatibilidad y limpieza en el build final.

> **Nota de desarrollo:** Este proyecto fue diseñado y finalizado localmente en 2023. Se ha consolidado en este repositorio en su estado final estable para su preservación y exhibición como portafolio técnico.

---

## 🛠️ Stack Tecnológico & Arquitectura
* **Lenguaje:** Java 17+
* **Interfaz Gráfica:** Swing (Java GUI) para la gestión intuitiva de opciones de randomización.
* **Manipulación de Archivos:** Flujos de entrada/salida (I/O) nativos de Java para el parseo y reescritura de archivos de configuración de decompilación (.c, .h, .json).

---

## 🚀 Características Principales (Features)
* **Compatibilidad Multi-Proyecto:** Soporte simultáneo para las estructuras de carpetas de `pokeemerald`, `pokeruby` y `pokefirered`.
* **Randomización Lógica:** Algoritmos de aleatoriedad aplicados a:
  * Encuentros salvajes (Wild Pokémon) respetando ratios y zonas.
  * Pokémon de entrenadores y líderes de gimnasio.
  * Objetos del suelo (Items) y tiendas.
  * Movimientos, tipos y estadísticas de los Pokémon.
* **Preservación de Compilación:** El software reescribe el código fuente de forma que el compilador de GBA (`arm-none-eabi-gcc`) pueda generar la ROM modificada sin errores de sintaxis o desalineación de memoria.

---

## 📦 Estructura del Proyecto

El backend del randomizer está diseñado bajo una arquitectura de procesamiento de archivos estructurada:
* **UI/Vista (`src/my/javaapplication2`):** Interfaz de usuario intuitiva para configurar las variables de la semilla (seed) y opciones de randomización.
* **Motor de Parseo:** Lectores y escritores de archivos que localizan arrays de C específicos (como `gWildMonHeaders` o `gTrainers`) para inyectar los datos aleatorizados.

---

## 💻 Cómo ejecutar y utilizar

### Requisitos previos
1. Tener clonado uno de los repositorios de decompilación oficiales (`pokeemerald`, `pokeruby` o `pokefirered`).
2. Tener instalado el Java Runtime Environment (JRE) 8 o superior.

### Instrucciones
1. Descarga el archivo `.jar` compilado desde la sección de [Releases](https://github.com/kevinmc37/Pokeemerald-Pokeruby-and-Pokefirered-Randomizer-2023-/releases) (o compila el código fuente).
2. Abre la aplicación y selecciona la ruta raíz de tu carpeta del proyecto de decompilación.
3. Elige tus opciones de randomización preferidas.
4. Haz clic en **Randomize** para parchear el código fuente.
5. Abre tu terminal de decompilación y ejecuta `make` de forma habitual para compilar tu nueva ROM personalizada.

---

## <a name="-screenshots"></a>📸 Screenshots

Aquí puedes ver la interfaz gráfica diseñada con Java Swing para configurar la aleatorización:

| Main Interface |
| :---: |
| <img width="682" height="543" alt="image" src="https://github.com/user-attachments/assets/52050e3f-d73d-4c4c-9a1f-3b67a7d4eb05" />

*The user interface allows you to easily load your decompilation files, configure your custom seed, and run the randomizer with a single click.*

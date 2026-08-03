---
sidebar_position: 1
---

# Instalación y uso de bibliotecas en C++

C++ es un lenguaje compilado. En macOS, el compilador de código fuente g++ forma parte de la colección de compiladores GNU (GNU's Not Unix, que originalmente se usaba junto con el kernel de Linux para construir el sistema operativo Linux) y viene preinstalado. Se puede elegir el estándar del lenguaje contra el que compilar usando el parámetro `std`.

Ejemplo:

```bash
g++ -std=c++20 mergesort.cpp
```

Existen otras opciones, por ejemplo, para compilar con distintas opciones de optimización (a veces útiles para prácticas de ingeniería inversa u optimizaciones en lenguaje ensamblador).

Para compilar usando cabeceras y bibliotecas no preinstaladas se utiliza CMake. Por ejemplo, instalé Boost con:

```bash
brew install boost
```

Se instaló en **/opt/homebrew/Cellar/boost/1.84.0_1**

En C++, cuando usamos `#include` en el código fuente, estamos importando cabeceras definidas en el espacio de nombres `std` u otros espacios de nombres. Esas cabeceras funcionan como plantillas y la biblioteca es el archivo que contiene el código fuente de la rutina. Para ejecutar un programa que requiere ambas, usamos:

```bash
g++ -o my_program my_program.cpp -I/usr/local/include -L/usr/local/lib -lboost_system -lboost_thread
```

En este comando:

- `I/usr/local/include` especifica el directorio que contiene los archivos de cabecera de Boost.
- `L/usr/local/lib` especifica el directorio que contiene las bibliotecas de Boost.
- `lboost_system` y `-lboost_thread` especifican las bibliotecas de Boost contra las que enlazar.

Nota: Los nombres de las bibliotecas (boost_system, boost_thread, etc.) pueden variar según las bibliotecas de Boost que necesites para tu proyecto.

Por ejemplo, para un código fuente en `.../completion_problems/algorithms/karatsuba`, usaría el siguiente archivo CMakeLists que le indica a CMake que busque Boost, incluya sus cabeceras y enlace contra sus bibliotecas.

```CMake
cmake_minimum_required(VERSION 3.5)
project(karatsuba)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Buscar Boost
set(Boost_USE_STATIC_LIBS OFF)
set(Boost_USE_MULTITHREADED ON)
set(Boost_USE_STATIC_RUNTIME OFF)
find_package(Boost 1.84.0 REQUIRED COMPONENTS system thread)

# Incluir cabeceras de Boost
include_directories(${Boost_INCLUDE_DIRS})

# Agregar archivos fuente
add_executable(karatsuba karatsuba.cpp)

# Enlazar contra las bibliotecas de Boost
target_link_libraries(karatsuba ${Boost_LIBRARIES})
```

Para construir el proyecto con CMake, sigue estos pasos en la terminal:

Navega al directorio de tu proyecto en la terminal.
Crea un directorio de build (no debes compilar en el directorio de fuentes):

```bash
mkdir build
cd build
```

Ejecuta CMake desde el directorio de build para generar los archivos de compilación:

```bash
cmake ..
```

Una vez que CMake haya generado los archivos de compilación, puedes construir el proyecto con tu herramienta de build preferida (por ejemplo, `make`). Dentro de `build`, simplemente escribe `make` y se generará el binario.

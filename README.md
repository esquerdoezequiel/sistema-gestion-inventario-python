# 📦 Sistema de Gestión de Inventario (CRUD en Consola)

Aplicación interactiva desarrollada en **Python** para administrar el catálogo inicial de productos de un comercio (alta, visualización, búsqueda y baja controlada). Proyecto realizado en el marco de la formación **Introducción a Python – Talento Tech**.

## 🚀 Características principales
* **Carga continua de productos:** Alta de nombre, categoría y precio entero positivo mediante listas anidadas, permitiendo ingresar múltiples ítems sin volver al menú principal.
* **Búsqueda dinámica:** Filtro insensible a mayúsculas y minúsculas por coincidencia parcial en el nombre del producto.
* **Baja segura:** Eliminación por índice en pantalla con validación de rango y paso previo de confirmación (`s/n`).
* **Blindaje de entradas:** Validación estricta de opciones de menú, campos vacíos y tipos numéricos.
* **Limpieza de consola multiplataforma:** Detección automática del entorno para limpiar la salida visual tanto en **Google Colab** como en terminales locales (**VS Code / OS**).

## 🛠️ Tecnologías y conceptos aplicados
* **Lenguaje:** Python 3
* **Estructuras y lógica:** Listas y sublistas, bucles `while True` anidados, ciclos `for` con `enumerate()`, condicionales y manejo de excepciones (`try/except`).
* **Módulos estándar:** `os` y `time`.

## ▶️ Cómo probarlo
Podés abrir el archivo `.ipynb` directamente en este repositorio para revisar el código documentado, o hacer clic en el botón **Open in Colab** dentro del cuaderno para ejecutarlo de forma interactiva en tu navegador.

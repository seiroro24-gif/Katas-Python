# 🐍 Proyecto 3: Katas de Python

Repositorio con la resolución completa, comentada e interactiva de las **40 katas de Python** propuestas en el **Proyecto 3** de *thePower Education*. Todos los ejercicios están encapsulados en funciones independientes (`Ejercicio1()` a `Ejercicio40()`) y conectados mediante un selector dinámico en consola para facilitar su prueba y revisión.

---

## 📋 Pasos seguidos durante el desarrollo

1. **Preparación del repositorio:** Creación del repositorio `katas_python` en GitHub, configuración del archivo `.gitignore` para excluir archivos de caché de Python (`__pycache__/`) y estructuración del código fuente.
2. **Desarrollo modular por funciones:** Implementación de cada ejercicio dentro de su propia función (`Ejercicio1` a `Ejercicio40`), encabezada por su enunciado original y acompañada de comentarios explicativos paso a paso.
3. **Implementación de menú interactivo:** Creación de un bucle principal (`while True`) al final del script que permite elegir por teclado qué ejercicio ejecutar (del `1` al `40`) mediante `eval()` o finalizar el programa escribiendo `fin`.
4. **Validación y control de errores:** Pruebas de entrada por teclado en todos los ejercicios interactivos, asegurando el manejo adecuado de excepciones (`ValueError`, excepciones personalizadas como `ErrorVacio`, y validación de rangos y saldos).

---

## 🧠 Conocimientos aplicados

- **Estructuras de datos:** Uso de listas, tuplas, conjuntos (`set`) para eliminar duplicados y diccionarios para el conteo de frecuencias de caracteres y palabras.
- **Programación funcional:** Aplicación de funciones anónimas `lambda` junto con `map()`, `filter()` y `functools.reduce()` para transformar, filtrar y acumular colecciones de datos.
- **Recursividad:** Implementación del cálculo del factorial de forma recursiva (`Ejercicio6`).
- **Manejo de excepciones:** Control de errores de tipo y división por cero con bloques `try / except`, además de creación y lanzamiento de excepciones propias mediante `raise` (`ErrorVacio`, `ValueError`).
- **Programación Orientada a Objetos (POO):** Diseño e instanciación de las clases `Arbol` (`Ejercicio34`), `UsuarioBanco` (`Ejercicio35`) y `procesar_texto` (`Ejercicio36`), con sus respectivos atributos y métodos.
- **Estructuras de control:** Uso de bucles `while` y `for`, así como condicionales `if / elif / else` para validación de horarios, calificaciones, áreas geométricas y descuentos.

---

## 📁 Estructura del Proyecto

```text
katas_python/
├── Katas.py        # Código fuente con las 40 katas resueltas y el menú interactivo
├── .gitignore      # Archivos excluidos del control de versiones
└── README.md       # Documentación del proyecto

# 📌 Parte 2 -- Ejercicio Algorítmico

## 🧠 Problema

Dado un arreglo de números enteros, encontrar:

-   El **segundo número mayor**
-   El **segundo número menor**

### 👉 Restricciones importantes:

-   El arreglo debe recorrerse **una sola vez**
-   No se permite ordenar el arreglo

------------------------------------------------------------------------

# 💻 Algoritmo en Pseudocódigo

    Algoritmo SegundoMayorYSegundoMenor

    Entrada: arreglo A con n elementos

    Si n < 2 entonces
        Mostrar "El arreglo debe tener al menos 2 elementos"
        Terminar

    Definir:
        mayor ← -∞
        segundoMayor ← -∞
        menor ← +∞
        segundoMenor ← +∞

    Para cada elemento x en A hacer:

        // Actualizar mayor y segundo mayor
        Si x > mayor entonces
            segundoMayor ← mayor
            mayor ← x
        Sino si x > segundoMayor Y x ≠ mayor entonces
            segundoMayor ← x
        FinSi

        // Actualizar menor y segundo menor
        Si x < menor entonces
            segundoMenor ← menor
            menor ← x
        Sino si x < segundoMenor Y x ≠ menor entonces
            segundoMenor ← x
        FinSi

    FinPara

    Mostrar segundoMayor
    Mostrar segundoMenor

    FinAlgoritmo

------------------------------------------------------------------------

# 🧩 Explicación del Funcionamiento

El algoritmo funciona porque:

1.  Recorre el arreglo **una sola vez**.
2.  Mantiene actualizadas cuatro variables clave:
    -   `mayor`
    -   `segundoMayor`
    -   `menor`
    -   `segundoMenor`
3.  Cada vez que se analiza un elemento:
    -   Si es mayor que el mayor actual, el valor anterior del mayor
        pasa a ser el segundo mayor.
    -   Si es menor que el menor actual, el valor anterior del menor
        pasa a ser el segundo menor.
4.  Se evita que el segundo valor sea igual al primero mediante la
    condición `x ≠ mayor` y `x ≠ menor`.

De esta forma se garantiza encontrar correctamente el segundo mayor y el
segundo menor sin necesidad de ordenar el arreglo.

------------------------------------------------------------------------

# 📊 Análisis de Complejidad

## ⏱ Complejidad en Tiempo

El algoritmo recorre el arreglo una sola vez.

Si el arreglo tiene `n` elementos:

Tiempo = **O(n)**

Es complejidad lineal.

------------------------------------------------------------------------

## 💾 Complejidad en Espacio

Solo se utilizan cuatro variables adicionales:

-   mayor
-   segundoMayor
-   menor
-   segundoMenor

No se utilizan estructuras adicionales que dependan de `n`.

Espacio = **O(1)**

Es complejidad constante.

------------------------------------------------------------------------

# ✅ Conclusión

-   Se cumple la restricción de recorrer el arreglo una sola vez.
-   No se utiliza ordenamiento.
-   Complejidad temporal óptima: **O(n)**.
-   Complejidad espacial constante: **O(1)**.

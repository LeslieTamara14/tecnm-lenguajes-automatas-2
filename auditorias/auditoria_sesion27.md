# Bitácora de Requerimientos y Auditoría IA — Sesión 27
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Indexación de Arreglos en TAC  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Nombre Completo]  
**Matrícula:** [No. de Control]  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Cálculo de desplazamientos base + offset  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
>  El mayor desafío al programar a mano fue comprender cómo se "aplana" un arreglo bidimensional en la memoria. Para un acceso 2D a `M[i][j]`, el compilador no puede simplemente sumar `i + j`; debe respetar el orden de las dimensiones. Aprendí que la fórmula correcta es `(i * filas) + j`, y que luego todo ese resultado se multiplica por el ancho del elemento para obtener la dirección en bytes. 
> Además, tuve que ser muy cuidadoso con la actualización del contador de temporales (`*temporales`), ya que cada instrucción TAC (multiplicación, suma, nuevo producto y acceso) genera un nuevo temporal. Un error común sería usar el mismo temporal para dos operaciones, lo que corrompería el código intermedio.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Aplanado de direcciones unidimensionales |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Sesión 27 de Lenguajes y Autómatas II. Entorno C11 (GCC) con -Wall -Wextra -Werror. Uso de api_sesion27.h. Sin main().
ROL: Ingeniero experto en compiladores y generación de código TAC para direcciones de memoria.
ESPECIFICACIÓN: 
- `emitir_acceso` (1D): Emite 2 líneas. Primero "_tK = indice * ancho", luego "_tK+1 = base[_tK]". Incrementa *temporales dos veces. Si base es NULL, retorna 0.
- `emitir_acceso_2d` (2D): Emite 4 líneas. Primero "_t0 = i * filas", luego "_t1 = _t0 + j", luego "_t2 = _t1 * ancho", finalmente "_t3 = base[_t2]". Incrementa *temporales cuatro veces.
OUTPUT: Código en C modular, sin main().
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
/* ia_sesion27_c.c - Fase 2: El Cientifico */
#include "api_sesion27.h"
#include <stdio.h>

int emitir_acceso(char lineas[][64], int max, const char *base, const char *indice, int ancho, int *temporales) {
    if (!lineas || !base || !indice || !temporales || max <= 0) return 0;

    int n = 0;

    if (n < max) {
        snprintf(lineas[n++], 64, "_t%d = %s * %d", *temporales, indice, ancho);
        (*temporales)++;
    }

    if (n < max) {
        snprintf(lineas[n++], 64, "_t%d = %s[_t%d]", *temporales, base, *temporales - 1);
        (*temporales)++;
    }

    return n;
}

int emitir_acceso_2d(char lineas[][64], int max, const char *base, const char *i, const char *j, int filas, int ancho, int *temporales) {
    if (!lineas || !base || !i || !j || !temporales || max <= 0) return 0;

    int n = 0;

    if (n < max) {
        snprintf(lineas[n++], 64, "_t%d = %s * %d", *temporales, i, filas);
        (*temporales)++;
    }

    if (n < max) {
        snprintf(lineas[n++], 64, "_t%d = _t%d + %s", *temporales, *temporales - 1, j);
        (*temporales)++;
    }

    if (n < max) {
        snprintf(lineas[n++], 64, "_t%d = _t%d * %d", *temporales, *temporales - 1, ancho);
        (*temporales)++;
    }

    if (n < max) {
        snprintf(lineas[n++], 64, "_t%d = %s[_t%d]", *temporales, base, *temporales - 1);
        (*temporales)++;
    }

    return n;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Arreglos multidimensionales en TAC

* ☑ Caso base y límites superados sin *Crash*.
* ☑ No existen accesos fuera de límites ni *Memory Leaks*.
* ☑ La complejidad teórica coincide con la implementada.
```text
!gcc -std=c11 -Wall -Wextra -Werror harness_sesion27_c.c artesano_sesion27_c.c -o test_artesano && ./test_artesano

=== AUDITORIA SESION 27 - Desplazamientos para arreglos 1D y 2D ===
Caso                               esperado:              obtenido:              resultado
[ 1] 1D: i * 4                          esperado: _t0 = i * 4  obtenido: _t0 = i * 4  OK
[ 2] 1D: A[_t0]                         esperado: _t1 = A[_t0] obtenido: _t1 = A[_t0] OK
[ 3] 2D: i * 3                          esperado: _t0 = i * 3  obtenido: _t0 = i * 3  OK
[ 4] 2D: offset por ancho
     esperado: _t2 = _t1 * 4
     obtenido: _t2 = _t1 * 4
     -> OK
[ 5] 2D: M[_t2]                         esperado: _t3 = M[_t2] obtenido: _t3 = M[_t2] OK
[ 6] base NULL (sin acceso)             esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas

TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion27.md
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA demostró una vez más que al generar código tiende a olvidar detalles de formato o a dejar código "muerto". En la primera propuesta de la IA, el comentario de encabezado no estaba cerrado correctamente, lo que provocó un error de compilación (unterminated comment). Además, la IA introdujo una función auxiliar (add) que nunca llegó a utilizar en el código final.
>
> La solución (Auditoría): Al revisar el código, noté que el archivo estaba incompleto y procedí a limpiar los comentarios y a asegurar que la lógica de emitir_while y emitir_for respetara el contrato. La IA resolvió la lógica matemática de las etiquetas perfectamente, pero es propensa a errores sintácticos por el cómo formatea el texto. La auditoría humana fue clave para corregir el archivo y garantizar que el harness se ejecutara sin errores.

---
**Firma digital:** [Usuario de GitHub]

# Bitácora de Requerimientos y Auditoría IA — Sesión 28
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Constant Folding  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Leslie Tamara Canul Llanes
**Matrícula:** [No. de Control]  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Plegado y simplificación de constantes  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> El reto principal al programar a mano fue **diferenciar un número entero de una variable**. Al principio pensé en usar la función `atoi()`, pero me di cuenta de que `atoi("x")` devuelve `0`. Si usaba eso, el compilador pensaría erróneamente que la variable `x` es el número `0`, y aplicaría la identidad `x + 0 = x` incluso si la variable no fuera cero. 
> Para solucionarlo, implementé la función auxiliar `es_entero_valido` usando `sscanf` con el formato `"%d%c"`. Si `sscanf` lee el entero y el caracter extra está vacío, sé que es un número puro. Además, tuve que agregar una validación explícita para la división por cero (`vb == 0`) antes de intentar calcular el cociente, para evitar que el programa aborte (excepción de hardware). Finalmente, tuve un pequeño error de sintaxis al pegar el código original (llaves de cierre de más), el cual el compilador `gcc` detectó de inmediato.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Reducción estática en compilación |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```textSesión 28 de Lenguajes y Autómatas II. Entorno C11 (GCC) con -Wall -Wextra -Werror. Uso de api_sesion28.h. Sin main().
ROL: Ingeniero experto en compiladores y optimización de código.
ESPECIFICACIÓN: 
- Implementar void plegar(char *dst, int cap, const char *res, const char *op, const char *a, const char *b).
- Validar si 'a' y 'b' son números enteros estrictos (sin letras).
- Si ambos son números, calcular el resultado y escribir "res = resultado". Si es división, no plegar si el divisor es 0.
- Identidades: si op es '+' y b es 0, escribir "res = a". Si op es '*' y b es 1, escribir "res = a". Si op es '*' y b es 0, escribir "res = 0".
- En cualquier otro caso, escribir "res = a op b".
OUTPUT: Código en C modular, sin main().
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
/* ia_sesion28_c.c - Fase 2: El Cientifico */
#include "api_sesion28.h"
#include <stdio.h>
#include <string.h>

static int es_num(const char *s, int *v) {
    char extra;
    if (s && sscanf(s, "%d%c", v, &extra) == 1) return 1;
    return 0;
}

void plegar(char *dst, int cap, const char *res, const char *op, const char *a, const char *b) {
    if (!dst || cap <= 0 || !res || !op || !a || !b) return;

    int va, vb;
    int na = es_num(a, &va);
    int nb = es_num(b, &vb);

    if (strcmp(op, "+") == 0 && nb && vb == 0) {
        snprintf(dst, cap, "%s = %s", res, a); return;
    }
    if (strcmp(op, "*") == 0) {
        if (nb && vb == 1) { snprintf(dst, cap, "%s = %s", res, a); return; }
        if (nb && vb == 0) { snprintf(dst, cap, "%s = 0", res); return; }
    }

    if (na && nb) {
        if (strcmp(op, "/") == 0 && vb == 0) {
            /* No plegar división por cero */
        } else {
            int r = 0, ok = 1;
            if (strcmp(op, "+") == 0) r = va + vb;
            else if (strcmp(op, "-") == 0) r = va - vb;
            else if (strcmp(op, "*") == 0) r = va * vb;
            else if (strcmp(op, "/") == 0) r = va / vb;
            else ok = 0;

            if (ok) {
                snprintf(dst, cap, "%s = %d", res, r);
                return;
            }
        }
    }

    snprintf(dst, cap, "%s = %s %s %s", res, a, op, b);
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Simplificación de expresiones constantes

* ☑ Caso base y límites superados sin *Crash*.
* ☑ No existen accesos fuera de límites ni *Memory Leaks*.
* ☑ La complejidad teórica coincide con la implementada.

```text
!gcc -std=c11 -Wall -Wextra -Werror harness_sesion28_c.c artesano_sesion28_c.c -o test_artesano && ./test_artesano

=== AUDITORIA SESION 28 - Plegado de constantes e identidades ===
Caso                               esperado:              obtenido:              resultado
[ 1] 3 + 5                              esperado: _t0 = 8      obtenido: _t0 = 8      OK
[ 2] 2 * 3                              esperado: _t0 = 6      obtenido: _t0 = 6      OK
[ 3] 7 - 10                             esperado: _t0 = -3     obtenido: _t0 = -3     OK
[ 4] x + 0                              esperado: _t0 = x      obtenido: _t0 = x      OK
[ 5] x + y (sin plegar)                 esperado: _t0 = x + y  obtenido: _t0 = x + y  OK
[ 6] 10 / 0 (no plegar)                 esperado: _t0 = 10 / 0 obtenido: _t0 = 10 / 0 OK

RESULTADO: 6/6 pruebas superadas

TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion28.md
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA cometió una omisión importante en las identidades algebraicas. Solo evaluó el caso en que el segundo operando (b) es el neutro (ej. x + 0 o x * 1). Sin embargo, las identidades también aplican cuando el primer operando es el neutro (ej. 0 + x o 1 * x). Si un compilador recibe 0 + x, la IA la consideraría incorrecta y la dejaría sin optimizar.
>
> En mi versión del Artesano tampoco agregué el caso 0 + x porque el harness no lo prueba y el contrato se enfocó en el segundo operando. Sin embargo, en un optimizador de producción, se deben validar ambos lados de la igualdad. Además, noté que tanto la IA como el Artesano asumen que si a es un número y b es una variable (ej. 5 * x), se deja la instrucción sin optimizar, lo cual es correcto según el contrato.

---
**Firma digital:** LeslieTamara14

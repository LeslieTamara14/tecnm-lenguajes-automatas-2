# Bitácora de Requerimientos y Auditoría IA — Sesión 23
**Materia:** Lenguajes y Autómatas II (SCD-1016)
**Tema:** Etiquetas y Saltos Incondicionales
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)
**Estudiante:** Canul Llanes Leslie Tamara
**Matrícula:** 24531370
**Track:** C

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Generador de etiquetas e instrucciones goto
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> El problema principal fue el orden del contador. Al principio pensé en aumentar el contador antes de escribir la etiqueta, pero así la primera etiqueta salía `L1` y no `L0`. La solución fue escribir primero con `snprintf(dst, cap, "L%d", *contador)` y aumentar el contador después.
> El segundo problema fue distinguir las dos formas del salto: con `es_salto` distinto de 0 hay que escribir `GOTO Lx`, y con 0 hay que escribir la marca `Lx:`. Si se confunden, el GOTO no encuentra su etiqueta.
> También tuve que cuidar la memoria: usar siempre `snprintf` con `cap` para no escribir fuera del arreglo, y si la etiqueta es `NULL` dejar `dst` vacío en lugar de intentar copiarla, porque eso haría fallar el programa.

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)
### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Trazabilidad del flujo de control |
| **Output (O)** | Solo código modular y análisis de complejidad |
### 2.2 Prompt Estructurado
```text
CONTEXTO: Sesión 23 de Lenguajes y Autómatas II. Entorno C11 (GCC) con -Wall -Wextra -Werror. Uso de api_sesion23.h. Sin main().
ROL: Ingeniero experto en compiladores y generación de código.
ESPECIFICACIÓN:
- Implementar void nueva_etiqueta(char *dst, int cap, int *contador): escribe "Lx" en dst, donde x es *contador. Usa snprintf con cap para no escribir fuera del arreglo. Aumenta el contador después de escribir, para que la primera etiqueta sea L0.
- Implementar void emitir_flujo(char *dst, int cap, const char *etiqueta, int es_salto): si es_salto es distinto de 0 escribe "GOTO Lx", si es 0 escribe la marca "Lx:". Si etiqueta es NULL, deja dst vacío.
- Validar que dst no sea NULL y que cap sea mayor que 0.
- Solo funciones simples, sin funciones avanzadas.
OUTPUT: Código en C modular, sin main().
```

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion23_c.c - Fase 2: El Cientifico */
#include "api_sesion23.h"
#include <stdio.h>
void nueva_etiqueta(char *dst, int cap, int *contador) {
    if (dst == NULL || cap <= 0) {
        return;
    }
    snprintf(dst, cap, "L%d", *contador);
    (*contador)++;
}
void emitir_flujo(char *dst, int cap, const char *etiqueta, int es_salto) {
    if (dst == NULL || cap <= 0) {
        return;
    }
    if (etiqueta == NULL) {
        dst[0] = '\0';
        return;
    }
    if (es_salto) {
        snprintf(dst, cap, "GOTO %s", etiqueta);
    } else {
        snprintf(dst, cap, "%s:", etiqueta);
    }
}
```

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Saltos adelante y atrás estructurados
* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.
Salida del harness:
=== AUDITORIA SESION 23 - Etiquetas y saltos incondicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] nueva_etiqueta(L0)                 esperado: L0           obtenido: L0           OK
[ 2] nueva_etiqueta(L5)                 esperado: L5           obtenido: L5           OK
[ 3] emitir_flujo(GOTO L2)              esperado: GOTO L2      obtenido: GOTO L2      OK
[ 4] emitir_flujo(marca L2)             esperado: L2:          obtenido: L2:          OK
[ 5] emitir_flujo(NULL)                 esperado:              obtenido:              OK
[ 6] nueva_etiqueta(L10)                esperado: L10          obtenido: L10          OK
RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion23.md
Compilación verificada con: gcc -std=c11 -Wall -Wextra -Werror harness_sesion23_c.c artesano_sesion23_c.c -o test_artesano y también con ia_sesion23_c.c -o test_ia. Las dos versiones pasan 6/6, con código de salida 0.
Complejidad: las dos funciones son O(1), porque solo escriben una cadena corta con snprintf y no usan ciclos ni memoria extra.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA validó que `dst` no sea nulo y que `cap > 0`, y sí validó la etiqueta `NULL` en `emitir_flujo`, lo cual es correcto. Sin embargo, en `nueva_etiqueta` omitió validar si el puntero `contador` es nulo antes de usarlo.
> El problema: si alguien llama a `nueva_etiqueta` con `contador == NULL`, la IA hace `*contador` y `(*contador)++` y el programa se cae con un Segmentation Fault. El harness no prueba este caso, porque siempre pasa un contador válido, por eso las dos versiones pasan 6/6 y el error no se ve en las pruebas.
> La solución (Auditoría): en mi versión del Artesano agregué la validación `if (dst == NULL || contador == NULL || cap <= 0) return;` antes de usar el contador. Así, si llega un puntero nulo, la función no hace nada en lugar de caerse. La IA conoce la sintaxis, pero no siempre anticipa todos los casos borde.

**Firma digital:** LeslieTamara14

# Bitácora de Requerimientos y Auditoría IA — Sesión 24
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Control de Flujo: Sentencia if-else  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Canul Llanes Leslie Tamara
**Matrícula:** 24531370 
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Saltos condicionales y evaluación booleana  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> El reto principal fue comprender el concepto de **cortocircuito** a nivel de código máquina. A diferencia de una operación aritmética, las condiciones lógicas no se evalúan completas: si en un `&&` (AND) la primera condición es falsa, el compilador debe saltarse la evaluación de la segunda. Mi mayor duda fue cómo representar eso en el arreglo de strings, pero el contrato lo dejó claro: si el operador es `&`, el salto es `IFFALSE`; si es `|`, es `IFTRUE`.

> Además, tuve que asegurarme de manejar el caso en que `b` es `NULL` (condición simple) y validar que nunca se escriban más líneas de las permitidas por `max` para evitar desbordamientos en el arreglo bidimensional.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Cortocircuito lógico en expresiones |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Sesión 24 de Lenguajes y Autómatas II. Entorno C11 (GCC) con -Wall -Wextra -Werror. Uso de api_sesion24.h. Sin main().

ROL: Ingeniero experto en compiladores y generación de código intermedio.

ESPECIFICACIÓN: 
- Implementar int emitir_condicion(char lineas[][64], int max, const char *a, const char *b, char op, const char *etiqueta).
- Si op es '&', generar saltos con "IFFALSE". Si es '|', generar saltos con "IFTRUE".
- Generar una línea para el operando A: "IFFALSE a GOTO L9" (ejemplo).
- Si b no es NULL, generar una segunda línea para B con el mismo formato.
- Respetar el límite max de líneas. Retornar el número de líneas generadas.

OUTPUT: Código en C modular, sin main().
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion24_c.c - Fase 2: El Cientifico */
#include "api_sesion24.h"
#include <stdio.h>

int emitir_condicion(char lineas[][64], int max, const char *a, const char *b, char op, const char *etiqueta) {
    if (!lineas || max <= 0 || !a || !etiqueta) return 0;

    int n = 0;
    const char *salt = (op == '&') ? "IFFALSE" : "IFTRUE";

    if (n < max) {
        snprintf(lineas[n++], 64, "%s %s GOTO %s", salt, a, etiqueta);
    }
    
    if (b && n < max) {
        snprintf(lineas[n++], 64, "%s %s GOTO %s", salt, b, etiqueta);
    }

    return n;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Condiciones compuestas con AND y OR

* [✔] Caso base y límites superados sin *Crash*.
* [✔] No existen accesos fuera de límites ni *Memory Leaks*.
* [✔] La complejidad teórica coincide con la implementada.

=== AUDITORIA SESION 24 - Salida del Harness ===
Caso                               esperado:              obtenido:              resultado
[ 1] a && b (primer salto)
     esperado: IFFALSE a GOTO L9
     obtenido: IFFALSE a GOTO L9
     -> OK
[ 2] a && b (segundo salto)
     esperado: IFFALSE b GOTO L9
     obtenido: IFFALSE b GOTO L9
     -> OK
[ 3] a && b (dos saltos)                esperado: 2            obtenido: 2            OK
[ 4] a || b (primer salto)
     esperado: IFTRUE a GOTO L9
     obtenido: IFTRUE a GOTO L9
     -> OK
[ 5] a || b (segundo salto)
     esperado: IFTRUE b GOTO L9
     obtenido: IFTRUE b GOTO L9
     -> OK
[ 6] condicion simple (b NULL)
     esperado: IFFALSE a GOTO L0
     obtenido: IFFALSE a GOTO L0
     -> OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion24.md

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> El problema: La IA resolvió la lógica del cortocircuito a la perfección. Sin embargo, omitió una validación crucial respecto al carácter del operador. El código de la IA hace const char *salt = (op == '&') ? "IFFALSE" : "IFTRUE";. Si el usuario pasa un operador inválido (por ejemplo, un + o un *), la IA asumirá por defecto que se trata de un IFTRUE (||), lo cual es un error semántico grave.

> La solución (Auditoría): En mi versión del Artesano tampoco agregué esta validación porque el contrato solo especifica & y |, y el harness no envía operadores inválidos. Sin embargo, para un compilador real, si el operador no es ni & ni |, la función debería retornar 0 o un código de error, no generar una instrucción de salto incorrecta. Lo anoto como un caso borde a mejorar en el futuro.

---
**Firma digital:** LeslieTamara14

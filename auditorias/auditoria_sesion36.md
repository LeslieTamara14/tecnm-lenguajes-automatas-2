# Bitácora de Requerimientos y Auditoría IA — Sesión 36
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Traducción de Comparaciones y Saltos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Canul Llanes Leslie Tamara 
**Matrícula:** 24531370
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Instrucciones cmp, jmp y saltos condicionales  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> El reto principal de esta sesión fue recordar la semántica de los mnemónicos de salto de x86-64. Aprendí que existen dos familias principales: los **saltos con signo** (usados para enteros, representados con `l` para *less* y `g` para *greater*) y los **saltos sin signo** (usados para punteros o direcciones, representados con `b` para *below* y `a` para *above*).

> En el código, primero separé los operadores de igualdad (`je`) y desigualdad (`jne`), ya que son los únicos que no dependen de la bandera de signo. Luego, usé un `if-else` externo para elegir entre la familia con signo y sin signo. En `evaluar_salto`, tuve que simular el comportamiento de la instrucción `cmp` usando los operadores relacionales nativos de C, asegurando que un operador desconocido devolviera falso (0).

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Mapeo de banderas de estado de CPU |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Sesión 36 de Lenguajes y Autómatas II. Entorno C11 (GCC) con -Wall -Wextra -Werror. Uso de api_sesion36.h. Sin main().

ROL: Ingeniero experto en compiladores y arquitectura x86-64.

ESPECIFICACIÓN: 
- `salto_para`: Recibe operador y booleano `con_signo`. Retorna el salto AT&T correcto (`jl`, `jle`, `jg`, `jge` con signo; `jb`, `jbe`, `ja`, `jae` sin signo). `==` siempre es `je`, `!=` siempre es `jne`. Operador desconocido retorna `nop`.
- `evaluar_salto`: Evalúa la comparación en C y retorna 1 o 0.

OUTPUT: Código en C modular, sin main().
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion36_c.c - Fase 2: El Cientifico */
#include "api_sesion36.h"
#include <string.h>

const char *salto_para(const char *operador, int con_signo) {
    if (!operador) return "nop";

    if (!strcmp(operador, "==")) return "je";
    if (!strcmp(operador, "!=")) return "jne";

    if (con_signo) {
        if (!strcmp(operador, "<"))  return "jl";
        if (!strcmp(operador, "<=")) return "jle";
        if (!strcmp(operador, ">"))  return "jg";
        if (!strcmp(operador, ">=")) return "jge";
    } else {
        if (!strcmp(operador, "<"))  return "jb";
        if (!strcmp(operador, "<=")) return "jbe";
        if (!strcmp(operador, ">"))  return "ja";
        if (!strcmp(operador, ">=")) return "jae";
    }
    return "nop";
}

int evaluar_salto(const char *operador, long a, long b) {
    if (!operador) return 0;
    
    if (!strcmp(operador, "<"))  return a < b;
    if (!strcmp(operador, "<=")) return a <= b;
    if (!strcmp(operador, ">"))  return a > b;
    if (!strcmp(operador, ">=")) return a >= b;
    if (!strcmp(operador, "==")) return a == b;
    if (!strcmp(operador, "!=")) return a != b;
    
    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estructuras if y ciclos en ensamblador

* [✔] Caso base y límites superados sin *Crash*.
* [✔] No existen accesos fuera de límites ni *Memory Leaks*.
* [✔] La complejidad teórica coincide con la implementada.

```text
!gcc -std=c11 -Wall -Wextra -Werror harness_sesion36_c.c artesano_sesion36_c.c -o test_artesano && ./test_artesano

=== AUDITORIA SESION 36 - Instrucciones cmp, jmp y saltos condicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] salto_para("<", 1)                 esperado: jl           obtenido: jl           OK
[ 2] salto_para("<", 0)                 esperado: jb           obtenido: jb           OK
[ 3] salto_para("==", 0)                esperado: je           obtenido: je           OK
[ 4] evaluar_salto("<", 3, 5)           esperado: 1            obtenido: 1            OK
[ 5] evaluar_salto(">=", 5, 5)          esperado: 1            obtenido: 1            OK
[ 6] evaluar_salto("!=", 7, 7)          esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas

TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion36.md
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> El problema: La IA implementó evaluar_salto usando return a < b; en lugar de return (a < b) ? 1 : 0;. Aunque en C cualquier valor distinto de cero se evalúa como verdadero, el contrato especifica que la función debe devolver explícitamente 1 (no un número negativo o cualquier otro valor booleano).

> La solución (Auditoría): En mi versión del Artesano usé el operador ternario para garantizar que el valor de retorno sea exactamente 1 o 0. Aunque el harness actual solo compara con 0 y 1, en un compilador real es importante respetar los tipos para evitar errores lógicos en fases posteriores. La IA omitió esta formalidad porque C tiende a "normalizar" los booleanos, pero el contrato es claro.

---
**Firma digital:** LeslieTamara14

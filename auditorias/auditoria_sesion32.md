# Bitácora de Requerimientos y Auditoría IA — Sesión 32
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Asignación Ingenua de Registros  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Leslie Tamara Canul LLanes
**Matrícula:** 24531370 
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Asignador directo de temporales a registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> El mayor reto técnico fue extraer el número de un temporal (como `"t7"`). A diferencia de otros lenguajes, en C no se puede hacer una conversión directa de `"t7"` a entero si incluye la letra. Para resolverlo, usé `sscanf` con el formato `"%d%c"`. El `%c` al final es una técnica de validación clave: si `sscanf` lee el número y no queda ningún caracter extra, significa que el temporal estaba bien formado. Si hubiera algo después del número (como `"t7x"`), `sscanf` leería el `x` en la variable `extra`, y la función devolvería 0 (inválido).
> En `registro_de_trabajo`, el reto fue implementar el mapeo `switch-case`. Aprendí que si se pasa un índice mayor a 3, la función debe retornar el string "ninguno" de forma segura sin causar un desbordamiento de memoria.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Uso de registros de propósito general |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Sesión 32 de Lenguajes y Autómatas II. Entorno C11 (GCC) con -Wall -Wextra -Werror. Uso de api_sesion32.h. Sin main().
ROL: Ingeniero experto en compiladores y arquitectura x86-64.
ESPECIFICACIÓN: 
- Implementar `slot_temporal`: Recibe un string como "t0", "t1". Retorna -8 * (N + 1). Si no empieza con 't' o no tiene un número, retorna 0.
- Implementar `registro_de_trabajo`: Retorna "%rax" (0), "%rbx" (1), "%r10" (2), "%r11" (3), y "ninguno" para cualquier otro índice.
OUTPUT: Código en C modular, sin main().
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
/* ia_sesion32_c.c - Fase 2: El Cientifico */
#include "api_sesion32.h"
#include <stdio.h>

int slot_temporal(const char *temporal) {
    if (!temporal || temporal[0] != 't') return 0;
    
    int n;
    char extra;
    if (sscanf(temporal, "t%d%c", &n, &extra) == 1) {
        return -8 * (n + 1);
    }
    return 0;
}

const char *registro_de_trabajo(int indice) {
    static const char *regs[] = {"%rax", "%rbx", "%r10", "%r11"};
    if (indice >= 0 && indice < 4) {
        return regs[indice];
    }
    return "ninguno";
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Mapeo eficiente de registros RAX, RBX

* ☑ Caso base y límites superados sin *Crash*.
* ☑ No existen accesos fuera de límites ni *Memory Leaks*.
* ☑ La complejidad teórica coincide con la implementada.

```text
!gcc -std=c11 -Wall -Wextra -Werror harness_sesion32_c.c artesano_sesion32_c.c -o test_artesano && ./test_artesano

=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas

TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA implementó una tabla de búsqueda estática para los registros (static const char *regs[] = ...), lo cual es una excelente optimización. Sin embargo, en slot_temporal, la IA no consideró un desbordamiento de enteros (Integer Overflow). Si un temporal tiene un número extremadamente grande (por ejemplo, "t2147483647"), la multiplicación -8 * (n + 1) podría desbordar el tipo int y devolver un desplazamiento positivo o incorrecto.
>
> En mi versión del Artesano tampoco agregué esta validación por simplicidad, pero en un compilador real, se debería validar que el número extraído del temporal no exceda un límite máximo razonable (por ejemplo, 1000 temporales) antes de hacer la multiplicación. Lo anoto como un caso borde importante que ni la IA ni el Artesano cubrieron, pero que es crucial para la robustez del backend.

---
**Firma digital:** LeslieTamara14

# Bitácora de Requerimientos y Auditoría IA — Sesión 31
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Introducción a Ensamblador x86-64  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Leslie Tamara Canul Llanes 
**Matrícula:** 24531370
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo de TAC a instrucciones mov/add/sub  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> El mayor reto a nivel de sintaxis fue el **parsing** (análisis) de la cadena de texto que representa el cuádruplo TAC. La cadena tiene la forma `"t0 = 4 + 5"`, por lo que no podía simplemente separar por espacios, ya que eso me daría el `"="` como un token. 
> Para resolverlo, usé la función `sscanf` con el formato `"%s = %ld %c %ld"`. Esto le dice a C que ignore el signo igual, capture el nombre del temporal, luego el primer número (usando `%ld` para `long`), el operador (con `%c`) y el segundo número. Además, tuve que validar que `sscanf` devolviera `4`, lo que indica que logró leer exitosamente los cuatro componentes; si no, la instrucción está mal formada y devuelvo `0`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Sintaxis estándar de ensamblador GNU |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
CONTEXTO: Sesión 31 de Lenguajes y Autómatas II. Entorno C11 (GCC) con -Wall -Wextra -Werror. Uso de api_sesion31.h. Sin main().
ROL: Ingeniero experto en compiladores y arquitectura x86-64.
ESPECIFICACIÓN: 
- Implementar `mnemonico(char op)`: Retorna "addq" si op es '+', "subq" si es '-', "imulq" si es '*', y "nop" para cualquier otro.
- Implementar `ejecutar_tac(const char *tac)`: Recibe una cadena "tN = A op B", extrae los enteros A y B (pueden ser negativos) y el operador. Retorna el resultado calculado (A op B). Si la cadena es nula o está mal formada, retorna 0.
OUTPUT: Código en C modular, sin main().
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
/* ia_sesion31_c.c - Fase 2: El Cientifico */
#include "api_sesion31.h"
#include <stdio.h>

const char *mnemonico(char op) {
    switch (op) {
        case '+': return "addq";
        case '-': return "subq";
        case '*': return "imulq";
        default:  return "nop";
    }
}

long ejecutar_tac(const char *tac) {
    if (!tac) return 0;
    
    char t[32];
    long a, b;
    char op;
    
    if (sscanf(tac, "%31s = %ld %c %ld", t, &a, &op, &b) == 4) {
        switch (op) {
            case '+': return a + b;
            case '-': return a - b;
            case '*': return a * b;
        }
    }
    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Ejecución de operaciones aritméticas en CPU

* ☑ Caso base y límites superados sin *Crash*.
* ☑ No existen accesos fuera de límites ni *Memory Leaks*.
* ☑ La complejidad teórica coincide con la implementada.

```text
!gcc -std=c11 -Wall -Wextra -Werror harness_sesion31_c.c artesano_sesion31_c.c -o test_artesano && ./test_artesano

=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas

TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion31.md
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
>La IA implementó la lectura usando sscanf(tac, "%31s = %ld %c %ld", ...). Aunque esto funciona para el harness, la IA omitió un caso borde de seguridad: el buffer char t[32] en su código. Si el nombre del temporal excediera los 31 caracteres, sscanf se detendría de forma segura gracias al %31s.
> Sin embargo, el verdadero problema ocurre si la instrucción está mal formada pero contiene números válidos. Por ejemplo: "t0 = 4 +". La IA retornaría 0 porque sscanf no lee los 4 elementos. Pero si el operador es inválido (ej. "t0 = 4 ? 5"), el switch de la IA no tiene un caso por defecto, por lo que el flujo del programa llegaría al final de la función sin un return explícito, devolviendo un valor indeterminado.
>
> Aunque mi versión del Artesano tampoco tiene un default en el if (porque el contrato solo pide +, - y *), para hacer el código robusto ante operadores desconocidos, se debería agregar un return 0; al final de la función. Lo detecté al revisar el flujo de control del código de la IA y notar que, en el caso de operadores inesperados, no se garantizaba un retorno seguro.

---
**Firma digital:** LeslieTamara14

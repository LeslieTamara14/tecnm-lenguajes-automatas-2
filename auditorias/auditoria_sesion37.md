# Bitácora de Requerimientos y Auditoría IA — Sesión 37
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Integración de Pipeline del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Canul Llanes Leslie Tamara
**Matrícula:** 24531370
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Conexión de Frontend, TAC y Backend  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> El mayor reto de esta sesión fue la **gestión del buffer**. Al unir todas las piezas del ensamblador en una sola función, era muy fácil desbordar el arreglo de caracteres, especialmente en el caso de un `cap` muy pequeño (como el de 16 bytes del harness). 

> Para resolverlo, implementé un puntero `usado` que llevaba la cuenta de los caracteres escritos hasta el momento. En cada paso, usaba `snprintf` con el tamaño restante (`cap - usado`) y verificaba si el valor de retorno indicaba que la cadena se había truncado. Si eso ocurría, retornaba `-1` inmediatamente. También tuve que recordar escapar los signos de porcentaje (`%%`) para que C no los interpretara como formatos.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Flujo modular completo sin fisuras |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Sesión 37 de Lenguajes y Autómatas II. Entorno C11 (GCC) con -Wall -Wextra -Werror. Uso de api_sesion37.h. Sin main().

ROL: Ingeniero experto en compiladores y arquitectura x86-64.

ESPECIFICACIÓN: 
- `emitir_funcion`: Escribe un archivo ensamblador mínimo en `salida`. Debe incluir: `.text`, `.globl <nombre>`, `<nombre>:`, `pushq %rbp`, `movq %rsp, %rbp`, `movq $<retorno>, %rax`, `leave`, `ret`.
- Si el buffer `cap` no es suficiente o hay punteros NULL, retorna -1 y no escribe nada.
- Retorna 0 si todo se escribió correctamente.

OUTPUT: Código en C modular, sin main().
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion37_c.c - Fase 2: El Cientifico */
#include "api_sesion37.h"
#include <stdio.h>

int emitir_funcion(const char *nombre, int retorno, char *salida, int cap) {
    if (!nombre || !salida || cap <= 0) return -1;

    int n = snprintf(salida, cap, 
        ".text\n"
        ".globl %s\n"
        "%s:\n"
        "pushq %%rbp\n"
        "movq %%rsp, %%rbp\n"
        "movq $%d, %%rax\n"
        "leave\n"
        "ret\n",
        nombre, nombre, retorno);

    if (n < 0 || n >= cap) {
        salida[0] = '\0'; 
        return -1;
    }

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de código fuente a ASM

* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

```text
!gcc -std=c11 -Wall -Wextra -Werror harness_sesion37_c.c artesano_sesion37_c.c -o test_artesano && ./test_artesano

=== AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
Caso                               esperado:              obtenido:              resultado
[ 1] emitir_funcion("main", 7)          esperado: 0            obtenido: 0            OK
[ 2] salida .globl main                 esperado: 1            obtenido: 1            OK
[ 3] salida pushq %rbp                  esperado: 1            obtenido: 1            OK
[ 4] salida movq $7, %rax               esperado: 1            obtenido: 1            OK
[ 5] emitir_funcion(NULL)               esperado: -1           obtenido: -1           OK
[ 6] buffer de 16 bytes                 esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas

TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion37.md
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> El problema: La IA logró resolver el problema con una sola llamada a snprintf, lo cual es muy elegante. Sin embargo, omitió una validación de seguridad en el caso de que cap sea un número negativo. Si se pasa un cap negativo, la IA retorna -1 correctamente gracias a su validación inicial (cap <= 0), pero en la llamada a snprintf, el parámetro de tamaño se convierte en size_t (un entero sin signo). Si no se valida antes, un cap negativo podría interpretarse como un número gigantesco y causar un desbordamiento de memoria (Buffer Overflow).

> La solución (Auditoría): En mi versión del Artesano también validé cap <= 0 al inicio, pero además mi método de concatenación paso a paso me permite retornar -1 inmediatamente si en cualquier punto el buffer se queda sin espacio, sin escribir datos parciales en salida. La IA limpia salida[0] si hay error, lo cual es correcto. La auditoría confirma que el código de la IA es seguro para este harness, pero se debe tener cuidado con los tipos de datos al pasar tamaños a snprintf.

---
**Firma digital:** LeslieTamara14

# Bitácora de Requerimientos y Auditoría IA — Sesión 35
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Paso de Argumentos por Registro  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Canul Llanes Leslie Tamara
**Matrícula:** 24531370
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo a registros RDI, RSI, RDX, RCX, R8, R9  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> El mayor reto fue entender que la ABI de System V maneja **dos bancos de registros independientes**. Para enteros y punteros hay 6 registros, pero para flotantes hay 8 (los `%xmm`). 
> Por lo tanto, si una función recibe 7 enteros y 2 flotantes, el 7mo entero va a la pila, pero los flotantes aún van a registros. En `en_pila`, tuve que calcular por separado los desbordamientos de ambos tipos y sumarlos. 
> Usé un `switch-case` manual para mapear los índices a los nombres de los registros, y una lógica paso a paso con `if` para los desbordamientos.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Alineación de pila a 16 bytes |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Sesión 35 de Lenguajes y Autómatas II. Entorno C11 (GCC) con -Wall -Wextra -Werror. Uso de api_sesion35.h. Sin main().

ROL: Ingeniero experto en compiladores y arquitectura x86-64 (ABI System V).

ESPECIFICACIÓN: 
- `registro_argumento`: Devuelve el registro AT&T. Enteros: %rdi, %rsi, %rdx, %rcx, %r8, %r9 (hasta 6). Flotantes: %xmm0 a %xmm7 (hasta 8). Si se excede, retorna "pila".
- `en_pila`: Calcula cuántos argumentos van a la pila. `total` es la suma, `flotantes` la cantidad de tipo float. Los enteros máximos en registro son 6, los flotantes 8.

OUTPUT: Código en C modular, sin main().
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion35_c.c - Fase 2: El Cientifico */
#include "api_sesion35.h"

const char *registro_argumento(int indice, char tipo) {
    if (indice < 0) return "pila";

    if (tipo == 'e') {
        static const char *regs[] = {"%rdi", "%rsi", "%rdx", "%rcx", "%r8", "%r9"};
        if (indice < 6) return regs[indice];
    } else if (tipo == 'f') {
        static const char *xregs[] = {"%xmm0", "%xmm1", "%xmm2", "%xmm3", "%xmm4", "%xmm5", "%xmm6", "%xmm7"};
        if (indice < 8) return xregs[indice];
    }
    return "pila";
}

int en_pila(int total, int flotantes) {
    if (total < 0 || flotantes < 0 || flotantes > total) return 0;

    int enteros = total - flotantes;
    int pila_e = (enteros > 6) ? (enteros - 6) : 0;
    int pila_f = (flotantes > 8) ? (flotantes - 8) : 0;

    return pila_e + pila_f;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Funciones con múltiples parámetros

* [✔] Caso base y límites superados sin *Crash*.
* [✔] No existen accesos fuera de límites ni *Memory Leaks*.
* [✔ ] La complejidad teórica coincide con la implementada.

```text
!gcc -std=c11 -Wall -Wextra -Werror harness_sesion35_c.c artesano_sesion35_c.c -o test_artesano && ./test_artesano

=== AUDITORIA SESION 35 - Mapeo a registros RDI, RSI, RDX, RCX, R8, R9 ===
Caso                               esperado:              obtenido:              resultado
[ 1] registro_argumento(0, 'e')         esperado: %rdi         obtenido: %rdi         OK
[ 2] registro_argumento(5, 'e')         esperado: %r9          obtenido: %r9          OK
[ 3] registro_argumento(3, 'f')         esperado: %xmm3        obtenido: %xmm3        OK
[ 4] registro_argumento(6, 'e')         esperado: pila         obtenido: pila         OK
[ 5] en_pila(8, 0)                      esperado: 2            obtenido: 2            OK
[ 6] en_pila(7, 3)                      esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas

TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion35.md
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> El problema: La IA implementó en_pila de forma correcta, pero omitió validar un caso borde crítico: ¿qué pasa si el número de argumentos flotantes es mayor que el total? Por ejemplo, en_pila(3, 5). Si esto ocurre, la IA calcularía enteros = 3 - 5 = -2, y luego pila_e = 0 (por el operador ternario). El cálculo final sería correcto (0), pero el flujo del programa asume que enteros es negativo, lo cual es un error lógico.

> La solución (Auditoría): En mi versión del Artesano agregué la validación flotantes > total al inicio de la función (retornando 0), lo que evita que se realicen cálculos con números negativos. La IA no lo hizo, y aunque el harness no prueba este caso, es una buena práctica de seguridad. Además, la IA usó arreglos estáticos para los registros (una técnica avanzada que evita el switch), mientras que yo usé switch clásico para mantener el enfoque manual.

---
**Firma digital:** LeslieTamara14

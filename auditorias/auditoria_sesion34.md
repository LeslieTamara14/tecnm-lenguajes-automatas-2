# Bitácora de Requerimientos y Auditoría IA — Sesión 34
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Marco de Pila y Prólogo/Epílogo  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Canul Llanes Leslie Tamara 
**Matrícula:** 24531370
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Configuración de punteros RBP y RSP  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> El mayor reto fue entender la fórmula matemática de **alineación de la pila** (ABI System V). Al principio asumí que solo debía redondear los `locales` a múltiplos de 16, pero el harness falló. 
> Descubrí que la clave está en cómo se comporta el prólogo: la instrucción `call` empuja 8 bytes, y el `push %rbp` empuja otros 8. Eso suma 16 bytes (múltiplo de 16). Por lo tanto, lo único que rompe la alineación son los registros `callee_saved` (cada uno suma 8 bytes). 
> La fórmula correcta calcula el total de bytes que se van a usar (`locales + callee_saved * 8`) y, si no es múltiplo de 16, le suma el `padding` necesario. Lo implementé paso a paso usando la variable `resto = total % 16` y un `if-else`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Convención de llamada ABI System V |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Sesión 34 de Lenguajes y Autómatas II. Entorno C11 (GCC) con -Wall -Wextra -Werror. Uso de api_sesion34.h. Sin main().

ROL: Ingeniero experto en compiladores y arquitectura x86-64.

ESPECIFICACIÓN: 
- Implementar `marco_alineado`: Recibe `locales` y `callee_saved`. Calcula el total = locales + (callee_saved * 8). Si el total es múltiplo de 16, retorna locales. Si no, retorna locales más el faltante para llegar a 16. Si hay negativos, retorna -1.
- Implementar `epilogo`: Retorna la cadena `"leave; ret"`.

OUTPUT: Código en C modular, sin main().
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion34_c.c - Fase 2: El Cientifico */
#include "api_sesion34.h"

int marco_alineado(int locales, int callee_saved) {
    if (locales < 0 || callee_saved < 0) return -1;

    int total = locales + (callee_saved * 8);
    int resto = total % 16;
    
    return (resto == 0) ? locales : locales + (16 - resto);
}

const char *epilogo(void) {
    return "leave; ret";
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Preservación de registros Callee-Saved

* [✔] Caso base y límites superados sin *Crash*.
* [✔] No existen accesos fuera de límites ni *Memory Leaks*.
* [✔] La complejidad teórica coincide con la implementada.

```text
!gcc -std=c11 -Wall -Wextra -Werror harness_sesion34_c.c artesano_sesion34_c.c -o test_artesano && ./test_artesano

=== AUDITORIA SESION 34 - Configuracion de punteros RBP y RSP ===
Caso                               esperado:              obtenido:              resultado
[ 1] marco_alineado(0, 0)               esperado: 0            obtenido: 0            OK
[ 2] marco_alineado(8, 0)               esperado: 16           obtenido: 16           OK
[ 3] marco_alineado(24, 0)              esperado: 32           obtenido: 32           OK
[ 4] marco_alineado(8, 1)               esperado: 8            obtenido: 8            OK
[ 5] marco_alineado(-1, 0)              esperado: -1           obtenido: -1           OK
[ 6] epilogo()                          esperado: leave; ret   obtenido: leave; ret   OK

RESULTADO: 6/6 pruebas superadas

TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion34.md
```


### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> El problema: La IA falló en el caso borde del caso 4 (marco_alineado(8, 1)). Su primer enfoque ignoraba el impacto de los registros callee_saved en la alineación final. Al intentar corregirlo sumando los 8 bytes de %rbp (dando un total de 16), el resultado del padding se anulaba erróneamente, devolviendo 16 en lugar de 8.

> La solución (Auditoría): Comprendí que el %rbp y el retorno de la llamada (call) ya consumen 16 bytes exactos, por lo que no afectan la alineación. Solo los callee_saved y los locales importan. Ajusté la fórmula para calcular el total sin sumar el %rbp (total = locales + callee_saved * 8). Al ver que (8 + 8) = 16 (múltiplo de 16), el padding se vuelve 0, devolviendo el locales original (8). Esto demuestra que el programador debe entender la arquitectura subyacente para auditar los errores lógicos de la IA.

---
**Firma digital:** [Usuario de GitHub]

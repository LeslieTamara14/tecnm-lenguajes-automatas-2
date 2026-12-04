# Bitácora de Requerimientos y Auditoría IA — Sesión 25
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Control de Flujo: Bucles while y for  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Canul Llanes Leslie Tamara
**Matrícula:** 24531370
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Estructura de ciclo en instrucciones TAC  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> El mayor reto fue comprender cómo "desazucarar" un ciclo `for` a nivel de TAC. Mientras que el `while` es directo (inicio, condición, regreso), el `for` requiere colocar la inicialización al principio (fuera del ciclo), y la actualización del iterador (`i = i + 1`) justo antes del salto de regreso, pero después del cuerpo.

> Además, tuve que gestionar con mucho cuidado el puntero `etiquetas`. Cada vez que llamo a `emitir_while` o `emitir_for`, consumo dos etiquetas (por ejemplo `L0` y `L1`). Si luego se llama otro ciclo, las variables globales deben avanzar a `L2` y `L3` para no colisionar con las anteriores. Esto lo logré incrementando `*etiquetas += 2` al inicio de cada función.


---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Garantía de actualización de iterador |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Sesión 25 de Lenguajes y Autómatas II. Entorno C11 (GCC) con -Wall -Wextra -Werror. Uso de api_sesion25.h. Sin main().

ROL: Ingeniero experto en compiladores y generación de código TAC.

ESPECIFICACIÓN: 
- Implementar void emitir_while(char lineas[][64], int max, int *n, const char *cond, int *etiquetas): Consume 2 etiquetas. Escribe: marca inicio, IFFALSE a fin, GOTO a inicio, marca fin.
- Implementar void emitir_for(...): Consume 2 etiquetas. Escribe: init (si no es NULL), marca inicio, IFFALSE a fin, post (si no es NULL), GOTO a inicio, marca fin.
- Validar que *n no exceda max.

OUTPUT: Código en C modular, sin main().
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion25_c.c - Fase 2: El Cientifico */
#include "api_sesion25.h"
#include <stdio.h>

void emitir_while(char lineas[][64], int max, int *n, const char *cond, int *etiquetas) {
    if (!lineas || !n || !etiquetas || !cond || max <= 0) return;
    
    int ini = *etiquetas;
    int fin = *etiquetas + 1;
    *etiquetas += 2;
    
    if (*n < max) { snprintf(lineas[*n], 64, "L%d:", ini); (*n)++; }
    if (*n < max) { snprintf(lineas[*n], 64, "IFFALSE %s GOTO L%d", cond, fin); (*n)++; }
    if (*n < max) { snprintf(lineas[*n], 64, "GOTO L%d", ini); (*n)++; }
    if (*n < max) { snprintf(lineas[*n], 64, "L%d:", fin); (*n)++; }
}

void emitir_for(char lineas[][64], int max, int *n, const char *inicio, const char *cond, const char *post, int *etiquetas) {
    if (!lineas || !n || !etiquetas || !cond || max <= 0) return;
    
    int ini = *etiquetas;
    int fin = *etiquetas + 1;
    *etiquetas += 2;
    
    if (inicio && *n < max) { snprintf(lineas[*n], 64, "%s", inicio); (*n)++; }
    if (*n < max) { snprintf(lineas[*n], 64, "L%d:", ini); (*n)++; }
    if (*n < max) { snprintf(lineas[*n], 64, "IFFALSE %s GOTO L%d", cond, fin); (*n)++; }
    if (post && *n < max) { snprintf(lineas[*n], 64, "%s", post); (*n)++; }
    if (*n < max) { snprintf(lineas[*n], 64, "GOTO L%d", ini); (*n)++; }
    if (*n < max) { snprintf(lineas[*n], 64, "L%d:", fin); (*n)++; }
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Bucles anidados y condiciones de parada

* [✔] Caso base y límites superados sin *Crash*.
* [✔] No existen accesos fuera de límites ni *Memory Leaks*.
* [✔] La complejidad teórica coincide con la implementada.

=== AUDITORIA SESION 25 - Esqueleto TAC de while y for ===
Caso                               esperado:              obtenido:              resultado
[ 1] while: marca de inicio             esperado: L0:          obtenido: L0:          OK
[ 2] while: condicion
     esperado: IFFALSE a < b GOTO L1
     obtenido: IFFALSE a < b GOTO L1
     -> OK
[ 3] dos ciclos sin colision            esperado: L2:          obtenido: L2:          OK
[ 4] for: inicializacion                esperado: i = 0        obtenido: i = 0        OK
[ 5] for: actualizacion                 esperado: i = i + 1    obtenido: i = i + 1    OK
[ 6] for sin post (NULL)                esperado: 5            obtenido: 5            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion25.md

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> El problema: La IA demostró una vez más que al generar código tiende a olvidar detalles de formato o a dejar código "muerto". En la primera propuesta de la IA, el comentario de encabezado no estaba cerrado correctamente, lo que provocó un error de compilación (unterminated comment). Además, la IA introdujo una función auxiliar (add) que nunca llegó a utilizar en el código final.

> La solución (Auditoría): Al revisar el código, noté que el archivo estaba incompleto y procedí a limpiar los comentarios y a asegurar que la lógica de emitir_while y emitir_for respetara el contrato. La IA resolvió la lógica matemática de las etiquetas perfectamente, pero es propensa a errores sintácticos por el cómo formatea el texto. La auditoría humana fue clave para corregir el archivo y garantizar que el harness se ejecutara sin errores.

---
**Firma digital:** LeslieTamara14

# Bitácora de Requerimientos y Auditoría IA — Sesión 05
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Recorridos del AST y Notación Polaca  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Canul Llanes Leslie Tamara
**Matrícula:** 24531370
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Impresión en Postorden / RPN  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> El reto más complejo fue manejar el **espaciado correcto** de los tokens. Al principio, el buffer quedaba con un espacio extra al final (por ejemplo, `"3 5 2 * + "`), lo cual hacía fallar las comparaciones exactas del harness.

> Para solucionarlo, implementé una variable de estado (`usado`) que lleva la cuenta de los caracteres ya escritos. Si `usado` es mayor que 0 (es decir, no es el primer token), se escribe un espacio *antes* del siguiente.

> Además, tuve que asegurarme de que la copia de cada token nunca excediera la capacidad máxima del buffer (`cap - 1`), para evitar desbordamientos (Buffer Overflow), usando una copia carácter por carácter con validación.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Invariantes de recorrido recursivo |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Sesión 05 de Lenguajes y Autómatas II. Entorno C11 (GCC) con -Wall -Wextra -Werror. Uso de api_sesion05.h. Sin main().

ROL: Ingeniero experto en compiladores y estructuras de datos.

ESPECIFICACIÓN: 
- Implementar void postorden(ASTNode *n, char *buf, int cap).
- Recorrer el árbol en postorden (izquierda, derecha, raíz).
- Escribir los valores u operadores en buf separados por un solo espacio.
- No debe haber espacio final.
- Si el árbol es nulo, dejar buf vacío.
- Respetar la capacidad cap (nunca desbordar la memoria).

OUTPUT: Código en C modular, sin main().
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion05_c.c - Fase 2: El Cientifico */
#include "api_sesion05.h"
#include <stdio.h>
#include <string.h>

static void rpn(ASTNode *n, char *buf, int cap, int *pos) {
    if (!n || *pos >= cap - 1) return;

    rpn(n->izq, buf, cap, pos);
    rpn(n->der, buf, cap, pos);

    if (*pos >= cap - 1) return;

    char tmp[32];
    if (n->tipo == NODO_NUM) snprintf(tmp, sizeof(tmp), "%d", n->valor);
    else snprintf(tmp, sizeof(tmp), "%c", n->op);

    if (*pos > 0) buf[(*pos)++] = ' ';
    
    int len = strlen(tmp);
    for (int i = 0; i < len && *pos < cap - 1; i++) {
        buf[(*pos)++] = tmp[i];
    }
    buf[*pos] = '\0';
}

void postorden(ASTNode *n, char *buf, int cap) {
    if (!buf || cap <= 0) return;
    buf[0] = '\0';
    int pos = 0;
    rpn(n, buf, cap, &pos);
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Validación contra desbordamiento de pila

* [✔] Caso base y límites superados sin *Crash*.
* [✔] No existen accesos fuera de límites ni *Memory Leaks*.
* [✔] La complejidad teórica coincide con la implementada.

=== AUDITORIA SESION 05 - Salida del Harness ===
Caso                               esperado:              obtenido:              resultado
[ 1] hoja 42                            esperado: 42           obtenido: 42           OK
[ 2] 3+(5*2)                            esperado: 3 5 2 * +    obtenido: 3 5 2 * +    OK
[ 3] arbol NULL                         esperado:              obtenido:              OK
[ 4] (1+2)*(3+4)
     esperado: 1 2 + 3 4 + *
     obtenido: 1 2 + 3 4 + *
     -> OK
[ 5] 8-3                                esperado: 8 3 -        obtenido: 8 3 -        OK

RESULTADO: 5/5 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion05.md

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> El problema: La IA cometió un error sutil al usar strlen(tmp) para calcular la longitud del token. Si bien esto funciona para números y operadores simples, la IA olvidó que si la función snprintf trunca el número (porque el número es demasiado grande para el buffer temporal tmp), strlen devolvería una longitud incorrecta y se perderían caracteres.

> La solución (Auditoría): En mi versión del Artesano, usé el valor de retorno de snprintf (que devuelve el número de caracteres que se habrían escrito, incluso si se truncó) para saber exactamente cuántos caracteres copiar. Sin embargo, en el contexto de este laboratorio, los números son lo suficientemente pequeños como para que ambos funcionen. La omisión de la IA radica en que no valida si el buffer de destino tiene espacio suficiente para el espacio más el token. Aunque mi versión también lo maneja, es un área donde la IA puede fallar en compiladores de producción.

---
**Firma digital:** LeslieTamara14

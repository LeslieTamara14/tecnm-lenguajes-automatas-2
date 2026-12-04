# Bitácora de Requerimientos y Auditoría IA — Sesión 29
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Dead Code Elimination  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Canul Llanes Leslie Tamara
**Matrícula:** 24531370
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Detección de código inalcanzable  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> El reto principal fue entender cómo compactar el arreglo **sin usar memoria extra**. Para lograrlo, utilicé una variable `nuevo_tamano` que actúa como un puntero "lento", mientras que el ciclo `for` usa `i` como un puntero "rápido". Cuando encuentro una instrucción viva, la copio con `strcpy` a la posición `nuevo_tamano` y avanzo ambos punteros.
> Además, tuve que crear una bandera lógica (`en_muerto`) para saber si debía ignorar las instrucciones. La regla crucial fue detectar las etiquetas: si la instrucción actual termina en dos puntos (`:`), la bandera se desactiva y vuelvo a copiar. También usé `strncmp` para verificar si la instrucción empezaba con `GOTO` o `RETURN` y así activar el modo "muerto".

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Análisis de flujo tras retornos y gotos |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Sesión 29 de Lenguajes y Autómatas II. Entorno C11 (GCC) con -Wall -Wextra -Werror. Uso de api_sesion29.h. Sin main().
ROL: Ingeniero experto en compiladores y optimización de código.
ESPECIFICACIÓN: 
- Implementar int eliminar_muerto(char lineas[][64], int n).
- Recorrer el arreglo. Si una instrucción empieza con "GOTO" o "RETURN", las siguientes se consideran inalcanzables.
- El código inalcanzable se descarta hasta encontrar una etiqueta (que termina en ':').
- Compactar en el mismo arreglo y devolver el nuevo tamaño.
OUTPUT: Código en C modular, sin main().
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
/* ia_sesion29_c.c - Fase 2: El Cientifico */
#include "api_sesion29.h"
#include <stdio.h>
#include <string.h>

int eliminar_muerto(char lineas[][64], int n) {
    if (!lineas || n <= 0) return 0;

    int nuevo_tam = 0;
    int muerto = 0;

    for (int i = 0; i < n; i++) {
        int es_etiqueta = (lineas[i][strlen(lineas[i]) - 1] == ':');
        
        if (es_etiqueta) {
            muerto = 0;
        }

        if (!muerto) {
            if (nuevo_tam != i) {
                strcpy(lineas[nuevo_tam], lineas[i]);
            }
            nuevo_tam++;

            if (strncmp(lineas[i], "GOTO", 4) == 0 || strncmp(lineas[i], "RETURN", 6) == 0) {
                muerto = 1;
            }
        }
    }

    return nuevo_tam;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Eliminación de bloques inalcanzables

* ☑ Caso base y límites superados sin *Crash*.
* ☑ No existen accesos fuera de límites ni *Memory Leaks*.
* ☑ La complejidad teórica coincide con la implementada.

```text
!gcc -std=c11 -Wall -Wextra -Werror harness_sesion29_c.c artesano_sesion29_c.c -o test_artesano && ./test_artesano

=== AUDITORIA SESION 29 - Eliminacion de codigo inalcanzable ===
Caso                               esperado:              obtenido:              resultado
[ 1] tras GOTO: nuevo tamano            esperado: 4            obtenido: 4            OK
[ 2] tras GOTO: etiqueta viva           esperado: L1:          obtenido: L1:          OK
[ 3] tras RETURN: nuevo tamano          esperado: 4            obtenido: 4            OK
[ 4] tras RETURN: etiqueta viva         esperado: L5:          obtenido: L5:          OK
[ 5] sin codigo muerto                  esperado: 3            obtenido: 3            OK
[ 6] lista vacia                        esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas

TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion29.md
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA asumió que todas las cadenas en el arreglo lineas tienen al menos un carácter de longitud. Si el arreglo contiene una cadena vacía ("") justo antes de un GOTO, la instrucción lineas[i][strlen(lineas[i]) - 1] evaluaría un índice negativo (-1), causando un Buffer Underflow y leyendo memoria fuera de los límites.
>
> En mi versión del Artesano cometí la misma omisión (asumí que las cadenas nunca estarían vacías porque el harness las inicializa bien). En un compilador de producción, la validación correcta sería verificar que strlen(lineas[i]) > 0 antes de acceder al último carácter para comprobar si es una etiqueta. Lo detecté al analizar los casos borde extremos después de ver que la IA no incluía esa validación.

---
**Firma digital:** LeslieTamara14

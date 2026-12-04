# Bitácora de Requerimientos y Auditoría IA — Sesión 33
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Derramamiento a Memoria (Spilling)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Canul Llanes Leslie Tamara
**Matrícula:** 24531370
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Manejo de pila ante agotamiento de registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> El reto principal al codificar a mano fue comprender la **heurística de desalojo**. Cuando el compilador se queda sin registros, no puede simplemente elegir una variable al azar; debe elegir la que "duela menos" sacar de la CPU. La regla del "próximo uso más lejano" (Belady's algorithm) dicta que si una variable no se usará hasta dentro de 20 instrucciones, es la mejor candidata para ir a la pila, ya que no retrasará la ejecución.
> Además, tuve que manejar el caso de **empate**: si dos variables se usan en el mismo momento futuro, el contrato pide desalojar la de índice menor. Lo resolví comparando con `<` en lugar de `<=` en mi ciclo `for`, asegurando que la primera variable encontrada se quede con el título de víctima.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Instrucciones push/pop hacia stack frame |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Sesión 33 de Lenguajes y Autómatas II. Entorno C11 (GCC) con -Wall -Wextra -Werror. Uso de api_sesion33.h. Sin main().

ROL: Ingeniero experto en compiladores y asignación de registros.

ESPECIFICACIÓN: 
- `ranuras_derrame`: Calcula cuántas variables no caben. Retorna 0 si las vivas son menores o iguales a los registros, sino retorna la diferencia.
- `victima_desalojo`: Recibe un arreglo de "próximos usos". Retorna el índice del valor con el próximo uso más lejano. Si hay empate, retorna el índice menor. Si el arreglo es NULL o n=0, retorna -1.

OUTPUT: Código en C modular, sin main().
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion33_c.c - Fase 2: El Cientifico */
#include "api_sesion33.h"

int ranuras_derrame(int vivas, int registros) {
    if (vivas <= registros) return 0;
    return vivas - registros;
}

int victima_desalojo(const int *proximos, int n) {
    if (!proximos || n <= 0) return -1;
    
    int victima = 0;
    for (int i = 1; i < n; i++) {
        if (proximos[i] > proximos[victima]) {
            victima = i;
        }
    }
    return victima;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estrés con más de 10 variables activas

* [✔] Caso base y límites superados sin *Crash*.
* [✔] No existen accesos fuera de límites ni *Memory Leaks*.
* [✔] La complejidad teórica coincide con la implementada.

```text
!gcc -std=c11 -Wall -Wextra -Werror harness_sesion33_c.c artesano_sesion33_c.c -o test_artesano && ./test_artesano

=== AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] ranuras_derrame(12, 8)             esperado: 4            obtenido: 4            OK
[ 2] ranuras_derrame(10, 8)             esperado: 2            obtenido: 2            OK
[ 3] ranuras_derrame(3, 8)              esperado: 0            obtenido: 0            OK
[ 4] victima_desalojo({1,9,4}, 3)       esperado: 1            obtenido: 1            OK
[ 5] victima_desalojo({2,2,2}, 3)       esperado: 0            obtenido: 0            OK
[ 6] victima_desalojo(NULL, 0)          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas

TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md
```


### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> El problema: La IA omitió validar que el número de registros pudiera ser un valor negativo en ranuras_derrame. Si el compilador se llama con registros = -1, la IA simplemente haría vivas - (-1), devolviendo un número mayor que las variables vivas.

> La solución (Auditoría): En mi versión del Artesano tampoco agregué la validación de negativos porque el contrato no lo pide y el harness no lo prueba, pero en un compilador real, un número negativo de registros sería un error fatal de configuración del backend. En victima_desalojo, tanto la IA como yo validamos correctamente que el puntero no sea NULL y que n > 0. Lo detecté al revisar los tipos de argumentos que el contrato especifica.



---
**Firma digital:** LeslieTamara14

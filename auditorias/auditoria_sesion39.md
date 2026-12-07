# Bitácora de Requerimientos y Auditoría IA — Sesión 39
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Auditoría de Rendimiento y Memoria  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Canul Llanes Leslie Tamara
**Matrícula:** 24531370
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Inspección de tiempos y fugas de memoria  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
>  El mayor reto fue entender la lógica del **Arena Allocation** en `bloques_arena`. A diferencia de una memoria dinámica tradicional, los bloques de la arena no comparten espacio sobrante. Por lo tanto, si necesito 33,000 bytes y cada bloque es de 4,096 bytes, debo hacer una división entera y, si hay residuo, sumar un bloque extra. 
> En `fugas_en_log`, tuve que validar la consistencia. Aprendí que si en cualquier punto de la lectura el número de liberaciones (`f`) supera al de reservas (`m`), la bitácora es inválida y debo abortar retornando -1. Usé `strtok` para separar por espacios y `strcmp` para identificar las letras.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Compilador sin memory leaks en Heap |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Sesión 39 de Lenguajes y Autómatas II. Entorno C11 (GCC) con -Wall -Wextra -Werror. Uso de api_sesion39.h. Sin main().
ROL: Ingeniero experto en compiladores y auditoría de memoria.
ESPECIFICACIÓN: 
- `bloques_arena`: Retorna cuántos bloques de tamaño `bloque` se necesitan para alojar `objetos` de `tamano` bytes. Los bloques no se comparten entre objetos (el total de bytes debe dividirse hacia arriba).
- `fugas_en_log`: Recibe una bitácora con tokens `m` (reserva) y `f` (liberación). Retorna la diferencia (`m - f`). Si hay más `f` que `m` o un token inválido, retorna -1.
OUTPUT: Código en C modular, sin main().

```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion39_c.c - Fase 2: El Cientifico */
#include "api_sesion39.h"
#include <string.h>

int bloques_arena(int objetos, int tamano, int bloque) {
    if (objetos <= 0 || tamano <= 0 || bloque <= 0) return 0;
    
    long total = (long)objetos * tamano;
    long b = total / bloque;
    if (total % bloque != 0) b++;
    
    return (int)b;
}

int fugas_en_log(const char *log) {
    if (!log) return 0;

    int vivos = 0;
    char buf[256];
    strncpy(buf, log, sizeof(buf) - 1);
    buf[sizeof(buf) - 1] = '\0';

    char *tok = strtok(buf, " ");
    while (tok) {
        if (!strcmp(tok, "m")) {
            vivos++;
        } else if (!strcmp(tok, "f")) {
            vivos--;
            if (vivos < 0) return -1;
        } else {
            return -1;
        }
        tok = strtok(NULL, " ");
    }
    return vivos;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de programas largos

* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

```text
!gcc -std=c11 -Wall -Wextra -Werror harness_sesion39_c.c artesano_sesion39_c.c -o test_artesano && ./test_artesano

=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 5] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 6] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas

TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md
```
 

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> El problema: La IA calculó correctamente los bloques de arena usando long para evitar desbordamientos, lo cual es una buena práctica. Sin embargo, tanto la IA como mi Artesano omitimos manejar el caso en el que el tamaño del bloque es 0. Aunque validamos bloque <= 0 retornando 0, en un compilador real, un bloque de tamaño 0 es un error de configuración fatal.

> La solución (Auditoría): En mi versión validé los tres parámetros al inicio (objetos <= 0 || tamano <= 0 || bloque <= 0). Esto asegura que el programa no intente hacer una división por cero (que causaría un crash). La IA también lo validó, por lo que en este aspecto ambos somos robustos. La diferencia es que la IA usó strncpy para copiar la bitácora, mientras que yo usé snprintf, pero ambas técnicas son seguras.

---
**Firma digital:** LeslieTamara14

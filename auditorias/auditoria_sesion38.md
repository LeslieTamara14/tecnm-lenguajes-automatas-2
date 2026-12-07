# Bitácora de Requerimientos y Auditoría IA — Sesión 38
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Enlace y Creación de Binarios ELF  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Nombre Completo]  
**Matrícula:** [No. de Control]  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Llamada a ensamblador as y enlazador gcc  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> El reto de esta sesión se dividió en dos partes. Primero, entender que el código de salida (`$?`) que ve el shell solo ocupa **8 bits**. Por eso, si una función `main` devuelve `-1` o `256`, el sistema operativo lo trunca a `255` o `0` respectivamente. Utilicé una máscara de bits (`& 0xFF`) para simularlo.
> El segundo reto fue parsear la cadena de texto de la tabla de símbolos. Aprendí que `strtok` modifica la cadena original, por lo que tuve que hacer una copia de seguridad (`copia`) antes de separar por espacios. Luego, para saber si un símbolo estaba indefinido, revisaba que los últimos dos caracteres de cada token fueran `:` y `U`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Generación de binario ejecutable nativo |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Sesión 38 de Lenguajes y Autómatas II. Entorno C11 (GCC) con -Wall -Wextra -Werror. Uso de api_sesion38.h. Sin main().

ROL: Ingeniero experto en compiladores y sistemas operativos.

ESPECIFICACIÓN: 
- `codigo_salida`: Retorna retorno_main & 0xFF para emular el recorte a 8 bits del shell.
- `simbolos_sin_resolver`: Recorre la tabla de símbolos (separados por espacios). Retorna cuántos terminan en ":U". Si la tabla es vacía o NULL, retorna 0.

OUTPUT: Código en C modular, sin main().
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion38_c.c - Fase 2: El Cientifico */
#include "api_sesion38.h"
#include <string.h>

int codigo_salida(int retorno_main) {
    return retorno_main & 0xFF;
}

int simbolos_sin_resolver(const char *tabla) {
    if (!tabla || !*tabla) return 0;

    int n = 0;
    char buf[512];
    strncpy(buf, tabla, sizeof(buf) - 1);
    buf[sizeof(buf) - 1] = '\0';

    char *tok = strtok(buf, " ");
    while (tok) {
        size_t len = strlen(tok);
        if (len >= 2 && tok[len - 2] == ':' && tok[len - 1] == 'U') {
            n++;
        }
        tok = strtok(NULL, " ");
    }
    return n;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Comprobación de código de salida ($?)

* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

```text
!gcc -std=c11 -Wall -Wextra -Werror harness_sesion38_c.c artesano_sesion38_c.c -o test_artesano && ./test_artesano

=== AUDITORIA SESION 38 - Llamada a ensamblador as y enlazador gcc ===
Caso                               esperado:              obtenido:              resultado
[ 1] codigo_salida(42)                  esperado: 42           obtenido: 42           OK
[ 2] codigo_salida(256)                 esperado: 0            obtenido: 0            OK
[ 3] codigo_salida(-1)                  esperado: 255          obtenido: 255          OK
[ 4] simbolos_sin_resolver("printf:U malloc:U main:T")
     esperado: 2
     obtenido: 2
     OK
[ 5] simbolos_sin_resolver("")
     esperado: 0
     obtenido: 0
     OK
[ 6] simbolos_sin_resolver("main:T")
     esperado: 0
     obtenido: 0
     OK

RESULTADO: 6/6 pruebas superadas

TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion38.md
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> El problema: La IA usó strncpy para copiar la cadena antes de aplicar strtok, lo cual es correcto. Sin embargo, omitió una validación crucial: si la tabla de símbolos es extremadamente larga (más de 511 caracteres), strncpy truncaría la cadena y el último token podría quedar cortado, afectando el conteo.

> La solución (Auditoría): En mi versión del Artesano también usé una copia (aunque con snprintf, que garantiza el terminador nulo). Para hacerlo completamente robusto, se debería calcular dinámicamente el tamaño de la cadena con malloc. Pero para el alcance del laboratorio y del harness, ambas implementaciones son correctas y seguras. La diferencia es que la IA usó size_t para la longitud, lo cual es una buena práctica para evitar desbordamientos con enteros con signo.

---
**Firma digital:** LeslieTamara14

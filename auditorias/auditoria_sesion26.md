# Bitácora de Requerimientos y Auditoría IA — Sesión 26
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** TAC para Llamadas a Funciones  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** [Nombre Completo]  
**Matrícula:** [No. de Control]  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Instrucciones param, call y return  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> El mayor desafío al codificar la función `emitir_llamada` a mano fue manejar la lógica de los argumentos opcionales (`a1`, `a2`). Debía emitir un `PARAM` solo si el argumento no era NULL, y llevar un conteo exacto (`emitidos`) para colocarlo en la instrucción `CALL` (ej. `CALL f, 2`). 
> Además, tuve que diferenciar entre una llamada con retorno (cuando se pasa un puntero `resultado` no nulo, generando `_t0 = CALL f, N`) y una llamada a una función `void` (solo `CALL f, N`). Para la función `emitir_return`, el reto fue usar `snprintf` de manera segura para evitar desbordamientos de memoria al momento de construir la cadena `RETURN valor` o simplemente `RETURN` si el valor era nulo.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Convención de paso de argumentos TAC |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Sesión 26 de Lenguajes y Autómatas II. Entorno C11 (GCC) con -Wall -Wextra -Werror. Uso de api_sesion26.h. Sin main().
ROL: Ingeniero experto en compiladores y generación de código TAC.
ESPECIFICACIÓN: 
- Implementar int emitir_llamada(...): Emite PARAM para a1 y a2 (si no son NULL). Emite "CALL funcion, N" donde N es el número de argumentos emitidos. Si el puntero 'resultado' no es NULL, formatear como "resultado = CALL funcion, N". Retornar N.
- Implementar void emitir_return(...): Escribe "RETURN valor" si el valor no es NULL, o "RETURN" si es NULL. Respetar el límite cap usando snprintf.
OUTPUT: Código en C modular, sin main().
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
/* ia_sesion26_c.c - Fase 2: El Cientifico */
#include "api_sesion26.h"
#include <stdio.h>

int emitir_llamada(char lineas[][64], int max, int *n, const char *funcion, const char *a1, const char *a2, const char *resultado) {
    if (!lineas || !n || !funcion || max <= 0) return 0;

    int args = 0;

    if (a1 && *n < max) {
        snprintf(lineas[*n], 64, "PARAM %s", a1);
        (*n)++; args++;
    }

    if (a2 && *n < max) {
        snprintf(lineas[*n], 64, "PARAM %s", a2);
        (*n)++; args++;
    }

    if (*n < max) {
        if (resultado) {
            snprintf(lineas[*n], 64, "%s = CALL %s, %d", resultado, funcion, args);
        } else {
            snprintf(lineas[*n], 64, "CALL %s, %d", funcion, args);
        }
        (*n)++;
    }

    return args;
}

void emitir_return(char *dst, int cap, const char *valor) {
    if (!dst || cap <= 0) return;
    
    if (valor) {
        snprintf(dst, cap, "RETURN %s", valor);
    } else {
        snprintf(dst, cap, "RETURN");
    }
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Llamadas anidadas f(g(x))

* ☑ Caso base y límites superados sin *Crash*.
* ☑ No existen accesos fuera de límites ni *Memory Leaks*.
* ☑ La complejidad teórica coincide con la implementada.

# Auditoría Sesión 26 - Llamadas, Parámetros y Retorno

## Compilación y ejecución (Artesano)

```bash
!gcc -std=c11 -Wall -Wextra -Werror harness_sesion26_c.c artesano_sesion26_c.c -o test_artesano && ./test_artesano
```

### Salida obtenida

```
=== AUDITORIA SESION 26 - Llamadas, parametros y retorno ===

Caso                               esperado:              obtenido:              resultado

[ 1] PARAM x
     esperado: PARAM x
     obtenido: PARAM x
     OK

[ 2] PARAM y
     esperado: PARAM y
     obtenido: PARAM y
     OK

[ 3] CALL con dos argumentos
     esperado: _t0 = CALL f, 2
     obtenido: _t0 = CALL f, 2
     -> OK

[ 4] llamada anidada f(g(x))
     esperado: _t1 = CALL f, 1
     obtenido: _t1 = CALL f, 1
     -> OK

[ 5] CALL sin argumentos
     esperado: _t0 = CALL p, 0
     obtenido: _t0 = CALL p, 0
     -> OK

[ 6] RETURN con valor
     esperado: RETURN _t0
     obtenido: RETURN _t0
     OK

RESULTADO: 6/6 pruebas superadas

TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion26.md
```

---

## Compilación y ejecución (IA)

```bash
!gcc -std=c11 -Wall -Wextra -Werror harness_sesion26_c.c ia_sesion26_c.c -o test_ia && ./test_ia
```

### Salida obtenida

```
=== AUDITORIA SESION 26 - Llamadas, parametros y retorno ===

Caso                               esperado:              obtenido:              resultado

[ 1] PARAM x
     esperado: PARAM x
     obtenido: PARAM x
     OK

[ 2] PARAM y
     esperado: PARAM y
     obtenido: PARAM y
     OK

[ 3] CALL con dos argumentos
     esperado: _t0 = CALL f, 2
     obtenido: _t0 = CALL f, 2
     -> OK

[ 4] llamada anidada f(g(x))
     esperado: _t1 = CALL f, 1
     obtenido: _t1 = CALL f, 1
     -> OK

[ 5] CALL sin argumentos
     esperado: _t0 = CALL p, 0
     obtenido: _t0 = CALL p, 0
     -> OK

[ 6] RETURN con valor
     esperado: RETURN _t0
     obtenido: RETURN _t0
     OK

RESULTADO: 6/6 pruebas superadas

TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion26.md
```
---

## Resultado esperado

Si la implementación es correcta, la última línea mostrada por el *harness* debe ser:

```text
RESULTADO: 6/6 pruebas superadas
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> El problema: La IA demostró una vez más que al generar código tiende a olvidar detalles de formato o a dejar código "muerto". En la primera propuesta de la IA, el comentario de encabezado no estaba cerrado correctamente, lo que provocó un error de compilación (unterminated comment). Además, la IA introdujo una función auxiliar (add) que nunca llegó a utilizar en el código final.

> La solución (Auditoría): Al revisar el código, noté que el archivo estaba incompleto y procedí a limpiar los comentarios y a asegurar que la lógica de emitir_while y emitir_for respetara el contrato. La IA resolvió la lógica matemática de las etiquetas perfectamente, pero es propensa a errores sintácticos por el cómo formatea el texto. La auditoría humana fue clave para corregir el archivo y garantizar que el harness se ejecutara sin errores.

---
**Firma digital:** LeslieTamara14

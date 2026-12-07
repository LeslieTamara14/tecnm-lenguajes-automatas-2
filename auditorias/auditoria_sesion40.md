# Bitácora de Requerimientos y Auditoría IA — Sesión 40
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 4: Demostración Final del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Canul Llanes Leslie Tamara 
**Matrícula:** 24531370
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Compilador Modular Funcional Completo  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> El mayor reto en este Hito Final fue manejar el **flujo de control del bucle principal**. A diferencia de un compilador tradicional que genera código, aquí debía interpretar el código paso a paso.

> Tuve que asegurarme de que la función `return` cortara la ejecución inmediatamente (con un `return` de C) y no siguiera procesando sentencias posteriores. También tuve que manejar el "lookahead" de las variables: si el programa decía `x = 5; y = x * 3`, al evaluar `y`, `x` ya debía estar en la tabla de variables con su valor (5). Finalmente, para evitar bucles infinitos si el texto tenía caracteres extraños, agregué un avance forzado del puntero (`p++`) cuando no se reconocía ni una asignación ni un `return`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Reporte Final de Arquitectura y Pruebas |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Sesión 40 de Lenguajes y Autómatas II. Entorno C11 (GCC) con -Wall -Wextra -Werror. Uso de api_sesion40.h. Sin main().

ROL: Ingeniero experto en compiladores e intérpretes.

ESPECIFICACIÓN: 
- Implementar `ejecutar_programa`. Recorrer las sentencias separadas por `;`.
- Si encuentra `return`, evaluar la expresión y terminar.
- Si encuentra una asignación `x = expr`, evaluar y guardar en la tabla de variables (máximo 16).
- Variables no asignadas valen 0. Si no hay `return`, retornar 0.

OUTPUT: Código en C modular, sin main().
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion40_c.c - Fase 2: El Cientifico */
#include "api_sesion40.h"
#include <stdio.h>
#include <string.h>
#include <ctype.h>

const char *saltar(const char *p) {
    while (*p == ' ' || *p == '\t' || *p == '\n' || *p == '\r') p++;
    return p;
}

int es_letra(char c) {
    return isalpha((unsigned char)c) || c == '_';
}

int es_alnum(char c) {
    return isalnum((unsigned char)c) || c == '_';
}

const char *leer_nombre(const char *p, char *destino, int cap) {
    int len = 0;
    while (es_alnum(*p)) {
        if (len < cap - 1) destino[len++] = *p;
        p++;
    }
    destino[len] = '\0';
    return p;
}

long buscar(const Variable *vars, int n, const char *nombre) {
    for (int i = 0; i < n; i++) {
        if (strcmp(vars[i].nombre, nombre) == 0) return vars[i].valor;
    }
    return 0;
}

const char *leer_atomo(const char *p, const Variable *vars, int n, long *valor) {
    p = saltar(p);
    int signo = 1;
    if (*p == '+' || *p == '-') {
        if (*p == '-') signo = -1;
        p++;
        p = saltar(p);
    }
    if (*p >= '0' && *p <= '9') {
        long v = 0;
        while (*p >= '0' && *p <= '9') {
            v = v * 10 + (*p - '0');
            p++;
        }
        *valor = signo * v;
        return p;
    }
    if (es_letra(*p)) {
        char nombre[16];
        p = leer_nombre(p, nombre, 16);
        *valor = signo * buscar(vars, n, nombre);
        return p;
    }
    *valor = 0;
    return p;
}

long evaluar(const char *p, const Variable *vars, int n, const char **fin) {
    long a = 0;
    long b = 0;
    p = leer_atomo(p, vars, n, &a);
    p = saltar(p);
    if (*p == '+' || *p == '-' || *p == '*') {
        char op = *p;
        p++;
        p = leer_atomo(p, vars, n, &b);
        if (op == '+') a += b;
        else if (op == '-') a -= b;
        else a *= b;
    }
    *fin = p;
    return a;
}

long ejecutar_programa(const char *fuente) {
    if (!fuente) return 0;

    Variable vars[16];
    int nvars = 0;
    const char *p = fuente;

    while (1) {
        p = saltar(p);
        if (*p == '\0') break;

        if (strncmp(p, "return", 6) == 0) {
            p += 6;
            const char *fin;
            return evaluar(p, vars, nvars, &fin);
        }

        char nombre[16];
        const char *p_ini = p;
        p = leer_nombre(p, nombre, 16);
        if (p == p_ini) {
            p++;
            continue;
        }

        p = saltar(p);
        if (*p == '=') {
            p++;
            const char *fin;
            long val = evaluar(p, vars, nvars, &fin);
            
            int encontrada = 0;
            for (int i = 0; i < nvars; i++) {
                if (strcmp(vars[i].nombre, nombre) == 0) {
                    vars[i].valor = val;
                    encontrada = 1;
                    break;
                }
            }
            if (!encontrada && nvars < 16) {
                strncpy(vars[nvars].nombre, nombre, 15);
                vars[nvars].nombre[15] = '\0';
                vars[nvars].valor = val;
                nvars++;
            }
            p = fin;
        }

        p = saltar(p);
        if (*p == ';') p++;
    }

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Batería de 10 programas completos de prueba

* [✓] Caso base y límites superados sin *Crash*.
* [✓] No existen accesos fuera de límites ni *Memory Leaks*.
* [✓] La complejidad teórica coincide con la implementada.

```text
!gcc -std=c11 -Wall -Wextra -Werror harness_sesion40_c.c artesano_sesion40_c.c -o test_artesano && ./test_artesano

=== AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
Caso                               esperado:              obtenido:              resultado
[ 1] x = 5; return x + 3                esperado: 8            obtenido: 8            OK
[ 2] x = 2; y = x * 3; return y - 1     esperado: 5            obtenido: 5            OK
[ 3] a = 4; b = a * a; return b         esperado: 16           obtenido: 16           OK
[ 4] return 7                           esperado: 7            obtenido: 7            OK
[ 5] x = 0; return x                    esperado: 0            obtenido: 0            OK
[ 6] return z                           esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas

TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion40.md
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> El problema: La IA implementó ejecutar_programa de forma correcta, pero omitió una validación crucial en la asignación: el tamaño del nombre de la variable. El contrato define que el nombre tiene máximo 16 caracteres (char nombre[16]). Si un programa malicioso declara una variable con 20 caracteres, la función leer_nombre de la IA trunca el nombre a 15 caracteres de forma segura (por el cap), pero luego el strncpy en el arreglo de variables podría no estar nulificado si se copia exactamente hasta el límite.

> La solución (Auditoría): En mi versión del Artesano agregué manualmente vars[num_vars].nombre[15] = '\0'; después del strncpy. La IA también lo incluyó en su código final, por lo que ambos somos robustos. El verdadero caso borde omitido por la IA es que si el programa tiene más de 16 variables diferentes, la IA simplemente las ignora, lo cual es correcto según el contrato pero no escala. En un compilador real, se debería usar memoria dinámica para la tabla de símbolos.



---
**Firma digital:** LeslieTamara14

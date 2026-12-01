# Bitácora de Requerimientos y Auditoría IA — Sesión 23
**Materia:** Lenguajes y Autómatas II (SCD-1016)
**Tema:** Etiquetas y Saltos Incondicionales
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)
**Estudiante:** Canul Llanes Leslie Tamara
**Matrícula:** 24531370
**Track:** C

## 1. Fase 1: El Artesano (Dificultad Manual)
Reto: Generador de etiquetas e instrucciones goto
> El problema principal fue el orden del contador. Al principio pensé en aumentar el contador antes de escribir la etiqueta, pero así la primera etiqueta salía L1 y no L0. La solución fue escribir primero con snprintf(dst, cap, "L%d", *contador) y aumentar el contador después.
> El segundo problema fue distinguir las dos formas del salto: con es_salto distinto de 0 hay que escribir GOTO Lx, y con 0 hay que escribir la marca Lx:. Si se confunden, el GOTO no encuentra su etiqueta.
> También tuve que cuidar la memoria: usar siempre snprintf con cap para no escribir fuera del arreglo, y si la etiqueta es NULL dejar dst vacío en lugar de intentar copiarla, porque eso haría fallar el programa.

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)
Matriz: Contexto C99 / GCC sin bibliotecas no estándar; Rol Ingeniero de software de sistemas y compiladores; Especificación Trazabilidad del flujo de control; Output Solo código modular y análisis de complejidad.
Prompt: CONTEXTO Sesión 23, C11 GCC -Wall -Wextra -Werror, api_sesion23.h, sin main(). ROL Ingeniero experto en compiladores. ESPECIFICACIÓN: nueva_etiqueta escribe Lx y aumenta el contador después, para que la primera sea L0; emitir_flujo con es_salto distinto de 0 escribe GOTO Lx, con 0 escribe Lx:; si etiqueta es NULL deja dst vacío; validar dst no NULL y cap mayor que 0; solo funciones simples. OUTPUT Código en C modular, sin main().

## 3. Código Devuelto por el Modelo
El código IA es el mismo de ia_sesion23_c.c ya puesto en Colab: nueva_etiqueta valida dst y cap pero NO valida contador NULL; emitir_flujo valida dst, cap y etiqueta NULL.

## 4. Fase 3: El Auditor (Resultados del Test Harness)
Pruebas: Saltos adelante y atrás estructurados. Las tres casillas marcadas.
Salida del harness:
=== AUDITORIA SESION 23 - Etiquetas y saltos incondicionales ===
[ 1] nueva_etiqueta(L0) esperado: L0 obtenido: L0 OK
[ 2] nueva_etiqueta(L5) esperado: L5 obtenido: L5 OK
[ 3] emitir_flujo(GOTO L2) esperado: GOTO L2 obtenido: GOTO L2 OK
[ 4] emitir_flujo(marca L2) esperado: L2: obtenido: L2: OK
[ 5] emitir_flujo(NULL) esperado: (vacío) obtenido: (vacío) OK
[ 6] nueva_etiqueta(L10) esperado: L10 obtenido: L10 OK
RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion23.md
Compilación: gcc -std=c11 -Wall -Wextra -Werror harness_sesion23_c.c artesano_sesion23_c.c -o test_artesano y también con ia_sesion23_c.c. Las dos pasan 6/6. Complejidad O(1) en las dos funciones.

Reporte Crítico: La IA validó dst y cap, y la etiqueta NULL en emitir_flujo, pero en nueva_etiqueta omitió validar si contador es nulo antes de usarlo. Si alguien llama con contador NULL, la IA hace *contador y se cae con Segmentation Fault. El harness no prueba ese caso, por eso pasa 6/6. La solución en el Artesano es if (dst == NULL || contador == NULL || cap <= 0) return;

Firma digital: LeslieTamara14

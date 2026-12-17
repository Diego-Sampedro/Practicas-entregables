# UT-2 · Programación multihilo (PSP · 2º DAM)

Proyecto Gradle con Kotlin para la JVM. Ábrelo con IntelliJ IDEA (File > Open > carpeta `hilos`).
Cada fichero tiene su propia función `main`: ejecútala con el triángulo verde.

- `es.dam.psp.ut2.ejemplos` (`src/main/kotlin/es/dam/psp/ut2/ejemplos/`): los ejemplos de los apuntes, numerados en el orden en que aparecen:
  E1_CrearHilos, E2_Interrumpir, E3_Estados, E4_Prioridades, E5_Carrera, E6_Interbloqueo,
  E7_ProductorConsumidor, E8_Semaforo y E9_Pool.
- `es.dam.psp.ut2.practicas` (`src/main/kotlin/es/dam/psp/ut2/practicas/`): el código de partida de las prácticas
  (Carrera, Banco, Panaderia, ContadorHilos y GeneradorDatos).

Si un programa necesita argumentos, añádelos en Run > Edit Configurations > Program arguments.

Antes de la Práctica 4 ejecuta `GeneradorDatos.kt` (el mismo de la UT-1) para crear la carpeta `datos/`.

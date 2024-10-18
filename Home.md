+---------------------------------------------------------------+
|                       Análisis de la función                  |
+---------------------------------------------------------------+
| Función: f(x) = 1/(x^2 - 2x - 3)                              |
| Denominador factorizado: (x - 3)(x + 1)                       |
| Asíntotas verticales: x = 3 y x = -1                          |
|                                                               |
| Intervalos:                                                  |
| 1. (-∞, -1): f(x) > 0 (Positiva)                             |
| 2. (-1, 3): f(x) < 0 (Negativa)                              |
| 3. (3, ∞): f(x) > 0 (Positiva)                               |
|                                                               |
| Conclusión: La integral tiene partes positivas y negativas.   |
| Se estima que la integral total es negativa.                  |
+---------------------------------------------------------------+
|                   Descomposición en fracciones parciales      |
+---------------------------------------------------------------+
| f(x) = 1/((x - 3)(x + 1))                                    |
| Descomposición:                                              |
| 1/(x - 3)(x + 1) = A/(x - 3) + B/(x + 1)                    |
| Multiplicando por el denominador:                             |
| 1 = A(x + 1) + B(x - 3)                                      |
|                                                               |
| Igualando coeficientes:                                       |
| A + B = 0                                                    |
| A - 3B = 1                                                   |
|                                                               |
| Solución: A = 1/4, B = -1/4                                   |
|                                                               |
| Descomposición final:                                         |
| f(x) = (1/4)/(x - 3) - (1/4)/(x + 1)                         |
+---------------------------------------------------------------+
|                          Integración                           |
+---------------------------------------------------------------+
| ∫ f(x) dx = ∫ [(1/4)/(x - 3) - (1/4)/(x + 1)] dx           |
| = (1/4) ln |x - 3| - (1/4) ln |x + 1| + C                    |
| = (1/4) ln |(x - 3)/(x + 1)| + C                             |
+---------------------------------------------------------------+
|                   Evaluación de la integral                   |
+---------------------------------------------------------------+
| Evaluar: ∫_{-∞}^{∞} f(x) dx                                  |
| Limites en las asíntotas:                                     |
| 1. Lim a → -1^- ∫_{-∞}^{a} f(x) dx                          |
| 2. Lim b → 3^+ ∫_{b}^{∞} f(x) dx                            |
|                                                               |
| Conclusión: La integral total es negativa.                    |
+---------------------------------------------------------------+
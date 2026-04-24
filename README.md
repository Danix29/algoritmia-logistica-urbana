# 🚚 Optimización Logística Urbana

> **Asignatura**: Algoritmia y Complejidad — UAH  
> **Curso**: 2025-26  
> **Stack**: Python · Programación Dinámica · Backtracking

## Descripción

Sistema de optimización logística en dos módulos integrados
para la empresa ficticia UAH-Route. Resuelve dos problemas NP clásicos:
selección óptima de pedidos y planificación de rutas de entrega.

## Módulo 1 — Selección de Pedidos (Knapsack 0/1)

**Problema**: dado un conjunto de pedidos `(id, peso, beneficio)` y
capacidad máxima `C`, seleccionar el subconjunto que maximice el beneficio.

Estado:    dp[i][c] = máximo beneficio con i pedidos y capacidad c
Recurrencia:
dp[i][c] = max(dp[i-1][c],
dp[i-1][c - peso[i]] + beneficio[i])
Complejidad: O(n · C) tiempo y espacio

## Módulo 2 — Ruteo TSP (Backtracking + Poda)

**Problema**: dado un grafo ponderado de puntos de entrega,
encontrar el orden que minimice la distancia total recorrida.

Estrategias de poda implementadas:

1. Distancia acumulada > mejor solución conocida → poda
2. Ventanas de tiempo excedidas → poda
3. Cota inferior MST (Prim) para ramificación y poda

## Análisis de complejidad

| Algoritmo | Tiempo | Espacio |
|-----------|--------|---------|
| Knapsack DP | O(n·C) | O(n·C) |
| TSP Backtracking (sin poda) | O(n!) | O(n) |
| TSP con poda | O(n!) peor caso, subexponencial en práctica | O(n) |
| Voraz (comparación) | O(n log n) | O(n) |

## Mejoras implementadas

- Comparador **Voraz vs DP**: ordenación por ratio beneficio/peso
- **Floyd-Warshall**: precálculo de distancias mínimas entre todos los nodos
- **Quicksort personalizado**: ordenación multiclave (beneficio, urgencia, distancia)
- **Métricas automáticas**: tiempos de ejecución, nodos explorados, ratio de poda

## Escenarios de prueba

5 escenarios en JSON: básico (N≤5), capacidad crítica,
ruteo complejo, poda con ventanas de tiempo y escenario libre.

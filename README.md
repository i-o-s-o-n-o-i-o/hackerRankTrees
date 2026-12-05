# Ejercicios HackerRank – Árboles (Python 3)
Estiduantes: 
- Maria Jose Agudo Angulo
- Geraldin Guerrero 

Solución de dos ejercicios del dominio **Data Structures → Trees** de HackerRank:

| Ejercicio | Archivo | Complejidad temporal | Complejidad espacial |
|---|---|---|---|
| [Tree: Height of a Binary Tree](https://www.hackerrank.com/challenges/tree-height-of-a-binary-tree/problem) | `tree_height_of_a_binary_tree.py` | O(n) | O(h) |
| [Tree: Inorder Traversal](https://www.hackerrank.com/challenges/tree-inorder-traversal/problem) | `tree_inorder_trasversal.py` | O(n) | O(h) |

`n` = número de nodos, `h` = altura del árbol (en el peor caso `h = n`, en un árbol balanceado `h = log n`).

## Requisitos

- Python 3.8 o superior 

## Cómo ejecutar

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/i-o-s-o-n-o-i-o/hackerRankTrees.git
   
   ```

2. Ejecutar cada programa. Ambos leen la entrada en el formato de HackerRank:
   - Línea 1: cantidad de nodos `n`
   - Línea 2: los `n` valores separados por espacios (se insertan en un árbol binario de búsqueda)

### Altura del árbol -Height of a Binary Tree

```bash
echo -e "7\n3 5 2 1 4 6 7" | python3 tree_height_of_a_binary_tree.py
```

Salida esperada:

```
3
```
## Ingresar la entrada manualmente Altura del árbol -Height of a Binary Tree

También puede ejecutar el programa y escribir la entrada a mano:

```powershell
python tree_height_of_a_binary_tree.py
```

El programa **no muestra ningún mensaje**: se queda esperando la entrada.
Escriba la cantidad de nodos, en este caso 7, presione Enter, luego escriba los valores separados por espacios, en este caso 3 5 2 1 4 6 7, y presione Enter otra vez.

Salida esperada: la altura del árbol, es decir, el número de aristas del camino más largo desde la raíz hasta una hoja (3 → 5 → 6 → 7)

```
3
```
### Recorrido inorden - Inorder Traversal

```bash
echo -e "6\n1 2 5 3 6 4" | python3 tree_inorder_trasversal.py
```

Salida esperada:

```
1 2 3 4 5 6
```
### Ingresar la entrada manualmente Recorrido inorden - Inorder Traversal

También puede ejecutar el programa y escribir la entrada a mano:

```powershell
python tree_inorder_trasversal.py
```

El programa **no muestra ningún mensaje**: se queda esperando la entrada.
Escriba la cantidad de nodos, en este caso 6, presione Enter, luego escriba los valores en desorden y separados por espacios, en este caso 1 2 5 3 6 4, y presione Enter otra vez

Salida esperada: los valores ordenados

```
1 2 3 4 5 6
```

> **Nota:** No use el botón ▶ (Run) de VS Code mientras el programa está
> esperando la entrada. Si la terminal se queda "pegada", presione `Ctrl + C`
> y vuelva a ejecutar.


## Análisis de complejidad (resumen)

Ambas funciones son recursivas y visitan cada nodo exactamente una vez, haciendo trabajo constante O(1) en cada visita:

T(n) = T(n_izq) + T(n_der) + O(1)  ⇒  **T(n) = O(n)**

La memoria extra la ocupa la pila de llamadas recursivas, cuya profundidad máxima es la altura del árbol: **O(h)**, es decir O(log n) si el árbol está balanceado y O(n) si está degenerado (como una lista).

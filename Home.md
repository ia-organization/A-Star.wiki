# Busca A*
O algoritmo que possui a solução mais amplamente conhecida para problemas de busca é o A*. Este algoritmo avalia o custo para se alcançar um nó (g(n)) e o custo para ir do nó ao objetivo (h(n)), nos dando a função:
		f(n) = g(n) + h(n).
Para encontrar o caminho de menor custo é feito o cálculo de f(n) para cada nó, escolhendo assim os nós com menor f(n) que possam ser visitados durante o processo.

Comparando o A* com o algoritmo de Dijkstra, é percebido que a diferença está na presença da função heurística que reduz a quantidade de nós expandidos através da priorização dos nós.

Uma desvantagem em se utilizar este algoritmo são as limitações da computação quando se trata de uma busca em que se tem muitos nós, isto é, problemas de larga escala. Além do tempo de processamento, existe o problema da capacidade de armazenamento, visto que o algoritmo armazena os nós visitados

# Explanação
`class Node:
    """
    A node class for A* Pathfinding
    """

    def __init__(self, parent=None, position=None):
        self.parent = parent
        self.position = position

        self.g = 0
        self.h = 0
        self.f = 0

    def __eq__(self, other):
        return self.position == other.position`

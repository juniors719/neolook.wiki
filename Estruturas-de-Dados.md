# Queue.h

Uma fila é uma estrutura de dados linear que segue a ordem "Primeiro a Entrar, Primeiro a Sair" (FIFO - First In, First Out). Ela mantém uma coleção de elementos onde a remoção de elementos ocorre no início da fila e a inserção de elementos ocorre no final da fila. No âmbito do projeto Neolook, a estrutura de dados TAD Queue será empregada na implementação do algoritmo FCFS, que adere ao princípio FIFO (First-In, First-Out).

# PriorityQueue.h

Esta classe representa uma fila de prioridade baseada em uma min heap, sendo uma estrutura de dados que mantém uma coleção de elementos onde o elemento de menor valor (ou maior prioridade) está sempre no topo da fila. Ela é útil em situações em que se deseja garantir que o elemento de menor valor possa ser rapidamente recuperado e removido. A min heap é uma árvore binária completa em que cada nó pai tem um valor menor ou igual ao de seus nós filhos, garantindo que o elemento de menor valor esteja sempre na raiz. 

A escolha da estrutura de dados TAD PriorityQueue no contexto do algoritmo SFJ (Shortest Job First) é justificada pela necessidade de ordenar a lista de processos com base no tempo de execução restante de cada processo, de forma a priorizar a execução dos mais curtos.
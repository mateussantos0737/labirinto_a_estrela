# Definição do Projeto — Sistema Inteligente de Navegação em Labirintos usando A*

## 1. Problema a ser resolvido
O projeto busca resolver o problema de encontrar um caminho entre uma posição inicial e uma posição de destino em um labirinto formado por uma grade de células. Algumas células poderão estar bloqueadas por obstáculos, que não podem ser atravessados.

## 2. Tema escolhido
Algoritmos de Busca (Busca Heurística), com implementação do algoritmo A* (A-Star).

## 3. Objetivo geral
Desenvolver um sistema que represente um labirinto e encontre um caminho válido entre o início e o destino por meio do algoritmo A*, aplicando Orientação a Objetos, testes unitários e boas práticas de desenvolvimento.

## 4. Objetivos específicos
- Representar o mapa por uma grade.
- Representar posições, paredes, início e objetivo.
- Explorar os estados possíveis por meio da busca A*.
- Utilizar uma função heurística para estimar a distância restante até o destino.
- Reconstruir e apresentar o caminho encontrado, quando existir.
- Testar componentes e situações relevantes.

## 5. Escopo inicial
O protótipo será limitado a um labirinto em grade, com movimentação entre células adjacentes e obstáculos. A primeira versão não terá aprendizado por treinamento, geração automática de mapas ou múltiplos agentes. Esses recursos não fazem parte do escopo inicial.

## 6. Organização preliminar das classes
- **Labirinto:** guarda a representação do mapa, início, objetivo e obstáculos; fornece operações para consultar posições e vizinhos válidos.
- **No:** representa um estado/posição e os dados associados que forem necessários durante a busca.
- **BuscaAStar:** organiza a execução da busca A*, a seleção dos estados a explorar e a reconstrução do caminho.
- **Visualizador:** apresenta o labirinto e, futuramente, o caminho encontrado.

## 7. Resultados esperados
Espera-se que o sistema encontre um caminho válido quando houver uma rota disponível e indique que não foi possível alcançar o destino quando não houver rota. Os resultados serão avaliados com diferentes mapas e testes.

## 8. Diagrama UML simplificado
O diagrama abaixo é preliminar e poderá ser ajustado durante o desenvolvimento.

```mermaid
classDiagram
    class Labirinto {
        - grade
        - inicio
        - objetivo
        + posicao_valida(posicao)
        + vizinhos(posicao)
    }
    class No {
        + posicao
        + pai
        + custo
    }
    class BuscaAStar {
        + encontrar_caminho(labirinto)
    }
    class Visualizador {
        + mostrar(labirinto, caminho)
    }
    BuscaAStar --> Labirinto : consulta
    BuscaAStar --> No : utiliza
    Visualizador --> Labirinto : exibe
```

## 9. Setup inicial
O projeto utiliza Python 3 e, nesta primeira etapa, contém apenas a estrutura inicial de execução. O núcleo da busca será implementado pelo grupo nas etapas seguintes, conforme a política de integridade acadêmica da disciplina.

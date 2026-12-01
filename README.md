# Sistema Inteligente de Navegação em Labirintos usando A*

## Descrição
Projeto acadêmico que propõe utilizar o algoritmo de busca heurística A* para encontrar um caminho entre uma posição inicial e um destino em um labirinto representado por uma grade, evitando obstáculos.

## Problema
Encontrar um caminho válido entre o ponto inicial e o objetivo, quando existem células bloqueadas (paredes), utilizando uma estratégia de busca que combina o custo do caminho percorrido e uma estimativa do custo restante.

## Tema
Algoritmos de Busca (busca heurística), com foco no algoritmo A*.

## Objetivos
- Representar um labirinto como uma grade.
- Definir início, destino e obstáculos.
- Implementar, em etapa posterior, a busca A*.
- Exibir o caminho encontrado e avaliar situações em que não há caminho.
- Organizar o código com Orientação a Objetos e testes unitários.

## Tecnologias previstas
- Python 3
- Git e GitHub
- unittest (testes)
- Uma biblioteca gráfica poderá ser escolhida posteriormente, se necessária.

## Estrutura prevista
```text
.
├── README.md
├── docs/
│   └── definicao_projeto.pdf
├── src/
│   ├── __init__.py
│   ├── labirinto.py
│   ├── no.py
│   ├── busca_astar.py
│   └── visualizador.py
└── tests/
    └── test_estrutura.py
```

## Como executar o protótipo inicial
```bash
python -m src
```

Nesta primeira etapa, o programa apenas confirma que a estrutura e o ambiente inicial estão configurados. O núcleo do algoritmo A* será implementado nas próximas etapas.

## Status
- [x] Definição inicial do problema e tema
- [x] Estrutura inicial do repositório
- [x] Diagrama de classes preliminar
- [x] Protótipo inicial (mensagem de execução)
- [ ] Representação funcional do labirinto
- [ ] Implementação do A*
- [ ] Visualização e testes completos

# Decision Tree

Árvore de decisão de um conjunto de dados de câncer de mama que categoriza novos pacientes.

## Dados para o treinamento

O modelo foi construído com a utilização de um conjunto de dados de 699 pacientes com câncer de mama. O conjunto de dados passou por normalização e limpeza, o que resultou em 500 pacientes no conjunto de dados finais para treinamento e teste.

São 500 pacientes no total, sendo 262 (52,4%) com casos de tumores benignos e 238 (47,6%) com casos de tumores malignos. Para o treinamento foram utilizados 80% dos dados, sendo 40% de casos de tumores benignos e 40% de tumores malignos, e para o teste os 20% restantes. Destes 20%, 12,4% são de tumores benignos e 7,6% são de tumores malignos.

### Origem e licença do dataset

Os dados são uma adaptação do dataset **Breast Cancer Wisconsin (Original)**, de William Wolberg, disponibilizado pelo [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/15/breast+cancer+wisconsin+original) ([DOI 10.24432/C5HP4Z](https://doi.org/10.24432/C5HP4Z)), sob a licença [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

Os dados foram adaptados e convertidos para JSON, com seleção de 500 registros. A licença MIT deste projeto não substitui nem altera a licença CC BY 4.0 aplicável ao dataset.

## Como executar

- Clone o repositório
- Inicie o seu servidor

Agora você pode acessar os resultados da predição da Árvore de decisão. Para visualizar a taxa de acerto vá em `inspecionar` e verifique o `console`.

## Código de terceiros

O arquivo `src/decision-tree.js` reutiliza e adapta código do projeto [decision-tree-js](https://github.com/lagodiuk/decision-tree-js), de Yurii Lahodiuk, copyright (c) 2013, licenciado sob a licença MIT. O texto integral da licença original está preservado em [`licenses/decision-tree-MIT.txt`](licenses/decision-tree-MIT.txt).

O restante do projeto permanece sob a licença MIT indicada no arquivo [`LICENSE`](LICENSE). A licença do projeto não substitui as licenças aplicáveis ao código de terceiros ou ao dataset.

# Relatório

## Identificação

- **Nome**: Leonardo Junqueira
- **Cartão UFRGS:** 00242318

## Dados utilizados

1. **Dataset 1**: [microdados_enade_2023.zip](https://download.inep.gov.br/microdados/microdados_enade_2023.zip)
    * **Descrição curta**: Dataset do Enade 2023, com o dados do desempenho e resposta do questionário socioeconômico dos estudantes que concluiram o curso superior em 2023.

## Código-fonte da visualização

- **Arquivo principal**: [enade2023.ipynb](https://github.com/LeoJunqueira/lab3-visualizacao/blob/main/enade2023.ipynb)

## Imagem da visualização gerada

![Visualização resultante](enade_plot.png)

## Descrição da visualização

### Legenda (*caption*)

A imagem mostra um Gráfico de Vionlino (Violin) que mostra a distribuição das notas dos estudantes. No eixo horizontal, estão representadas as categorias de faixa de salarial familiar. No eixo vertical estão representadas as notas de 0 a 100. Dentro de cada violino, as linhas tracejadas indicam os quartis,sendo a linha central a mediana desse grupo. A linha vermelha tracejada, que atravessa a imagem é a média geral de todos os estudantes avaliados, e que serve como base.

### Conclusão demonstrada pela visualização

Analisando a imagem, nota-se que a medida que avançamos da esquerda para a direita no gráfico, a concentração de alunos (corpo do violino) vai ficando progressivamente mais alta na faixas de renda maiores. A partir da faixa de 3 a 4,5 salários mínimos, começam a ter sua mediana acima da linha vermelha (Média geral). Isso mostra que o ensino superior não foi capaz de nivelar o desempenho dos alunos e que as vantagens socioeconômicas garantem uma bagagem educacional prévia de maior qualidade, que continuam determinando o desempenho dos alunos até o final do curso.

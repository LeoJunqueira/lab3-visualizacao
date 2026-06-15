# Relatório

> [!CAUTION]
>
> - Você <ins>**não pode utilizar ferramentas de IA para escrever este relatório**</ins>.

## Identificação

- **Nome**: <mark>`Leonardo Junqueira`</mark>
- **Cartão UFRGS:** <mark>`00242318`</mark>

## Dados utilizados

> [!IMPORTANT]
>
> - Os dados utilizados devem ser informados como **links** para as fontes originais.
> - Se houver mais de um conjunto de dados, liste todos separadamente.
> - Para cada conjunto de dados, inclua também uma **descrição curta** explicando os dados.

1. **Dataset 1**: <mark>`[<link>]https://download.inep.gov.br/microdados/microdados_enade_2023.zip`</mark>
    * **Descrição curta**: <mark>`Dataset do Enade 2023, com o dados do desempenho e resposta do questionário socioeconômico dos estudantes que concluiram o curso superior em 2023.`</mark>

## Código-fonte da visualização

> [!IMPORTANT]
>
> - Indique abaixo onde está, dentro deste repositório, o código-fonte usado para gerar a visualização.

- **Arquivo principal**: <mark>`enade2023.ipynb`</mark>

## Imagem da visualização gerada

> [!IMPORTANT]
>
> - Insira aqui uma imagem da visualização criada por você. Troque `imagem-da-visualizacao.png` pelo caminho correto do arquivo no repositório. 
> - Se você criou alguma visualização interativa, então descreva aqui como acessá-la. Por exemplo, se for uma página HTML, coloque o link, ou se for uma visualização 3D, descreva como compilar e executar o código. 

![Visualização resultante](enade_plot.png)

## Descrição da visualização

### Legenda (*caption*)

> [!IMPORTANT]
>
> - Escreva um texto curto explicando como interpretar a visualização. Descreva os elementos visuais, eixos, cores, símbolos ou interações relevantes.
> - Este texto seria a legenda (*caption*) que acompanharia a figura em uma publicação, por exemplo.

<mark>`A imagem mostra um Gráfico de Vionlino (Violin) que mostra a distribuição das notas dos estudantes. No eixo horizontal, estão representadas as categorias de faixa de salarial familiar. No eixo vertical estão representadas as notas de 0 a 100. Dentro de cada violino, as linhas tracejadas indicam os quartis,sendo a linha central a mediana desse grupo. A linha vermelha tracejada, que atravessa a imagem é a média geral de todos os estudantes avaliados, e que serve como base.`</mark>

### Conclusão demonstrada pela visualização

> [!IMPORTANT]
>
> - Escreva uma conclusão curta sobre os dados com base na visualização.
> - Explique qual insight, padrão ou tendência pode ser observado.

<mark>`Analisando a imagem, nota-se que a medida que avançamos da esquerda para a direita no gráfico, a concentração de alunos (corpo do violino) vai ficando progressivamente mais alta na faixas de renda maiores. A partir da faixa de 3 a 4,5 salários mínimos, começam a ter sua mediana acima da linha vermelha (Média geral). Isso mostra que o ensino superior não foi capaz de nivelar o desempenho dos alunos e que as vantagens socioeconômicas garantem uma bagagem educacional prévia de maior qualidade, que continuam determinando o desempenho dos alunos até o final do curso.`</mark>

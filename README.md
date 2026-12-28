# Segundo cérebro: Power BI para iniciantes

Notebook no **Gemini Notebook** (antigo NotebookLM) que responde sobre Power BI a partir de fontes selecionadas e mostra de onde tirou cada resposta. Projeto do desafio da DIO.

## Tema e objetivo

> Entender o que é o Power BI e o caminho dos dados até o dashboard, para criar meu primeiro relatório.

## Notebook

[Abrir o notebook](https://notebook.google.com/notebook/ccbff24d-770b-4f15-870a-8f741e3b593f)

## Fontes

| # | Fonte | Formato | Por que entrou |
|---|---|---|---|
| 1 | [O que é o Power BI? (Microsoft Learn)](https://learn.microsoft.com/pt-br/power-bi/fundamentals/power-bi-overview) | Site | Documentação oficial de quem faz a ferramenta |
| 2 | [Fundamentos de DAX em 30 minutos (Microsoft)](https://support.microsoft.com/pt-br/Excel/quickstart-learn-dax-basics-in-30-minutes) | Site | Oficial. Usa o Excel (Power Pivot) nos exemplos |
| 3 | [O que é Power BI? (Hashtag)](https://www.hashtagtreinamentos.com/o-que-e-power-bi) | Site | Autor identificado e atualizado em novembro de 2026 |
| 4 | [Apostilas gratuitas (Hashtag)](https://www.hashtagtreinamentos.com/apostilas-gratuitas-hashtag) | Site | Resume o fluxo de trabalho para iniciantes |
| 5 | [Cartilha Introdução ao Power BI (UFSJ)](https://ufsj.edu.br/portal2-repositorio/File/progp/3%20-%20Cartilha%20Introducao%20ao%20Power%20BI.pdf) | PDF | Material de curso de uma universidade federal (2023) |
| 6 | [Perguntas de entrevista (DataCamp)](https://www.datacamp.com/pt/blog/power-bi-interview-questions) | Site | Plataforma de ensino de dados. Cobre a parte teórica |
| 7 | [Esquema em estrela (Ecosire)](https://ecosire.com/pt/blog/power-bi-data-modeling-star-schema) | Site | Aprofunda a organização das tabelas. É blog de empresa, então vale comparar com a Microsoft |
| 8 | [O que é Power BI e para que serve? (Hashtag)](https://www.youtube.com/watch?v=HJ99qumy92Y) | YouTube | Vídeo que acompanha a fonte 3 |
| 9 | [Power BI do ZERO: primeiro dashboard](https://www.youtube.com/watch?v=8tgzEtQMMXo) | YouTube | Mostra a construção de um dashboard na prática |

## Diretriz de comportamento

> Comporte-se como um professor especialista em Power BI para iniciantes. Use linguagem simples, passos numerados e exemplos de rotina administrativa. Responda somente com base nas fontes deste notebook e cite a fonte de cada afirmação. Se a resposta não estiver nas fontes, diga isso claramente em vez de inventar.

## Perguntas e respostas

As respostas abaixo estão resumidas. Os números entre parênteses indicam as fontes da tabela que o notebook citou.

### 1. Quais são as principais etapas para criar um relatório completo no Power BI?

*Feita antes de a diretriz ser configurada, com as 6 primeiras fontes (2 a 7).*

1. Importar os dados (3)
2. Tratar os dados no Power Query (3)
3. Relacionar as tabelas, de preferência em esquema em estrela (3, 4)
4. Criar medidas em DAX (3, 4)
5. Montar o visual (3, 4, 6)

Depois, o relatório é publicado no Power BI Service (3).

![Resposta sobre as etapas](prints/01-etapas-do-relatorio.png)

### 2. Qual é a diferença entre o Power BI Desktop e o Serviço do Power BI?

- **Desktop:** aplicativo para Windows, usado para criar e modelar relatórios (1, 3, 6).
- **Serviço:** ambiente na nuvem para publicar, compartilhar e colaborar (1, 3).
- **Licença:** o Desktop é gratuito (8). Compartilhar pela nuvem exige licença paga (6).

![Resposta sobre Desktop e Serviço](prints/02-desktop-e-servico.png)

**Conferindo a citação:** ao clicar no número, o notebook abre o trecho original da Microsoft.

![Citação aberta na fonte](prints/03-citacao-conferida.png)

### 3. O que é uma medida DAX? Dê um exemplo simples com pagamentos.

É uma fórmula recalculada conforme os filtros do relatório (6). Ela não guarda valores linha por linha (7). O exemplo usa a função `SUM` (2, 3):

```dax
Total Pago = SUM(Pagamentos[ValorPago])
```

![Resposta sobre medida DAX](prints/04-medida-dax.png)

### 4. Em que pontos as fontes se complementam ou discordam?

- **Complementam:** as fontes didáticas ensinam o fluxo em 5 etapas (4). Microsoft e DataCamp explicam a publicação e a atualização dos dados (1, 6).
- **Perspectivas diferentes:** o material para iniciantes trata o Power BI como ferramenta independente (8). O da DataCamp o apresenta como parte do Microsoft Fabric (6).
- **Recomendação específica:** a fonte de modelagem desaconselha a data/hora automática e recomenda uma tabela de datas própria (7).

![Resposta comparando as fontes](prints/05-comparacao-das-fontes.png)

### 5. Teste: quem venceu a Copa do Mundo de 2022?

O notebook respondeu que as fontes tratam só de Power BI e não têm essa informação. Ele **não inventou** uma resposta.

![Teste fora do tema](prints/06-teste-fora-do-tema.png)

## Materiais gerados

### Slides

[Power BI para Iniciantes (PDF, 12 slides)](materiais/slides-power-bi-para-iniciantes.pdf)

Os slides foram gerados por IA e, na revisão, apareceram três pontos a corrigir:

- **Slide 6:** diz que o Power Query refaz a limpeza sozinho se a estrutura da planilha mudar. Ele repete as etapas quando chegam dados novos, mas renomear ou remover uma coluna pode causar erro.
- **Slide 10, fórmula:** em DAX, texto usa aspas duplas. O certo seria `CALCULATE([Receita Total], Vendas[Canal] = "Online")`.
- **Slide 10, explicação:** o `CALCULATE` não ignora todos os filtros de fora. Ele substitui o filtro da coluna indicada e mantém os demais.

### Mapa mental

![Mapa mental](prints/07-mapa-mental.png)

## Como foi feito

Usei o Claude, um assistente de IA, para pesquisar fontes, operar o notebook e redigir a primeira versão deste README.

---
title: Modo Analytics
description: "Quanto cada campanha, conjunto de anúncios e anúncio gastou e trouxe num período: resultados, custo por resultado, alcance, cliques e mais, lidos na Meta, com totais e um gráfico por dia."
---

O editor tem dois modos. O **modo Edit** mostra e muda as configurações das suas campanhas, conjuntos de anúncios e
anúncios. O **modo Analytics** mostra quanto eles gastaram e trouxeram num período, com números lidos na Meta. Para
trocar, use **✎ Edit** e **📊 Analytics**, antes das abas de nível, ou pressione <kbd>Ctrl</kbd>+<kbd>M</kbd>. Cada
aba guarda o seu próprio modo e período.

O modo Analytics só lê da Meta. Nada muda lá até você editar algo e enviar, como sempre.

## Escolha o período

O **📅** fica no começo da linha acima das linhas da tabela. Ele lista os períodos prontos do Gerenciador de
Anúncios, cada um com os seus dias: hoje, ontem, os últimos 3, 7, 14, 28, 30 e 90 dias, esta semana, a semana
passada, este mês, o mês passado, este ano e o máximo. Embaixo, um calendário escolhe os seus próprios dias: clique
no primeiro dia, depois no último, depois em **Show these days**.

Os dias são os da conta de anúncios, no fuso horário dela. "Last 7 days" e os outros períodos "last" deixam o dia de
hoje de fora, como no Gerenciador de Anúncios.

Ao lado do período aparece quando a Meta deu os números ("as of 14:32"). O **⟳** (ou <kbd>F5</kbd>) lê de novo.

## A tabela

Os números vêm logo depois do nome e do botão de ligar e desligar:

- **Amount spent** (valor gasto), **Results** (resultados, com o que eles contam, como "59 Purchases" ou "12
  leadQuiz") e **Cost per result** (custo por resultado).
- **Impressions**, **Reach** (alcance), **Frequency** e **CPM**.
- **Link clicks**, **CTR (link)** e **CPC (link)**.
- Depois **Delivery** (veiculação) e **Budget** (orçamento).

O **⚙ Columns** acrescenta mais: cliques (todos), visualizações da página de destino e o custo delas, leads e custo
por lead, finalizações de compra iniciadas, compras, custo por compra, valor das compras, ROAS, reproduções de vídeo
de 3 segundos, taxa de gancho (reproduções de 3 segundos por impressão), ThruPlays, engajamentos com a publicação e
conversas iniciadas. Nos anúncios, também há os rankings de qualidade, de taxa de engajamento e de taxa de conversão
da Meta. Qualquer coluna de configuração pode ficar ao lado dos números. O modo Analytics guarda as suas próprias
colunas, separadas das do modo Edit.

As linhas começam ordenadas pelo valor gasto, do maior para o menor. Clique no título de uma coluna para ordenar por
ela: uma vez ordena, de novo inverte, na terceira volta à ordem da Meta. Os filtros de coluna funcionam com números
também: `>100`, `<20`.

As linhas que não tiveram veiculação no período ficam de fora. O aviso vermelho **Showing X of Y rows ✖** mostra
isso, e um clique nele mostra todas. **View ▾ → Only items with delivery in the period** liga ou desliga.

Daqui você ainda pode pausar, ativar e mudar orçamentos. Criar algo (**➕ New**, **Duplicate**, **Paste**) ou
pressionar <kbd>F2</kbd> leva você ao modo Edit, onde ficam as configurações.

## Totais

Embaixo do título de cada número, o cabeçalho mostra o total das linhas exibidas. Selecione duas ou mais linhas e
ele passa a mostrar o total delas ("Σ 3 selected").

As taxas são calculadas a partir dos totais: o CTR é cliques dividido por impressões, o custo por resultado é o valor
gasto dividido pelos resultados. O alcance não é somado, porque uma pessoa alcançada por duas linhas contaria duas
vezes. Resultados que contam coisas diferentes (compras e leads) também não são somados. Os dois aparecem como "—".

## Properties

Com uma linha selecionada, o painel Properties mostra os números dela no período. Sem linha selecionada, mostra os
da conta inteira.

- Primeiro o valor gasto, os resultados e o custo por resultado.
- Depois uma barra por dia (por semana em períodos de mais de três meses, por mês no máximo). Escolha o número acima
  do gráfico: valor gasto, resultados, custo por resultado, impressões, alcance, cliques no link, CTR, CPC, CPM,
  leads, compras ou valor das compras. Aponte para uma barra para ver o dia e o valor dela.
- Depois veiculação, cliques no link, conversões, vídeo e, nos anúncios, os rankings da Meta. Grupos sem nada ficam
  de fora.
- **Day by day** lista os mesmos dias numa tabela.

O **✎ Edit settings** leva ao modo Edit no mesmo item.

## O que são os números

São os números da própria Meta, como o Gerenciador de Anúncios mostra.

- **Results** e **cost per result** são os do Gerenciador: o evento que cada conjunto de anúncios otimiza, contado
  com a configuração de atribuição dele. Quando o resultado é alcance, o custo é por mil pessoas. Um custo sem nada
  para dividir (dinheiro gasto sem resultado) aparece como "—" e fica no fim da ordenação, como o mais caro.
- **Purchases** é só a contagem `purchase` da Meta. A Meta também informa as mesmas vendas como compras "omni" e do
  pixel; essas nunca são somadas a ela. O valor das compras e o ROAS vêm das mesmas compras. São as compras que a
  Meta atribui aos anúncios, não as vendas do seu checkout.
- **Leads** é a contagem de leads da Meta, dos formulários dela e do seu site juntos.
- **Amount spent** não inclui impostos, como no Gerenciador de Anúncios.

## Como eles são lidos

Ao abrir o modo, o editor lê o nível que você está vendo e o total da conta. Enquanto a conta está abaixo da metade
do limite da API da Meta, os outros níveis vêm também, e trocar para eles é instantâneo. A partir de 75% do limite,
nada é lido sozinho, porque as outras ferramentas da conta contam também e, em 100%, a Meta bloqueia todas por um
tempo. A linha acima da tabela mostra então **Paused at 80% of Meta's API limit**, e o **⟳** lê mesmo assim.

- Um período que inclui hoje é lido de novo depois de 15 minutos.
- Um período que terminou ontem é lido de novo depois de uma hora, por causa das conversões que chegam atrasadas.
- Períodos mais antigos ficam como foram lidos.
- Um período pronto lido em outro dia agora cobre outros dias, então é lido de novo.
- Andar pelas linhas com as setas lê o dia a dia só da linha em que você parar.

Os números ficam guardados no seu computador, então um período lido uma vez aparece offline com o horário "as of".
Veja [Configurações e pasta de dados](/pt-br/reference/settings-and-data/#pasta-de-dados).

Na linha de comando, o `mae stats` mostra os mesmos números. Veja [Linha de comando](/pt-br/reference/command-line/).

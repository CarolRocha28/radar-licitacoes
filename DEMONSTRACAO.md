# Radar de Licitações Públicas

**Carolina Rocha** · Engenharia de dados · Minas Gerais

“Qual é o maior edital de Obras publicado este mês em Minas Gerais?” Foi uma das perguntas que usei para testar o Radar. Em vez de percorrer os avisos do PNCP um a um, a equipe comercial pode perguntar pelo Telegram, conferir o prazo e abrir o edital na fonte.

[Assistir à demonstração de 21 segundos](./radar.mp4) · [Ver o painel em tamanho original](./imagens/painel.png) · [Consultar o PNCP](https://pncp.gov.br/)

## Uma oportunidade encontrada pelo Radar

No teste de 20 de dezembro de 2026, o Hermes apontou uma contratação da **AMESP**, em Pouso Alegre, para recomposição de vias e manutenção asfáltica. O valor estimado era de **R$ 303.120.418,17**. Foi o maior valor de Obras entre os registros de MG disponíveis naquele período. A base cobria apenas parte do mês.

[Conferir o aviso original no PNCP](https://pncp.gov.br/app/editais/20362307000140/2026/40)

## O que o painel mostra

![Painel do Power BI com editais por área, modalidade, município e dia de publicação](imagens/painel.png)

O recorte de **13 a 20 de dezembro de 2026** reúne **1.948 editais divulgados** em **468 municípios**, com **R$ 3,39 bilhões** em valores estimados informados. O total representa estimativas de contratação. Os números são históricos e o cartão de vencimentos depende da data de consulta.

O gráfico por área ajuda a escolher um segmento. Os filtros de município e período permitem reduzir a lista antes de conferir os editais e os prazos na página de detalhes.

## Consulta pelo Telegram

<img src="imagens/telegram.png" alt="Conversa no Telegram em que o Hermes informa o total de editais, a última coleta e o período disponível" width="610">

O Hermes envia um resumo diário e responde a perguntas sobre a base. Na conversa acima, a data da coleta e o intervalo de publicações ajudam a interpretar a resposta. O acesso ao bot é restrito.

## Da publicação à consulta

![Arquitetura do Radar com coleta no PNCP, processamento no Supabase e consulta pelo Power BI e Telegram](imagens/arquitetura.png)

| Etapa | Decisão de projeto |
|---|---|
| Coleta | O GitHub Actions agenda a coleta diária em Python. O identificador do PNCP permite atualizar um aviso já conhecido sem duplicá-lo. |
| Bronze | O PostgreSQL no Supabase preserva o JSON recebido e o instante da coleta. |
| Prata | Cada edital ocupa uma linha. Regras de palavras-chave, exclusões e prioridade classificam o objeto por área. |
| Ouro | A visão reúne contratações com situação “Divulgada no PNCP”. Para saber se as propostas estão abertas, a consulta também verifica os horários de abertura e encerramento. |
| Consumo | O Hermes consulta a base com acesso de leitura. O Power BI usa uma exportação em CSV e reflete a última atualização do arquivo. |

### Como validei os resultados

Reprocessei os mesmos dados e conferi a quantidade de identificadores distintos. Comparei a exportação com a visão de consulta e as respostas do Telegram com os registros do PostgreSQL. Para análises comerciais, a classificação por palavras-chave serve como triagem. A confirmação dos requisitos e prazos deve ser feita no edital oficial.

## Sobre o projeto

Desenvolvi o Radar durante a Imersão Engenharia de Dados Agêntica da [Xperiun](https://xperiun.com), em dezembro de 2026, com apoio do Claude Code e do Codex na implementação e na revisão.

Este repositório apresenta o funcionamento e os resultados do projeto. O código-fonte e as configurações de operação ficam em repositório privado.

© 2026 [Carolina Rocha](https://github.com/CarolRocha28) · Dados públicos do [Portal Nacional de Contratações Públicas](https://pncp.gov.br/).

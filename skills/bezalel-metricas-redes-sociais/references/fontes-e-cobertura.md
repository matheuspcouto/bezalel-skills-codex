# Fontes e cobertura

Leia ao coletar dados ou avaliar uma conexão. O cadastro Bezalel em `bezalel-skills-codex/docs/chatgpt/FONTES.md` indica @palmasmetodista nas quatro redes. Confirme na conta as opções da interface, o histórico, as métricas e as permissões. Busque, se disponíveis, um resumo de conta por período, uma série diária ou semanal e um relatório por publicação. Registre se o dado por publicação mede desempenho no período ou acumulado desde a postagem.

| Rede | Perfil público | Painel oficial |
| --- | --- | --- |
| Instagram | [@palmasmetodista](https://www.instagram.com/palmasmetodista/) | [Meta Business Suite](https://business.facebook.com/) |
| Facebook | [@palmasmetodista](https://www.facebook.com/palmasmetodista/) | [Meta Business Suite](https://business.facebook.com/) |
| YouTube | [@palmasmetodista](https://www.youtube.com/@palmasmetodista) | [YouTube Studio da IMEP](https://studio.youtube.com/channel/UCvELzb9Y4o7kH1rQADKjdOA) |
| TikTok | [@palmasmetodista](https://www.tiktok.com/@palmasmetodista) | [TikTok Studio](https://www.tiktok.com/tiktokstudio) |

| Rede | Primeira coleta | Indicadores a procurar |
| --- | --- | --- |
| Instagram | Meta Business Suite ou Insights do perfil profissional. Exporte os relatórios disponíveis ou use capturas com período e rótulos visíveis. | Alcance, visualizações, interações, seguidores e conteúdo por formato. |
| Facebook | Insights da Página no Meta Business Suite. Exporte os relatórios disponíveis ou use capturas. Identifique a Página e os filtros aplicados. | Alcance, visualizações, interações, seguidores e desempenho por publicação. |
| YouTube | YouTube Studio, Analytics/Insights, Modo avançado e exportação da visualização. Solicite uma visão do canal e outra por conteúdo. Confira se a exportação cobre todas as linhas necessárias. | Visualizações, tempo de exibição, inscritos ganhos/perdidos, retenção ou duração média, CTR de impressões quando disponível. |
| TikTok | Analytics do TikTok Studio. Use download quando disponível ou capturas da visão geral e dos vídeos. | Visualizações, interações, evolução de seguidores, tempo médio de exibição ou conclusão quando disponíveis. |

Para comparar campanhas com atividade orgânica, solicite exportações de mídia paga somente se o escopo incluir campanhas e os arquivos relevantes estiverem disponíveis. Registre filtros de atribuição quando forem pertinentes.

## Automação futura

- **Meta.** Verifique Instagram Insights para conta profissional e Page Insights para a Página. Identifique os ativos, o responsável autorizado, o modelo de login, as permissões e a cobertura das métricas vigentes. [Visão geral do Meta Insights](https://developers.facebook.com/docs/insights/overview/) · [Endpoints documentados](https://developers.facebook.com/docs/insights/references/)
- **YouTube.** Verifique a YouTube Analytics API com OAuth em leitura e os relatórios aceitos para o canal confirmado. Para coleta em volume, avalie as diferenças da Reporting API e seus requisitos. [Exportação pelo Studio](https://support.google.com/youtube/answer/9717005?hl=pt-BR) · [Autorização das APIs](https://developers.google.com/youtube/reporting/guides/authorization)
- **TikTok.** A Display API documenta contadores por vídeo, incluindo visualizações, curtidas, comentários e compartilhamentos. Retenção e tempo médio não constam entre os campos documentados dessa consulta. Mantenha os relatórios do Studio para métricas que a integração autorizada não entregar. [TikTok Analytics](https://ads.tiktok.com/business/library/HowTo_Guide_From_Custom_Identity_to_TikTok_FIRST.pdf) · [Campos da consulta de vídeos](https://developers.tiktok.com/docs/en/tiktok-api-v2-video-query)

Ao avaliar uma integração recorrente, confira os campos e a granularidade com uma exportação real da mesma conta e janela. Para contadores cumulativos, guarde a data da coleta e considere os intervalos entre capturas e eventuais correções da plataforma. Só classifique uma fonte como integrada depois de uma leitura autorizada e verificada.

## Dicionário de indicadores

Quando a análise for recorrente, mantenha uma aba Dicionário no Google Sheets autorizado ou entregue primeiro o esquema local se não houver pedido de edição externa. Campos mínimos: rede, formato, rótulo nativo, definição, unidade, fonte, janela (período ou acumulado), fuso, data de extração, data de vigência e regra de comparação. Nunca preencha lacuna como zero. Preserve dados brutos e mapeie divergências antes de agregar.

No YouTube Shorts, mantenha Visualizações e Visualizações engajadas em linhas distintas. A primeira inclui inícios ou repetições conforme metodologia atual; a segunda reflete quem escolheu continuar assistindo. Marque a mudança iniciada em 31/03/2025 quando a série cruzar essa data. Não misture métricas, formatos ou janelas ao comparar cortes do Podimep e não some contadores de plataformas para representar pessoas únicas.

Fonte: [contagem de visualizações de Shorts, YouTube](https://support.google.com/youtube/answer/10059070?hl=pt-BR).

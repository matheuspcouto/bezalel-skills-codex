---
name: bezalel-analise-live
description: Analisa lives de culto e pregações do Bezalel com transcrição, notas, marcadores, carrossel de resumo e sugestão de áudio. Entrega no chat por padrão; prepara PDF e entrega no WhatsApp para aprovação quando previsto pela automação; sem e-mail.
ultima_revisao: 2027-01-01
---

# Análise de live Bezalel

Use para análise sob demanda ou como etapa da rotina semanal. Entregue em português
brasileiro, no chat por padrão. Prepare o PDF apenas quando solicitado ou previsto
na configuração da automação. Não há envio por e-mail: o PDF vai no WhatsApp para
aprovação de Matheus e só depois sobe no Drive. O agendamento fica fora da skill.
Não crie miniaturas, não edite nem publique a live ou cortes, não altere o YouTube
e não envie ao grupo a partir desta etapa de análise.

## Identificar a fonte

- Use o link, a transcrição ou a gravação indicada pelo usuário. Se o pedido identificar um culto recente da IMEP sem link, consulte as [transmissões da Igreja Metodista em Palmas](https://www.youtube.com/@palmasmetodista/streams). Confira data, horário e nome de quem ministrou nas fontes disponíveis. Para pedidos relativos como “ontem”, use o horário local de Brasília.
- Se o pedido abranger os cultos das 17h e das 19h30, analise cada fonte em bloco próprio.
  Priorize o horário anunciado, quando confirmado. Se não houver horário anunciado,
  só classifique como 19h30 por inferência quando a fala situar inequivocamente o culto
  como o segundo do dia no contexto da programação, por exemplo “no primeiro culto…”.
  Marque **19h30 (inferido)** e registre a evidência. Se só houver o início real da
  transmissão, identifique-o como tal. Em caso de ambiguidade, peça o link do culto
  pendente e prossiga com as fontes confirmadas.
- No navegador integrado, expanda a descrição do vídeo e abra **Mostrar transcrição**.
  Confira idioma, minutagem e cobertura, mesmo quando o tema já estiver no título.
  Se o painel estiver indisponível, confira o CC do player, **Idiomas** no Studio
  e a exportação de transcrição, quando disponível. Registre as fontes consultadas
  e a lacuna. Preserve o tema confirmado e omita capítulos sem minutagem verificável.
- A data do Studio identifica a postagem. Se a data no título divergir,
  registre as duas com suas fontes. Use uma data como data da celebração
  somente com confirmação independente. Sem confirmação, indique a pendência.
- Se pedirem revisão de miniaturas, descreva a arte atual e a sugestão no relatório.
  Preserve todas as miniaturas, inclusive as de eventos especiais. Se houver grafias
  divergentes, confirme a identidade com o responsável antes de sugerir uma arte nominal.
- Se a legenda e a transcrição no navegador estiverem indisponíveis, use uma
  gravação autorizada já disponível como alternativa, sem baixar a mídia por
  padrão. Reutilize a transcrição local com `faster-whisper` documentada em
  [bezalel-legendas](../bezalel-legendas/SKILL.md), sem instalar outro Whisper
  nem chamar API externa por rotina. Mantenha bruto e revisado separados,
  confira nomes, passagens bíblicas e frases marcantes contra o áudio e só
  use minutagem da live se a gravação puder ser alinhada a esse relógio.
  Se não houver gravação autorizada, mantenha a lacuna explícita.
- Para as referências bíblicas, use a lista da descrição da live como base e confronte
  cada referência com a transcrição quando possível. Inclua também as referências
  confirmadas na fala. Se uma referência só constar na descrição, mantenha na lista
  com a indicação **fonte: descrição**, sem atribuir fala, seção ou minutagem a ela.

## Analisar a ministração

- Delimite o início, o desenvolvimento e o encerramento da palavra. Inclua o convite à oração quando fizer parte da mensagem. Deixe de fora avisos e outros momentos do culto que não contribuam para compreender a ministração.
- Faça anotações detalhadas na ordem da mensagem. Registre os argumentos, textos bíblicos, exemplos do pregador e aplicações, distinguindo a leitura ou interpretação proposta do conteúdo do texto bíblico. Confirme nomes e referências quando a legenda automática trouxer dúvidas. Omita informações pessoais que não sejam necessárias ao resumo.
- Use o título anunciado quando confirmado no chat e no PDF. Se não houver
  título confirmado, identifique a lacuna; uma sugestão editorial, se solicitada,
  deve ficar separada e não substituir o título oficial no PDF.
- **Frase marcante:** escolha um gancho curto, provocador e representativo que desperte
  vontade de ler ou assistir. Prefira uma afirmação que contrarie uma ideia comum
  ou uma promessa presente na mensagem, sem clickbait. Não use uma declaração
  genérica de intenção. Use aspas apenas para fala confirmada e inclua link com
  minutagem quando disponível. Se não houver frase verificável, informe a lacuna.
- **Carrossel de resumo da pregação:** cortes em vídeo da pregação estão pausados
  pela qualidade da imagem da live. Entregue apenas texto: 5 slides (até 6 quando
  a mensagem tiver 3 pontos), com uma frase curta por slide (capa com gancho,
  frase marcante, pontos da pregação e fechamento), uma sugestão de foto por
  slide e um rascunho de legenda no padrão do perfil, conforme
  [bezalel-legendas](../bezalel-legendas/SKILL.md). Priorize fotos do próprio
  culto/evento em Fotografia (`POSTS DO MÊS/FOTOS DO MÊS`), depois o acervo por
  tema em `FOTOS & VIDEOS IMEP / ACERVOS`. Se não houver foto que combine,
  informe a lacuna; nunca sugira foto genérica de banco de imagem.
  Matheus/Design faz a escolha final; não gere imagens, pois a arte é do Design.
- **Áudio para vídeos da igreja:** prefira 20 a 40 segundos de uma fala útil como
  narração. Sugira imagens da igreja que combinem. Indique início, fim, duração
  e link para o início no relógio da live. Marque como **aproximados** os tempos
  tirados da transcrição e informe que áudio e imagem exigem revisão na edição.
  Não declare ter conferido som, sobreposição de vozes ou enquadramento só com a
  transcrição. Se faltar minutagem ou trecho adequado, informe a limitação.
- Não invente fatos, versículos, citações, nomes ou minutagens. Se citar a Bíblia
  literalmente, confira livro, capítulo, versículo e tradução/edição na fonte.

## Marcar os blocos do culto

- Examine a live inteira, antes e depois da Palavra. Distinga **Abertura** em
  `00:00`, quando corresponder ao vídeo, de **Louvor inicial**, que começa no
  primeiro cântico. Identifique também **Palavra**, **Apelo**, **Ceia do Senhor**
  quando houver, **Dízimos e ofertas** e **Conclusão do culto**, na ordem real.
  Use `HH:MM:SS` no relógio do vídeo e link clicável no início de cada bloco.
- Use as transições como evidência. Separe intervalos distintos do mesmo bloco e
  trate **Avisos** e **Homenagem/oração por pessoas** como entradas distintas
  quando forem momentos diferentes. Na nota dos marcadores, explique
  sobreposições confirmadas, como música durante o apelo, e informe até quando
  vai a fala de despedida e quando o vídeo termina. Diferencie o fim do culto
  da tela final; se não puder confirmar algum limite, diga qual.
- Marque como aproximados os limites inferidos das legendas. Se um bloco ou um dos limites não puder ser identificado na fonte, informe a lacuna. Em material parcial, indique o trecho coberto e preserve os tempos só quando a relação com o relógio da live for conhecida.
- Após a tabela com **Bloco**, **Início** e **Fim**, ofereça uma lista em texto simples, com o início e o nome de cada bloco identificado, pronta para copiar na descrição do YouTube. Mantenha a lista em ordem cronológica e informe limites aproximados junto da tabela. Para capítulos manuais, comece em `00:00` com um rótulo fiel ao que aparece nesse ponto e confirme pelo menos três marcações em ordem crescente e capítulos de pelo menos 10 segundos. Se os dados confirmados forem insuficientes, entregue a lista de referência e indique a limitação. [Regras de capítulos do YouTube](https://support.google.com/youtube/answer/9884579?hl=pt-BR)

## Entrega no chat

Identifique no topo a data, o horário, a pessoa que ministrou e o link da fonte, conforme confirmação. Organize cada culto nas seções abaixo, adaptando a extensão ao conteúdo e ao que o usuário pediu.

1. **Título sugerido para a live** em caixa alta, tema + pregador, separados por ` // `
2. **Frase marcante**
3. **Resumo da ministração** com referências bíblicas, notas por tema e uma síntese final
4. **Marcadores do culto** com os intervalos e a lista de inícios para copiar
5. **Carrossel de resumo** em texto, com fotos sugeridas e rascunho de legenda
6. **Texto para o grupo do WhatsApp**
7. **Áudio para vídeos da igreja**

Salve os dados do resumo em arquivo estruturado para a automação do YouTube de
segunda, às 10h30. Por culto, ela entrega no WhatsApp quatro mensagens separadas:
(1) status curto e pedido de aprovação; (2) somente o título; (3) somente a
descrição completa, com capítulos; (4) somente as tags para o campo Tags do
Studio (até 500 caracteres). Só aplique no YouTube após aprovação de Matheus.

### Padrão de metadados no YouTube

- Aplique o padrão aos próximos vídeos de culto e Podimep. A revisão retroativa
  do acervo discutida em dezembro de 2026 foi encerrada; não retome o lote nem
  baixe manualmente cada replay antigo para transcrevê-lo sem novo pedido.
- **Título:** caixa alta, somente tema/título + pregador/convidado, separados por
  ` // `. Não inclua data nem “Culto DD-MM-AAAA”. No Podimep, não inclua o número
  do episódio no título: coloque `Podimep EP #NNN` na primeira linha da descrição.
  Preserve o tema já confirmado no título mesmo quando a transcrição não estiver
  disponível.
- **Descrição de culto:** comece com uma frase marcante curta e uma síntese fiel
  da mensagem; inclua um único CTA de inscrição no início, os campos de pregador,
  tema e referências bíblicas, os capítulos, o endereço e os links fixos da IMEP,
  a pergunta para comentários e exatamente três hashtags temáticas no final.
  Em “Venha nos conhecer”, use somente o endereço. Não inclua o link do PDF.
- **Formatação da descrição (padrão confirmado por Matheus em 01/01/2027):**
  entregue a descrição como arquivo `.txt` anexado, nunca só no corpo da
  mensagem, para preservar as quebras de linha ao copiar. Separe cada bloco
  com uma linha em branco: frase marcante, síntese, CTA de inscrição,
  separador `━━━━━━━━━━━━━━━`, campos (pregador/tema/texto bíblico),
  separador, capítulos (um por linha, sem linha em branco entre eles),
  separador, “Venha nos conhecer” com endereço e link do Google Maps,
  separador, “Acompanhe a IMEP” com Instagram, site e Podimep, lema
  “Alcançando vidas, fazendo discípulos. ❤️”, pergunta para comentários e
  as três hashtags. Nunca entregue os blocos colados sem linha em branco
  entre eles.
- **Descrição do Podimep:** abra com `Podimep EP #NNN` e uma apresentação de 1 a 3
  linhas com convidado, tema e benefício do episódio. Inclua um único CTA de
  inscrição, os dados do convidado e tema, capítulos, endereço e links fixos da
  IMEP, pergunta para comentários e exatamente três hashtags temáticas.
- Para o roteiro e os capítulos do Podimep no YouTube e Spotify, consulte
  [bezalel-podimep-roteiro](../bezalel-podimep-roteiro/SKILL.md). Marque as
  perguntas e os blocos reais da edição, com ajuste se os cortes diferirem.
- **Tags do Studio:** preencha o campo em todos os vídeos, com até 500 caracteres.
  Priorize o tema, o nome confirmado do pregador ou convidado e os termos
  pertinentes ao conteúdo.
  Tags são distintas das três hashtags visíveis no fim da descrição.
- Só aplique alterações no YouTube após aprovação de Matheus.

## PDF do resumo da palavra

- Gere um arquivo por culto. Nome:
  `IMEP - Resumo da palavra - <Título da ministração> - DD-MM-AAAA - HHhMM.pdf`.
  Use `DD/MM/AAAA` no conteúdo e hífens no nome do arquivo. Remova só caracteres
  incompatíveis com o sistema de arquivos, sem mudar o título no conteúdo. Se
  título ou horário não forem confirmados nem sustentados pela evidência disponível,
  sinalize a pendência em vez de preencher o nome definitivo por suposição.
- Siga o template aprovado: banner azul-marinho com título, subtítulo e
  identificação do culto; logo oficial horizontal azul; corpo em uma coluna;
  seções numeradas; caixa de frase marcante; síntese; rodapé com o link
  **Assistir à ministração no YouTube** e número da página. Se faltar o template
  ou o logo, informe a lacuna, não improvise marca oficial.
- Use o título confirmado, data, hora, pregador confirmado e link da live. Liste
  as referências bíblicas. Nas seções numeradas, siga o raciocínio da mensagem,
  com **TEXTOS** pertinentes e minutagem clicável quando houver. Inclua a frase
  marcante confirmada e a síntese final. Identifique títulos, identidades ou
  marcações não verificadas, sem preencher lacunas com dados presumidos.
- Delegue a renderização e a revisão visual à ferramenta ou skill de PDF que
  estiver disponível. Antes de entregar, abra e confira todas as páginas, quebras,
  legibilidade, logo e links. Não declare validado um PDF que não pôde revisar.

## Entrega do resumo (sem e-mail)

- A partir de 14/12/2026, a rotina de segunda, às 9h, entrega um PDF por culto
  no WhatsApp para aprovação de Matheus. Sem envio por e-mail e sem registrar
  endereços reais de e-mail nesta skill.
- Só após aprovação, suba o PDF no Drive em `POSTS DO MÊS/RESUMOS DA PALAVRA`,
  ponto de retirada do Social Media. A pasta fica fora da limpeza geral dos
  arquivos já postados.
- Salve em arquivo o texto do grupo para a demanda `[Whats] Resumo da Palavra`
  de segunda, às 11h. O Social Media posta o PDF e o link da live no grupo e
  depois apaga o PDF da pasta. Os resumos não são guardados. O link do PDF não
  entra na descrição da live.

## Exemplos sintéticos

- **Marcadores:** Abertura em `00:00`, Louvor quando o primeiro cântico começar,
  e blocos separados para Palavra, Apelo, Ceia, Ofertas, Avisos, Homenagem e
  encerramento quando realmente ocorrerem. Os rótulos não impõem uma ordem fixa.
- **Carrossel e áudio:** para uma mensagem sobre acolhimento, sugira uma capa
  com gancho e uma foto do próprio culto que ajude a ilustrar o tema, se houver.
  Uma fala de 24 segundos pode servir como narração de imagens de acolhida.
- **Gancho ilustrativo, não citação:** “Comunhão é mais do que ocupar o mesmo
  lugar”. Prefira uma ideia concreta a uma declaração genérica de intenção.

## Ver também

- [bezalel-podimep-roteiro](../bezalel-podimep-roteiro/SKILL.md)
- [bezalel-planejamento-criativo](../bezalel-planejamento-criativo/SKILL.md)
- [bezalel-planejamento-editorial](../bezalel-planejamento-editorial/SKILL.md)
- [bezalel-legendas](../bezalel-legendas/SKILL.md)
- [bezalel-estrategia-social](../bezalel-estrategia-social/SKILL.md)
- [bezalel-metricas-redes-sociais](../bezalel-metricas-redes-sociais/SKILL.md)
- [bezalel-revisao-tecnica](../bezalel-revisao-tecnica/SKILL.md)
- [bezalel-revisao-privacidade](../bezalel-revisao-privacidade/SKILL.md)

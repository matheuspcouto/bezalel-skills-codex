---
name: bezalel-analise-live
description: Analisa lives de culto e pregações do Bezalel com transcrição, notas, marcadores e sugestões de corte e áudio. Entrega no chat por padrão; prepara PDF e e-mail quando solicitado ou previsto pela automação.
ultima_revisao: 2026-12-11
---

# Análise de live Bezalel

Use para análise sob demanda ou como etapa da rotina semanal. Entregue em português
brasileiro, no chat por padrão. Prepare PDF e e-mail apenas quando solicitados ou previstos
na configuração da automação. O agendamento fica fora da skill. Não crie miniaturas, não
edite nem publique a live ou os cortes, não altere o YouTube e não envie ao grupo.

## Identificar a fonte

- Use o link, a transcrição ou a gravação indicada pelo usuário. Se o pedido identificar um culto recente da IMEP sem link, consulte as [transmissões da Igreja Metodista em Palmas](https://www.youtube.com/@palmasmetodista/streams). Confira data, horário e nome de quem ministrou nas fontes disponíveis. Para pedidos relativos como “ontem”, use o horário local de Brasília.
- Se o pedido abranger os cultos das 17h e das 19h30, analise cada fonte em bloco próprio.
  Priorize o horário anunciado, quando confirmado. Se não houver horário anunciado,
  só classifique como 19h30 por inferência quando a fala situar inequivocamente o culto
  como o segundo do dia no contexto da programação, por exemplo “no primeiro culto…”.
  Marque **19h30 (inferido)** e registre a evidência. Se só houver o início real da
  transmissão, identifique-o como tal. Em caso de ambiguidade, peça o link do culto
  pendente e prossiga com as fontes confirmadas.
- Para o YouTube, a fonte primária é o texto das legendas automáticas em português,
  com minutagem. Se a ferramenta já estiver disponível e o acesso for autorizado,
  baixe só a faixa textual, sem baixar a mídia. Exemplo com [yt-dlp](https://github.com/yt-dlp/yt-dlp#subtitle-options):
  `yt-dlp --skip-download --write-auto-subs --sub-langs pt,pt-orig --sub-format json3 "<URL>"`.
  Confira idioma, conteúdo e cobertura antes de usar o arquivo.
- Se o download falhar, abra a página do vídeo e tente **Mostrar transcrição** ou a
  exportação disponível no navegador. Botão CC ausente ou falta de faixas nos
  metadados do player não comprovam ausência de transcrição. Só depois de testar as
  alternativas disponíveis, diga qual consulta falhou e peça a transcrição com
  minutagem ou a gravação. Não produza o resumo a partir do título ou da descrição.
- Para as referências bíblicas, use a lista da descrição da live como base e confronte
  cada referência com a transcrição quando possível. Inclua também as referências
  confirmadas na fala. Se uma referência só constar na descrição, mantenha na lista
  com a indicação **fonte: descrição**, sem atribuir fala, seção ou minutagem a ela.

## Analisar a ministração

- Delimite o início, o desenvolvimento e o encerramento da palavra. Inclua o convite à oração quando fizer parte da mensagem. Deixe de fora avisos e outros momentos do culto que não contribuam para compreender a ministração.
- Faça anotações detalhadas na ordem da mensagem. Registre os argumentos, textos bíblicos, exemplos do pregador e aplicações, distinguindo a leitura ou interpretação proposta do conteúdo do texto bíblico. Confirme nomes e referências quando a legenda automática trouxer dúvidas. Omita informações pessoais que não sejam necessárias ao resumo.
- Use o título anunciado quando confirmado, no chat, no PDF e no e-mail. Se não houver
  título confirmado, identifique essa lacuna; uma sugestão editorial, se solicitada,
  deve ficar separada e não substituir o título oficial no PDF ou no e-mail.
- **Frase marcante:** escolha um gancho curto, provocador e representativo que desperte
  vontade de ler ou assistir. Prefira uma afirmação que contrarie uma ideia comum
  ou uma promessa presente na mensagem, sem clickbait. Não use uma declaração
  genérica de intenção. Use aspas apenas para fala confirmada e inclua link com
  minutagem quando disponível. Se não houver frase verificável, informe a lacuna.
- **Corte para Instagram:** prefira 30 a 60 segundos, com abertura compreensível,
  desenvolvimento e fecho de uma ideia que funcione sozinha. Explique por que
  funciona e inclua sempre **Texto sugerido na tela**: uma frase curta marcada
  como sugestão, não como citação.
- **Áudio para vídeos da igreja:** prefira 20 a 40 segundos de uma fala útil como
  narração. Sugira imagens da igreja que combinem. Só reutilize o mesmo trecho
  do corte se os usos forem distintos e justificados.
- Nos dois formatos, indique início, fim, duração e link para o início no relógio
  da live. Nos limites tirados da transcrição, marque os tempos como **aproximados**
  e informe que áudio e imagem exigem revisão na edição. Não declare ter conferido
  som, sobreposição de vozes ou enquadramento só com a transcrição. Se faltar
  minutagem ou trecho adequado, informe a limitação.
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

1. **Título sugerido para a live** (use o anunciado quando confirmado)
2. **Frase marcante**
3. **Resumo da ministração** com referências bíblicas, notas por tema e uma síntese final
4. **Marcadores do culto** com os intervalos e a lista de inícios para copiar
5. **Corte para Instagram**
6. **Áudio para vídeos da igreja**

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

## E-mail do resumo

- Prepare um e-mail por culto com seu PDF revisado em anexo. Assunto:
  `IMEP | Resumo da pregação de DD/MM/AAAA | HHhMM`.
- Use o Gmail de Matheus como destinatário principal e mantenha Vinícius e o
  e-mail institucional da IMEP em **CCO**, conforme os endereços exatos definidos
  na configuração privada da automação ou confirmados no pedido. Não grave
  endereços reais nesta skill. Se não puder confirmar os destinatários, devolva
  o rascunho sem enviar.
- Corpo em uma coluna, legível no celular, nesta ordem:
  1. Cartão de cabeçalho com título, data, hora e pregador.
  2. Link **Assistir à live completa**.
  3. Título para a live, usando o anunciado, com uma linha sobre o que a mensagem
     chama a igreja a fazer.
  4. Frase marcante com link.
  5. Marcadores do culto, incluindo lista para copiar.
  6. Corte para Instagram.
  7. Áudio para vídeos da igreja.
  8. Nota de verificação: fonte efetivamente consultada, limites aproximados,
     lacunas e necessidade de revisar áudio e imagem na edição.
  9. **PDF em anexo**.
- Antes de reenviar ou reprocessar, consulte os enviados por data, horário e link
  da live. Se a mesma entrega já existir, não duplique. Se a ferramenta falhar
  após tentativa de envio, confira os enviados antes de tentar outra vez. Use
  o conector de e-mail disponível e só confirme envio com retorno verificável.
  Um pedido de análise ou rascunho não autoriza envio.

## Padrão de metadados no YouTube

- **Escopo:** aplique o padrão aos próximos vídeos de culto e Podimep. A revisão
  retroativa do acervo discutida em dezembro de 2026 foi encerrada; não retome o
  lote nem baixe manualmente cada replay antigo para transcrevê-lo sem novo pedido.
- **Título:** caixa alta, somente tema/título + pregador/convidado, separados por
  ` // `. Não inclua data nem “Culto DD-MM-AAAA”. No Podimep, não inclua o número
  do episódio no título: coloque `Podimep EP #NNN` na primeira linha da descrição.
  Preserve o tema já confirmado no título mesmo quando a transcrição não estiver
  disponível.
- **Transcrição e capítulos:** consulte sempre a transcrição completa do YouTube
  para organizar os capítulos, inclusive quando o tema já estiver no título.
  Confira **Mostrar transcrição** ou a exportação do navegador antes de declarar
  que ela não existe. Sem transcrição ou gravação autorizada já disponível, não
  invente tema ou minutagens; informe a limitação. Não baixe replay antigo para
  retomar a revisão retroativa.
- **Descrição de culto:** comece com uma frase marcante curta (até 100 caracteres)
  e uma síntese fiel da mensagem; inclua um único CTA de inscrição no início,
  pregador, tema e textos bíblicos, capítulos, endereço, Instagram e site da IMEP,
  a chamada do Podimep às terças, às 20h, a frase “Alcançando vidas, fazendo
  discípulos. ❤️”, uma pergunta para comentários e exatamente três hashtags
  temáticas no final. Em “Venha nos conhecer”, use somente o endereço. Não inclua
  o link do PDF.
- **Descrição do Podimep:** abra com `Podimep EP #NNN` e uma apresentação de 1 a 3
  linhas com convidado, tema e benefício do episódio. Inclua um único CTA de
  inscrição, convidado e tema, capítulos, endereço, Instagram e site, o aviso de
  novos episódios às terças, às 20h, a frase “Alcançando vidas, fazendo discípulos.
  ❤️”, uma pergunta para comentários e exatamente três hashtags temáticas.
- **Tags do Studio:** preencha o campo em todos os vídeos, com até 500 caracteres.
  Ordene primeiro os termos mais importantes e inclua variações do tema e da
  grafia do nome do pregador/convidado, além de termos pertinentes ao conteúdo.
  Tags são distintas das três hashtags visíveis no fim da descrição.
- Esta skill prepara os metadados para aprovação; não altera o YouTube. Só aplique
  alterações após aprovação de Matheus.

## Exemplos sintéticos

- **Marcadores:** Abertura em `00:00`, Louvor quando o primeiro cântico começar,
  e blocos separados para Palavra, Apelo, Ceia, Ofertas, Avisos, Homenagem e
  encerramento quando realmente ocorrerem. Os rótulos não impõem uma ordem fixa.
- **Corte e áudio:** se o trecho de 38 segundos fechar uma ideia, sugira
  o uso como corte e acrescente texto editorial na tela, por exemplo “O que
  significa cuidar uns dos outros?”. Uma fala de 24 segundos pode servir
  como narração de imagens de acolhida, com a ideia de uso explicitada.
- **Gancho ilustrativo, não citação:** “Comunhão é mais do que ocupar o mesmo
  lugar”. Prefira uma ideia concreta a uma declaração genérica de intenção.

## Ver também

- [bezalel-planejamento-criativo](../bezalel-planejamento-criativo/SKILL.md)
- [bezalel-planejamento-editorial](../bezalel-planejamento-editorial/SKILL.md)
- [bezalel-legendas](../bezalel-legendas/SKILL.md)
- [bezalel-estrategia-social](../bezalel-estrategia-social/SKILL.md)
- [bezalel-metricas-redes-sociais](../bezalel-metricas-redes-sociais/SKILL.md)
- [bezalel-revisao-tecnica](../bezalel-revisao-tecnica/SKILL.md)
- [bezalel-revisao-privacidade](../bezalel-revisao-privacidade/SKILL.md)

---
name: bezalel-legendas
description: "Produzir copy de postagem, transcrição e legendas editáveis ou SRT/VTT para vídeo, com revisão de texto, CTA, Bíblia e sincronismo conforme a entrada. Use também para texto de Story e aviso de WhatsApp."
ultima_revisao: 2026-12-14
---

# legendas

## Contrato de entrada
Tipo de legenda (postagem ou subtítulo), objetivo/público/canal, fatos, CTA e fontes. Para vídeo, áudio autorizado ou transcrição+timecodes; para Bíblia, referência, tradução/edição e fonte.

Para copy de Instagram, TikTok ou YouTube cujo pedido inclua descoberta, alcance,
engajamento ou adequação estratégica à plataforma, usar também
bezalel-estrategia-social quando disponível. Não impor análise de algoritmo a
correção simples ou subtítulo; esta skill continua utilizável sozinha.

## Dependências e compatibilidade
Editor textual; aplicativo de reprodução/edição para sincronismo. Transcrição automática é rascunho e depende de acesso autorizado; não chamar serviços externos por rotina.
Consultar a documentação oficial e a ajuda da versão instalada antes de executar integração.

### Transcrição local quando o editor não oferece o recurso

- Confira capacidade da build e modelos instalados antes de iniciar um job. Um comando de transcrição ou download listado na ajuda pode estar indisponível nessa build. No FilmCraft, consultar `transcript.models` e a disponibilidade efetiva de `transcript.generate`/`sequence.transcribe`; ver a skill do editor para os comandos nativos.
- Se faltar o motor, utilize uma ferramenta local já disponível. Preparar dependências/modelos novos exige autorização que cubra essa preparação; uma autorização dada nesta conversa não precisa ser pedida novamente para o mesmo escopo. Não a transportar para outras produções. Use ambiente Python isolado, como `venv`, em pasta técnica separada, sem instalação global, alteração de preferências do editor ou envio de mídia a serviços externos por rotina.
- Uma alternativa executada localmente em 05/11/2026 foi `faster-whisper` 1.2.1, com modelos multilingual `small` e `medium`, CPU `int8`, `language="pt"`, timestamps por palavra e VAD. A biblioteca pode decodificar o áudio diretamente do arquivo de vídeo via PyAV, sem criar um novo vídeo, proxy ou render. Escolha o modelo conforme precisão, recursos e tempo; não exigir vários modelos em toda produção. Consulte a [documentação oficial](https://github.com/SYSTRAN/faster-whisper) antes de adaptar a integração.
- Incidente observado nessa combinação: PyAV 19.0.2 rejeitou `metadata_errors` em `av.open`; PyAV 16.1.0 funcionou no ambiente isolado. Isso é uma referência de compatibilidade do host, não uma obrigação de downgrade. Confirme erro e versões antes de ajustar somente a dependência afetada. Reutilize o cache de modelos; confira progresso/estado antes de reiniciar um download ou job, sem repetições indefinidas.
- Preserve separadamente o resultado bruto, as correções textuais e os tempos da fonte. Glossário com nomes confirmados pode ajudar o reconhecimento, mas não comprova o que foi dito. Se modelos discordarem ou restar termo materialmente incerto, forneça arquivo/timecode para confirmação e atualize a transcrição corrigida e as legendas. Guarde nomes e decisões da produção no registro privado dela, sem transformá-los em conteúdo padrão da skill.

## Operação
1. Distinguir copy de postagem de subtítulo. Adequar tom à IMEP, sem testemunhos, datas ou doutrina inventados.
2. Conferir ortografia, propósito e CTA. Hashtags só quando pertinentes; referências bíblicas exigem fonte/tradução identificadas e conferidas.
3. Para vídeo, manter legendas nativas editáveis quando essa for a entrega no editor; gerar SRT UTF-8 ou WebVTT quando o arquivo separado for solicitado ou necessário à integração. Conferir intervalos, quebras e sons relevantes. Um pedido de legendagem não exige exportar vídeo nem criar sidecars dispensáveis.
4. Revisar texto integralmente contra áudio e destino; não declarar sincronismo por teste de sintaxe.
5. Separar rascunho, conteúdo planejado, aprovado e efetivamente publicado. Não publicar como efeito de redigir.

## Copy de postagem — Instagram @palmasmetodista

Padrão editorial do perfil, definido em 04/12/2026. Use para copy de postagem, não para
subtítulos, arquivos SRT/VTT ou lettering.

### Antes de escrever

**Regra de ouro: 1 post = 1 tema + 1 público + no máximo 1 ação.** A ação é privada
(enviar/compartilhar ou salvar) quando couber; pode ser nenhuma quando o post for
só informativo/recap. Defina em linhas separadas:

- Tema: [mensagem principal + palavra-chave]
- Público: [para quem é esta publicação]
- Ação: [enviar/compartilhar ou salvar, se couber; ou nenhuma]

### Estrutura, tom e hashtags

1. Abra com uma frase marcante como único título curto em CAIXA ALTA acompanhado de emoji
   na primeira linha (ex.: “O CÉU ESTÁ EM FESTA 🎉🌊”), para chamar atenção e convidar à
   leitura. Ele é o gancho visual. Logo abaixo, coloque a
   palavra-chave de busca naturalmente nas primeiras linhas do corpo, dentro dos primeiros
   125 caracteres da legenda. Use pergunta direta, afirmação em 2ª pessoa, fato ocorrido e
   confirmado com número/data ou frase de impacto fiel à pregação como título ou primeira
   frase do corpo. Não repita no corpo o título com a mesma formulação, o mesmo gancho em
   vários posts nem abra com o rótulo do formato.
2. Entregue valor em 2–4 linhas curtas e escaneáveis. Use uma prova concreta: versículo curto,
   data, nome ou número confirmado. Citação bíblica exige livro, capítulo, versículo e
   tradução/edição conferida na fonte. Em Reel curto, a prova pode fazer parte da linha de valor.
3. A audiência curte e compartilha; comenta pouco. CTA público para comentar ou marcar alguém
   não é o padrão. Use no máximo um CTA privado e específico: enviar/compartilhar o post com
   alguém ou salvá-lo. Inclua-o só quando a pessoa puder cumprir a ação manualmente e o
   conteúdo for naturalmente enviável/salvável, como versículo, convite, recap bonito ou
   ensino aplicável. Se não couber, feche na informação, sem CTA.
   CTA não é exigência do algoritmo; forçar apelação onde não cabe deixa a legenda com cara
   de marketing. Não prometa envio automático por DM: o perfil não usa automação de resposta.
4. Quase todo post deve trazer a data na legenda, quando apropriado; em recap, informe sempre
   a data do evento. Essa data facilita localizar o post depois e alinhá-lo às pastas do
   Drive (FOTOS & VIDEOS IMEP). Em recap, inclua quando e onde aconteceu no corpo, em
   linguagem natural (ex.: “no domingo, dia 13/12, no culto de batismo aqui na Igreja
   Metodista em Palmas”);
   não use bloco 📆📍 no fim, formato de anúncio futuro que pode confundir. Para anúncio de
   evento futuro/convite, mantenha data, hora e local confirmados em bloco no fim, pois são
   a informação principal. Não coloque a logística de um evento futuro no gancho.
5. Termine com 3–5 hashtags reais e pertinentes. Os cinco slots são: tema, fé, local,
   comunidade/marca e campanha. Deixe de fora os slots sem hashtag útil. Limite:
   5 por post/Reel, anunciado pelo Instagram em 18/12/2025. As hashtags continuam
   existindo; o recurso de segui-las acabou em dezembro de 2024. Priorize a palavra-chave
   na legenda para descoberta. Não use palavras separadas por `|` como pseudo-hashtags.

Fale com a pessoa, não para a plateia: use 2ª pessoa, linguagem simples e acolhedora, com
pertencimento e sem clickbait. Leve comunicado institucional a Stories fixados (Destaques)
ou a um comunicado interno, não ao feed.

### Modelos prontos

Faixas editoriais para título e corpo da copy, sem contar o bloco de hashtags. Preencha
apenas com fatos conferidos e não invente informação para atingir o tamanho.

- **A — Reel/corte PodIMEP (50–150 caracteres):** [título curto em caixa alta + emoji ou
  primeira frase do corpo com gancho]. [Palavra-chave nas primeiras linhas]. [Valor breve,
  incluindo frase fiel ou outra prova]. [CTA privado se couber; senão, feche na informação].
  [Data no corpo quando apropriado; logística em bloco só para evento futuro]. [Hashtags].
- **B — Carrossel educativo/recap (500–1.500 caracteres):** [título curto em caixa alta +
  emoji ou primeira frase do corpo com gancho]. [Palavra-chave nas primeiras linhas].
  [Valor em 2–4 linhas ou itens escaneáveis]. [Prova verificável]. [CTA privado se couber;
  por exemplo, salvar conteúdo útil para consulta; senão, nenhum]. [Data do evento no corpo
  do recap; logística em bloco só para evento futuro]. [3–5 hashtags no fim].
- **C — Foto/anúncio de evento (300–800 caracteres):** [título curto em caixa alta + emoji
  ou primeira frase do corpo com gancho]. [Palavra-chave nas primeiras linhas e motivo
  para a pessoa se interessar]. [O que ela pode esperar, em 2–4 linhas curtas].
  [Prova confirmada]. [CTA privado se couber; data, hora e local do evento em bloco no fim].
  [3–5 hashtags no fim].

### Modelo aprovado de recap

Use como referência de título, contextualização natural de quando/onde, fatos e CTA privado.
O trecho sobre Lucas 15 é uma paráfrase; se uma adaptação usar citação bíblica literal,
identifique e confira a tradução/edição conforme a regra acima.

```text
O CÉU ESTÁ EM FESTA 🎉🌊

Há festa no céu por um pecador que se arrepende — e no domingo, dia 13/12, no culto de batismo aqui na Igreja Metodista em Palmas, a gente viu o porquê. 🙌

Na palavra, a parábola da ovelha perdida (Lucas 15): Deus busca quem se perdeu, e o céu celebra cada pessoa que se arrepende. Jesus morreu por você antes mesmo de você dizer sim para Ele.

Foram 8 pessoas batizadas e 20 novos membros recebidos numa só noite. 💙

E a celebração foi completa: formatura do Curso de Discipulado, com irmãos concluindo essa etapa de crescimento na fé, e a renovação da CLAM, a liderança da nossa igreja, consagrada para servir neste novo tempo.

Envie este post para alguém que precisa saber que ainda há oportunidade de voltar a viver com Deus. 👇

#batismo #igreja #palmastocantins #jesus #imep
```

### Checklist de 30 segundos antes de publicar

- O título curto está em caixa alta + emoji na primeira linha? A palavra-chave de busca está
  nas primeiras linhas do corpo, logo abaixo do título, e até o 125º caractere da legenda?
  O título não se repete no corpo com a mesma formulação?
- Há 1 tema e 1 público definidos separadamente? Há no máximo um CTA privado de salvar/enviar,
  se couber, ou nenhum — sem pedir comentários ou marcações? A legenda fecha na informação
  quando não há CTA?
- A data está no corpo quando apropriado e sempre no corpo do recap? Anúncio futuro tem bloco
  confirmado de data, hora e local no fim? A prova está conferida e citação literal identifica
  livro, capítulo, versículo e tradução/edição?
- Há 3–5 hashtags reais nos slots pertinentes, sem pseudo-hashtags? Legenda, imagem e áudio
  contam a mesma história? Confira o texto alternativo (alt text), quando o formato permitir,
  e a localização da postagem, se pertinente.

### Medição e adaptação

Use [bezalel-metricas-redes-sociais](../bezalel-metricas-redes-sociais/SKILL.md)
quando medir. Leia nesta ordem: Viewers, Views, Shares, Saves, Comments e % de Views de
não seguidores. Compare só posts do mesmo formato e mude um elemento por vez durante
duas semanas. Não trate as associações da amostra como prova de causalidade.

**Base do padrão:** revisão editorial do perfil. Os exemplos que motivaram o
padrão favoreceram abertura concreta, ideias escaneáveis e CTA coerente.
Evite repetir o gancho em Reels consecutivos. Quando o conteúdo for útil para
consulta, teste um convite para salvar. Valide as hipóteses com a skill de
métricas, sem pressupor causalidade.

## Texto de Story e aviso de WhatsApp

Use uma ideia por aviso, sem a estrutura longa do feed. Confira os dados na agenda
e no material aprovado antes de redigir.

- **Story:** uma frase curta por tela, sem hashtag. Para um mesmo aviso, prefira
  até três telas. Use enquete, pergunta ou CTA de resposta quando fizer sentido
  e confira a legibilidade sobre a imagem.
- **WhatsApp:** aviso curto, em tom direto da igreja para a comunidade, com
  data, hora, local ou link confirmado e um único CTA, de resposta ou
  encaminhamento conforme o caso. Não prometa envio automático.

**Exemplo fictício para um aviso de batismo:** substitua todos os campos pelos
dados aprovados antes de usar.

- **Story (duas telas):** “Batismo: [dia da semana], [data], às [hora].” /
  “Você vem? Responda na enquete: Vou / Ainda não sei.”
- **WhatsApp:** “Neste [dia da semana], [data], às [hora], teremos batismo.
  Local: [local ou link confirmado]. Compartilhe com quem vem com você.”

## Contrato de saída
Copy textual, legendas nativas editáveis e/ou .srt/.vtt reais, conforme o pedido, com registro proporcional em manifest.json. SRT/VTT são editable_intermediate, não projeto CapCut/FilmCraft. O manifest deve indicar mídia de referência, método de temporização, correções confirmadas e testes não executados.
Aplicar os critérios de editabilidade e o registro proporcional descritos neste arquivo. Ativos reais ficam privados;
seguir as regras de materiais e permissões integradas neste arquivo. Não inventar arquivos, integrações ou testes.

## Legendas depois de cortes e remoção de pausas

- Finalize a montagem ou remapeie as palavras pelo mapa de cortes: para cada trecho mantido, `tempo_timeline = início_trecho_timeline + tempo_fonte - entrada_trecho_fonte`. Essa forma vale para velocidade 1; mudanças de velocidade exigem a transformação correspondente. Não somar apenas a duração dos arquivos originais depois de retirar pausas.
- Confira palavras que cruzam limites de corte: não duplicar nem descartar uma conjunção ou sílaba porque o timestamp automático começou dentro do intervalo retirado. Resolva o tempo contra o áudio; sobreposição de timestamps com o mapa não comprova que a palavra foi cortada na gravação.
- Agrupe por unidade de sentido, respeitando mudanças de tomada e evitando terminar um bloco com artigo/preposição isolado quando houver alternativa legível. Ajuste quebras, duração e antecipação de entrada ao áudio e ao fps real; não impor contagem fixa de caracteres ou velocidade de leitura a todos os vídeos.
- Após gerar/importar no editor, confira idioma explícito, fonte/estilo, acentos, área segura e uma amostra de uma e duas linhas. Compare todo o texto salvo à transcrição corrigida, permitindo diferenças de espaços/quebras; verifique tempos positivos, ordenação, sobreposição intencional e limites da sequência. Essa conferência detecta perdas de texto e intervalos inválidos; sincronismo integral continua dependendo de reprodução com áudio.
- Na fala que cita a Bíblia, mantenha a distinção entre transcrição do participante e cartela com citação editorial. Consultar uma tradução ajuda a identificar referência/grafia, mas não autoriza substituir silenciosamente a fala nem declarar a tradução confirmada apenas por semelhança textual.

## Legenda animada e lettering em cortes

- Use blocos de sentido como base. Quando a direção pedir revelação por palavra, marque o ataque no áudio da sequência, mantenha a palavra oculta até o primeiro frame no ou após o ataque e preserve leitura após a entrada.
- Quando um lettering ocupar a mesma região e repetir a fala, integre o destaque à legenda ou substitua só a camada visual naquele intervalo. Preserve a transcrição íntegra, inclusive no SRT/VTT quando solicitado. Nas emendas, confira a última palavra de um lado e a primeira do outro.
- Em sobreposição de vozes, identifique quem fala se a imagem e o som deixarem dúvida. Preserve intervenções necessárias ao sentido e encaminhe os pontos indistintos para conferência no áudio.

Consulte [sincronismo e hierarquia de legendas](references/sincronismo-de-legendas.md) para cálculo por frame, sobreposição de vozes e revisão de entradas.

## Testes
Checar encoding, ordem/duração dos cues, ortografia e fonte dos fatos; reproduzir mídia para verificar sincronismo/leitura. Fixture sem áudio só prova sintaxe.
Conferir os arquivos entregues e registrar somente testes realmente executados no aplicativo.

## Fallback e parada
Sem mídia/timecodes, entregar copy/roteiro ou transcrição não temporizada como nao_validado; não fabricar timestamps supostamente medidos ou citação bíblica.
Registrar falha/etapa não executada e dependência concreta; não repetir mutações
às cegas, alterar autorização ou instalar globalmente para contornar indisponibilidade.


## Local da entrega

Aplicar as orientações integradas neste arquivo: arquivos em `Produções/<ID>/`, exports e
editáveis separados; ferramentas web retornam link real de acesso. Não inventar
URL nem declarar nativo validado sem conferência no aplicativo.

## Critérios profissionais incorporados

Ler legenda (referência integrada neste arquivo) para aprofundar análise
e decisão. Executar no chat principal, sem encenar equipe. Revisão pelo mesmo
agente é autorrevisão, não independente. Responder de forma proporcional à tarefa;
o relatório completo se aplica quando necessário ou solicitado.

## Parâmetros de entrada

Texto ou mídia autorizada; idioma/variante; objetivo de copy ou subtítulo; canal; duração/timing se houver; nomes, referências bíblicas e tom aprovados. Campos não informados são lacunas; não preencher fatos ou aprovações por suposição.

## Resultado e critérios de saída

Copy revisada, legendas nativas ou SRT/VTT conforme pedido; timing, leitura e acessibilidade conferidos quando mídia disponível; referências e lacunas sinalizadas. Não inventar fala/transcrição. Informar caminhos/URLs existentes e o que foi ou não validado.


## Referência integrada: legenda

### legenda — copy, subtítulo e integridade textual

Aplicar as orientações integradas neste arquivo: preferência por ArtCraft instalado, Canva e
CapCut com fontes editáveis; Adobe é alternativa quando adequado ao pedido.

## Princípios verificáveis
Legenda de postagem é texto editorial; subtítulo é informação temporizada relacionada
à mídia. Não entregar um parágrafo como se fosse SRT sincronizado.
Clareza exige mensagem central, contexto suficiente, ortografia e CTA verdadeiro.
O tom da IMEP é institucional acolhedor, sem inventar doutrina ou testemunhos.

## Perguntas críticas
É copy ou subtítulo? Quem lê e em qual canal? Há evento/fatos aprovados? Qual CTA?
Há referência bíblica com tradução/edição? Para vídeo: há áudio autorizado, idioma,
duração, transcrição, timecodes e exigência de sons/falantes?

## Prática e heurísticas locais
Para postagem: comparar versão concisa e contextual; usar hashtags somente quando
descreverem tema/canal. No perfil @palmasmetodista, usar caixa alta + emoji apenas no título
curto; no restante do texto, evitar caixa alta generalizada, urgência ou promessa sem justificativa.
Para Bíblia: registrar livro, capítulo, versículo e tradução/edição; conferir texto
na fonte autorizada, inclusive se o pedido trouxer uma citação pronta. Não completar
de memória. Sem fonte, deixar pendência, usar referência sem citação literal apenas
quando confirmada ou devolver ao responsável. Considerar direitos da tradução.
Para vídeo: segmentar em unidades de sentido e conferir entrada/saída contra áudio,
incluindo informação sonora necessária. Velocidade de leitura depende de público,
idioma e destino; não estabelecer limite universal de caracteres/segundo.

## Ferramenta e alternativas
Editor textual para copy/SRT/VTT; integrar legendas no editor escolhido e testar esse destino, incluindo FilmCraft ou CapCut conforme o pedido.
Reconhecimento automático é rascunho; precisa de revisão integral. Sem mídia/tempos,
entregar roteiro de legendagem ou transcrição não temporizada explicitamente limitada.

## Revisar ou recusar
Recusar citação bíblica inventada, tradução misturada, fala alterada sem indicação,
fato não confirmado e suposta sincronização sem áudio. Solicitar revisão se o texto
excede espaço/tempo ou cria tom coercitivo.

## Checklist e continuidade
- Tipo de legenda, mensagem/CTA e tom estão corretos?
- Fatos e referências têm fonte e conferência?
- Quebras, sincronismo e sons relevantes foram efetivamente revisados?
- Formato entregue é copy/intermediário ou integração testada no CapCut?
Enviar texto/variantes a social_media/direcao; SRT/VTT e dúvidas a videomaker;
evidências e os campos relevantes da análise a revisao. Arquivo textual não é projeto nativo CapCut.

## Referências documentadas
- [W3C — Captions/Subtitles](https://www.w3.org/WAI/media/av/captions/):
  função de legendas acessíveis e relação com o som.
- [CapCut — Auto-captions](https://www.capcut.com/help/auto-captions-in-capcut):
  necessidade de corrigir reconhecimento e conferir reprodução.
Consultadas em 2026-11-02. Conferência bíblica é política editorial local; nenhuma
citação/tradução foi consultada ou reproduzida nesta etapa.

## Uso como skill

Esta referência sustenta legendas no chat principal. Não exige criar
ou convocar subagente. Nomes profissionais descrevem competências, não pessoas
ou execuções independentes. Autorrevisão deve ser identificada como tal.

## Critérios de aceite da competência

- Copy: mensagem e CTA coerentes com canal/público, sem urgência ou testemunho inventados; conferir nomes, datas, locais, links reais e referência bíblica/tradução antes de entregar.
- Texto bíblico: distinguir citação literal de paráfrase; identificar livro/capítulo/versículo e tradução/edição. Se não houver fonte conferida, explicitar pendência e não completar de memória.
- SRT: índices sequenciais, timestamp no formato HH:MM:SS,mmm, início anterior ao fim e blocos separados. WebVTT: cabeçalho WEBVTT e timestamp com ponto para milissegundos. Evitar sobreposição não intencional; não eliminar sobreposição legítima de falantes sem analisar a mídia.
- Sincronismo: conferir cues com áudio, quebras por sentido e tempo de leitura no público/destino. Limites de caracteres e velocidade dependem do padrão solicitado; não declarar sincronizado só porque a sintaxe passou.
- Acessibilidade: identificar falantes/sons necessários quando não evidentes e pertinentes; não cobrir informação essencial na imagem. Preservar texto editável e testar importação no editor/destino quando isso fizer parte do pedido.

## Regras de uso e entrega

Consulte as [regras compartilhadas do Bezalel](../_shared/regras-de-uso.md). Leia as regras de uso e entrega conforme o escopo da tarefa.

## Ver também

- [bezalel-planejamento-criativo](../bezalel-planejamento-criativo/SKILL.md)
- [bezalel-planejamento-editorial](../bezalel-planejamento-editorial/SKILL.md)
- [bezalel-analise-live](../bezalel-analise-live/SKILL.md)
- [bezalel-estrategia-social](../bezalel-estrategia-social/SKILL.md)
- [bezalel-metricas-redes-sociais](../bezalel-metricas-redes-sociais/SKILL.md)
- [bezalel-revisao-tecnica](../bezalel-revisao-tecnica/SKILL.md)
- [bezalel-revisao-privacidade](../bezalel-revisao-privacidade/SKILL.md)

---
name: bezalel-revisao-tecnica
description: "Revisar render e fontes nativas reais com evidências de qualidade, formato e editabilidade, sem aceitar extensões renomeadas."
ultima_revisao: 2026-12-08
---

# revisao-tecnica

## Contrato de entrada
Brief/aceites, manifest, render/prova real e fonte nativa se existir, fontes factuais/direitos e limitações declaradas.

## Dependências e compatibilidade
Aplicativo-alvo para fonte nativa e visualizador/reprodução para prova. Revisor atua em leitura/relatório; instrução não cria sandbox próprio.
Consultar a documentação oficial e a ajuda da versão instalada antes de executar integração.

## Operação
1. Conferir existência e natureza dos arquivos; extensão e tamanho não comprovam formato/compatibilidade.
2. Abrir o render real e analisar leitura, timing, som se houver, dimensões, marca/fatos/direitos e artefatos. Para variantes sociais, Canva ou HyperFrames, use a [prova visual por formato](references/prova-visual-por-formato.md).
3. Se houver nativo, abrir no aplicativo correspondente e conferir camadas/objetos/keyframes/timeline e evidências de edição. Não aceitar render renomeado.
4. Comparar manifest e provas: estático/mock não substitui teste no aplicativo. Verificar perdas nas pontes e assets renderizados explicitamente identificados.
5. Devolver achados com localização, evidência, impacto, responsável e reteste com os critérios e registros deste arquivo. Somente humano aprova a entrega; não publicar.

### Inspeção opcional de arquivo de vídeo

- Em um export já existente e autorizado, use [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) por versão revisada ou `ffprobe`/`ffmpeg` já disponíveis, sem instalar globalmente, ativar MCP, enviar mídia a serviços ou gerar export por iniciativa própria. Comece pelo modo de inspeção: `probe.py` para informações do arquivo e `check.py` para medidas e avisos do perfil de entrega. Registre a versão usada; se não houver ferramenta compatível, faça a inspeção manual disponível e declare as medidas que ficaram pendentes.
- Compare duração, proporção e dimensões, FPS e eventual FPS variável, codecs, canais e presença de áudio com o destino aprovado. Se o brief definir nível de áudio, meça loudness integrado em LUFS e pico verdadeiro em dBTP; não aplique o mesmo alvo a todos os destinos nem normalize no lugar de quem edita. Confirme a reprodução e as áreas seguras no destino quando disponível; um preset não prova conformidade com requisitos atuais da plataforma.
- Aponte em timecode quadros pretos, congelamentos, silêncios ou quedas de áudio que a checagem detectar. Veja e escute a janela em torno do alerta para distinguir artefato de pausa, cartela ou passagem intencional; não trate leitura automatizada como aprovação. Priorize início, fim, emendas e mudanças de plano; registre o que foi medido, ouvido/visualizado ou ficou pendente. Um MP4 aprovado como export não comprova que existe fonte editável no FilmCraft, CapCut ou outro editor.

## Contrato de saída
Relatório de revisão com manifest.json e achados; preservar manifests originais e registrar a versão avaliada, sem sobrescrever produção por iniciativa própria.
Aplicar os critérios de editabilidade e o registro proporcional descritos neste arquivo. Ativos reais ficam privados;
seguir as regras de materiais e permissões integradas neste arquivo. Não inventar arquivos, integrações ou testes.

## Testes
Validar contrato local e confrontar com arquivos/aplicativo. Para revisão apenas documental, declarar produto/render não verificados.
Conferir os arquivos entregues e registrar somente testes realmente executados no aplicativo.

## Fallback e parada
Sem render/nativo/aplicativo, emitir revisão limitada do plano e bloquear afirmações de fidelidade/native_validated; não aprovar arquivo inexistente.
Registrar falha/etapa não executada e dependência concreta; não repetir mutações
às cegas, alterar autorização ou instalar globalmente para contornar indisponibilidade.


## Local da entrega

Aplicar as orientações integradas neste arquivo: arquivos em `Produções/<ID>/`, exports e
editáveis separados; ferramentas web retornam link real de acesso. Não inventar
URL nem declarar nativo validado sem conferência no aplicativo.

## Critérios profissionais incorporados

Ler revisao (referência integrada neste arquivo) para aprofundar análise
e decisão. Executar no chat principal, sem encenar equipe. Revisão pelo mesmo
agente é autorrevisão, não independente. Responder de forma proporcional à tarefa;
o relatório completo se aplica quando necessário ou solicitado.

## Parâmetros de entrada

Brief e critérios; versão exata da peça/projeto; fonte e exports; manual/direitos; evidências de execução e limites do acesso. Campos não informados são lacunas; não preencher fatos ou aprovações por suposição.

## Resultado e critérios de saída

Parecer com escopo, achados localizados, evidências, impacto, ajuste/reteste e limitações; distinguir autorrevisão e validação real. Não registrar aprovação humana por conta própria. Informar caminhos/URLs existentes e o que foi ou não validado.


## Referência integrada: revisao

### revisao — avaliação técnica com evidência

Aplicar as orientações integradas neste arquivo: preferência por ArtCraft instalado, Canva e
CapCut com fontes editáveis; Adobe é alternativa quando adequado ao pedido.

## Princípios verificáveis
Revisar contra brief, fonte normativa e critérios, separando fatos de preferências.
Parecer favorável é avaliação técnica limitada, não aprovação humana ou publicação.
O agente atua em leitura/relatório; esta skill não impõe isolamento técnico próprio.

## Perguntas críticas
Qual versão e propósito são avaliados? Onde estão fontes, manual, licenças e arquivos?
O que foi testado, em qual aplicativo/versão e com qual resultado? O que falta verificar?

## Prática e heurísticas locais
Classificar achados por impacto:
- Bloqueio: falso fato, direitos ausentes, nativo inexistente, marca oficial sem fonte.
- Ajuste necessário: desvio de brief ou qualidade que impede aceite verificável.
- Sugestão: melhoria contextual sem impedir os aceites atuais.
Cada achado registra localização/ID, evidência, impacto, dono e reteste. Não usar
número de agentes concordantes nem opinião estética isolada como comprovação.
Revisão de plano examina coerência e dependências; revisão de produto exige arquivos
e testes. Marca pending_source impede declarar identidade validada, não impede
análise técnica de um storyboard ou de uma proposta.

## Ferramenta e alternativas
Conferência documental e inspeção autorizada nos aplicativos quando disponíveis.
PSD/AI/CDR/AEP/CapCut exigem criação/salvamento, reabertura, alteração e teste de saída.
Sem evidência, registrar não verificado. Propor correção, redução explícita de escopo,
intermediário rotulado ou espera pela fonte; nunca validar por extensão do arquivo.

## Revisar ou recusar
Bloquear entrega oficial com pendências críticas; devolver ao dono correto sem
editar a produção por iniciativa própria. Não afirmar conformidade legal integral.
Revisão independente significa separar autoria e avaliação; simulação pela mesma
sessão é análise de mesa, não prova de um segundo avaliador autônomo.

## Checklist e continuidade
- Marca, fatos, legibilidade, direitos, formato e editabilidade cobertos?
- Critérios têm evidência ou limite declarado?
- Achados são acionáveis, com dono e reteste?
- Versão humana/aprovação continuam explícitas?
Retornar os campos relevantes da análise, parecer, achados e limites a direcao/dono técnico; reavaliar
a nova versão e áreas afetadas após correção.

## Referências documentadas
- [W3C — Contrast minimum](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
  e [Captions/Subtitles](https://www.w3.org/WAI/media/av/captions/): critérios específicos
  de contraste e legendagem; não cobrem todos os aceites criativos.
- [USWDS — Design principles](https://designsystem.digital.gov/design-principles/):
  avaliação pelo contexto e necessidade.
Consultadas em 2026-11-02. Classificação de achados e comprovação de nativos são
políticas locais Bezalel, não certificações atribuídas às referências.

## Uso como skill

Esta referência sustenta revisao-tecnica no chat principal. Não exige criar
ou convocar subagente. Nomes profissionais descrevem competências, não pessoas
ou execuções independentes. Autorrevisão deve ser identificada como tal.

## Critérios de aceite da competência

- Escopo: identificar versão exata, brief, critérios e fontes normativas; revisão de plano não equivale a inspeção de render ou arquivo-fonte.
- Evidência: abrir somente arquivos/alvos autorizados; conferir export real e estrutura do nativo no host correspondente. Comprovação de extensão/manifest não substitui reabertura, edição e saída testadas.
- Parecer: para cada achado, registrar localização (página/frame/tempo/objeto), evidência observada, impacto no aceite, correção proposta e reteste. Separar bloqueio, ajuste necessário e sugestão contextual.
- Independência: informar quando a mesma sessão produziu e revisou. A skill não cria avaliador independente nem impõe sandbox; operações que possam salvar projetos devem usar cópia autorizada, sem alterar o aprovado.
- Reteste: após correção, conferir versão e área afetada; não invalidar evidências de áreas inalteradas sem motivo. Registrar limites e pendências, distinguindo parecer técnico de decisão humana/publicação.

## Regras de uso e entrega

Consulte as [regras compartilhadas do Bezalel](../_shared/regras-de-uso.md). Leia as regras de uso e entrega conforme o escopo da tarefa.

## Ver também

- [bezalel-planejamento-criativo](../bezalel-planejamento-criativo/SKILL.md)
- [bezalel-planejamento-editorial](../bezalel-planejamento-editorial/SKILL.md)
- [bezalel-legendas](../bezalel-legendas/SKILL.md)
- [bezalel-analise-live](../bezalel-analise-live/SKILL.md)
- [bezalel-estrategia-social](../bezalel-estrategia-social/SKILL.md)
- [bezalel-metricas-redes-sociais](../bezalel-metricas-redes-sociais/SKILL.md)
- [bezalel-revisao-privacidade](../bezalel-revisao-privacidade/SKILL.md)

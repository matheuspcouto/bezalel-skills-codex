---
name: bezalel-filmcraft-video
description: "Montar e validar vídeo editável no FilmCraft, preservando sequência, cortes, áudio, mídia e projeto FCPROJ. Use como primeira opção para montagem nativa quando o FilmCraft instalado atender."
ultima_revisao: 2026-12-08
---

# FilmCraft

**Windows, 2026-12-08:** FilmCraft 0.20.1 reconferido no executável e na CLI. Os testes e comandos históricos abaixo não foram reexecutados nesta revisão; confira a ajuda da versão em uso.

## Regra permanente: edição sem exportação automática

Por instrução expressa do usuário em 05/11/2026, **nunca exportar sem pedido explícito de exportação**. O padrão é fazer os ajustes no FilmCraft ou no editor solicitado, salvar o projeto editável e preservar suas dependências; o usuário cuida da exportação manual.

- Pedidos de editar, ajustar, finalizar, testar ou validar não autorizam exportar. Não gerar MP4/MOV, renders de teste, sequências de imagens, proxies ou cópias de intercâmbio por rotina. Não oferecer nem solicitar exportação como etapa obrigatória.
- Revisar pela timeline, reprodução/prévia do próprio editor, inspeção de parâmetros, reabertura e edição de elementos. Evitar render externo e processamento de mídia desnecessário; salvar o projeto nativo não é exportação.
- Entregar o caminho do projeto salvo e informar o que foi conferido. Sem export, registrar `projeto_editavel_verificado` quando houver evidência e `exportacao_nao_solicitada`; não afirmar validação do vídeo final nem executar export apenas para obter `native_validated`.
- Esta regra prevalece sobre instruções de export/render/teste de export e intercâmbio abaixo. Esses procedimentos só se aplicam quando o usuário pedir explicitamente a saída correspondente. Exportações realizadas em pedidos anteriores não são autorização permanente para novas versões.


## Antes de executar

Para cortes curtos do Bezalel, aplique o estilo padrão definido em `bezalel-edicao-video`, na seção Cortes verticais com referência editorial. Confirme se a versão em uso preserva a edição do texto e da animação. Quando precisar de uma inserção de motion separada, preserve sua fonte editável e confira a composição no export.

Em cortes verticais com foco em retenção, use o roteiro de retenção da mesma seção como mapa da timeline.

Receber brief, formato final, fontes/ativos autorizados e requisito de edição.
Consultar procedimento específico (referência integrada neste arquivo), com comandos e
limitações observadas no host. Consultar --version e --help do executável oficial instalado para verificar versão e comandos, sem abrir arquivos de trabalho.
Não instalar, iniciar bridge/MCP/servidor ou alterar preferências por rotina.

## Produção e validação

1. Confirmar CLI e catálogo oficiais da versão instalada; não inventar IDs/params.
2. Trabalhar em Produções/<ID>/; criar editaveis/, assets/, revisao/ e exports/ somente quando necessários à entrega autorizada.
3. Usar destino novo/cópia e preservar fonte estruturada, texto e dependências.
4. Criar/salvar, reabrir e conferir edição de um elemento no aplicativo/motor. Testar export somente quando solicitado, conforme a regra inicial.
5. Revisar pela prévia do editor; inspecionar render/export apenas se autorizado. Registrar CLI/GUI separadamente.
6. Usar matriz de editabilidade (orientações integradas abaixo): ajuda,
   extensão, mock e teste estático não validam nativo.

Sem host ou recurso necessário, fornecer intermediário real com limite explícito;
não fabricar arquivo nativo nem declarar teste não executado. A preferência por
ArtCraft não autoriza manipular fotos/contas fora do pedido.

## Parâmetros de entrada

Objetivo/público; roteiro/texto aprovado; mídia e direitos; duração/aspecto/resolução/fps; tratamento de áudio/legendas; canal; ferramenta e prazo. Campos não informados são lacunas; não preencher fatos ou aprovações por suposição.

## Resultado e critérios de saída

Montagem e projeto editável com mídia vinculada; áudio/legendas quando pedidos; prova de revisão de imagem, som e timeline. Export somente mediante pedido explícito, no formato acordado. Informar caminhos/URLs existentes e o que foi ou não validado.


## Operações verificadas no FilmCraft 0.17.1 — 05/11/2026

Complemento ao procedimento abaixo, baseado na CLI instalada e em projeto salvo/reaberto no host. Reconfirmar o catálogo na versão de destino. Não houve exportação nem medição do mix processado nesta verificação.

- **Lotes de comandos.** Usar `run` com JSONL UTF-8 e salvar logs privados por etapa coerente. Ao chamar a CLI por código, passar argumentos como array, por exemplo com `execFile`, sem interpolar JSON em shell. Filtrar `commands --json`/`effects.list` antes de imprimir catálogos extensos. IDs de itens/clipes/efeitos vêm de retornos e `inspect`, não de números copiados de outra execução. Nessa versão há 254016000000 ticks por segundo; manter frames inteiros para cortes, confirmando a unidade de cada campo em `describe`.
- **Montagem por intervalos.** `timeline.place` aceita `item`, `frame`, `sourceIn:{frame:…}`, `duration:{frame:…}`, `track` e `audioTrack`. Usar o mapa de cortes de `bezalel-edicao-video`. Ao reconstruir a montagem, conferir que ganho, cor, efeitos e ajuste de escala foram preservados em todos os novos segmentos. `clip.fitToFrame` ajusta fontes menores ao canvas; conferir seu resultado na prévia.
- **Áudio editável.** `clip.audioPeak` informa pico da fonte; `clip.audioGain` permite ajustar ganho. Consultar `effects.list kind=Audio detail=true` para os parâmetros de `highpass`, `denoise`, `single_band_compressor` e `hard_limiter` quando esses processadores forem pertinentes. `effects.setParam` modifica o efeito identificado no clipe; localizar o índice atual, incluindo efeitos intrínsecos, antes de escrever. Nesta sessão foi verificado o ajuste do `denoise.amount` de 22 para 40 em todos os segmentos, com cópia anterior; isso comprova persistência do controle, não melhora auditiva medida nem um preset universal.
- **Transições com mídia disponível.** `sequence.applyVideoTransition` e `sequence.applyAudioTransition` aceitam `clip`, `effect`, `frames`, `edge` e `align`; `sequence.setTransition` ajusta duração/alinhamento. Foram usados `cross_dissolve` e `constant_power`. Antes de centralizar, conferir os handles: quadros disponíveis além das entradas/saídas visíveis de ambos os clipes. Quando a fonte de entrada começa no frame zero, centralizar pode pedir mídia inexistente; se houver cauda suficiente na saída, avaliar alinhamento `start`, ou reduzir/reformular a transição e revisar a prévia.
- **Legendas nativas.** `transcript.set` pode guardar palavras com tempos da fonte; `captions.add`, `captions.setText`, `captions.setTimes`, `captions.setTrack`, `captions.setStyle` e `captions.list` permitem editar e conferir a faixa. Na geração com `transcript.createCaptions`, conferir perdas de palavras nos intervalos retirados e agrupamentos que atravessam tomadas; geração automática não é aceite textual. Definir explicitamente `language:"pt-BR"` quando aplicável, pois o idioma da transcrição não garantiu o idioma da faixa gerada. Seguir `bezalel-legendas` para transcrição local, remapeamento e revisão.
- **CLI e GUI abertas no mesmo arquivo.** Salvar pela CLI não atualiza necessariamente o projeto já carregado na GUI. Conferir alterações humanas não salvas antes de reabrir; preservar esse trabalho e evitar que uma GUI desatualizada sobrescreva a versão nova. Diferenciar o monitor Origem da montagem no Programa. No controle Windows, usar a skill disponível: observar o diálogo de arquivo em sua própria janela; se houver erro de geometria, ativá-lo e capturar novo estado com screenshot antes de uma tentativa de recuperação. Entrada detectada do usuário exige nova observação, sem repetir ações com estado antigo.

## Verificação local anterior

Em 04/11/2026, o FilmCraft 0.17.0 (Windows) reabriu uma sequência sintética com dois trechos, áudio e trilha de legenda. Após editar a legenda no projeto, o export síncrono produziu MP4 H.264 a 24 fps com áudio AAC e SRT com o texto editado e os tempos esperados. Quando esse export for solicitado, confira texto, acentos e timecodes no SRT e a presença da faixa de áudio no MP4. Se houver legenda queimada, confira também um quadro em que ela deve aparecer.

## Referência integrada: operacao

### FilmCraft — procedimento da versão observada

Versão CLI observada: 0.17.0, Windows, 2026-11-03. Fonte primária: ajuda
e --version do executável instalado. Outras máquinas precisam repetir detecção.
A consulta de ajuda não prova criação, render, edição ou licença ativa.

Inventariar clipes, timebase, fps, áudio, direitos e roteiro antes de montar. Escolher sequência pelas exigências do canal, não pelo preset padrão.

Ajuda observada: commands --json; describe ID; exec ID PARAMS; run FILE.jsonl; inspect project|sequence; import FILE; export OUT; render --seconds S --out FRAME.png; probe MEDIA. --project FILE.fcproj abre fonte e --save-as FILE cria destino. --data-dir deve apontar para estado privado separado quando precisar isolar presets.

As linhas run usam {"id":...,"params":...}. Tempos aceitam segundos em muitos comandos; o motor também usa ticks. Ler describe antes de converter unidades. Não escrever formato interno do FCPROJ nem tratar conversão de outro editor como preservação automática.

Export não deve aceitar mídia offline como entrega final: o CLI reporta placeholders e erro, a menos que --allow-offline os aceite. Não usar essa flag para contornar falha. Preferir render síncrono; fila não é export concluído. Não usar --bridge sem autorização sobre a sessão ao vivo.

Validar abertura da sequência salva, edição de corte/título/nível em cópia, sincronismo e mídia relinkável. Render de amostra e export final somente sob pedido explícito. Guardar FCPROJ e dependências acessíveis.

## Verificação de saída

Conferir: mídia offline; cortes; timebase/fps; inteligibilidade e clipping; música; sincronismo; captions; export e dependências.
Guardar evidência em revisao/ e manifest.json; registrar comandos executados,
software/versão, arquivos presentes e resultado de cada etapa. Reteste numa cópia,
sem alterar o original aprovado. Ler somente esta referência para este aplicativo.

## Regras de uso e entrega

Consulte as [regras compartilhadas do Bezalel](../_shared/regras-de-uso.md). Leia as regras de uso e entrega conforme o escopo da tarefa. Em produção, consulte também as orientações de tipografia ou de intercâmbio se forem pertinentes.

## Ver também

- [bezalel-effectcraft-motion](../bezalel-effectcraft-motion/SKILL.md)
- [bezalel-photocraft-design](../bezalel-photocraft-design/SKILL.md)
- [bezalel-vectorcraft-vetores](../bezalel-vectorcraft-vetores/SKILL.md)
- [bezalel-lightcraft-foto](../bezalel-lightcraft-foto/SKILL.md)
- [bezalel-canva-design](../bezalel-canva-design/SKILL.md)
- [bezalel-capcut-video](../bezalel-capcut-video/SKILL.md)
- [bezalel-google-agenda](../bezalel-google-agenda/SKILL.md)
- [bezalel-organizar-drive-e-midias](../bezalel-organizar-drive-e-midias/SKILL.md)

**Fluxos relacionados:** [bezalel-edicao-video](../bezalel-edicao-video/SKILL.md), [bezalel-legendas](../bezalel-legendas/SKILL.md).

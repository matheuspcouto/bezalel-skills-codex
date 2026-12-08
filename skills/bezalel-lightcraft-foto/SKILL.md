---
name: bezalel-lightcraft-foto
description: "Selecionar e tratar fotos e importar presets XMP/DNG no LightCraft, preservando originais, biblioteca de ajustes e exports, com limites de interoperabilidade explícitos. Use como primeira opção para tratar fotos e trabalhar com presets no aplicativo instalado."
ultima_revisao: 2026-12-08
---

# LightCraft

**Windows, 2026-12-08:** LightCraft 0.18.1 reconferido no executável e na CLI. Os testes e comandos históricos abaixo não foram reexecutados nesta revisão; confira a ajuda da versão em uso.

## Antes de executar

Receber brief, formato final, fontes/ativos autorizados e requisito de edição.
Consultar procedimento específico (referência integrada neste arquivo), com comandos e
limitações observadas no host. Consultar --version e --help do executável oficial instalado para verificar versão e comandos, sem abrir arquivos de trabalho.
Não instalar, iniciar bridge/MCP/servidor ou alterar preferências por rotina.

## Produção e validação

1. Confirmar CLI e catálogo oficiais da versão instalada; não inventar IDs/params.
2. Trabalhar em Produções/<ID>/ com exports/, editaveis/, assets/ e revisao/.
3. Usar destino novo/cópia e preservar fonte estruturada, texto e dependências.
4. Criar/salvar, reabrir, editar elemento e testar export no aplicativo/motor.
5. Abrir a prévia/render e revisar contra o brief. Registrar CLI/GUI separadamente.
6. Usar matriz de editabilidade (orientações integradas abaixo): ajuda,
   extensão, mock e teste estático não validam nativo.

Sem host ou recurso necessário, fornecer intermediário real com limite explícito;
não fabricar arquivo nativo nem declarar teste não executado. A preferência por
ArtCraft não autoriza manipular fotos/contas fora do pedido.

## Parâmetros de entrada

Originais autorizados, seleção, destino, ajustes pretendidos e biblioteca de trabalho/cópia; versão e recursos do LightCraft disponível. Campos não informados são lacunas; não preencher fatos ou aprovações por suposição.

## Resultado e critérios de saída

Originais preservados, biblioteca/ajustes realmente reabertos, exports e evidências; sem inventar extensão nativa única. Informar caminhos/URLs existentes e o que foi ou não validado.


## Verificação local

Em 04/11/2026, o LightCraft 0.18.0 no Windows importou um DNG sintético com mosaico Bayer e sem prévia embutida, aplicou exposição +1 em biblioteca isolada e exportou PNG. Após reabrir o catálogo, `develop.get` confirmou o valor e o hash do DNG original permaneceu igual. Use `light.exposure` como identificador do controle, conforme o catálogo da CLI. Verifique separadamente o RAW do modelo de câmera e o perfil de cor usados na produção.

Em 05/11/2026, no LightCraft 0.18.1, foram importadas 29 variantes de presets: 10 DNG de celular, 9 DNG de câmera e 10 XMP. O pacote `.lcpreset` foi salvo e a biblioteca isolada foi reaberta. A instalação na biblioteca principal aberta foi realizada pela interface e conferida por exportação dos 29 presets, comparando nomes, grupos e ajustes. Cada preset foi aplicado após reset em imagem sintética e exportado como PNG; a folha de contato foi revisada e os hashes dos 29 originais permaneceram iguais. Isso comprova importação e render nesse teste, não equivalência visual com Lightroom nem adequação a toda foto.

## Referência integrada: operacao

### LightCraft — procedimento da versão observada

Versão CLI observada: 0.18.1, Windows, 2026-11-05. Fonte primária: ajuda, catálogo de comandos
e --version do executável instalado. Outras máquinas precisam repetir detecção.
A consulta de ajuda não prova criação, render, edição ou licença ativa.

Separar ingestão, seleção, desenvolvimento e export. Receber apenas arquivos/pastas autorizados, preservar originais e registrar decisões por IDs. Biblioteca fotográfica pode conter dados pessoais e nunca acompanha o repositório público.

Ajuda observada: commands --json; controls --json; run --demo; run --library DIR; render IN -o OUT --set CONTROL=VALUE --settings FILE; merge; comandos preset.* e app.export via run e catálogo. `preset` não é um subcomando independente da CLI observada. --library abre ou cria biblioteca e persiste alterações: usar diretório privado novo para validação; a biblioteca principal só deve ser alterada quando esse destino estiver no pedido. Não usar --connect sem escopo sobre app aberto.

Controls fornece IDs e limites; não assumir nomes de sliders de Lightroom. Ajustar exposição, balanço de branco, contraste e cor por condição de luz, preservando pele e detalhe. Testar preset em amostra; não aplicar automático em lote sem revisão.

render gera imagem e pode aplicar settings/preset; isso não preserva sozinho um catálogo editável. Guardar RAW/JPEG original, biblioteca persistida/arquivos de ajustes reais e versões de export. Para demonstrar edição, reabrir biblioteca e confirmar ajuste antes/depois num arquivo sintético ou autorizado. Sem evidência de formato/catálogo, classificar ajustes como editable_intermediate; não inventar extensão nativa nem declarar JPEG como projeto.

merge escreve arquivos junto às fontes em alguns modos; usar cópias em pasta controlada. Nunca iniciar denoise-serve, calibrate com escrita em perfil de usuário ou serviços de rede como preparação automática.

## Presets de Lightroom e pacotes LightCraft

### Descoberta e importação

- Inventariar os arquivos autorizados e identificar a biblioteca de destino. Rótulos como Celular, Câmera e Desktop indicam variantes do pacote, não uma restrição de instalação no computador. Preservar variantes e nomes internos; não deduplicar apenas pelo nome do arquivo.
- O catálogo 0.18.1 aceita `.lcpreset`, presets `.xmp`, `.lrtemplate`, fotos DNG/JPEG/TIFF com ajustes XMP embutidos e ZIPs desses formatos. Abrir um DNG como foto não comprova que seus ajustes foram importados como preset.
- Consultar `commands --json` antes de usar `preset.import` com `paths`, `group` opcional e `dryRun: true`; executar pela forma `run --demo` para simulação ou em biblioteca isolada autorizada. Examinar `imported`, `skipped`, `failed` e `unmapped`: `ok: true` não significa que a lista `failed` esteja vazia.
- Na versão testada, passar uma pasta a `preset.import` não encontrou os DNG existentes nela. Enumerar os arquivos DNG e fornecer seus caminhos explicitamente; uma lista vazia de importados não comprova incompatibilidade dos arquivos.
- Usar argumentos estruturados ou JSON e transporte UTF-8 para caminhos com espaços/acentos. Se houver erro de caminho, conferir a existência do arquivo antes de atribuir a falha ao formato. Não construir comandos de shell por concatenação de nomes de arquivos.

### Biblioteca, export e conferência

- Presets importados em biblioteca isolada não estão automaticamente instalados na biblioteca principal. Para o destino solicitado, importar pela CLI quando livre ou pela interface `File > Import Profiles & Presets…` / menu do painel Presets.
- Se a biblioteca estiver aberta e bloqueada, preservar o bloqueio e o trabalho em andamento. Usar a interface existente; não apagar locks, encerrar o processo ou iniciar controle remoto como contorno automático.
- `preset.export` recebe `path` e, opcionalmente, `ids` ou `group`, e grava `.lcpreset` JSON. A interface oferece `Export User Presets…`. Esse é um pacote LightCraft, não um preset Lightroom. A leitura de XMP não comprova exportação de presets XMP.
- Conferir o arquivo realmente criado: alteração de texto em seletor de arquivo pode não ser incorporada pelo aplicativo. Reabrir o pacote e comparar nomes, grupos e ajustes; quando necessário, conferir a instalação por exportação da biblioteca principal.
- Manter XMP/DNG originais, pacote LightCraft e registro de limitações separados. Em novos catálogos, importar o pacote novamente; não editar manualmente os arquivos internos da biblioteca para instalar presets.

### Limites do resultado

- Registrar os campos `unmapped` por preset. No teste apareceram `CameraProfile`, `ColorVariance`, `Glow`, `GrainSeed` e campos descritivos como `Preset`, `ShowInPresets` e `ShowInQuickActions`; nem todo aviso representa um efeito visual perdido. Conferir os valores e não anunciar paridade integral.
- Ao extrair presets de fotos portadoras, o importador descarta crop, geometria e balanço de branco personalizado da foto. Avaliar essas diferenças sem repor automaticamente os valores em todas as imagens.
- A associação de `Adobe Color` a `lc.color` observada no teste não torna os motores de cor equivalentes. Perfis, máscaras e outros recursos Adobe exigem verificação específica na versão-alvo.
- Preservar os valores do preset solicitado, inclusive exposição, e avisar quando exigirem ajuste por foto. Na amostra houve exposição +4,17 EV; não transformá-la em padrão nem normalizar os presets silenciosamente.
- Para validar aplicação, usar imagem sintética ou amostra autorizada, resetar antes de cada variante, exportar e inspecionar o resultado. Comparação entre motores exige a mesma imagem de origem nos dois aplicativos; render sintético no LightCraft não valida aparência no Lightroom. Para preparar XMP ou orientar o aplicativo Adobe, consultar a [skill Lightroom](../bezalel-lightroom-foto/SKILL.md).

## Verificação de saída

Conferir: originais intactos; seleção por IDs; biblioteca/ajustes persistidos; antes/depois; cor/pele; metadata privada; export e reabertura.
Guardar evidência em revisao/ e manifest.json; registrar comandos executados,
software/versão, arquivos presentes e resultado de cada etapa. Reteste numa cópia,
sem alterar o original aprovado. Ler somente esta referência para este aplicativo.

## Regras de uso e entrega

Consulte as [regras compartilhadas do Bezalel](../_shared/regras-de-uso.md). Leia as regras de uso e entrega conforme o escopo da tarefa. Em produção, consulte também as orientações de tipografia ou de intercâmbio se forem pertinentes.

## Ver também

- [bezalel-effectcraft-motion](../bezalel-effectcraft-motion/SKILL.md)
- [bezalel-filmcraft-video](../bezalel-filmcraft-video/SKILL.md)
- [bezalel-photocraft-design](../bezalel-photocraft-design/SKILL.md)
- [bezalel-vectorcraft-vetores](../bezalel-vectorcraft-vetores/SKILL.md)
- [bezalel-canva-design](../bezalel-canva-design/SKILL.md)
- [bezalel-capcut-video](../bezalel-capcut-video/SKILL.md)
- [bezalel-google-agenda](../bezalel-google-agenda/SKILL.md)
- [bezalel-organizar-drive-e-midias](../bezalel-organizar-drive-e-midias/SKILL.md)

**Fluxos relacionados:** [bezalel-lightroom-foto](../bezalel-lightroom-foto/SKILL.md).

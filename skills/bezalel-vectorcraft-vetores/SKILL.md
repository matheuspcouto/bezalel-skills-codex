---
name: bezalel-vectorcraft-vetores
description: "Construir vetores e layouts no VectorCraft preservando objetos, texto, artboards e fonte própria editável. Use como primeira opção de edição vetorial quando o VectorCraft instalado atender."
ultima_revisao: 2026-12-08
---

# VectorCraft

**Windows, 2026-12-08:** VectorCraft 0.24.1 reconferido no executável e na CLI. Os testes e comandos históricos abaixo não foram reexecutados nesta revisão; confira a ajuda da versão em uso.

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

Canal e dimensões/unidade; páginas/variações; texto aprovado; manual/logos; imagens/fontes autorizadas; restrições de impressão ou projeção; aplicativo e requisito de edição. Campos não informados são lacunas; não preencher fatos ou aprovações por suposição.

## Resultado e critérios de saída

Composição revisada; fonte em camadas/objetos no aplicativo real ou intermediário rotulado; exports por canal; dependências, evidências e limitações. Informar caminhos/URLs existentes e o que foi ou não validado.


## Verificação local

Para reaproveitamento no CorelDRAW, preserve o VECTORCRAFT e exporte uma cópia SVG com texto vivo. Em 04/11/2026, o CorelDRAW 2022 (24.0.0.301, Windows) abriu um SVG do VectorCraft 0.21.0 com texto em Arial e acentos. Foi possível editar, salvar em CDR e reabrir com a edição preservada. Teste no destino as fontes da IMEP e os demais recursos usados. A validação do SVG no CorelDRAW é independente da validação do AI no Illustrator.

## Referência integrada: operacao

### VectorCraft — procedimento da versão observada

Versão CLI observada: 0.21.0, Windows, 2026-11-03. Fonte primária: ajuda
e --version do executável instalado. Outras máquinas precisam repetir detecção.
A consulta de ajuda não prova criação, render, edição ou licença ativa.

Planejar artboards, unidades, objetos, grupos, alinhamentos, tipografia e destino digital/gráfico. Usar logos oficiais; não vetorizar marca presumida para substituir fonte normativa.

Ajuda observada: commands retorna catálogo JSON; run --in FILE --cmd ID --params JSON --export FILE; convert IN OUT; info FILE. run pode iniciar documento novo; ler o comando de criação antes de supor parâmetros. Formato próprio de leitura/escrita: .vectorcraft. Abertura de AI/PDF/SVG não comprova preservação total.

Inspecionar importWarnings e export warnings: edição nativa embutida e aparência PDF podem divergir. --outline-text converte texto em curvas e reduz manutenção textual. --preserve-editing em PDF é específico dessa ferramenta e não equivale a AI nativo Adobe. Não usar --replace-lossy como atalho para sobrescrever importação com perdas.

Salvar arquivo .vectorcraft pelo host. Reabrir com info, conferir artboards/objetos/fontes/avisos, editar um objeto e um texto em cópia e exportar SVG/PDF/PNG conforme brief. Verificar transparência, clipping e medidas no receptor; pacote deve manter fontes licenciadas/vínculos autorizados.

Não iniciar MCP/porta/bridge persistente automaticamente. Caso autorizado, usar limites de leitura/escrita para a pasta da produção.

## Verificação de saída

Conferir: objetos vetoriais versus bitmaps; texto vivo; artboards; dimensões/unidades; importWarnings; clipping; export e perfil.
Guardar evidência em revisao/ e manifest.json; registrar comandos executados,
software/versão, arquivos presentes e resultado de cada etapa. Reteste numa cópia,
sem alterar o original aprovado. Ler somente esta referência para este aplicativo.

## Regras de uso e entrega

Consulte as [regras compartilhadas do Bezalel](../_shared/regras-de-uso.md). Leia as regras de uso e entrega conforme o escopo da tarefa. Em produção, consulte também as orientações de tipografia ou de intercâmbio se forem pertinentes.

## Ver também

- [bezalel-effectcraft-motion](../bezalel-effectcraft-motion/SKILL.md)
- [bezalel-filmcraft-video](../bezalel-filmcraft-video/SKILL.md)
- [bezalel-photocraft-design](../bezalel-photocraft-design/SKILL.md)
- [bezalel-lightcraft-foto](../bezalel-lightcraft-foto/SKILL.md)
- [bezalel-canva-design](../bezalel-canva-design/SKILL.md)
- [bezalel-capcut-video](../bezalel-capcut-video/SKILL.md)
- [bezalel-google-agenda](../bezalel-google-agenda/SKILL.md)
- [bezalel-organizar-drive-e-midias](../bezalel-organizar-drive-e-midias/SKILL.md)

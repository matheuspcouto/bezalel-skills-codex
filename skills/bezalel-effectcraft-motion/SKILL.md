---
name: bezalel-effectcraft-motion
description: "Criar e verificar motion editável no EffectCraft instalado, com composições, texto, keyframes e render real. Use como primeira opção para produção de motion nativo quando o EffectCraft instalado atender."
ultima_revisao: 2026-12-08
---

# EffectCraft

**Windows, 2026-12-08:** EffectCraft 0.21.0 reconferido no executável e na CLI. Os testes e comandos históricos abaixo não foram reexecutados nesta revisão; confira a ajuda da versão em uso.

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

Conferir existência de fonte, export e dependências e registrar os testes no aplicativo; extensão e declaração no manifest não validam o conteúdo.

Sem host ou recurso necessário, fornecer intermediário real com limite explícito;
não fabricar arquivo nativo nem declarar teste não executado. A preferência por
ArtCraft não autoriza manipular fotos/contas fora do pedido.

## Parâmetros de entrada

Storyboard/brief; mensagem; duração, resolução, proporção e fps; ativos/fontes; comportamento das animações; som; alpha e aplicativo-alvo quando exigidos. Campos não informados são lacunas; não preencher fatos ou aprovações por suposição.

## Resultado e critérios de saída

Fonte com composições, camadas e keyframes quando suportados; render revisado; assets e evidências; explicitação de efeitos rasterizados e perdas. Informar caminhos/URLs existentes e o que foi ou não validado.


## Verificação local

Em 04/11/2026, o EffectCraft 0.21.0 (Windows) reabriu um ECPROJ com dois keyframes lineares de posição, retornou a posição interpolada no instante intermediário e renderizou 48 quadros. Para validar animação editável, confira a propriedade e os keyframes após reabrir, verifique um valor entre as chaves quando houver interpolação e revise o render.

## Referência integrada: operacao

### EffectCraft — procedimento da versão observada

Versão CLI observada: 0.21.0, Windows, 2026-11-03. Fonte primária: ajuda
e --version do executável instalado. Outras máquinas precisam repetir detecção.
A consulta de ajuda não prova criação, render, edição ou licença ativa.

Planejar composições, duração/fps, camadas de texto/shapes, âncoras, hierarquia e keyframes antes do código. Usar IDs/propriedades retornados pelo catálogo e pela árvore props. Não presumir que toda API After Effects exista no EffectCraft.

Ajuda observada: info; commands --filter TEXT; exec ID --params JSON; run --commands FILE; props COMP LAYER; render-frame; render. A seleção de projeto usa --project FILE.ecproj e a gravação nova --save-as FILE. O comando script aceita objeto estilo After Effects, mas recursos e formatos precisam ser conferidos na versão real.

Usar --empty e destino novo quando iniciar teste sintético; não abrir projeto ativo via bridge por rotina. Preservar ECPROJ criado pelo host, arquivos de comandos e assets, com paths relinkáveis.

Para validação: salvar, executar info no projeto reaberto, editar texto/keyframe numa cópia, renderizar frame e trecho representativo e inspecionar ambos. Falha de render/prop impede native_validated, mesmo que ECPROJ exista.

## Verificação de saída

Conferir: duração/fps; fontes; texto; ordem de layers; âncoras; easing; keyframes; alpha e áudio quando exigidos.
Guardar evidência em revisao/ e manifest.json; registrar comandos executados,
software/versão, arquivos presentes e resultado de cada etapa. Reteste numa cópia,
sem alterar o original aprovado. Ler somente esta referência para este aplicativo.

## Regras de uso e entrega

Consulte as [regras compartilhadas do Bezalel](../_shared/regras-de-uso.md). Leia as regras de uso e entrega conforme o escopo da tarefa. Em produção, consulte também as orientações de tipografia ou de intercâmbio se forem pertinentes.

## Ver também

- [bezalel-filmcraft-video](../bezalel-filmcraft-video/SKILL.md)
- [bezalel-photocraft-design](../bezalel-photocraft-design/SKILL.md)
- [bezalel-vectorcraft-vetores](../bezalel-vectorcraft-vetores/SKILL.md)
- [bezalel-lightcraft-foto](../bezalel-lightcraft-foto/SKILL.md)
- [bezalel-canva-design](../bezalel-canva-design/SKILL.md)
- [bezalel-capcut-video](../bezalel-capcut-video/SKILL.md)
- [bezalel-google-agenda](../bezalel-google-agenda/SKILL.md)
- [bezalel-organizar-drive-e-midias](../bezalel-organizar-drive-e-midias/SKILL.md)

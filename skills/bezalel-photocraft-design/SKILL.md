---
name: bezalel-photocraft-design
description: "Criar composição ou retoque em PhotoCraft com camadas, máscaras e fonte PCRAFT, além de exports adequados. Use como primeira opção para composição e retoque raster no aplicativo instalado."
ultima_revisao: 2026-12-08
---

# PhotoCraft

**Windows, 2026-12-08:** PhotoCraft 0.23.1 reconferido no executável e na CLI. Os testes e comandos históricos abaixo não foram reexecutados nesta revisão; confira a ajuda da versão em uso.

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

Em 04/11/2026, o Photoshop 2022 (23.1.1, Windows) abriu o PSD exportado pelo PhotoCraft 0.20.1 com camada de texto em Arial e fundo separados. A edição com acentos persistiu em uma cópia salva e reaberta no Photoshop. Use esse caminho como opção para texto simples. Verifique máscaras, efeitos e outros recursos separadamente no receptor quando estiverem presentes.

Em 04/11/2026, o PhotoCraft 0.20.1 no Windows criou um documento pela interface, salvou o PSD e reabriu o arquivo com o texto acentuado em camada de texto editável. A CLI também leu essa camada e exportou PNG. Quando o controle de acessibilidade do seletor nativo falhar, observe a janela do diálogo separadamente e use as coordenadas da captura atual para selecionar o campo ou arquivo. A validação visual desta rodada usou PSD.

## Referência integrada: operacao

### PhotoCraft — procedimento da versão observada

Versão CLI observada: 0.20.1, Windows, 2026-11-03. Fonte primária: ajuda
e --version do executável instalado. Outras máquinas precisam repetir detecção.
A consulta de ajuda não prova criação, render, edição ou licença ativa.

Definir canvas, resolução/dimensões, perfil e finalidade antes de compor. Organizar fundo, imagens, texto, máscaras e ajustes sem achatar a única fonte. Preservar originais e licenças de fontes/imagens.

Ajuda observada: commands; info FILE; run FILE|--new JSON --cmd ID --params JSON --out FILE; convert. run requer uma fonte ou --new e ao menos comando ou saída. Confirmar parâmetros de criação e de cada comando no catálogo. O formato próprio observado é .pcraft; PSD é alternativa de interoperabilidade, sujeita a perdas.

Não usar batch sobre pasta real antes de testar numa amostra/cópia autorizada. Evitar --in-place, que permite substituir o original. Usar pasta e nomes novos; --format pode divergir da extensão, então confirmar formato efetivo. TIFF sem opção de camadas pode sair achatado: não inferir editabilidade pela extensão.

Salvar PCRAFT no motor, abrir info e conferir árvore de camadas. Em uma cópia, alterar texto/elemento ou ajuste e gerar export. Quando UI estiver disponível, reabrir no editor, confirmar texto/máscaras e revisar visualmente. Prova CLI e prova GUI são registradas separadamente.

## Verificação de saída

Conferir: canvas; cor; acentos/fontes; masks/layers; transparência; recortes; texto editável; resolução do export.
Guardar evidência em revisao/ e manifest.json; registrar comandos executados,
software/versão, arquivos presentes e resultado de cada etapa. Reteste numa cópia,
sem alterar o original aprovado. Ler somente esta referência para este aplicativo.

## Regras de uso e entrega

Consulte as [regras compartilhadas do Bezalel](../_shared/regras-de-uso.md). Leia as regras de uso e entrega conforme o escopo da tarefa. Em produção, consulte também as orientações de tipografia ou de intercâmbio se forem pertinentes.

## Ver também

- [bezalel-effectcraft-motion](../bezalel-effectcraft-motion/SKILL.md)
- [bezalel-filmcraft-video](../bezalel-filmcraft-video/SKILL.md)
- [bezalel-vectorcraft-vetores](../bezalel-vectorcraft-vetores/SKILL.md)
- [bezalel-lightcraft-foto](../bezalel-lightcraft-foto/SKILL.md)
- [bezalel-canva-design](../bezalel-canva-design/SKILL.md)
- [bezalel-capcut-video](../bezalel-capcut-video/SKILL.md)
- [bezalel-google-agenda](../bezalel-google-agenda/SKILL.md)
- [bezalel-organizar-drive-e-midias](../bezalel-organizar-drive-e-midias/SKILL.md)

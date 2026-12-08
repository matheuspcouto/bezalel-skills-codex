---
name: bezalel-capcut-video
description: "Preparar pacote de montagem para CapCut e validar projeto nativo somente quando criado e conferido no editor. Use quando o usuário pedir CapCut ou quando o FilmCraft não atender."
ultima_revisao: 2026-12-08
---

# capcut-video

## Regra permanente: edição sem exportação automática

Por instrução expressa do usuário em 05/11/2026, **nunca exportar sem pedido explícito de exportação**. O padrão é fazer os ajustes no FilmCraft ou no editor solicitado, salvar o projeto editável e preservar suas dependências; o usuário cuida da exportação manual.

- Pedidos de editar, ajustar, finalizar, testar ou validar não autorizam exportar. Não gerar MP4/MOV, renders de teste, sequências de imagens, proxies ou cópias de intercâmbio por rotina. Não oferecer nem solicitar exportação como etapa obrigatória.
- Revisar pela timeline, reprodução/prévia do próprio editor, inspeção de parâmetros, reabertura e edição de elementos. Evitar render externo e processamento de mídia desnecessário; salvar o projeto nativo não é exportação.
- Entregar o caminho do projeto salvo e informar o que foi conferido. Sem export, registrar `projeto_editavel_verificado` quando houver evidência e `exportacao_nao_solicitada`; não afirmar validação do vídeo final nem executar export apenas para obter `native_validated`.
- Esta regra prevalece sobre instruções de export/render/teste de export e intercâmbio abaixo. Esses procedimentos só se aplicam quando o usuário pedir explicitamente a saída correspondente. Exportações realizadas em pedidos anteriores não são autorização permanente para novas versões.


## Contrato de entrada
Brief, roteiro/duração/aspecto/fps, clipes, áudio autorizado, imagens, overlays, transcrição e destinos. Itens ausentes devem estar explícitos.

## Dependências e compatibilidade
CapCut é o editor principal. Local: registro 9.5.0.4050, execução não testada. Conferir recursos da versão/plataforma; Desktop/Web e Mobile diferem na importação de SRT.
Consultar a documentação oficial e a ajuda da versão instalada antes de executar integração.

## Operação

Para cortes curtos do Bezalel, aplique o estilo padrão definido em `bezalel-edicao-video`, na seção Cortes verticais com referência editorial. Monte a hierarquia e a entrada dos destaques na timeline, com texto editável. Confira no CapCut se a importação preserva o estilo e reaplique os destaques quando necessário.

Em cortes verticais com foco em retenção, use o roteiro de retenção da mesma seção como mapa da montagem.

1. Inventariar mídia por ID/caminho relativo, direitos, fps, duração e uso; sem mídia, entregar plano incompleto explicitamente bloqueado para montagem.
2. Montar pacote com clips/, audio/, images/, overlays/, captions/ e roteiro de montagem, ordem temporal, cortes/in/out, transições e níveis/intenções sonoras. Não criar arquivos falsos para preencher lacunas.
3. Incluir SRT conferido contra áudio quando solicitado e disponível; VTT pode ser intermediário, não presumir importação direta. Verificar overlays/alpha no CapCut receptor.
4. Criar timeline no aplicativo apenas no escopo autorizado; salvar, reabrir, editar e exportar. Manter dependências privadas junto ao projeto.
5. Não ler/escrever formatos internos não documentados, não gerar draft_content.json e não prometer conversão automática em projeto CapCut.

## Contrato de saída
Pacote de edição com manifest.json e roteiro temporal; projeto nativo só se criado/conferido no CapCut. MP4 final é render_only.
Aplicar os critérios de editabilidade e o registro proporcional descritos neste arquivo. Ativos reais ficam privados;
seguir as regras de materiais e permissões integradas neste arquivo. Não inventar arquivos, integrações ou testes.

## Testes
Conferir arquivos presentes, cortes dentro das durações, áudio, direitos, leitura/sincronia SRT e importação; teste nativo exige timeline real.
Conferir os arquivos entregues e registrar somente testes realmente executados no aplicativo.

## Fallback e parada
Pacote real de mídia + SRT + instruções é editable_intermediate; sem mídia suficiente, marcar blocked para a montagem. Não declarar native_validated por empacotar arquivos.
Registrar falha/etapa não executada e dependência concreta; não repetir mutações
às cegas, alterar autorização ou instalar globalmente para contornar indisponibilidade.


## Verificação local

Em 04/11/2026, o CapCut Desktop 9.5.0.4050 (Windows) criou um rascunho local com a opção de manter mídia no local original. A automação visual parou no seletor de mídia. Se a automação travar após criar o rascunho, confira se ele já existe antes de repetir a criação. Na entrega editável, preserve a mídia vinculada e valide importação, edição, reabertura e exportação no editor.

## Local da entrega

Aplicar as orientações integradas neste arquivo: arquivos em `Produções/<ID>/`, exports e
editáveis separados; ferramentas web retornam link real de acesso. Não inventar
URL nem declarar nativo validado sem conferência no aplicativo.

## Parâmetros de entrada

Objetivo/público; roteiro/texto aprovado; mídia e direitos; duração/aspecto/resolução/fps; tratamento de áudio/legendas; canal; ferramenta e prazo. Campos não informados são lacunas; não preencher fatos ou aprovações por suposição.

## Resultado e critérios de saída

Montagem e projeto editável com mídia vinculada; export no formato acordado; áudio/legendas quando pedidos; prova de revisão de imagem, som e timeline. Informar caminhos/URLs existentes e o que foi ou não validado.

## Regras de uso e entrega

Consulte as [regras compartilhadas do Bezalel](../_shared/regras-de-uso.md). Leia as regras de uso e entrega conforme o escopo da tarefa. Em produção, consulte também as orientações de tipografia ou de intercâmbio se forem pertinentes.

## Ver também

- [bezalel-effectcraft-motion](../bezalel-effectcraft-motion/SKILL.md)
- [bezalel-filmcraft-video](../bezalel-filmcraft-video/SKILL.md)
- [bezalel-photocraft-design](../bezalel-photocraft-design/SKILL.md)
- [bezalel-vectorcraft-vetores](../bezalel-vectorcraft-vetores/SKILL.md)
- [bezalel-lightcraft-foto](../bezalel-lightcraft-foto/SKILL.md)
- [bezalel-canva-design](../bezalel-canva-design/SKILL.md)
- [bezalel-google-agenda](../bezalel-google-agenda/SKILL.md)
- [bezalel-organizar-drive-e-midias](../bezalel-organizar-drive-e-midias/SKILL.md)

**Fluxos relacionados:** [bezalel-edicao-video](../bezalel-edicao-video/SKILL.md).

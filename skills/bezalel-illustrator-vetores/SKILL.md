---
name: bezalel-illustrator-vetores
description: "Criar vetores, ícones e peças no Illustrator, com objetos/textos/camadas e AI validado somente no aplicativo. Use somente quando o usuário pedir Illustrator ou quando o VectorCraft não atender."
ultima_revisao: 2026-12-08
---

# illustrator-vetores

## Contrato de entrada
Brief, artboards/dimensões, destino, textos/fontes licenciadas, paleta confirmada e requisitos de vetores/AI.

## Dependências e compatibilidade
Illustrator disponível e scripting oficial compatível com a versão instalada. Não encontrado nas verificações locais; APIs do Photoshop não se aplicam ao Illustrator.
Consultar a documentação oficial e a ajuda da versão instalada antes de executar integração.

## Operação
1. Planejar artboards e camadas, objetos vetoriais, textos e vínculos; distinguir paths de bitmap embutido.
2. Conferir documentação de scripts da versão. Criar documento por API oficial ou manualmente no host; não executar código de terceiros não inspecionado.
3. Salvar AI pelo Illustrator, reabrir e testar objeto, texto e camada; gerar prova e conferir clipping, efeitos e cores.
4. Registrar fonte e licença dos textos; texto convertido em curvas perde editabilidade textual e deve ser declarado.

## Contrato de saída
AI criado/salvo no aplicativo e prova visual se executado; manifest.json e dependências. AI só é native_validated após provas completas.
Aplicar os critérios de editabilidade e o registro proporcional descritos neste arquivo. Ativos reais ficam privados;
seguir as regras de materiais e permissões integradas neste arquivo. Não inventar arquivos, integrações ou testes.

## Testes
Reabertura AI, objetos e camadas, edição de texto, fonte/vínculos, escala e saída. Para SVG/PDF, inspecionar conteúdo vetorial e testar importação separadamente.
Conferir os arquivos entregues e registrar somente testes realmente executados no aplicativo.

## Fallback e parada
Sem aplicativo, fornecer SVG/PDF vetorial genuíno e guia de importação como editable_intermediate, nao_validado no Illustrator; não alegar equivalência de camadas ou AI nativo.
Registrar falha/etapa não executada e dependência concreta; não repetir mutações
às cegas, alterar autorização ou instalar globalmente para contornar indisponibilidade.


## Local da entrega

Aplicar as orientações integradas neste arquivo: arquivos em `Produções/<ID>/`, exports e
editáveis separados; ferramentas web retornam link real de acesso. Não inventar
URL nem declarar nativo validado sem conferência no aplicativo.

## Parâmetros de entrada

Canal e dimensões/unidade; páginas/variações; texto aprovado; manual/logos; imagens/fontes autorizadas; restrições de impressão ou projeção; aplicativo e requisito de edição. Campos não informados são lacunas; não preencher fatos ou aprovações por suposição.

## Resultado e critérios de saída

Composição revisada; fonte em camadas/objetos no aplicativo real ou intermediário rotulado; exports por canal; dependências, evidências e limitações. Informar caminhos/URLs existentes e o que foi ou não validado.

## Regras de uso e entrega

Consulte as [regras compartilhadas do Bezalel](../_shared/regras-de-uso.md). Leia as regras de uso e entrega conforme o escopo da tarefa. Em produção, consulte também as orientações de tipografia ou de intercâmbio se forem pertinentes.

## Ver também

- [bezalel-after-effects-motion](../bezalel-after-effects-motion/SKILL.md)
- [bezalel-photoshop-design](../bezalel-photoshop-design/SKILL.md)
- [bezalel-coreldraw-vetores](../bezalel-coreldraw-vetores/SKILL.md)
- [bezalel-lightroom-foto](../bezalel-lightroom-foto/SKILL.md)

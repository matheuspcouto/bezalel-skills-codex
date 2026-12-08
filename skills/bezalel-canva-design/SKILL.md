---
name: bezalel-canva-design
description: "Produzir artes, carrosséis, stories e templates recorrentes no Canva, preservando design e prova visual quando houver acesso autorizado. Use quando o Canva for solicitado ou for adequado ao formato e à edição compartilhada."
ultima_revisao: 2026-12-08
---

# canva-design

## Contrato de entrada
Brief, formato/páginas, texto aprovado, manual/ativos oficiais e destino. Receber ID de design/template se houver; não inventar marca enquanto pending_source.

## Dependências e compatibilidade
Conector oficial/MCP autenticado e ferramentas necessárias disponíveis, ou sessão Canva autorizada. Verificar permissões no alvo antes da mutação; ferramenta listada não comprova login.
Consultar a documentação oficial e a ajuda da versão instalada antes de executar integração.

## Operação
1. Conferir brief, identidade e direitos. Escolher template recorrente ou composição conforme o caso.
2. Identificar ferramenta exposta e sua documentação atual; não inventar endpoint/operação. Executar apenas criação/edição do alvo autorizada pelo pedido.
3. Preservar ID/URL do design real na conta; revisar cada página, texto e recorte. Exportar prova visual quando a ferramenta permitir e abrir a prova para revisão.
4. Reabrir o design e conferir estrutura/permissões. Testar edição somente em uma cópia autorizada ou no conteúdo novo que o pedido permite alterar; não modificar design aprovado ou apenas consultado para validar uma exportação. Se esse teste estiver fora do escopo, declarar editabilidade não testada. Registrar limites de fontes/permissões e não publicar/compartilhar como efeito de salvar.

## Contrato de saída
Design nativo real na conta, ID/URL sanitizado, prova exportada efetivamente revisada e manifest.json. Sem versão pública registrar web-service e data de uso.
Aplicar os critérios de editabilidade e o registro proporcional descritos neste arquivo. Ativos reais ficam privados;
seguir as regras de materiais e permissões integradas neste arquivo. Não inventar arquivos, integrações ou testes.

## Testes
Conferir páginas, dimensões, leitura, edição, reabertura e prova visual. Testes locais validam manifest, não a conta.
Conferir os arquivos entregues e registrar somente testes realmente executados no aplicativo.

## Fallback e parada
Se autenticação/integração falhar, parar chamadas repetitivas e entregar especificação/assets possíveis como editable_intermediate, nao_validado, ou blocked se não houver fonte. Não prometer design editável salvo na conta.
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

- [bezalel-effectcraft-motion](../bezalel-effectcraft-motion/SKILL.md)
- [bezalel-filmcraft-video](../bezalel-filmcraft-video/SKILL.md)
- [bezalel-photocraft-design](../bezalel-photocraft-design/SKILL.md)
- [bezalel-vectorcraft-vetores](../bezalel-vectorcraft-vetores/SKILL.md)
- [bezalel-lightcraft-foto](../bezalel-lightcraft-foto/SKILL.md)
- [bezalel-capcut-video](../bezalel-capcut-video/SKILL.md)
- [bezalel-google-agenda](../bezalel-google-agenda/SKILL.md)
- [bezalel-organizar-drive-e-midias](../bezalel-organizar-drive-e-midias/SKILL.md)

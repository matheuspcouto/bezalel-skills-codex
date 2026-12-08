---
name: bezalel-coreldraw-vetores
description: "Preparar vetores e materiais gráficos para CorelDRAW, verificando automação por versão e CDR no host real. Use somente quando o usuário pedir CorelDRAW ou quando o VectorCraft não atender."
ultima_revisao: 2026-12-08
---

# coreldraw-vetores

## Contrato de entrada
Brief, exigência CDR, medidas/unidades, condições da gráfica, ativos, fontes e versão de destino.

## Dependências e compatibilidade
CorelDRAW compatível com SO e automação instalada. Local: Windows, CorelDRAW 24.0.0.301 e componente VBA listado; COM verificado no fluxo SVG → CDR descrito abaixo. VBA ainda pendente. Consultar API v24 e não presumir paridade Mac.
Consultar a documentação oficial e a ajuda da versão instalada antes de executar integração.

## Operação
1. Confirmar especificações de produção e planejar páginas, objetos, textos e camadas.
2. Verificar automação suportada na instalação/versão (VBA/objeto de aplicação quando disponível) antes de desenvolver macro. Não habilitar macros globalmente ou reduzir segurança.
3. Criar documento por mecanismo oficial ou edição no host. Salvar CDR pelo aplicativo, reabrir e editar objetos/texto; conferir saída/prova.
4. Em importação SVG/PDF, verificar fontes, curvas, clipping, transparência, cor e estrutura resultante; não afirmar que a estrutura original foi mantida.

## Contrato de saída
CDR real e prova se possível, guia de edição/importação, dependências e manifest.json com versão e limitações.
Aplicar os critérios de editabilidade e o registro proporcional descritos neste arquivo. Ativos reais ficam privados;
seguir as regras de materiais e permissões integradas neste arquivo. Não inventar arquivos, integrações ou testes.

## Testes
Medidas/unidades, objetos, texto, camadas, edição, reabertura e saída no CorelDRAW-alvo; lista de instalação não valida macro/CDR.
Conferir os arquivos entregues e registrar somente testes realmente executados no aplicativo.

## Fallback e parada
Sem execução real, entregar SVG/PDF vetorial e guia de importação/edição, editable_intermediate e nao_validado. Nunca renomear SVG para .cdr.
Registrar falha/etapa não executada e dependência concreta; não repetir mutações
às cegas, alterar autorização ou instalar globalmente para contornar indisponibilidade.


## Verificação local

Em 04/11/2026, no CorelDRAW 2022 (24.0.0.301, Windows), OpenDocument via COM abriu o SVG exportado pelo VectorCraft 0.21.0 com texto vivo em Arial e acentos. A edição persistiu após SaveAs com opções explícitas de salvamento e reabertura do CDR. No PowerShell testado, as chamadas COM Import e SaveAs com apenas o caminho falharam. Para tipografia da IMEP, valide a fonte efetivamente usada, os acentos e as quebras de linha no destino. Teste clipping, transparência e demais recursos quando presentes.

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
- [bezalel-illustrator-vetores](../bezalel-illustrator-vetores/SKILL.md)
- [bezalel-lightroom-foto](../bezalel-lightroom-foto/SKILL.md)

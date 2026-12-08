---
name: bezalel-hyperframes-motion
description: "Preparar motion alternativo em HyperFrames HTML/JS com fonte preservada e preview/render revisados quando o runtime estiver disponível. Use para prévias em HTML/JS; não é o caminho de produção nativa."
ultima_revisao: 2026-12-08
---

# hyperframes-motion

## Contrato de entrada
Brief e objetivo de prévia ou motion por código, duração, aspecto, texto/assets e DESIGN.md. Se nativo ArtCraft/Adobe for requisito, manter plano separado de reconstrução e perdas.

## Dependências e compatibilidade
Node >=22; CLI HyperFrames, browser/renderer e FFmpeg compatíveis. GSAP só é dependência quando a composição o utiliza; outras formas de animação exigem adaptação compatível com a versão e o seek do renderer. Checar versão/--help e efeitos antes de instalar/executar localmente; não instalar globalmente.
Consultar a documentação oficial e a ajuda da versão instalada antes de executar integração.

## Operação
1. Usar quando solicitado ou com vantagem real, como reprodução por código. Definir identidade do projeto; registrar direção visual em DESIGN.md quando necessário.
2. Em runtime disponível, scaffold oficial inspecionado; evitar init sobre pasta existente. Preservar HTML/JS/assets e dependências.
3. Conferir o contrato da versão para composição, duração e dimensões. Se usar GSAP, manter timeline pausada e registrada em window.__timelines conforme o runtime; se usar outro mecanismo, validar seu controle temporal/seek no renderer. Construção determinística, sem animação dependente de relógio livre ou loops infinitos.
4. Conferir versão e ajuda da CLI. Use check quando disponível; em versões anteriores, use as verificações separadas suportadas. Evite repetir lint se a checagem combinada já o inclui. Revise a prévia/render autorizado com a [prova visual por formato](../bezalel-revisao-tecnica/references/prova-visual-por-formato.md) e registre a versão efetiva.
5. Exportar MP4. Alpha só se tecnicamente suportado e testado no receptor; não presumir que MP4 ou WebM resolva composição no AE/CapCut.

## Contrato de saída
Projeto-fonte HTML/JS e manifest.json; MP4/prova se gerados, intermediário alpha somente quando testado. Código é editable_intermediate; MP4 é render_only.
Aplicar os critérios de editabilidade e o registro proporcional descritos neste arquivo. Ativos reais ficam privados;
seguir as regras de materiais e permissões integradas neste arquivo. Não inventar arquivos, integrações ou testes.

## Testes
Testar seek repetível, duração, clipping/leitura e render com runtime; estático/mock não substitui preview/render.
Conferir os arquivos entregues e registrar somente testes realmente executados no aplicativo.

## Fallback e parada
Sem CLI/dependências, entregar fonte candidata e comandos condicionais como nao_validado, sem fingir MP4. Se nativo for obrigatório, reconstruir com a skill do aplicativo escolhido e validar; não prometer conversão automática.
Registrar falha/etapa não executada e dependência concreta; não repetir mutações
às cegas, alterar autorização ou instalar globalmente para contornar indisponibilidade.


## Local da entrega

Aplicar as orientações integradas neste arquivo: arquivos em `Produções/<ID>/`, exports e
editáveis separados; ferramentas web retornam link real de acesso. Não inventar
URL nem declarar nativo validado sem conferência no aplicativo.

## Parâmetros de entrada

Storyboard/brief; mensagem; duração, resolução, proporção e fps; ativos/fontes; comportamento das animações; som; alpha e aplicativo-alvo quando exigidos. Campos não informados são lacunas; não preencher fatos ou aprovações por suposição.

## Resultado e critérios de saída

Fonte com composições, camadas e keyframes quando suportados; render revisado; assets e evidências; explicitação de efeitos rasterizados e perdas. Informar caminhos/URLs existentes e o que foi ou não validado.

## Regras de uso e entrega

Consulte as [regras compartilhadas do Bezalel](../_shared/regras-de-uso.md). Leia as regras de uso e entrega conforme o escopo da tarefa.

## Ver também

- [bezalel-previa-conceito](../bezalel-previa-conceito/SKILL.md)
- [bezalel-hyperframes-after-effects-handoff](../bezalel-hyperframes-after-effects-handoff/SKILL.md)

**Fluxos relacionados:** [bezalel-revisao-tecnica](../bezalel-revisao-tecnica/SKILL.md).

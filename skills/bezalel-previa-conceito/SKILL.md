---
name: bezalel-previa-conceito
description: "Preparar storyboard ou prévia de conceito Bezalel antes da produção nativa, usando HyperFrames quando viável."
ultima_revisao: 2026-12-08
---

# Prévia antes do editável final

Usar quando o usuário deseja validar ideia, ritmo, composição ou mensagem antes
de investir no projeto ArtCraft/Canva/CapCut. HyperFrames é o recurso já previsto
na base; confirmar a ferramenta se o usuário estiver se referindo a outro produto.

1. Definir o que a prévia deve provar: ordem de leitura, estilo, duração, timing,
   texto, som ou transição. Registrar as suposições e o que ainda será aproximado.
2. Escolher storyboard quando bastar; para movimento usar hyperframes-motion
   se runtime estiver disponível. Não instalar nem hospedar por iniciativa própria.
3. Preservar HTML/JS/assets em Produções/<ID>/previa/ e render/prova reais quando
   gerados. Não preencher manifest com MP4/PNG inexistente. Identificar PRÉVIA.
4. Comparar ao brief e apresentar a versão exata ao humano. Aprovação da ideia
   não é aprovação normativa de marca, arquivo final ou publicação.
5. Registrar a escolha e produzir a fonte final no aplicativo acordado, com a
   skill ArtCraft/Canva/CapCut correspondente. Documentar diferenças inevitáveis
   de fontes, efeitos, easing, composição e rasterizações.
6. Conferir editabilidade e fidelidade do projeto final no host. A fonte
   HyperFrames e o MP4 não se transformam automaticamente em ECPROJ/FCPROJ/PCRAFT.

Se houver serviço web com URL real, devolver link de acesso/edição conforme
permissões existentes. Preview localhost não é link compartilhável. Se não
houver runtime, entregar storyboard/fonte candidata e indicar render não executado.

## Parâmetros de entrada

Ideia/brief; o que validar; texto, referências/ativos, duração/ritmo e formato; nível de fidelidade; ferramenta final prevista. Campos não informados são lacunas; não preencher fatos ou aprovações por suposição.

## Resultado e critérios de saída

Storyboard ou fonte/render de prévia identificada; suposições e aproximações; escolha humana registrada; plano de reconstrução nativa e diferenças esperadas. Informar caminhos/URLs existentes e o que foi ou não validado.

## Regras de uso e entrega

Consulte as [regras compartilhadas do Bezalel](../_shared/regras-de-uso.md). Leia as regras de uso e entrega conforme o escopo da tarefa.

## Direção e reconstrução opcional

Para um carrossel de campanha ou outra peça importante sem direção fechada, mantenha o mesmo texto e formato nas duas prévias. Varie só o que ajuda a decisão, como hierarquia tipográfica versus fotografia. Mostre o mesmo quadro de capa e um quadro interno nas duas direções; explique o que cada uma ganha no celular. Se não puder renderizar, entregue alternativas identificadas como storyboard, nunca como prova.

Para uma vinheta própria ou autorizada, e só quando o pedido for reconstruir uma referência em HyperFrames, confira se a versão oferece esse fluxo. Comece com um trecho curto e compare quadros equivalentes na abertura, no ponto de maior movimento e no final. Registre camada editável, camada rasterizada e perda conhecida. A reconstrução continua sendo fonte HyperFrames; se o destino for AEP, use a [ponte específica](../bezalel-hyperframes-after-effects-handoff/SKILL.md).

Referências: [Huashu Design](https://github.com/alchaincyf/huashu-design/blob/master/README.en.md) e [HyperFrames](https://github.com/heygen-com/hyperframes).

## Ver também

- [bezalel-hyperframes-motion](../bezalel-hyperframes-motion/SKILL.md)
- [bezalel-hyperframes-after-effects-handoff](../bezalel-hyperframes-after-effects-handoff/SKILL.md)

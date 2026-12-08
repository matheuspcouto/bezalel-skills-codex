---
name: bezalel-hyperframes-after-effects-handoff
description: "Experimental — reconstrução parcial no After Effects a partir de HyperFrames. Não usar para produção; use somente quando o usuário pedir explicitamente essa reconstrução."
ultima_revisao: 2026-12-08
---

# hyperframes-after-effects-handoff

Experimental — reconstrução parcial no After Effects a partir de HyperFrames. Não usar para produção; use somente quando o usuário pedir explicitamente essa reconstrução.

## Contrato de entrada
Fonte HyperFrames, spec exportável dos elementos/timing, render de referência quando existir e editabilidade exigida. Não converter vídeo final em camadas fictícias.

## Dependências e compatibilidade
After Effects e API compatível para validar saída. Este pacote não inclui conversor. Quando solicitado, preparar reconstrução específica com contrato explícito; começar por texto, shapes e transforms simples. Não interpretar HTML/CSS/JS arbitrário como projeto nativo.
Consultar a documentação oficial e a ajuda da versão instalada antes de executar integração.

## Operação
1. Inventariar elementos e classificar: reconstruível, asset renderizado, unsupported/blocked. Registrar propriedade, tipo, timing, easing, fonte e perda conhecida.
2. Documentar elementos, propriedades e timing em uma especificação da produção; se autorizado, gerar JSX próprio compatível com a versão do AE. Não depender de demo/conversor pré-existente nem inferir conversão universal do DOM.
3. Elementos não representáveis (CSS filters, shaders, vídeo, layouts dinâmicos, easing fora do subset) exigem asset renderizado identificado, ou bloqueio. Nunca omitir silenciosamente.
4. Executar reconstrução no AE quando disponível, salvar/reabrir AEP e testar edição; comparar render com referência em tempos equivalentes.
5. Preservar fonte HyperFrames e separar artefatos da ponte. Classificar fidelidade como medida ou não medida; não afirmar igualdade visual só por usar os mesmos números.

## Contrato de saída
Mapa de handoff, fonte preservada, script/asset reais e manifest.json separado. Camadas reconstruídas e assets achatados devem estar discriminados.
Aplicar os critérios de editabilidade e o registro proporcional descritos neste arquivo. Ativos reais ficam privados;
seguir as regras de materiais e permissões integradas neste arquivo. Não inventar arquivos, integrações ou testes.

## Testes
Testes estáticos rejeitam propriedades/tipos não suportados; comparação visual exige dois renders reais. Sem AE/render, fidelidade e native_validation ficam não testadas.
Conferir os arquivos entregues e registrar somente testes realmente executados no aplicativo.

## Fallback e parada
Sem reconstrução possível, conservar HTML/JS e fornecer render_only identificado quando existir, ou blocked para a parcela sem asset. Não fabricar AEP nem promover o nível pelo nome da extensão.
Registrar falha/etapa não executada e dependência concreta; não repetir mutações
às cegas, alterar autorização ou instalar globalmente para contornar indisponibilidade.


## Local da entrega

Aplicar as orientações integradas neste arquivo: arquivos em `Produções/<ID>/`, exports e
editáveis separados; ferramentas web retornam link real de acesso. Não inventar
URL nem declarar nativo validado sem conferência no aplicativo.

## Parâmetros de entrada

Fonte HyperFrames e dependências; storyboard/render existente; requisitos de fidelidade; versão/capacidade do After Effects; perdas aceitáveis. Campos não informados são lacunas; não preencher fatos ou aprovações por suposição.

## Resultado e critérios de saída

Plano ou reconstrução real em AE quando autorizado/disponível; assets e fonte; AEP/render somente se produzidos e testados; diferenças de tipografia, easing e efeitos explicitadas. Informar caminhos/URLs existentes e o que foi ou não validado.

## Regras de uso e entrega

Consulte as [regras compartilhadas do Bezalel](../_shared/regras-de-uso.md). Leia as regras de uso e entrega conforme o escopo da tarefa.

## Ver também

- [bezalel-previa-conceito](../bezalel-previa-conceito/SKILL.md)
- [bezalel-hyperframes-motion](../bezalel-hyperframes-motion/SKILL.md)

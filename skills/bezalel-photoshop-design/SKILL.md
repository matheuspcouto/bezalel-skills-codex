---
name: bezalel-photoshop-design
description: "Preparar composições raster e layouts avançados para Photoshop, com camadas e validação real de PSD. Use somente quando o usuário pedir Photoshop ou quando o PhotoCraft não atender."
ultima_revisao: 2026-12-08
---

# photoshop-design

## Contrato de entrada
Brief, dimensões/resolução/perfil definidos pelo destino, textos, assets autorizados e estrutura de camadas desejada.

## Dependências e compatibilidade
Photoshop compatível, licença/acesso e API confirmados. Local observado: 23.1; standalone UXP .psjs requer >=23.5, portanto não assumir esse caminho. Avaliar JSX legado suportado ou edição manual; não atualizar automaticamente.
Consultar a documentação oficial e a ajuda da versão instalada antes de executar integração.

## Operação
1. Planejar grupos, textos, máscaras, ajustes e vínculos. Preservar originais.
2. Conferir API oficial da versão antes de desenvolver JSX/UXP/JS; não executar automação sobre documento aberto do usuário sem alvo/escopo. Usar cópia de trabalho.
3. Executar automação no Photoshop quando viável, conferir composição e salvar PSD pelo aplicativo sem sobrescrever original.
4. Reabrir PSD; conferir camadas/máscaras/texto e testar edição e saída. Abrir a prova real para revisão.

## Contrato de saída
PSD editável verificado ao abrir, editar, salvar e reabrir no Photoshop. Identificar o aplicativo de origem, preservar dependências autorizadas e registrar versão, prova visual quando disponível e testes no manifest.json.
Aplicar os critérios de editabilidade e o registro proporcional descritos neste arquivo. Ativos reais ficam privados;
seguir as regras de materiais e permissões integradas neste arquivo. Não inventar arquivos, integrações ou testes.

## Testes
Verificar reabertura, camadas separadas, texto editável, vínculos/fontes e exportação. Mock de API não comprova PSD.
Conferir os arquivos entregues e registrar somente testes realmente executados no aplicativo.

## Fallback e parada
Sem Photoshop funcional, entregar assets separados e script/guia de montagem como editable_intermediate, status nao_validado. Nenhum arquivo achatado ou renomeado é PSD validado.
Registrar falha/etapa não executada e dependência concreta; não repetir mutações
às cegas, alterar autorização ou instalar globalmente para contornar indisponibilidade.


## Verificação local

Em 04/11/2026, o Photoshop 2022 (23.1.1, Windows) abriu via COM um PSD exportado pelo PhotoCraft 0.20.1 com fundo e camada de texto separados. A camada manteve Arial (ArialMT) e acentos. A edição persistiu depois de salvar uma cópia no Photoshop e reabri-la. Para intercâmbio, preserve o PCRAFT original e teste na cópia PSD os recursos efetivamente usados, como máscaras, efeitos e objetos inteligentes. Esse teste cobriu apenas texto simples e fundo.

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
- [bezalel-illustrator-vetores](../bezalel-illustrator-vetores/SKILL.md)
- [bezalel-coreldraw-vetores](../bezalel-coreldraw-vetores/SKILL.md)
- [bezalel-lightroom-foto](../bezalel-lightroom-foto/SKILL.md)

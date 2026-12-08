---
name: bezalel-after-effects-motion
description: "Criar motion diretamente no After Effects por JSX/ExtendScript, preservando composições, camadas e keyframes e validando AEP no host. Use somente quando o usuário pedir After Effects ou quando o EffectCraft não estiver disponível."
ultima_revisao: 2026-12-08
---

# after-effects-motion

## Contrato de entrada
Brief/storyboard, duração/aspecto/fps, texto, ativos/fontes autorizados e exigência de editabilidade. Demo sintética não define marca IMEP.

## Dependências e compatibilidade
After Effects e API oficial compatíveis, com disponibilidade conferida na máquina atual. Consultar a documentação de scripting Adobe e a ajuda da versão instalada. Não instalar plugins nem alterar preferências amplas automaticamente.
Consultar a documentação oficial e a ajuda da versão instalada antes de executar integração.

## Operação
1. Usar esta alternativa quando Adobe/AEP for solicitado ou justificado, após avaliar ArtCraft. Planejar composições, textos, shapes, controles, keyframes e efeitos suportados; conferir API/versão antes do código.
2. Preparar JSX específico para o brief com API compatível. Inspecionar o script e usar projeto vazio ou cópia de trabalho; não converter HTML/vídeo em AEP por mudança de extensão.
3. Com AE disponível, executar JSX no aplicativo e salvar AEP real em armazenamento privado externo. Não sobrescrever projetos existentes.
4. Reabrir AEP, editar título e keyframe, conferir fontes/objetos e renderizar prévia; revisar frames e timing contra storyboard.
5. Atualizar manifest com evidências reais. Script pode criar/salvar, mas não se autodeclara native_validated.

## Contrato de saída
JSX/ExtendScript e assets; AEP e render somente se realmente gerados. manifest.json sempre inclui versão, etapas manuais e resultados. Priorizar camadas nativas em vez de vídeo achatado.
Aplicar os critérios de editabilidade e o registro proporcional descritos neste arquivo. Ativos reais ficam privados;
seguir as regras de materiais e permissões integradas neste arquivo. Não inventar arquivos, integrações ou testes.

## Testes
Testes locais de geração e mock verificam chamadas e timing, não AE. Native exige salvamento, reabertura, edição e render/prova visual no aplicativo.
Conferir os arquivos entregues e registrar somente testes realmente executados no aplicativo.

## Fallback e parada
Sem AE, fornecer script de criação, especificação e assets como editable_intermediate, nao_validado; preview.path null se inexistente, nenhum falso .aep.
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

Consulte as [regras compartilhadas do Bezalel](../_shared/regras-de-uso.md). Leia as regras de uso e entrega conforme o escopo da tarefa. Em produção, consulte também as orientações de tipografia ou de intercâmbio se forem pertinentes.

## Ver também

- [bezalel-photoshop-design](../bezalel-photoshop-design/SKILL.md)
- [bezalel-illustrator-vetores](../bezalel-illustrator-vetores/SKILL.md)
- [bezalel-coreldraw-vetores](../bezalel-coreldraw-vetores/SKILL.md)
- [bezalel-lightroom-foto](../bezalel-lightroom-foto/SKILL.md)

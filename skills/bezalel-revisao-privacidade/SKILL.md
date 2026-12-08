---
name: bezalel-revisao-privacidade
description: "Revisar riscos de privacidade antes de anexar, compartilhar ou versionar arquivos, e antes de usar MCP, conectores e integrações. Use para avaliar diffs, links internos, permissões, credenciais, mídias e dados pessoais do Bezalel."
ultima_revisao: 2026-12-08
---

# Revisão de privacidade e acessos

Faça a revisão em leitura. Identifique o que vai sair da origem, para onde,
para quem e com qual finalidade. Se a exposição pretendida estiver incerta,
confirme o destino e quem terá acesso.

## Contrato de entrada

Informe o material a revisar (arquivos, diffs, links, anexos, projeto ou
integração), a operação pretendida, o destino, o público e a finalidade.
Use apenas os materiais apresentados e as fontes autorizadas.

## Procedimento

1. **Git público:** separe alterações locais, índice e histórico alcançável.
   Rode os validadores disponíveis e confira também texto, links, IDs, metadados
   e materiais fora do alcance dos scanners. Só entram no pacote público
   contexto institucional autorizado, procedimentos, exemplos sintéticos
   e orientações de integração.
2. **Chat, projeto e anexos:** confira quem vê o projeto e quais arquivos irão
   para o serviço. Use somente o recorte necessário e autorizado. Considere
   fotos, vozes, metadados, contatos, escalas e dados sensíveis. Se tratamento
   ou destinatário estiver indefinido, sinalize ao responsável.
3. **Integrações:** o usuário fornece a referência pertinente e autoriza a
   conexão no serviço de origem. Confira provedor, conta, finalidade, leitura
   ou escrita e destino. Aponte permissões amplas e destinatários desconhecidos.
   Credenciais ficam no gerenciador ou mecanismo seguro da integração;
   instruções e arquivos privados ficam fora do repositório público.
4. **Achados:** registre caminho e linha quando seguro, categoria, risco, quem
   é afetado e correção indicada; não repita segredos, links privados ou dados
   pessoais. Na suspeita de exposição, oriente a interromper o envio e acionar
   o responsável em privado para restringir acesso, revogar credenciais ou
   avaliar o incidente. Não execute a remediação por iniciativa própria.

## Contrato de saída

Parecer em texto com escopo, verificações realizadas, achados, correções
recomendadas, pendências e responsável pela decisão. Registre o que requer
conferência no serviço de origem ou no Git. Um parecer vale apenas para as
evidências inspecionadas.

## Parâmetros de entrada

- Origem, destino, finalidade, conta e quem pode ver ou editar.
- Tipo de operação e escopo autorizado: leitura, anexação, compartilhamento,
  publicação, histórico Git ou uso de conector.
- Classes de dados e necessidade de cada dado para a finalidade.
- Evidências disponíveis: diff, inventário, metadados, configuração de acesso
  ou registros do serviço, sem solicitar credenciais nem dados desnecessários.

## Resultado e critérios de saída

### Checklist de privacidade

- Conferir o destino, quem tem acesso, permissões e destinatários indiretos.
- Procurar identificação, fotos ou vozes de menores e metadados associados.
- Verificar pedidos de oração, dados de saúde e convicção religiosa.
- Identificar credenciais, segredos e links privados ou que concedam acesso.
- Confirmar se o recorte é necessário, autorizado e proporcional. Separar
  o que foi conferido do que ainda precisa de decisão ou evidência.

## Testes e fallback

Combine scanner e leitura manual quando aplicáveis; resultado sem achados não
prova ausência de exposição. Se não puder verificar público, histórico ou
permissões, informe a lacuna e não recomende o envio até esclarecê-la.

## Regras de uso

Não publique, compartilhe, conecte serviços nem altere permissões ou arquivos
como efeito da revisão. A decisão e a autorização dessas ações seguem com o
usuário. Não amplie o acesso só para concluir a auditoria.

## Ver também

- [bezalel-planejamento-criativo](../bezalel-planejamento-criativo/SKILL.md)
- [bezalel-planejamento-editorial](../bezalel-planejamento-editorial/SKILL.md)
- [bezalel-legendas](../bezalel-legendas/SKILL.md)
- [bezalel-analise-live](../bezalel-analise-live/SKILL.md)
- [bezalel-estrategia-social](../bezalel-estrategia-social/SKILL.md)
- [bezalel-metricas-redes-sociais](../bezalel-metricas-redes-sociais/SKILL.md)
- [bezalel-revisao-tecnica](../bezalel-revisao-tecnica/SKILL.md)

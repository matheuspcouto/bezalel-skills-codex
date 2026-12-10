---
name: bezalel-motion-design
description: "Projetar animação Bezalel com storyboard, timing e keyframes editáveis, preferindo EffectCraft e permitindo prévia em HyperFrames. Use para direção e planejamento de motion: storyboard, timing e keyframes. A execução usa EffectCraft por padrão."
ultima_revisao: 2026-12-08
---

# motion-design

EffectCraft instalado primeiro; HyperFrames como prévia de conceito; After Effects apenas quando solicitado/justificado.

## Motion para cortes de vídeo

Use as [composições e receitas para cortes](references/motion-para-cortes.md) quando a edição precisar de lettering, cartelas ou ênfase audiovisual. Use a legenda como camada de leitura, diferencie apoio e destaque pela hierarquia tipográfica e marque cada entrada na timeline da fala. Preserve âncoras e áreas seguras dentro de cada composição.

Quando duas cartelas formarem uma passagem contínua, mantenha cobertura de fundo em todos os frames. Se a ênfase pedir corte seco, amarre câmera, zoom e tratamento aos mesmos limites. Em uma edição de vídeo, confira o resultado no editor e só gere render, proxy ou intercâmbio mediante pedido explícito da saída.

## Procedimento

1. Confirmar duração, aspecto, fps, mensagens, áudio, fontes, acessibilidade e aplicativo editável final. Identificar o que precisa permanecer texto, objeto ou keyframe.
2. Criar storyboard por blocos: entrada, tempo de leitura, transição e saída. Timing, spacing, staging, continuidade e easing devem apoiar a mensagem.
3. Quando o usuário quiser validar a ideia primeiro, usar previa-conceito e opcionalmente hyperframes-motion. A prévia não é o nativo final nem garante conversão automática.
4. Após escolha humana do conceito complexo, usar effectcraft-motion para construção em camadas. Confirmar API/CLI e propriedades da versão; não transpor comandos Adobe por semelhança.
5. Preservar duração, âncoras, texto, dependências e keyframes. Não aplicar bounce/transição universal nem efeitos que prejudiquem leitura; evitar flashes desconfortáveis.
6. Salvar e reabrir o projeto, editar um texto ou keyframe e conferir frames, clipping, fontes, movimento e som na prévia. Renderizar quando fizer parte da saída autorizada. Registrar explicitamente se a prova foi CLI ou GUI.
7. Se uma ponte for solicitada, mapear o que ficou editável, foi rasterizado ou se perdeu. Nenhum MP4/HTML renomeado vira ECPROJ/AEP.

Quando houver uma decisão criativa em aberto num teaser ou vinheta, compare
duas ou três direções com uma frase e um frame estático da mesma passagem
para cada opção. Use o mesmo texto e aspecto para julgar hierarquia e leitura;
mostre o que muda em ritmo, escala e atmosfera. Reutilize a prévia de conceito
já existente; anime só a direção escolhida. Em peça simples ou direção já
aprovada, pule a comparação.

## Saída verificável

Storyboard, fonte da prévia se usada, projeto real do aplicativo final, render quando autorizado e matriz de preservação quando houver ponte.

Critérios profissionais: motion (referência integrada neste arquivo).

## Execução e referências

Trabalhar no chat principal; skill é procedimento, não subagente. Ler o critério
profissional indicado e as regras de ferramenta e entrega deste arquivo conforme necessário. Para pedidos
simples, responder diretamente com as evidências úteis; usar o brief completo
e os campos úteis do workflow em produções complexas ou quando exigidos.

Revisar conteúdo, direitos, marca, legibilidade e editabilidade da versão exata.
Autorrevisão não é revisão independente. Aprovação humana não autoriza publicação.

## Parâmetros de entrada

Storyboard/brief; mensagem; duração, resolução, proporção e fps; ativos/fontes; comportamento das animações; som; alpha e aplicativo-alvo quando exigidos. Campos não informados são lacunas; não preencher fatos ou aprovações por suposição.

## Resultado e critérios de saída

Fonte com composições, camadas e keyframes quando suportados; render revisado; assets e evidências; explicitação de efeitos rasterizados e perdas. Informar caminhos/URLs existentes e o que foi ou não validado.


## Referência integrada: motion

### motion — intenção temporal e fonte editável

Aplicar as orientações integradas neste arquivo: preferência por ArtCraft instalado, Canva e
CapCut com fontes editáveis; Adobe é alternativa quando adequado ao pedido.

## Princípios verificáveis
Timing define duração e relação entre ações; spacing e easing mudam a percepção
de velocidade. Staging e hierarquia guiam atenção; transições precisam preservar
continuidade. Tipografia cinética deve comunicar antes de ornamentar.

## Perguntas críticas
Qual duração, fps, aspecto e destino? Quantas mensagens cabem com leitura confortável?
Há áudio, marca e fontes? Qual fonte editável é exigida? Qual versão do EffectCraft/aplicativo escolhido?
Há motivo concreto para HyperFrames ou foi solicitado pelo usuário?

## Prática e heurísticas locais
Storyboard em blocos com entrada, leitura, transição e saída. Reservar pausa real
para informação principal; testar com pessoas/dispositivo quando possível, sem
afirmar tempo universal de leitura. Comparar animação discreta e tipografia cinética.
Usar curvas de velocidade conscientemente; Easy Ease não decide a intenção sozinho.
Evitar flashes e movimento competitivo com informação essencial.

## Ferramenta e alternativas
Avaliar EffectCraft instalado primeiro. After Effects é alternativa quando
solicitado/justificado, com scripting oficialmente suportado na versão disponível. A documentação Adobe descreve scripts ExtendScript; a API concreta
deve ser conferida antes de implementar. Não assumir suporte de recursos novos,
instalar plugins ou habilitar rede/acesso amplo como preparação automática.
Organizar composições, layers de texto/shapes, nomes, controles e keyframes.
HyperFrames pode oferecer reprodução por código: preservar fonte e comparar custo
com exigência AEP. Não há ponte implementada nesta base; eventual ponte é experimental,
com tabela de elementos preservados, rasterizados e perdidos.

## Revisar ou recusar
Sem aplicativo compatível não declarar nativo validado; oferecer storyboard, especificação e código-fonte
quando cabível. SVG/MP4 não equivalem a projeto AEP. Recusar perda de editabilidade
ocultada, dependência ausente, texto sem leitura e automação não verificada.

## Checklist e continuidade
- Timing fecha a duração e respeita texto/áudio?
- ArtCraft instalado, Canva/CapCut e fonte editável foram avaliados conforme a tarefa?
- Fonte, camadas, keyframes e dependências são preservados?
- Houve salvamento, reabertura, alteração de texto/keyframe e render no aplicativo escolhido?
Enviar plano de camadas e timeline ao operador; exportação para videomaker somente
se houver montagem; pacote e evidências a revisao com os campos relevantes da análise.

## Referências documentadas
- [Adobe — Scripts](https://helpx.adobe.com/after-effects/desktop/automate-in-after-effects/automate-animation/scripts.html):
  scripting para automatizar tarefas dentro do AE.
- [Adobe — Speed](https://helpx.adobe.com/after-effects/desktop/animate-in-after-effects/speed-between-keyframes/speed.html):
  controle de velocidade e curvas.
Consultadas em 2026-11-02. Blocos, pausas e critérios de ponte são heurísticas locais;
nenhum script de AE ou conversor foi implementado/testado nesta etapa.

## Uso como skill

Esta referência sustenta motion-design no chat principal. Não exige criar
ou convocar subagente. Nomes profissionais descrevem competências, não pessoas
ou execuções independentes. Autorrevisão deve ser identificada como tal.

## Critérios de aceite da competência

- Estrutura: definir composições, camadas, âncoras, ordem, duração e fps antes de animar; preservar textos/shapes editáveis quando suportados. Identificar assets rasterizados.
- Movimento: justificar entradas, permanência e saída pela leitura e mensagem; conferir keyframes, curvas/easing, alinhamento e continuidade. Não adicionar efeitos que escondam texto ou disputem atenção sem propósito.
- Reprodutibilidade: para fonte por código, conferir tempo inicial, seek e reprodução determinística; um frame isolado não comprova duração ou animação inteira.
- Alpha/áudio: confirmar canal alpha, codec e interpretação no aplicativo receptor quando requisitados; avaliar halos/premultiplicação. Não presumir transparência em MP4 comum.
- Fidelidade: comparar frames e intervalos representativos com a prévia; registrar diferenças de fonte, timing, easing e efeitos. Render achatado não recupera camadas/keyframes nem comprova projeto reconstruído.

## Regras de uso e entrega

Consulte as [regras compartilhadas do Bezalel](../_shared/regras-de-uso.md). Leia as regras de uso e entrega conforme o escopo da tarefa. Em produção, consulte também as orientações de tipografia ou de intercâmbio se forem pertinentes.

## Ver também

- [bezalel-design-grafico](../bezalel-design-grafico/SKILL.md)
- [bezalel-producao-video](../bezalel-producao-video/SKILL.md)
- [bezalel-edicao-video](../bezalel-edicao-video/SKILL.md)
- [bezalel-fotografia](../bezalel-fotografia/SKILL.md)
- [bezalel-tratamento-fotografico](../bezalel-tratamento-fotografico/SKILL.md)

---
name: bezalel-lightroom-foto
description: "Orientar seleção, tratamento e uso de presets XMP/DNG no Lightroom Web/Mobile, incluindo extração de ajustes embutidos e intercâmbio com LightCraft com compatibilidade verificada. Use para Lightroom Web/Mobile; prefira LightCraft quando o aplicativo instalado estiver disponível."
ultima_revisao: 2026-12-08
---

# lightroom-foto

## Contrato de entrada
Finalidade/destino, IDs de imagens autorizadas, RAW/JPEG, critérios de seleção e escopo de armazenamento/upload. Sem fotos, analisar só plano/metadados declarados.

## Dependências e compatibilidade
Lightroom Web/Mobile acessível na versão-alvo; integração de controle remoto não verificada. Não afirmar controle remoto nem importar/sincronizar fotos reais sem autorização específica.
Consultar a documentação oficial e a ajuda da versão instalada antes de executar integração.

## Operação
1. Fazer culling por narrativa, expressão/dignidade, foco intencional, exposição e redundância; autorização é filtro separado da qualidade.
2. Ajustar exposição, balanço de branco/cor e consistência por condição de luz; testar amostra antes de lote, preservar pele e contexto.
3. Conferir compatibilidade de presets/perfis no aplicativo-alvo. XMP e DNG não são equivalentes nem têm suporte universal entre Web/Mobile; não distribuir presets sem direitos.
4. Se solicitado e suportado, gerar/importar preset no aplicativo e reaplicar em amostra, conferir resultado e reversibilidade; registrar o que foi efetivamente testado.
5. Exportar dimensões/perfil conforme destino, avaliar remoção de metadados pessoais e revisar série.

## Presets XMP/DNG e referência JPG

### Recuperar ajustes sem inventar o preset original

- Um JPG guarda a aparência renderizada e pode também conter XMP Camera Raw (`crs:`). Verificar os metadados antes de concluir que só é possível estimar os ajustes. Sem ajustes embutidos, analisar o visual produz uma aproximação, não a recuperação da edição original.
- Se houver ajustes, preservá-los em uma cópia XMP de preset com nome/grupo claros; não copiar identificação de arquivo, enquadramento ou dados pessoais dispensáveis como parte do estilo. Conferir atributos e sequências, incluindo curvas, contra a fonte. Não alterar o JPG original.
- Metadados com `AlreadyApplied=True` indicam ajustes já incorporados à imagem renderizada. Testar o preset extraído em outra foto sem esse tratamento para evitar aplicação duplicada. O nome comercial informado pelo usuário não prova que os ajustes sejam idênticos ao preset distribuído: podem incluir edições posteriores.
- Converter ou renomear JPG para DNG não recupera dados RAW nem cria automaticamente um preset útil. Distinguir arquivo de imagem DNG, ajustes embutidos e preset XMP. Sem importação e reaplicação no Lightroom, entregar o intermediário como `nao_validado`, mesmo que o XML seja válido ou funcione no LightCraft.

### Android, Web e entrega do arquivo

- No Android, o fluxo documentado é abrir uma foto, acessar `Presets/Predefinições > Yours/Suas > menu > Import Presets/Importar predefinições` e selecionar o XMP ou formato aceito pela versão. Um DNG também pode ser adicionado como foto e usado em `Create Preset/Criar predefinição`.
- Para guardar um preset como DNG, a documentação móvel consultada indica aplicar os ajustes e usar `Compartilhar > Exportar como > Configurações: Preset/Predefinição > Tipo: DNG`. Confirmar as opções efetivamente disponíveis na versão e registrar a exportação realizada; não prometer esse menu em toda edição do produto.
- Distinguir aplicativo instalado de Lightroom Web. Não reproduzir menus do desktop no navegador. Na Web, baixar `Original` preserva o formato da imagem original; `Original (DNG)` não é um conversor de JPG. Para uso sincronizado, verificar conta Adobe, assinatura/sincronização e disponibilidade do preset em `Suas`.
- Um link absoluto para arquivo local no PC não permite download no celular. Entregar por um meio acessível ao destino; upload ao Drive exige pedido com arquivo e destino definidos, não é implícito na criação do preset. Confirmar o upload antes de oferecer URL e não confundir ausência de visualizador XMP no Android com falha na importação pelo Lightroom.
- Fontes oficiais consultadas em 05/11/2026: [importação/exportação móvel](https://helpx.adobe.com/ca/lightroom/mobile/work-with-presets/import-and-export-presets.html) e [downloads na Web](https://helpx.adobe.com/lightroom/web/share-your-work/review-and-download/download-photos.html). Reconsultar conforme a versão-alvo; instruções documentadas não equivalem a teste executado.

### Intercâmbio com LightCraft

O LightCraft 0.18.1 importou XMP e presets extraídos de DNG no teste local de 05/11/2026. As variantes rotuladas Celular também foram aproveitadas no PC. O motor pode adaptar controles e omitir perfis ou campos; não afirmar cores idênticas nem compatibilidade universal. `.lcpreset` é o pacote próprio do LightCraft e não substitui XMP/DNG para Lightroom. A [skill LightCraft](../bezalel-lightcraft-foto/SKILL.md) descreve biblioteca de destino, importação, conferência e limites observados.

## Contrato de saída
Seleção por IDs, plano/ajustes preservados, presets só se efetivamente compatíveis e testados, exportações reais e manifest.json.
Aplicar os critérios de editabilidade e o registro proporcional descritos neste arquivo. Ativos reais ficam privados;
seguir as regras de materiais e permissões integradas neste arquivo. Não inventar arquivos, integrações ou testes.

## Testes
Antes/depois, amostra por luz, original preservado, importação/reaplicação de preset e exportação. Não declarar teste a partir de lista de sliders.
Conferir os arquivos entregues e registrar somente testes realmente executados no aplicativo.

## Fallback e parada
Sem Lightroom/integração, fornecer instruções e receita de ajustes condicionais como editable_intermediate, nao_validado; sem exame de fotos não afirmar tratamento aplicado.
Registrar falha/etapa não executada e dependência concreta; não repetir mutações
às cegas, alterar autorização ou instalar globalmente para contornar indisponibilidade.


## Local da entrega

Aplicar as orientações integradas neste arquivo: arquivos em `Produções/<ID>/`, exports e
editáveis separados; ferramentas web retornam link real de acesso. Não inventar
URL nem declarar nativo validado sem conferência no aplicativo.

## Parâmetros de entrada

Objetivo e destino; originais autorizados; orientação de seleção/tratamento; manual; recortes; requisitos de cor/resolução; prazo e limite de edição. Campos não informados são lacunas; não preencher fatos ou aprovações por suposição.

## Resultado e critérios de saída

Seleção justificada; ajustes não destrutivos/biblioteca e originais preservados; exports apropriados; registro do tratamento e autorização de uso, sem uploads implícitos. Informar caminhos/URLs existentes e o que foi ou não validado.

## Regras de uso e entrega

Consulte as [regras compartilhadas do Bezalel](../_shared/regras-de-uso.md). Leia as regras de uso e entrega conforme o escopo da tarefa. Em produção, consulte também as orientações de tipografia ou de intercâmbio se forem pertinentes.

## Ver também

- [bezalel-after-effects-motion](../bezalel-after-effects-motion/SKILL.md)
- [bezalel-photoshop-design](../bezalel-photoshop-design/SKILL.md)
- [bezalel-illustrator-vetores](../bezalel-illustrator-vetores/SKILL.md)
- [bezalel-coreldraw-vetores](../bezalel-coreldraw-vetores/SKILL.md)

**Fluxos relacionados:** [bezalel-lightcraft-foto](../bezalel-lightcraft-foto/SKILL.md).

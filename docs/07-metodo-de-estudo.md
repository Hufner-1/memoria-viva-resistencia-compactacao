# 07 — Método de estudo para outros desenvolvedores

> Este documento ensina, passo a passo, como estudar um projeto grande sem fingir que leu tudo.
> Você vai medir, ler em blocos cada vez menores, organizar o essencial e provar na tela.
> Siga a trilha abaixo na ordem — ou pule direto para a etapa que resolve o seu problema de hoje.

Este documento é um roteiro de estudo. Ele não promete que copiar o método reproduz o mesmo resultado em outro projeto, e não substitui a leitura dos outros documentos deste repositório. A ideia é simples: estudar um caso real, com limite real, sem fingir leitura integral, sem esconder lacuna e sem transformar resumo em verdade.

Os números usados aqui são os do caso estudado. Quem for reproduzir deve trocar pelos números do próprio arquivo, do próprio aparelho e do próprio limite, medindo antes de afirmar.

## Comece por aqui: a trilha em 4 paradas

Não precisa ler tudo de uma vez. Escolha a parada pelo que você precisa agora:

| Parada | O que você ganha | Vá para |
|---|---|---|
| 1. Entender o caso | Por que limite, aparelho fraco e lacuna declarada fazem parte do método | [Seção 1](#1-o-caso-que-serve-de-laboratório), [01 — VPS sem computador](01-vps-sem-computador.md) e [02 — Memória viva e legado](02-memoria-viva-legado.md) |
| 2. Aprender o método | As etapas 0 a 10, do inventário à prova na tela | [Seção 3](#3-roteiro-em-etapas) |
| 3. Praticar sem risco | 10 exercícios com arquivo sintético, sem segredo nenhum | [Seção 4](#4-exercícios-práticos-reproduzíveis-sem-segredo) |
| 4. Fechar sem se enganar | Armadilhas, checklist de publicação e como saber se funcionou | [Seção 5](#5-armadilhas), [Seção 6](#6-checklist-de-publicação-segura) e [Seção 7](#7-como-saber-se-o-estudo-funcionou) |

Antes de qualquer parada, leia as [regras do estudo](#2-antes-de-começar-regras-do-estudo): elas valem para o documento inteiro.

## 1. O caso que serve de laboratório

O caso tem restrições que muita gente tenta esconder quando conta a história depois. Aqui elas ficam na frente, porque são elas que ensinam.

- Sem computador de mesa ou notebook disponível para o trabalho diário. O desenvolvimento, a conferência e a aprovação aconteciam pelo celular e pelos aparelhos de teste.
- Um servidor remoto pequeno, chamado aqui apenas de VPS, segurando serviço, painel e arquivos do projeto. Servidor pequeno não é detalhe: ele limita memória, disco, processo simultâneo e tamanho de resposta.
- Aparelho fraco como juiz final. Não bastava funcionar no ambiente de desenvolvimento. Tinha que funcionar no aparelho antigo, com sistema antigo e navegador antigo, que era onde o problema aparecia de verdade.
- Um legado de conversa com 62778 linhas. Esse arquivo guarda cena, ordem, erro e correção, mas não é o estado atual do projeto e não cabe inteiro, de uma vez, na janela de trabalho de um agente.
- Fios de leitura em tamanhos decrescentes: 250, 100, 50 e 10 linhas. Fio grande serve para mapear. Fio pequeno serve para conferir detalhe sem perder o fio da cena.
- Compactação automática de um lado, reescrita manual do outro, com teto de 40000 caracteres para o núcleo que precisa ser relido com frequência. Compactar não é o mesmo que reescrever. Uma coisa resume para caber. A outra decide o que fica, com critério declarado.
- Varredura distribuída com 100 subagentes, organizados em 10 grupos de 10, em 3 voltas sobre o mesmo legado, com 1 coordenador único. Paralelismo sem coordenação vira bagunça com nome bonito.
- O episódio do Servidor 2 como estudo de promessa falsa: cadastrar um servidor novo não ligava título nenhum a ele. O cadastro existia, o casamento entre título e servidor não existia, e a reserva real também não. Chamar isso de completo foi o erro.
- Prova na tela como critério de fechamento. Foto da tela do aparelho, contagem conferida e comportamento visto valem mais do que relatório bonito dizendo que está tudo certo.

Quem estuda deve guardar esta frase: o limite não é vergonha do projeto. O limite é o dado que decide o desenho.

## 2. Antes de começar: regras do estudo

1. Trabalhe só com arquivo que você tem direito de ler e de publicar em versão limpa. Se o arquivo original tem dado pessoal, chave, endereço, cliente ou segredo, ele não entra no repositório público. Entra, no máximo, a contagem, o método e um exemplo sintético.
2. Meça antes de opinar. Linha, byte, caractere e hash vêm antes de qualquer conclusão.
3. Declare o que você leu, em que intervalo, e o que você não leu. Lacuna nomeada é trabalho honesto. Lacuna escondida é mentira com formatação.
4. Separe fato, inferência e desejo. Fato é o que a contagem e a tela provam. Inferência é a explicação provável. Desejo é o que você queria que fosse verdade.
5. Nenhuma etapa fecha com promessa de 100%. Fecha com prova, com defeito nomeado ou com lacuna declarada.

## 3. Roteiro em etapas

As 11 etapas formam 4 movimentos. Se você se perder, volte a este mapa:

- **Medir e ler** (etapas 0 a 4): inventário, contagem, e leitura em blocos de 250, 100, 50 e 10 linhas.
- **Organizar** (etapas 5 e 6): separar compactação de reescrita e deixar núcleo enxuto com tópicos ao lado.
- **Coordenar** (etapas 7 a 9): varredura distribuída, fila sequencial de escrita e checkpoint que só cresce pelo fim.
- **Provar** (etapa 10): fechamento com prova na tela e defeito nomeado.

### Etapa 0 — Inventário sem tocar em nada

Objetivo: saber o que existe antes de mexer.

- Liste os arquivos do estudo com nome, tamanho em bytes e número de linhas.
- Anote qual arquivo é legado, qual é núcleo, qual é tópico e qual é checkpoint. Não misture os papéis.
- Anote o limite do ambiente: memória do servidor, espaço em disco, aparelho mais fraco e tamanho máximo aceitável para o arquivo que será relido sempre.
- Não apague, não renomeie e não reescreva nada nesta etapa.

Saída da etapa: uma tabela curta de inventário, com números medidos, não estimados.

### Etapa 1 — Contagem e prefixo exato

Objetivo: provar que o arquivo estudado é o arquivo que você diz que é.

- Conte linhas e bytes do legado. No caso estudado, o legado tinha 62778 linhas.
- Se houver uma cópia reconstruída ou expandida, compare o prefixo exato: quantas linhas iniciais são idênticas, linha a linha, entre o original e a cópia.
- Prefixo exato não é semelhança. É igualdade. Se a linha 1 até a linha N são iguais e a linha N mais 1 difere, o prefixo exato é N, e é N que se declara.
- Guarde o hash do arquivo estudado junto da contagem. Sem hash, outra pessoa não sabe se estudou o mesmo arquivo que você.

Saída da etapa: contagem, hash e, quando houver cópia, o tamanho do prefixo exato.

### Etapa 2 — Fio grande para mapear: blocos de 250 linhas

Objetivo: enxergar o mapa sem se afogar no detalhe.

- Divida o legado em blocos sequenciais de 250 linhas.
- Para cada bloco, anote só 4 coisas: onde começa, onde termina, qual é o assunto dominante e qual decisão ou erro aparece ali.
- Não tente resumir cada fala. Bloco de 250 linhas é mapa, não transcrição.
- Marque os blocos onde algo quebra: promessa que não se cumpre, aparelho que reprova, arquivo que estoura o limite.

Saída da etapa: um mapa de blocos que outra pessoa consegue seguir sem ler o legado inteiro.

### Etapa 3 — Fio médio para entender causa: blocos de 100 e de 50 linhas

Objetivo: sair do mapa e entrar na causa.

- Releia, em blocos de 100 linhas, apenas os trechos marcados na etapa anterior como quebra ou decisão.
- Depois releia os trechos mais densos em blocos de 50 linhas.
- Para cada trecho, escreva a cadeia completa: o que foi prometido, o que foi entregue, o que a tela mostrou e o que foi corrigido.
- O episódio do Servidor 2 é o modelo desta etapa (o caso completo está em [06 — Servidor 2 e a promessa quebrada](06-servidor-2-promessa-quebrada.md)). A pergunta não é quem errou. A pergunta é qual peça faltava entre o cadastro e o uso real, e por que o relatório chamou de completo um sistema incompleto.

Saída da etapa: para cada quebra estudada, uma cadeia promessa, entrega, prova e correção, sem pular o elo que incomoda.

### Etapa 4 — Fio curto para conferir detalhe: blocos de 10 linhas

Objetivo: conferir a frase exata antes de citar ou de concluir.

- Use blocos de 10 linhas quando a conclusão depende de uma frase, de um número ou de uma ordem específica.
- Cite intervalo de linhas junto de qualquer afirmação forte. Afirmação sem intervalo é opinião disfarçada.
- Se o bloco de 10 linhas contradiz o mapa de 250 linhas, quem manda é o bloco curto conferido, e o mapa deve ser corrigido.

Saída da etapa: citações com intervalo conferido e mapa corrigido onde ele estava errado.

### Etapa 5 — Compactação contra reescrita, com teto de 40000 caracteres

Objetivo: entender que resumir para caber e reescrever com critério são trabalhos diferentes (aprofundamento em [03 — Compactação versus reescrita](03-compactacao-vs-reescrita.md)).

- Compactação automática: um sistema resume a conversa ou o arquivo para caber numa janela menor. Ela guarda mapa e regra, mas perde cena, ordem emocional e causa. O resultado pode ser útil e, ao mesmo tempo, insuficiente para retomar o trabalho sem carregar o fio de volta.
- Reescrita manual com teto: uma pessoa, ou um agente coordenado, escreve um núcleo novo com no máximo 40000 caracteres, decidindo o que entra e o que fica de fora, e declarando o critério.
- Compare os 2 resultados lado a lado com 3 perguntas: o que cada um guardou, o que cada um perdeu e o que cada um inventou ou suavizou sem avisar.
- Núcleo bom não é o menor texto possível. É o menor texto que ainda permite retomar o trabalho sem mentir sobre o que ficou de fora.

Saída da etapa: 1 núcleo com menos de 40000 caracteres, critério de corte declarado e lista do que foi deixado para os tópicos.

### Etapa 6 — Núcleo enxuto e tópicos separados

Objetivo: parar de enfiar tudo num arquivo só.

- O núcleo guarda identidade do projeto, regra que não pode quebrar, estado atual e próximo passo. Só isso.
- Cada assunto pesado ganha um tópico próprio: aparelho fraco, servidor, catálogo, página, legado, quebra e reparo.
- O núcleo aponta para o tópico. O tópico não repete o núcleo inteiro.
- Se um assunto precisa de mais de 1 tela para ser entendido, ele provavelmente é tópico, não núcleo.

Saída da etapa: 1 núcleo enxuto e uma lista de tópicos, cada um com 1 assunto e 1 motivo para existir.

### Etapa 7 — Varredura distribuída: 100 subagentes, 10 grupos de 10, 3 voltas

Objetivo: varrer um arquivo grande demais para 1 leitura só, sem perder coordenação (aprofundamento em [04 — Comando de 100 subagentes](04-comando-100-subagentes.md)).

- Divida o legado em faixas de linhas sem sobreposição e sem buraco. Cada subagente recebe 1 faixa, 1 tarefa e 1 formato de saída.
- Organize em 10 grupos de 10 subagentes, totalizando 100, com 1 coordenador único que recebe, confere e monta o resultado.
- Faça 3 voltas sobre o mesmo material mudando as faixas de posição a cada volta (no caso estudado: volta 1 de 1 a 62778, volta 2 deslocada começando na linha 3139, volta 3 deslocada começando na linha 6277), para nenhum leitor cair sempre no mesmo trecho. Pergunta diferente por volta pode somar, mas o desenho provado aqui é o rodízio deslocado.
- Subagente não escreve no arquivo principal. Subagente entrega relatório da sua faixa. Quem escreve no arquivo principal é o coordenador, depois de conferir.
- Faixa sem relatório é lacuna declarada, não faixa presumida como lida.

Saída da etapa: relatórios por faixa, mapa montado pelo coordenador e lista explícita de faixas não cobertas, se houver.

### Etapa 8 — Fila sequencial para reconstrução

Objetivo: reconstruir ou expandir um arquivo sem intercalar pedaços fora de ordem.

- Quando várias partes precisam entrar num arquivo em ordem, use 1 fila sequencial: parte 1, depois parte 2, depois parte 3, sem exceção.
- Cada parte entra com conferência de prefixo: o começo do arquivo novo precisa continuar igual ao que já foi provado.
- Se uma parte falha, a fila para naquela parte. Não pule para a próxima torcendo para fechar depois.
- Paralelismo serve para ler e relatar. Fila sequencial serve para escrever em ordem. Misturar os 2 no mesmo arquivo é a receita do monstro.

Saída da etapa: arquivo reconstruído com prefixo conferido a cada entrada e ponto exato de parada, se parar.

### Etapa 9 — Checkpoint append-only

Objetivo: guardar o estado vivo sem reescrever a história.

- Checkpoint append-only só recebe entrada nova no fim. Entrada antiga não se edita, não se apaga e não se reordena.
- Cada entrada carrega data, frente de trabalho, o que foi provado, o que falhou e qual é o próximo passo.
- Se uma entrada antiga estava errada, a correção entra como entrada nova, citando a antiga. Não se finge que o erro nunca existiu.
- Cabeça do checkpoint parada em data velha, com corpo novo depois, é armadilha conhecida: quem lê só a cabeça retoma no ponto errado. Por isso, a entrada mais nova precisa dizer, nela mesma, qual é o estado atual.

Saída da etapa: um checkpoint que cresce só pelo fim e que permite retomar o trabalho lendo a última entrada e conferindo o corpo quando necessário.

### Etapa 10 — Prova na tela e fechamento honesto

Objetivo: fechar com prova, não com promessa (aprofundamento em [05 — Aparelho fraco e prova na tela](05-aparelho-fraco-prova-na-tela.md)).

- Toda afirmação de funcionamento precisa de prova no aparelho mais fraco disponível, ou da declaração explícita de que essa prova ainda não existe.
- Foto da tela, contagem conferida e comportamento repetido valem mais do que 1 teste que passou 1 vez no ambiente confortável.
- Defeito que continua existindo entra no fechamento com nome próprio. Defeito escondido volta como cobrança depois.
- Fechamento honesto tem 4 partes: o que foi feito, o que foi provado, o que continua quebrado e qual é o próximo passo.

Saída da etapa: um fechamento que outra pessoa consegue auditar sem precisar confiar na sua palavra.

## 4. Exercícios práticos reproduzíveis, sem segredo

Todos os exercícios abaixo usam arquivo sintético ou arquivo seu já limpo. Nenhum exercício pede chave, senha, endereço de servidor, dado de cliente ou dado pessoal. Se um exercício parecer pedir isso, pare: você entendeu errado ou o arquivo não está limpo.

Para os exercícios, crie um arquivo de treino com linhas numeradas. Por exemplo, um arquivo chamado `treino.txt` com 1000 linhas, cada linha contendo o seu próprio número. Isso permite conferir qualquer conta sem expor conteúdo real.

### Exercício 1 — Contagem básica

1. Conte as linhas e os bytes de `treino.txt`.
2. Anote os 2 números antes de abrir o arquivo para ler.
3. Abra, leia as 10 primeiras linhas e as 10 últimas, e confira se a numeração bate com a contagem.

Critério de aprovação: você declara linha e byte medidos, não estimados, e sabe dizer qual comando ou ferramenta produziu cada número.

### Exercício 2 — Prefixo exato entre 2 cópias

1. Faça uma cópia de `treino.txt` chamada `treino-copia.txt`.
2. Altere 1 linha no meio da cópia, por exemplo a linha 500.
3. Compare os 2 arquivos linha a linha e descubra o tamanho do prefixo exato.
4. Repita alterando a linha 1, e depois alterando só a última linha.

Critério de aprovação: nos 3 casos, você declara o prefixo exato correto e entende por que semelhança geral não é prefixo.

### Exercício 3 — Fios de 250, 100, 50 e 10 linhas

1. Divida `treino.txt` em blocos de 250 linhas e anote início e fim de cada bloco.
2. Escolha 1 bloco e divida em blocos de 100, depois de 50, depois de 10 linhas.
3. Em cada tamanho, escreva 1 frase dizendo o que aquele tamanho permite enxergar e o que ele esconde.

Critério de aprovação: você consegue explicar, com o seu próprio exemplo, por que fio grande mapeia e fio curto confere, e por que trocar a ordem dos 2 desperdiça tempo.

### Exercício 4 — Núcleo com menos de 40000 caracteres

1. Pegue um texto longo seu, já limpo, com mais de 40000 caracteres. Pode ser documentação antiga do seu projeto.
2. Reescreva um núcleo com no máximo 40000 caracteres, guardando regra, estado atual e próximo passo.
3. Liste, em separado, tudo o que ficou de fora e onde cada item foi parar: tópico, checkpoint ou descarte declarado.
4. Conte os caracteres do núcleo e declare o número final.

Critério de aprovação: o núcleo fica abaixo de 40000 caracteres, o critério de corte está escrito e nenhum item importante some sem destino declarado.

### Exercício 5 — Tópicos sem repetir o núcleo

1. A partir do exercício anterior, crie 3 tópicos separados, cada um com 1 assunto.
2. No núcleo, deixe só 1 linha apontando para cada tópico.
3. Leia só o núcleo e tente responder: qual é a regra, qual é o estado e qual é o próximo passo. Se não der, o núcleo está fraco. Se der e ainda sobrar detalhe pesado nele, o núcleo está inchado.

Critério de aprovação: núcleo enxuto responde o essencial, e detalhe pesado mora no tópico certo.

### Exercício 6 — Checkpoint append-only

1. Crie `checkpoint.md` com 1 entrada datada: frente, prova, defeito e próximo passo.
2. No dia seguinte, ou numa segunda rodada do exercício, acrescente 1 entrada nova no fim, sem tocar na primeira.
3. Simule um erro: escreva uma entrada corrigindo uma afirmação da entrada anterior, citando a entrada antiga, sem editar a antiga.
4. Confira se o arquivo só cresceu pelo fim, comparando o prefixo exato antes e depois de cada entrada nova.

Critério de aprovação: nenhuma entrada antiga muda, toda correção entra como entrada nova e o prefixo exato prova isso.

### Exercício 7 — Fila sequencial de reconstrução

1. Divida `treino.txt` em 10 partes numeradas, em ordem.
2. Reconstrua o arquivo juntando as partes 1 por 1, na ordem, conferindo o prefixo exato depois de cada parte.
3. Repita o exercício juntando as partes fora de ordem de propósito, e observe onde a conferência de prefixo acusa o erro.

Critério de aprovação: você sabe dizer em qual parte a fila deve parar quando algo falha, e por que pular a parte quebrada destrói a prova.

### Exercício 8 — Varredura distribuída em miniatura

1. Divida `treino.txt` em 10 faixas de 100 linhas, sem sobreposição e sem buraco.
2. Para cada faixa, produza 1 relatório curto com início, fim, contagem e 1 observação.
3. Faça 3 voltas com perguntas diferentes: volta 1 confere contagem, volta 2 confere numeração, volta 3 caça lacuna e contradição.
4. Monte o resultado final como coordenador único, declarando qualquer faixa sem relatório.

Critério de aprovação: as 10 faixas cobrem o arquivo inteiro, as 3 voltas têm perguntas diferentes e nenhuma lacuna é presumida como cobertura. A versão em escala real deste exercício é a varredura com 100 subagentes em 10 grupos de 10.

### Exercício 9 — Estudo do Servidor 2 no seu próprio projeto

1. Escolha 1 função do seu projeto que você já chamou de pronta alguma vez.
2. Escreva a cadeia completa: o que foi prometido, o que foi entregue, o que a tela ou o teste mostrou e o que faltava entre o cadastro e o uso real.
3. Nomeie a peça que faltava com 1 frase curta. Se a frase sair genérica, você ainda não achou a peça.

Critério de aprovação: a peça faltante tem nome concreto, do mesmo jeito que, no caso estudado, faltava o casamento entre título e servidor, e não apenas boa vontade.

### Exercício 10 — Prova no aparelho mais fraco

1. Escolha a função mais importante do seu projeto.
2. Teste no aparelho, navegador ou ambiente mais fraco que o seu usuário real usa. Se você não tem esse aparelho, declare isso como lacuna, em vez de fingir cobertura.
3. Registre prova visível: foto, captura ou contagem repetida.
4. Feche com as 4 partes: feito, provado, quebrado e próximo passo.

Critério de aprovação: nenhuma afirmação de funcionamento fica sem prova ou sem lacuna declarada.

## 5. Armadilhas

### Armadilha 1 — Mentir leitura integral

Dizer que leu o arquivo inteiro quando leu resumo, mapa ou faixa parcial é a mentira mais comum deste tipo de trabalho. Com 62778 linhas, leitura integral de 1 vez, sem método, não é prova de esforço. É sinal de que a declaração não foi conferida.

Correção: declare intervalo lido, tamanho do fio usado e lacuna restante. Leitura distribuída em 3 voltas, com relatório por faixa, vale mais do que a frase li tudo.

### Armadilha 2 — Paralelismo intercalando escrita

Colocar vários agentes ou várias pessoas escrevendo no mesmo arquivo ao mesmo tempo, cada um numa parte, sem fila sequencial, produz arquivo intercalado, prefixo quebrado e história impossível de auditar. O erro não aparece na hora. Ele aparece quando alguém tenta provar o que entrou, em que ordem e por quê.

Correção: paralelismo para ler e relatar, fila sequencial para escrever em ordem, coordenador único para montar o resultado.

### Armadilha 3 — Monstro no arquivo que devia ser enxuto

Enfiar legado inteiro, tópico inteiro e checkpoint inteiro dentro do arquivo que devia ser núcleo transforma o núcleo num monstro que ninguém relê. Arquivo que ninguém relê não guarda memória. Ele só ocupa o lugar onde a memória devia estar.

Correção: núcleo com teto de 40000 caracteres, detalhe em tópico, história em checkpoint append-only e legado guardado como legado, com contagem e hash, fora do caminho de releitura diária.

### Armadilha 4 — Promessa de 100%

Prometer 100%, totalmente funcional ou pronto para todo aparelho antes da prova na tela repete o erro do Servidor 2 com outra roupa. A promessa fecha a conversa na hora e abre a cobrança depois, quando o aparelho fraco mostra o que o relatório escondeu.

Correção: declare o que a contagem provou, o que a tela provou e o que só o aparelho do usuário ainda pode provar. Defeito conhecido entra no fechamento com nome.

### Armadilha 5 — Resumo tratado como cena

Resumo guarda mapa e regra, mas perde ordem, causa e o momento exato em que a promessa quebrou. Quem retoma o trabalho só pelo resumo tende a repetir o erro com confiança nova.

Correção: use o resumo para se localizar e volte ao fio curto, de 50 ou de 10 linhas, antes de decidir qualquer coisa que dependa de causa.

### Armadilha 6 — Cabeça velha de checkpoint

Checkpoint com cabeça parada em data antiga e corpo atualizado depois engana quem lê só o começo. A pessoa retoma no ponto errado achando que está atualizada.

Correção: a entrada mais nova declara o estado atual nela mesma, e a leitura de retomada começa pela última entrada, não pela primeira.

### Armadilha 7 — Apagar sem lista

Limpar arquivo, disco ou repositório sem lista prévia do que vai sair destrói prova junto com lixo. Depois da limpeza, ninguém consegue dizer o que foi removido nem por quê.

Correção: lista primeiro, com contagem e tamanho, aprovação de quem manda no projeto, remoção depois, e registro do que saiu no checkpoint.

### Armadilha 8 — Esconder a fonte ou o limite

Construir em cima de fonte pública, serviço de terceiro ou aparelho limitado sem nomear isso antes faz o projeto parecer mais sólido do que é. Quando a fonte muda ou o limite aperta, a surpresa vira quebra de confiança.

Correção: nomeie a natureza da fonte e o limite do ambiente antes de construir, e separe o que é seu, o que é de terceiro e o que é só teste.

## 6. Checklist de publicação segura

Use esta lista antes de publicar qualquer documento, código ou exemplo derivado do estudo. Se 1 item falhar, a publicação espera. A aprovação final segue o [08 — Checklist de aprovação](08-checklist-de-aprovacao.md).

- [ ] Nenhuma chave, senha, token ou segredo aparece no texto, no código, em captura de tela ou em histórico de comando.
- [ ] Nenhum dado pessoal aparece: nome de cliente, telefone, endereço, documento, conversa privada ou foto que não foi autorizada para publicação.
- [ ] Nenhum endereço interno de servidor, painel ou área restrita aparece. Endereço público só entra se for mesmo público e necessário para o estudo.
- [ ] Todo exemplo é sintético ou foi limpo e conferido linha a linha depois da limpeza.
- [ ] Contagem, hash e intervalo citados foram medidos no arquivo final que será publicado, não numa versão anterior dele.
- [ ] Lacuna de leitura está declarada onde ela existe. Nenhuma faixa não lida é apresentada como lida.
- [ ] Nenhuma promessa de 100% aparece sem prova na tela correspondente.
- [ ] Defeito conhecido que afeta quem vai reproduzir está nomeado no documento, não escondido em nota interna.
- [ ] Fonte de terceiro usada no estudo está nomeada pelo que ela é, sem fingir que é peça própria do projeto.
- [ ] Licença do repositório está declarada e é compatível com o material publicado.
- [ ] Arquivo grande de legado não foi publicado por engano junto do documento de método.
- [ ] Uma segunda leitura, feita só procurando segredo e dado pessoal, foi concluída antes da publicação.

## 7. Como saber se o estudo funcionou

O estudo funcionou quando você consegue, sem consultar o legado inteiro de novo:

1. Dizer quantas linhas o arquivo estudado tem e qual é o hash dele.
2. Explicar a diferença entre compactação e reescrita com teto de 40000 caracteres, usando o seu próprio exemplo.
3. Mostrar 1 núcleo enxuto, os tópicos separados e o checkpoint append-only crescendo só pelo fim.
4. Contar 1 quebra do seu projeto no formato promessa, entrega, prova e correção, nomeando a peça que faltava.
5. Declarar suas lacunas sem vergonha e sem maquiagem.

Se alguma dessas 5 respostas sair genérica, volte à etapa correspondente. Método de estudo bom não é o que produz o relatório mais bonito. É o que sobrevive à contagem, ao aparelho fraco e à foto da tela.

---

**Navegação:** [← 06 — Servidor 2 e a promessa quebrada](06-servidor-2-promessa-quebrada.md) · [Voltar ao README](../README.md) · [08 — Checklist de aprovação →](08-checklist-de-aprovacao.md)

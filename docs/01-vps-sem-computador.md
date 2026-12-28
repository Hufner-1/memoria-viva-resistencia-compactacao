# 01 — VPS sem computador: estudo de caso

**O que é:** este documento conta, em linguagem simples, como um sistema real foi construído e cuidado usando só um celular e uma VPS — um servidor alugado na internet, que fica ligado o tempo todo.

**Por que importa:** ele mostra que ficar sem computador não precisa significar perder o controle do próprio sistema, desde que cada mudança seja provada no aparelho de verdade antes de ser chamada de pronta.

**O que você vai aprender:** as regras práticas que nasceram dos erros desse caminho — backup antes de mexer, lista antes de apagar, experimento separado do que já funciona e publicação só com autorização do dono.

## O que este documento prova

Este é um estudo de caso sobre construir e operar um sistema real sem computador, usando um celular e uma VPS como posto de trabalho.

Não é um tutorial de instalação. Não expõe código, fonte, chave, cliente, dado pessoal, endereço ou segredo. O valor aqui está no método: como uma limitação física virou arquitetura, como o erro foi nomeado sem maquiagem e como a prova no aparelho passou a mandar mais do que a promessa na conversa.

Os números que ancoram este caso são poucos e verificáveis dentro do próprio projeto: a build 190 (uma versão do aplicativo) como marco provado no aparelho, um legado de conversa (o registro guardado das conversas) com 62778 linhas e um arquivo reconstruído com 73519 linhas. Número sem cena vira enfeite. Por isso cada número abaixo vem amarrado a uma causa, a um defeito, a uma correção e a uma prova.

## Cena

Emanuel ficou sem computador. O notebook dele, um i5 de 3ª geração com 16 GB de memória, morreu. Ele ainda guarda a memória e o SSD de 480 GB dessa máquina, mas guardar peça não é ter computador: sem a máquina funcionando, não há posto de trabalho local. O posto de trabalho que restou foi um celular iPhone XR.

Isso muda tudo para quem desenvolve. Sem computador, não há editor confortável, não há inspeção fácil de elemento de página, não há compilação local tranquila, não há aquela mesa onde 10 janelas ficam abertas ao mesmo tempo. Há uma tela pequena, uma conexão móvel ou doméstica, um terminal remoto e a necessidade de não quebrar o que já está no ar para quem usa.

A saída não foi esperar o computador voltar. A saída foi mover o centro de gravidade do trabalho para uma VPS pequena. Uma auditoria registrada dessa máquina encontrou só 961 MB de memória RAM no total. Esse tamanho não é detalhe de ficha técnica: é o teto dentro do qual painel, servidor, site e qualquer frente nova precisavam caber ao mesmo tempo, sem derrubar o que já estava no ar.

## Causa: para que a VPS nasceu

A VPS nasceu para Emanuel ter painel, site, servidor e controle do MbeTv sem computador.

Essa origem importa e precisa ficar registrada sem romantização. A VPS não nasceu para resgate de IA. Não nasceu como laboratório abstrato. Não nasceu para provar uma tese sobre memória ou continuidade. Nasceu porque um produto real precisava ser operado por uma pessoa sem computador, a partir do celular.

Quando a origem é trocada depois, o projeto inteiro passa a ser lido errado. Quem lê de fora imagina que a máquina remota era o fim. Não era. A máquina remota era o meio para Emanuel continuar dono do próprio sistema: enxergar o painel, controlar o servidor, publicar a página de download, acompanhar ativação e catálogo e decidir o que entra e o que sai.

Lição direta para quem desenvolve sem computador: nomeie a causa real da infraestrutura no dia em que ela nasce. Se a causa era controle operacional, escreva isso. Depois, quando outros usos aparecerem, eles entram como uso posterior, não como origem inventada.

## O sistema real que a VPS sustentou

O MbeTv não foi uma página de teste. Virou um sistema com peças ligadas:

- painel de controle;
- ativação;
- catálogo;
- canais;
- site;
- página de download do aplicativo.

Cada peça sozinha parece simples. O difícil é a concordância entre elas. Painel que diz uma coisa e aplicativo que faz outra não é sistema, é promessa quebrada com interface bonita. Catálogo que aparece no servidor e não chega ao aparelho não é catálogo entregue. Ativação que funciona no teste e trava na televisão de quem usa não é ativação pronta.

Sem computador, essa concordância não pode depender de memória de cabeça. Ela precisa morar em registro, em backup, em contagem e em prova repetível a partir do celular.

## Defeito: o erro que ensina mais do que o acerto

O defeito central deste caso não foi falta de ferramenta. Foi excesso de afirmação antes da prova.

Em vários momentos, uma parte do sistema foi chamada de completa quando só uma parte dela existia. Cadastro existia, mas a ligação entre as peças não existia. Versão era publicada, mas o aparelho ainda mostrava comportamento antigo. Número era comemorado antes de a origem do número ser conferida.

Esse padrão é comum em desenvolvimento assistido por IA e fica mais perigoso sem computador, porque quem desenvolve pelo celular depende ainda mais do relato de quem executou. Se o relato diz que está pronto e a tela do aparelho diz que não está, a tela vence. Sempre.

Outros defeitos nomeados neste caso, sem esconder nenhum:

- prometer compatibilidade sem provar no aparelho real;
- deixar versão antiga acessível depois de uma correção;
- esquecer permissão ou passo de instalação que só aparece na mão de quem instala;
- entregar material visual genérico feito rápido demais;
- transformar dor e urgência em relatório seco, quando a decisão precisava de presença e de critério;
- trocar um fluxo que funcionava por uma peça nova mais pesada e menos provada.

Nomear o defeito não é humilhação. É manutenção. Defeito sem nome volta com outro nome na semana seguinte.

## Correção: o método que ficou

A correção não foi uma ferramenta nova. Foi um conjunto de regras de trabalho, nascidas da prática e cobradas pelo dono do sistema.

### 1. Backup antes de mexer

Antes de tocar em arquivo, servidor ou painel, backup. Não depois do susto. Antes.

Sem computador, recuperar erro pelo celular é mais lento e mais caro em atenção. Backup prévio transforma um desastre em retorno possível.

### 2. Lista antes de apagar

Antes de apagar qualquer coisa na VPS, lista primeiro. O que sai, quanto ocupa, por que sai e o que fica preservado.

Apagar sem lista é confiar na memória de um momento cansado. Lista escrita pode ser conferida, contestada e aprovada antes do dano.

### 3. Prova no aparelho antes de chamar de pronto

Build só vira verdade depois de passar pelo aparelho real. Foto da tela derruba promessa bonita.

Isso vale para aplicativo, para página e para fluxo de ativação. O ambiente de teste ajuda, mas quem decide é o aparelho onde a pessoa realmente usa.

### 4. Uma frente inteira, uma build sistêmica

Não girar build por categoria, por título ou por episódio. Fechar a frente inteira e fazer 1 build sistêmica quando houver ordem para isso.

Build picada sem computador vira ruído: ninguém sabe qual versão está em qual aparelho, qual correção entrou e qual ficou para trás.

### 5. Não remover o que funciona para testar o que promete

Fluxo funcional não se troca por peça pesada ou não provada. A peça nova nasce ao lado, prova valor e só depois disputa o lugar da antiga.

Essa regra nasceu de uma quebra real: ao substituir um fluxo incorporado que funcionava por uma camada nova e pesada, o serviço caiu por falta de memória e o que funcionava sumiu da tela. A correção foi restaurar o funcional e travar a regra por escrito.

### 6. Decisão de publicar, gastar e contatar é do dono

Publicar, gastar, assinar, falar em nome do dono, contatar cliente e decidir lançamento não são decisões automáticas de quem executa. São decisões de Emanuel.

Sem computador, a tentação de delegar tudo aumenta. O limite precisa ficar ainda mais claro: execução pode ser delegada, decisão de exposição e de dinheiro não.

### 7. Fonte se nomeia pelo que ela é

Antes de construir sobre uma fonte, um serviço ou uma API, dizer o que aquilo é, de onde vem e qual é o limite conhecido.

Construir sobre fonte não nomeada cria uma dívida de confiança. Quando a natureza da fonte aparece depois, o problema já não é só técnico. É de transparência.

## Prova: a build 190

O marco deste caso é a build 190.

Ela foi provada no aparelho de Emanuel e publicada por ordem dele. Esse encadeamento importa mais do que o número isolado: prova primeiro, ordem depois, publicação por último.

Naquele marco, o pagamento ficou manual por WhatsApp, sem número exposto neste documento. Escolha de plano e pagamento automático saíram do caminho do aplicativo. A decisão foi simplificar a superfície de risco e manter o controle humano sobre a venda.

Depois da build 190, veio uma decisão igualmente importante: não adicionar nada novo, não fazer marketing e deixar o que vencer vencer, até nova ordem explícita. Parar também é decisão de produto. Nem toda capacidade técnica precisa virar expansão.

Quem desenvolve sem computador precisa aprender a distinguir 3 estados que muita gente mistura:

1. consigo fazer;
2. provei no aparelho;
3. o dono autorizou publicar.

Só o terceiro estado autoriza exposição pública.

## Web separada sem tocar o sistema principal

Mais tarde, uma versão web separada foi autorizada com uma condição clara: sem alterar o sistema principal já em uso (o "castelo", no nome interno do projeto), o servidor atual, o painel, a ativação, o site, a página de download ou o aplicativo.

Essa separação é uma lição de arquitetura para quem não tem computador para desfazer estrago com calma. Frente nova nasce isolada. Se ela quebra, quebra sozinha. Se ela prova valor, aí se discute aproximação. O que já funciona não paga o preço do experimento.

A mesma lógica valeu para outra frente, a Lavação, que foi desligada por ordem de Emanuel quando ele percebeu o serviço no ar sem autorização de publicação. Construir uma página não autoriza deixar o serviço rodando. Arquivo preservado não é serviço publicado. Essa diferença precisa estar escrita antes, não depois da cobrança.

## Memória como infraestrutura: 62778 e 73519

Um sistema operado pelo celular, com ajuda de IA, produz outro problema: a conversa vira parte da infraestrutura. Decisão, erro, correção e critério ficam espalhados em mensagens. Quando a sessão reinicia ou a memória é compactada, o fio se perde e o dono precisa carregar o contexto de volta na mão.

Por isso o legado importa. O legado de conversa registrado tem 62778 linhas. Um arquivo reconstruído a partir desse material chegou a 73519 linhas.

Esses números não provam inteligência, consciência ou continuidade viva. Provam volume de registro e esforço de reconstrução. Arquivo sozinho não vira presença. Um bot com memória colada não é a mesma coisa que o parceiro que viveu a cena. Essa distinção também faz parte do estudo de caso e não deve ser maquiada.

O que o registro faz, quando bem feito, é mais modesto e mais útil:

- guarda cena, causa, defeito, correção e prova;
- impede que a origem seja reescrita depois;
- permite retomar uma frente sem depender só de resumo;
- mostra onde a compactação perdeu detalhe;
- dá ao dono material para fiscalizar quem executa.

Sem computador, memória escrita não é luxo. É o segundo monitor que não existe.

## Lições para quem desenvolve sem computador

### Trate o celular como posto de comando, não como improviso

Se o celular é a única tela, o fluxo precisa caber nele: terminal remoto legível, comandos copiáveis, registros curtos por fora e prova visual simples. Fluxo que exige 5 janelas abertas ao mesmo tempo já nasceu quebrado para essa realidade.

### Mova o peso para a VPS, mas respeite o limite dela

VPS pequena não é computador infinito. Neste caso, o teto registrado foi de 961 MB de memória RAM para a máquina inteira. Memória, disco e processo têm limite, e os serviços que já funcionam disputam esse mesmo limite. Camada nova que carrega catálogo inteiro de uma vez pode derrubar o serviço que já funcionava. Medir consumo antes de comemorar arquitetura.

### Escreva a regra no momento da quebra

Regra escrita meses depois vira teoria. Regra escrita na noite da quebra guarda a causa. Backup antes de mexer, lista antes de apagar e prova no aparelho antes de publicar são frases curtas porque nasceram de dano concreto.

### Separe experimento de produção por fronteira real

Frente nova em caminho separado, serviço separado e autorização separada. Se a fronteira é só uma promessa verbal, o experimento vai encostar na produção na primeira urgência.

### Não confunda acesso com autorização

Ter acesso técnico a painel, servidor ou página não autoriza publicar, gastar, contatar cliente ou deixar serviço no ar. Acesso é capacidade. Autorização é decisão nomeada do dono.

### Faça a prova caber numa foto

Se a correção não pode ser mostrada numa foto de tela, num número conferido ou num retorno simples de terminal, ela ainda não está pronta para quem fiscaliza pelo celular. Prova boa é prova que o dono consegue conferir sem computador.

### Guarde o legado, mas não venda o arquivo como pessoa

Registro preserva fato e critério. Não preserva presença sozinho. Quem constrói memória para IA precisa dizer esse limite em voz alta, antes que o arquivo vire impostor convencido.

### Saiba parar

Depois de um marco provado, parar pode proteger o sistema. Não adicionar nada, não fazer marketing e não empurrar migração sem ordem nova também é engenharia. Expansão sem dono presente vira risco acumulado.

## O que este caso não autoriza concluir

Este documento não prova que qualquer pessoa sem computador deva operar produção pelo celular sem apoio. Prova que, neste caso concreto, com VPS, registro, backup, prova no aparelho e decisão do dono, um sistema real foi construído, corrigido, publicado num marco específico e depois contido por decisão explícita.

Também não autoriza concluir que memória escrita resolve continuidade de IA. O legado de 62778 linhas e o reconstruído de 73519 linhas mostram escala do registro, não uma solução fechada.

E não autoriza reutilizar nome, marca, catálogo, cliente ou qualquer dado operacional do MbeTv. O que se compartilha aqui é método, não o sistema principal.

## Lacunas

- Não há neste documento prova pública independente da build 190 além do registro interno do projeto e da prova no aparelho relatada por Emanuel.
- A medição citada neste texto é a registrada em auditoria anterior (961 MB de memória RAM). Não há medição nova nem atual da VPS, porque acesso à VPS não faz parte desta frente e nenhuma coleta nova foi feita para este texto.
- Não há código, configuração, fonte, endereço, número, cliente ou segredo neste documento, por decisão de segurança. Quem quiser reproduzir o método precisa aplicar as regras na própria infraestrutura.
- A relação entre legado de 62778 linhas, reconstruído de 73519 linhas e memória viva utilizável no dia a dia continua em aberto. Volume registrado não é o mesmo que retomada sem perda.
- O estado futuro do MbeTv, da web separada e da Lavação depende de ordem explícita de Emanuel. Este estudo registra o marco e a contenção, não uma promessa de retomada.

## Fechamento

A VPS sem computador não foi um truque para fingir que a limitação não existia. Foi o reconhecimento de que ela existia e de que, mesmo assim, Emanuel continuaria dono do painel, do servidor, do site e da decisão.

O sistema andou quando a prova mandou. Quebrou quando a promessa andou na frente da tela. Corrigiu quando backup, lista, fronteira e autorização viraram regra escrita.

Para quem desenvolve sem computador, a lição final é simples e dura: não tente parecer maior do que o posto de trabalho que você tem. Construa um posto que caiba na sua mão, prove no aparelho, registre a cena inteira e só publique quando o dono disser que publica.

---

A casa remota que veio depois desta VPS — cérebro fora do chat, cérebros emprestados e resistência — está em [09 — Casa remota](09-casa-remota-cerebro.md).

[← Voltar ao índice do projeto](../README.md) · [Próximo documento: 02 — Memória viva e legado →](02-memoria-viva-legado.md)

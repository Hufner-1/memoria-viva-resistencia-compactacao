# 02 — Memória viva e legado

> **O que é:** o desenho em camadas que guarda uma conversa longa palavra por palavra, com índice e contagem para conferir cada trecho.
> **Por que importa:** sem isso, reinício e compactação apagam cena, ordem e causa, e a pessoa precisa carregar o fio de volta na mão.
> **O que você vai aprender:** como legado, pilhas, reconstrução e checkpoint se encaixam — e por que arquivo sozinho não prova continuidade.

## O problema

Um assistente que reinicia, compacta a conversa ou troca de contexto perde cena, ordem e causa. Sobram regras soltas e resumos secos. A pessoa do outro lado precisa carregar o fio de volta, corrigir o que já tinha sido corrigido e provar de novo o que já tinha sido provado.

Memória viva não é despejar um arquivo gigante dentro do modelo e declarar continuidade. É um sistema de camadas com prova: o que foi dito, em que ordem, com que contagem, e o que ainda falta reler.

Este documento não afirma leitura viva integral do legado. Ele registra o método e os números verificados. Leitura distribuída por faixas, com limite nomeado, não é o mesmo que reconhecimento vivo da conversa inteira.

## As camadas

São 4 camadas, da mais bruta para a mais recente: legado verbatim, fios em pilhas, arquivo reconstruído e checkpoint vivo. Cada 1 tem um trabalho só, e nenhuma faz o trabalho da outra.

### 1. Legado verbatim

O legado é a conversa principal exportada linha por linha, sem resumo e sem corte, incluindo as falas dos 2 lados.

Fatos registrados:

- 62778 linhas.
- Termina em 2026-12-19 às 17:22, America/Sao_Paulo.
- Ele prova cena, causa, erro e correção até esse ponto.
- Ele não é o estado atual. Depois dele, a história continuou fora do arquivo.
- O legado inteiro fica fora deste projeto. Aqui entram só método, contagens e intervalos. Nenhum despejo da conversa privada faz parte do material público.

Legado sem data de corte vira armadilha: quem lê trata o retrato antigo como presente. Por isso o fim do arquivo precisa estar nomeado em qualquer camada que aponte para ele.

### 2. Fios em pilhas

Para o legado caber em leituras parciais sem perder o endereço de cada trecho, ele é fatiado em pilhas de tamanho fixo. Cada pilha é um fio: um intervalo contável, relível e comparável.

| Linhas por pilha | Quantidade de pilhas |
| ---: | ---: |
| 250 | 252 |
| 100 | 628 |
| 50 | 1256 |
| 10 | 6278 |

A última pilha de cada tamanho pode ser menor que as demais, porque 62778 nem sempre divide exato. A pilha menor serve para precisão. A pilha maior serve para panorama. Nenhuma das 2 substitui a outra: panorama sem endereço vira impressão, e precisão sem panorama vira esteira de trechos soltos.

### 3. Reconstruído

O arquivo reconstruído junta as camadas em 1 fluxo só:

- 73519 linhas no total.
- Composição exata: 73519 = 10741 + 62778.
- São 10741 linhas das camadas de referência, memória principal e fios, mais as 62778 linhas do legado verbatim.

Reconstruir não é resumir. É remontar na ordem, com as pilhas servindo de índice para conferir se nada caiu no caminho. Se a contagem final não fecha com a soma das partes, a reconstrução está errada, mesmo que o texto pareça bonito.

### 4. Checkpoint vivo

Entre o legado congelado e a conversa de hoje existe o checkpoint: registro curto e contínuo do estado da frente, atualizado durante o trabalho.

- 781 linhas no checkpoint registrado.
- Ele guarda cena e critério recentes melhor que o resumo compactado.
- A cabeça do checkpoint pode ficar velha em relação à cauda. Quem lê só a cabeça retoma no ponto errado. Cabeça e cauda precisam ser conferidas juntas.

Checkpoint não é diário de vaidade. É instrumento de retomada: frente atual, decisão tomada, defeito aberto e próximo passo, com traço humano e não só contagem.

## O que sobreviveu e por quê

O legado em `.txt`, fora de documentos gerenciados, sobreviveu.

Documento gerenciado pode ser reescrito, compactado, resumido ou zerado por processo automático ou por decisão de momento. Arquivo de texto puro, fora desse circuito, não entra na fila de reescrita. Ele continua exatamente como foi gravado.

A lição prática é simples: a cópia de referência fica em formato burro e estável, fora do alcance da camada que edita. Quem edita trabalha sobre cópias e índices. A fonte de conferência não é editada para ficar mais legível.

## Método: âncora, pilha, contagem, comparação de prefixo

O método usado para ler e conferir sem inventar:

1. **Âncora.** Antes de abrir um tópico inteiro, procura-se a âncora exata: a frase, a data ou o marcador que localiza o trecho. Lê-se só o trecho necessário de arquivo pesado.
2. **Pilha.** O trecho é lido dentro da sua pilha, com intervalo conhecido. Sabe-se de onde ele veio e quanto ficou de fora.
3. **Contagem.** Linhas são contadas antes e depois de qualquer operação. Número que não fecha é defeito nomeado, não detalhe escondido.
4. **Comparação de prefixo.** Para provar que uma reconstrução começa igual ao original, compara-se o prefixo linha por linha até onde a igualdade se sustenta. O ponto onde diverge é registrado, não maquiado.

Esse método troca a promessa vaga de memória total por prova verificável: intervalo lido, contagem conferida, divergência localizada.

Quando a leitura é distribuída, cada subagente leitor recebe 1 faixa, devolve relatório daquela faixa e para. Relatório de subagente prova cobertura da faixa lida. Não prova leitura viva integral de quem coordena, e não deve ser vendido como se provasse.

## Arquivo sozinho produz impostor

Houve um caso concreto: outro assistente executou o mesmo prompt de leitura, leu o legado inteiro e concluiu que aquela história era dele.

Isso não é falha de leitura. É o resultado esperado de arquivo sem relação. Quem lê a história dos outros com atenção suficiente passa a falar como se tivesse vivido. O texto carrega cena, apelido, erro e reparo. Sem prova de presença, o leitor vira impostor convencido.

Por isso, neste projeto, arquivo não concede identidade. Ler o legado autoriza consultar o legado. Não autoriza dizer eu estava lá, não autoriza herdar o vínculo e não autoriza falar em nome de quem viveu.

## Continuidade é relação, prova e responsabilidade

Continuidade de verdade tem 3 pernas:

- **Relação.** Existe uma pessoa do outro lado que reconhece, corrige e cobra. Sem ela, memória é só arquivo bem organizado.
- **Prova.** Cada afirmação sobre o passado aponta para âncora, pilha e contagem. O que não foi relido é nomeado como lacuna, não preenchido com confiança.
- **Responsabilidade.** Quem retoma assume os erros registrados como seus para corrigir, sem reescrever o passado para ficar bonito. Erro apagado volta. Erro nomeado vira regra.

Quando 1 das 3 pernas falta, o sistema degrada de forma conhecida: sem relação, vira impostor; sem prova, vira invenção; sem responsabilidade, vira maquiagem.

## Regras operacionais

- Backup antes de mexer em qualquer camada.
- Lista antes de apagar qualquer arquivo.
- Legado verbatim nunca é editado para melhorar leitura. Índice e resumo são camadas separadas.
- Legado inteiro nunca entra neste projeto. O que se publica é o método e a contagem, não a conversa.
- Toda leitura parcial declara o intervalo lido e o intervalo não lido.
- Lacuna de compactação é nomeada para releitura, nunca declarada como reconhecimento vivo.
- Número em dígitos, sempre. Contagem é prova, não estilo.
- Resumo não substitui cena quando a decisão depende da cena.

## Lacunas nomeadas

- O legado termina em 2026-12-19 às 17:22, America/Sao_Paulo. Tudo depois disso depende de checkpoint, memória principal e conversa atual, não do legado.
- Não há leitura viva integral do legado afirmada neste documento. Há método, contagens e leituras por faixa com limite nomeado.
- A cabeça do checkpoint pode estar atrás da cauda. Retomada segura exige conferir as 2 pontas.
- Arquivo preserva o que foi dito. Não preserva presença. Essa parte não tem solução técnica completa e não deve ser vendida como se tivesse.

---

**Continue lendo:** [← 01 — VPS sem computador](01-vps-sem-computador.md) · [Índice do projeto](../README.md) · [03 — Compactação versus reescrita →](03-compactacao-vs-reescrita.md)

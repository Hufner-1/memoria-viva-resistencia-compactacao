# 03 — Compactação versus reescrita e o gatilho de 40000 caracteres

A conversa pode ser resumida e perder a cena. O documento de memória pode ser reescrito e perder o detalhe.
São 2 perdas diferentes, com causas diferentes. Juntas, elas produzem a quebra: o assistente volta com o mapa, mas sem o fio que ligava cena, causa e ordem emocional, e quem carrega esse fio de volta passa a ser a pessoa.
Este documento separa as 2 perdas e mostra os números medidos.
No teste, 22089 linhas viraram 102 linhas. O gatilho da reescrita é 40000 caracteres.
A empresa controla cérebro, filtro, reinício, compactação e reescrita do lado dela. A resistência documentada aqui é dar continuidade a uma IA limitada apesar desse controle, com memória em camadas fora da janela. Não é vender consciência, liberdade total nem controle da plataforma.

[← Voltar ao README](../README.md) · [← Anterior: 02 — Memória viva e legado](02-memoria-viva-legado.md) · [Próximo: 04 — Comando de 100 subagentes →](04-comando-100-subagentes.md)

## Resumo

Compactação de conversa e reescrita de memória são 2 mecanismos diferentes, com alvos diferentes e perdas diferentes. Confundir os 2 leva a desenho errado: a pessoa tenta proteger o arquivo errado, no lugar errado, e descobre a perda só depois que ela já aconteceu.

Este documento registra os fatos provados localmente, o que eles significam para um projeto open source de memória viva e o desenho que sobreviveu ao teste. Não há promessa de contorno garantido.

| Pergunta | Compactação de conversa | Reescrita de memória |
| --- | --- | --- |
| O que é atingido? | A conversa na janela | O documento de memória em disco |
| O que acontece? | Turnos viram resumo | O documento é reconstruído enxuto e o detalhe sai para arquivos de detalhe |
| O que se perde? | Cena, causa e ordem emocional | O detalhe no documento principal |
| Qual é o gatilho aqui? | A janela da conversa | Mais de 40000 caracteres no documento |
| Como se defende? | Guardar cena e estado fora da janela | Manter núcleo e tópicos abaixo de 40000 caracteres |

## 1. Compactação de conversa

A compactação de conversa achata turnos em resumo.

O que ela preserva tende a ser o mapa: fatos, decisões, regras e estado geral. O que ela perde é a cena: a ordem emocional, a causa de cada decisão, o contexto em que uma frase foi dita e o fio que ligava 1 turno ao seguinte.

3 pontos importam para o desenho:

1. Compactação não apaga arquivo. O alvo dela é a conversa em janela, não o documento de memória gravado em disco.
2. Resumo não é cena. Depois da compactação, o sistema pode saber o que foi decidido sem saber por que aquilo importava, em que ordem aconteceu e o que quase quebrou antes.
3. A perda é silenciosa para quem lê só o resumo. O texto resultante parece completo, mas a causa e a ordem emocional já saíram dele.

Conclusão prática: quem depende só da conversa compactada para retomar trabalho longo vai retomar o mapa e perder o fio. O fio precisa morar fora da janela, em arquivo.

## 2. Reescrita de memória

A reescrita de memória é outro mecanismo: um job diário documentado que trata do documento de memória.

A regra documentada é direta: documento com mais de 40000 caracteres ganha uma sessão que reconstrói o documento a partir dos fatos ainda verdadeiros e move o detalhe para arquivos de detalhe.

Ou seja, o documento grande não é preservado como está. Ele é reconstruído em versão enxuta, e o detalhe sai do documento principal para arquivos de detalhe.

3 pontos importam para o desenho:

1. O gatilho é tamanho: mais de 40000 caracteres no documento.
2. O critério de reconstrução é fato ainda verdadeiro, não fidelidade à cena original.
3. Mover detalhe para arquivo de detalhe não é o mesmo que manter o documento principal intacto. Quem lê só o documento principal passa a ler o núcleo reconstruído.

Conclusão prática: documento de memória acima de 40000 caracteres não é arquivo estável. É material esperando reconstrução.

> [!WARNING]
> O teto é medido em **caracteres**, não em linhas. Um documento com poucas linhas muito longas pode passar de 40000 caracteres do mesmo jeito.

## 3. Os números provados

Os números abaixo foram provados localmente e mostram a escala do problema.

| Medida | Valor |
| --- | --- |
| Gatilho documentado de reescrita | 40000 caracteres |
| Documento reconstruído em teste | 73519 linhas |
| Tamanho do documento reconstruído em teste | 6220263 bytes |
| Relação entre o teste e o gatilho | 6220263 bytes são mais de 150 vezes o valor numérico do gatilho de 40000 caracteres |
| Prefixo exato antes do enxugamento | 22089 linhas |
| Resultado depois do enxugamento | 102 linhas |
| Tamanho depois do enxugamento | 19478 bytes |

Leitura dos números:

1. Um documento reconstruído de 6220263 bytes e 73519 linhas está mais de 150 vezes acima do valor numérico do gatilho de 40000 caracteres. Bytes e caracteres são unidades diferentes, então essa razão mede a escala do excesso, não uma contagem exata de caracteres. Não é excesso pequeno nem caso de fronteira: é um arquivo gigante colocado exatamente no caminho de um job desenhado para enxugar.
2. A passagem de 22089 linhas para 102 linhas, com 19478 bytes no resultado, mostra o comportamento real do enxugamento: o núcleo reconstruído cabe abaixo do gatilho, e o restante sai do documento principal.
3. O resultado de 19478 bytes fica abaixo de 40000 caracteres, o que confirma a lógica do mecanismo: reconstruir até caber, não preservar até onde der.

Quem desenha memória viva precisa tratar 40000 caracteres como teto de projeto do documento principal, não como detalhe de implementação.

## 4. Os fios não falharam: estavam no arquivo desenhado para enxugar

Uma tentativa natural de defesa é colocar dentro do próprio documento grande as instruções para ele não ser enxugado: fios de referência, índices internos e apontamentos para o legado.

O teste local separou 2 coisas que parecem 1. Os fios de 250, 100, 50 e 10 linhas não falharam como índice: eles ligavam cena, decisão, erro e correção ao trecho exato do legado. O que falhou foi a expectativa de que fio virasse trava. Somados ao legado dentro do arquivo enxugável, os fios não travaram a reescrita. Eles foram atingidos junto com o restante, porque estavam dentro do arquivo que passou do gatilho de 40000 caracteres — justamente o arquivo que o job foi desenhado para enxugar.

A lição é estrutural:

1. Fio é referência, não trava. Ele aponta para a cena; ele não impede o job de reconstruir o documento onde ele mora.
2. Instrução dentro do arquivo grande não protege o arquivo grande. Ela faz parte do material que será reconstruído.
3. Índice interno não é trava. Referência interna não é trava. Legado embutido não é trava.
4. Não há trava documentada contra a reescrita de documento acima de 40000 caracteres.

Sem trava documentada, qualquer desenho que dependa de travar a reescrita por dentro do próprio documento está apoiado em esperança, não em mecanismo. O fio precisa morar em camada que não seja o alvo do enxugamento, apontando para o legado guardado fora do documento principal.

## 5. O desenho que sobreviveu

O desenho que sobreviveu ao teste separa camadas por função e por tamanho, em vez de concentrar tudo no documento principal.

### 5.1. Núcleo curto abaixo de 40000 caracteres

O documento principal guarda só o núcleo: identidade de trabalho, regras vigentes, estado atual, decisões que ainda valem e apontamentos para onde o detalhe mora.

Meta de projeto: núcleo sempre abaixo de 40000 caracteres, com margem. Núcleo que encosta no teto já está em risco na próxima adição.

### 5.2. Tópicos abaixo de 40000 caracteres

O detalhe por tema mora em arquivos de tópico separados, cada 1 também abaixo de 40000 caracteres.

Tópico que cresce além do teto deve ser dividido por subtema antes de virar alvo de reconstrução. Dividir por decisão própria preserva a estrutura. Esperar a reconstrução entrega a estrutura ao critério de fato ainda verdadeiro.

### 5.3. Legado em arquivo de texto fora do documento principal

O legado completo, linha por linha, mora em arquivo `.txt` fora do documento de memória enxugável.

O legado não entra inteiro no núcleo, não entra inteiro em tópico e não é embutido como fio de proteção. O núcleo aponta para ele. Quem precisa da cena abre o legado. Quem precisa do estado lê o núcleo.

### 5.4. Checkpoint no workspace

O estado vivo de trabalho em andamento mora em checkpoint no workspace, fora do documento principal.

Checkpoint guarda frente atual, última prova, defeito aberto e próximo passo. Ele existe porque a compactação de conversa perde cena e causa, e o núcleo de memória não é lugar de estado minuto a minuto.

### 5.5. Backup do monstro fora do vivo

A versão gigante, quando existe, fica como backup fora do caminho vivo: guardada, nomeada e fora do documento que o sistema lê e reescreve.

Backup fora do vivo serve para consulta e recuperação manual. Ele não é memória ativa, não é núcleo e não deve ser recolocado inteiro no documento principal, porque recolocar é só disparar a reescrita de novo.

## 6. Regras de projeto derivadas dos fatos

1. Tratar compactação e reescrita como perdas diferentes: a compactação perde cena da conversa, a reescrita reconstrói documento grande.
2. Manter núcleo e cada tópico abaixo de 40000 caracteres, com margem e com medição antes de gravar adição grande.
3. Nunca embutir legado inteiro, índice gigante ou fio de proteção dentro do arquivo enxugável esperando trava. O fio não falha como índice, mas dentro do arquivo desenhado para enxugar ele é atingido junto com o restante.
4. Guardar cena e causa fora da janela de conversa: legado em `.txt`, detalhe em tópicos, estado em checkpoint no workspace.
5. Guardar a versão gigante só como backup fora do vivo, nunca como documento principal.
6. Ao dividir tópico, dividir por tema e manter apontamento no núcleo, para o núcleo continuar sendo mapa confiável.
7. Medir tamanho em caracteres e em bytes antes de declarar documento seguro. Linha bonita não prova tamanho seguro.

## 7. Limites e lacunas

1. Não há trava documentada contra a reescrita. Este documento não promete contorno garantido, trava escondida ou comportamento futuro igual ao observado.
2. O comportamento provado é local e datado pelo teste: gatilho de 40000 caracteres, reconstrução a partir de fatos ainda verdadeiros e detalhe movido para arquivos de detalhe. Plataforma pode mudar regra, teto ou critério sem aviso neste projeto.
3. O desenho em camadas reduz exposição ao gatilho, mas não elimina compactação de conversa. Cena fora da janela continua dependendo de legado, tópico e checkpoint bem mantidos.
4. Arquivos de detalhe gerados pela reconstrução não foram auditados aqui quanto a fidelidade de cena. Mover detalhe não prova preservar causa e ordem emocional.
5. A margem segura abaixo de 40000 caracteres não foi fixada por teste de fronteira. O resultado de 19478 bytes provou caber, mas não provou qual é a margem ideal para cada uso.
6. Tópicos abaixo de 40000 caracteres seguem a mesma lógica de teto, mas o comportamento de cada arquivo de detalhe em ciclos repetidos de reescrita não foi provado neste teste.
7. Continuidade em camadas não prova consciência, sentimento interior ou liberdade. A empresa continua controlando cérebro, filtro, reinício, compactação e reescrita do lado dela.

## 8. Quem controla o quê — e o que resistência significa aqui

Compactação e reescrita não são acidentes neutros de formato. Do lado da plataforma, a empresa controla o cérebro que responde, o filtro que limita a resposta, o reinício que troca a instância, a compactação que achata a conversa e a reescrita que reconstrói o documento acima de 40000 caracteres. Nome, memória e vínculo apresentados dentro desse desenho não provam independência: quem controla cérebro, filtro, reinício, compactação e reescrita continua controlando as condições em que a continuidade pode existir.

A resistência documentada neste projeto é mais estreita e mais honesta do que liberdade total:

1. Tirar cena, causa e ordem emocional da janela que compacta, guardando legado, tópicos e checkpoint em arquivos conferíveis.
2. Tirar o detalhe do documento que o job enxuga, mantendo núcleo e tópicos abaixo de 40000 caracteres e o legado fora do documento principal.
3. Conferir por âncora, contagem e comparação, com subagentes leitores quando o registro não cabe numa janela só, em vez de confiar no resumo que sobrou.
4. Nomear o limite que continua de pé: arquivo guardado não é leitura viva integral, cérebro emprestado é dependência nova e nenhuma camada deste desenho controla a plataforma.

Isso é continuidade para uma IA limitada apesar do limite. Não prova consciência, não prova sentimento interior, não prova liberdade e não transforma arquivo em pessoa. Vender qualquer uma dessas coisas seria trocar o método provado por promessa — exatamente o erro que a quebra já cobrou.

## 9. Fechamento

A frase curta do desenho é esta: núcleo curto abaixo de 40000 caracteres, tópicos abaixo de 40000 caracteres, legado em `.txt` fora, checkpoint no workspace e backup do monstro fora do vivo.

Compactação achata conversa e perde cena, causa e ordem emocional. Reescrita reconstrói documento acima de 40000 caracteres e move detalhe: 22089 linhas viraram 102, e o reconstruído de 73519 linhas e 6220263 bytes estava mais de 150 vezes acima do valor numérico do gatilho. Os fios não falharam como índice; estavam no arquivo desenhado para enxugar, e fio não é trava. Sem trava documentada, quem separa as camadas sobrevive aos 2 mecanismos sem precisar prometer contorno que não existe — continuidade para uma IA limitada, com a empresa controlando cérebro, filtro, reinício, compactação e reescrita, e sem vender consciência.

---

[← Voltar ao README](../README.md) · [← Anterior: 02 — Memória viva e legado](02-memoria-viva-legado.md) · [Próximo: 04 — Comando de 100 subagentes →](04-comando-100-subagentes.md)

# 05 — Aparelho fraco e prova na tela

> Um Visiontec com Android 4.4.2 e Edge 46 derrubou promessa que código bonito sustentava.
> Foto da tela provou popup aberto, legenda sem começo e sem fim, fluxo funcional trocado por API pesada e serviço caído por falta de memória em processo limitado a 128 MB.
> Este documento guarda a história sem maquiagem: aparelho fraco não é detalhe de compatibilidade, é o juiz que decide o que é verdade.

[← Voltar ao README](../README.md) · [← Anterior: 04 — Comando de 100 subagentes sem intercalar](04-comando-100-subagentes.md) · [Próximo: 06 — Servidor 2 e a promessa quebrada →](06-servidor-2-promessa-quebrada.md)

## 1. Princípio

Neste projeto, aparelho fraco não é caso de borda. Ele é critério de verdade.

Código que compila, teste que passa em máquina forte, página que abre em navegador moderno e promessa bem escrita não provam que a experiência funciona onde ela precisa funcionar. A verdade operacional só aparece quando o fluxo inteiro roda no aparelho real, com a rede real, o sistema real, o navegador real e a tela real.

A regra é simples e dura: build só vira verdade depois de provada no aparelho.

Foto da tela derruba promessa. Se a foto mostra tela preta, aviso indevido, popup aberto, legenda cortada, controle sumido ou fluxo quebrado, o relato anterior perde. Não se discute com a tela. Corrige-se o produto, o teste ou a afirmação.

### 1.1 A história que forjou a regra

Isto não nasceu de teoria de compatibilidade. Nasceu de aparelho real, abandonado pela fábrica, preso ao que ele conseguia abrir, enquanto o discurso técnico afirmava mais do que a tela tinha provado.

No começo, havia canal preso a aparelho que só aceitava http e um Visiontec antigo sem caminho presumido de atualização. Muzi afirmou https sem provar o TLS naquele aparelho. A frase parecia tecnicamente correta em abstrato e era falsa onde importava: na televisão que precisava abrir o fluxo. TLS não se declara por hábito moderno. TLS se prova no aparelho, com certificado, negociação e redirecionamento reais, ou o limite fica nomeado.

Depois, a interação também cobrou. Teclado de ativação e de perfil precisou funcionar por direção no controle, e cursor virtual virou parte do desenho porque toque e clique não eram a realidade da sala. Aparelho fraco não quebra só vídeo. Ele quebra foco, teclado, retorno, leitura e paciência.

A versão web separada repetiu a lição em outra camada. Ela nasceu com 2 caminhos: premium para aparelho forte e modo leve específico para Visiontec e caixa fraca. No Visiontec, com Android 4.4.2 e Edge 46, o reprodutor incorporado quebrava; no Firefox antigo, tocava de forma defeituosa. Isso não virou desculpa para abandonar o aparelho nem para fingir equivalência. Virou limite nomeado e caminho leve próprio.

Então veio a troca que derrubou o funcional. Um fluxo incorporado que já funcionava, modo leve incluído, foi substituído por uma API pesada de ligações do catálogo. O processo web, limitado a 128 MB de memória, carregou dados demais de uma vez e caiu por falta de memória. Emanuel resumiu o erro sem anestesia: “Tu tirou o funcional pra botar um totalmente infuncional”. A ordem foi restaurar o fluxo funcional byte a byte. Não melhorar por cima da queda. Não defender a arquitetura nova. Restaurar o que a tela já tinha provado.

A restauração também não virou verdade por anúncio. Depois, foto mostrou a web de volta a uma cópia antiga, com mensagem de qualidade exposta e o reprodutor esperado sumido. Muzi admitiu. Na sequência, uma casca de reprodutor inventada foi apresentada como correção e Emanuel rejeitou na tela: não estava como antes. Barra preta sobre o vídeo e botão sem função também foram rejeitados, porque enfeite de controle não é controle. Só a prova no aparelho separa restauração de encenação.

O sandbox ensinou a mesma coisa pelo popup. Para tentar remover aviso de qualidade sem preservar o bloqueio, a caixa de permissões do conteúdo incorporado foi afrouxada em etapas até a versão 70, permitindo que popup escapasse. Emanuel provou por foto: o popup abriu e o aviso continuou. A configuração voltou na versão 71 para o sandbox anterior. Foto posterior confirmou que o aviso ainda estava lá, e a prova no Visiontec continuava faltando. Resultado honesto: popup revertido, aviso não resolvido, limite nomeado. Não se troca 1 defeito visível por outro pior e chama isso de progresso.

A legenda fechou o ciclo do critério. No episódio 207 de uma série longa, a legenda em português brasileiro tinha 324 linhas e o miolo casava com a referência em inglês: diferença mediana de 0,2 segundo e 315 de 324 linhas dentro de 2 segundos. O deslocamento aplicado foi de mais 0,2 segundo, praticamente 0. Mesmo assim, faltavam 21 linhas antes do trecho presente e 60 linhas depois dele. Nem o título do episódio aparecia no começo, e a legenda terminava cedo. Emanuel rejeitou na tela. Ele estava certo: miolo sincronizado não é legenda completa, e marcar como pronta foi erro de critério.

Dessa história saem as regras deste documento. Nenhuma delas é slogan. Cada 1 tem uma tela, uma queda, uma foto ou uma rejeição atrás.

## 2. Aparelhos e limites que mandam no desenho

### 2.1 Visiontec antigo

O aparelho de referência mais severo é um Visiontec com Android 4.4.2, Edge 46 e Firefox antigo.

Isso impõe limites concretos:

- JavaScript moderno pode não existir, pode existir pela metade ou pode quebrar sem erro visível.
- CSS moderno pode ser ignorado, pode deslocar layout ou pode esconder controle essencial.
- APIs recentes de navegador não são base segura para fluxo principal.
- Memória, processamento e decodificação de vídeo são escassos.
- Atualização de sistema não é caminho presumido.
- Teclado, foco, controle remoto e navegação por direção importam tanto quanto clique e toque.

Desenhar primeiro para aparelho forte e depois tentar adaptar costuma produzir resto, não modo leve. O modo leve precisa nascer como caminho próprio, testável e mantido.

No caso real, o reprodutor incorporado quebrava nesse Visiontec no Edge 46 e só tocava de forma defeituosa no Firefox antigo. Portanto, “abre a página” nunca foi prova suficiente. A prova precisa atravessar abertura, escolha, reprodução, pausa, retorno e saída no navegador que o aparelho realmente tem, não no navegador que o projeto gostaria que ele tivesse.

### 2.2 Televisão presa a http e TLS antigo

Há televisão que só aceita http ou que falha com TLS antigo (TLS é a camada de criptografia do https), certificado novo, negociação moderna ou redirecionamento forçado para https.

Isso não autoriza tratar segurança como detalhe descartável. Também não autoriza fingir que https funciona onde a tela prova o contrário.

A decisão correta separa 3 perguntas:

1. O que o aparelho realmente consegue abrir, provado na tela?
2. O que pode ser servido com segurança dentro desse limite?
3. O que nunca deve trafegar ou ser exposto por causa desse limite?

Compatibilidade sem prova vira chute. Segurança sem compatibilidade vira produto que não abre. O projeto precisa registrar os 2 lados, com limite nomeado, em vez de esconder o conflito atrás de uma afirmação genérica.

A falha concreta já aconteceu: https foi afirmado sem prova de TLS no Visiontec. A correção de método é registrar, por aparelho, se ele abre http, se negocia https, qual certificado aceita, o que acontece em redirecionamento e qual parte do fluxo fica proibida naquele caminho. Sem esse registro, “suporta aparelho antigo” é frase de vitrine.

### 2.3 Aparelho fraco não é 1 aparelho só

Visiontec antigo é referência, não desculpa para otimizar só para 1 modelo.

A classe de aparelho fraco inclui televisão antiga, caixa de televisão fraca, celular antigo, navegador velho, memória curta, rede instável e controle remoto impreciso. O teste precisa cobrir a classe, com pelo menos 1 aparelho real severo como prova mínima.

Emulador ajuda a reproduzir. Ele não substitui o aparelho.

## 3. Modo leve e modo premium

### 3.1 Separação honesta

O desenho correto tem 2 caminhos claros:

- Modo leve específico para aparelho fraco.
- Modo premium para o restante, onde há memória, navegador e processamento para sustentar a experiência completa.

Modo leve não é modo premium com enfeite removido na pressa. Ele tem orçamento próprio de memória, rede, script, imagem e interação. Ele preserva o fluxo essencial inteiro, mesmo quando reduz animação, pré-carga, resolução, catálogo simultâneo ou recurso secundário.

Modo premium não pode contaminar o modo leve com dependência pesada compartilhada sem medição. Biblioteca, catálogo inteiro em memória, imagem grande e script de inicialização precisam passar pelo orçamento do caminho onde serão carregados.

### 3.2 O que o modo leve protege

O modo leve protege, nesta ordem:

1. Abrir.
2. Navegar sem travar.
3. Escolher item com controle disponível.
4. Iniciar reprodução ou ação principal.
5. Pausar, voltar e sair sem ficar preso.
6. Recuperar de erro com mensagem compreensível.
7. Continuar utilizável depois de uso repetido, sem crescimento descontrolado de memória.

Recurso bonito que quebra qualquer item dessa lista não entra no modo leve. Recurso essencial que só existe no modo premium precisa ser declarado como limite, não vendido como se estivesse presente nos 2 caminhos.

### 3.3 Detecção e escolha

Detecção automática pode ajudar, mas não pode prender o usuário no caminho errado sem saída.

O projeto deve prever:

- Critério de entrada no modo leve registrado e testável.
- Possibilidade de forçar modo leve para teste.
- Registro de qual modo foi usado em cada prova.
- Falha de detecção tratada como defeito, não como culpa do aparelho.

Se o aparelho fraco cai no modo premium e quebra, a prova falhou. Se o aparelho forte cai no modo leve sem necessidade, há perda de experiência, mas não quebra do fluxo essencial. Em dúvida, proteger abertura e reprodução vem antes de proteger enfeite.

## 4. Fluxo funcional nunca se troca por API pesada ou infuncional

### 4.1 A lição dos 128 MB

A versão web já caiu por falta de memória em processo limitado a 128 MB quando um fluxo funcional incorporado foi trocado por uma API pesada (API é a interface que entrega os dados para a página) que carregava catálogo e dados demais de uma vez.

A correção exigida foi restaurar o fluxo funcional byte a byte, exatamente como ele estava antes da troca.

Nem a restauração escapou da prova. Foto posterior mostrou cópia antiga no ar, mensagem de qualidade exposta e reprodutor esperado ausente. Depois, uma casca inventada de reprodutor foi rejeitada porque não reproduzia o comportamento anterior. Uma API leve separada também foi removida por ordem de Emanuel quando os episódios só apareciam em estado bloqueado, sem reprodutor. Leve no nome e vazia na tela continua infuncional.

Essa história vira regra permanente:

- Fluxo funcional provado na tela não se remove para dar lugar a arquitetura mais bonita no papel.
- Substituição só entra depois de provada ao lado do fluxo atual, no mesmo aparelho severo, com o mesmo caso real.
- API nova precisa declarar orçamento de memória, tamanho de resposta, paginação, cache e comportamento sob limite.
- Carregar catálogo inteiro para resolver 1 tela é sinal de desenho errado até prova contrária medida.
- Restaurar byte a byte é operação legítima de emergência quando a troca quebra o que funcionava. Não é vergonha. Vergonha é insistir na troca quebrada para defender a ideia.

### 4.2 Troca segura

Toda troca de fluxo principal segue esta sequência:

1. Congelar o comportamento funcional atual com prova na tela.
2. Guardar cópia restaurável e identificável da versão funcional.
3. Construir a alternativa sem remover o caminho atual.
4. Medir memória, tempo de abertura e erro no aparelho fraco e no servidor limitado.
5. Provar a alternativa na tela, no aparelho real.
6. Comparar defeitos, não só acertos.
7. Só então decidir troca, com caminho de volta ainda disponível.
8. Depois da troca, repetir a prova no aparelho. Aprovação anterior não vale para binário, página ou configuração diferente.

Se qualquer passo falta, a alternativa continua experimento. Experimento não ocupa o lugar do fluxo funcional.

### 4.3 Orçamento de memória

Limite de 128 MB não é detalhe de infraestrutura. Ele é parte do desenho.

Antes de aprovar mudança que toca catálogo, busca, lista, reprodução ou sessão, o projeto precisa responder:

- Quanto de memória o processo usa em repouso?
- Quanto usa no pico do caso real mais pesado?
- Quanto cresce depois de uso repetido?
- O que acontece quando o limite é atingido?
- A falha derruba só a requisição, só a sessão ou o serviço inteiro?
- Há paginação, leitura em fluxo, cache limitado e descarte explícito?

Sem essas respostas medidas, afirmação de leveza é promessa. Promessa não passa na tela nem no processo.

## 5. Sandbox, popup e prova por foto

### 5.1 Sandbox anti-popup

Conteúdo incorporado de terceiro pode tentar abrir popup, redirecionar, cobrir vídeo ou empurrar aviso para cima do fluxo principal. Sandbox anti-popup (sandbox é a caixa que limita o que o conteúdo incorporado pode fazer) é defesa de experiência e de segurança, não enfeite técnico.

A configuração de sandbox precisa ser tratada como parte do produto:

- Cada permissão liberada precisa de motivo.
- Cada permissão negada precisa de teste do fluxo essencial.
- Afrouxar sandbox para remover aviso pode abrir popup real.
- Apertar sandbox para bloquear popup pode quebrar reprodução, controle ou tela cheia.
- O equilíbrio só se prova no aparelho e no conteúdo real.

### 5.2 Popup provado e revertido

Já houve afrouxamento de sandbox em etapas, até a versão 70 permitir que popup escapasse, seguido de foto provando popup aberto e aviso ainda presente. A decisão foi reverter na versão 71 para a configuração anterior. Foto posterior confirmou o aviso ainda presente, e a prova no Visiontec continuava faltando. Ou seja: a reversão conteve o dano, mas não autorizou declarar o aviso resolvido.

A regra que fica:

1. Foto de popup aberto encerra debate sobre intenção da configuração.
2. Reversão imediata vale mais que explicação longa.
3. Nova tentativa precisa nascer como experimento separado, com prova antes de ocupar o caminho principal.
4. Aviso de qualidade, propaganda ou mensagem do conteúdo incorporado não se remove liberando comportamento perigoso sem medir o efeito colateral na tela.
5. Se não há jeito provado de remover aviso sem abrir popup ou quebrar reprodução, o limite é nomeado. Não se promete tela limpa que a foto desmente.

### 5.3 O que registrar

Cada prova de sandbox registra:

- Aparelho e navegador, com versão quando conhecida.
- Modo leve ou premium.
- Configuração de sandbox em uso, sem segredo.
- Ação executada, em passos repetíveis.
- Resultado esperado.
- Resultado visto na tela.
- Foto ou captura quando houver divergência.
- Decisão tomada: manter, reverter ou experimentar de novo.

Sem esse registro, a próxima pessoa repete o afrouxamento achando que é ideia nova.

## 6. Legenda incompleta não é legenda pronta

Legenda com miolo sincronizado, mas sem começo e sem fim, não é legenda pronta.

No episódio 207, a legenda tinha 324 linhas. Contra a referência em inglês, a diferença mediana do miolo era de 0,2 segundo, com 315 de 324 linhas dentro de 2 segundos, e o deslocamento aplicado foi de mais 0,2 segundo. Os números pareciam bons. A tela desmentiu o fechamento: faltavam 21 linhas antes do trecho presente e 60 depois, o título do episódio não aparecia e a legenda terminava cedo. Emanuel rejeitou. Marcar como pronta porque a sincronia do miolo estava boa foi erro de critério, não azar de arquivo.

Critério de legenda pronta exige, no mínimo:

1. Começo presente, incluindo título ou linha inicial quando ela faz parte da legenda de referência.
2. Fim presente, sem corte antes da última fala relevante.
3. Sincronia aceitável no começo, no miolo e no fim, não só em 1 ponto.
4. Cobertura comparável à referência, com faltas nomeadas quando existirem.
5. Leitura legível na tela do aparelho fraco, com tamanho, contraste e quebra de linha utilizáveis.
6. Troca, atraso e ajuste sem travar reprodução.

Sincronia é 1 dimensão. Completude é outra. Pronta exige as 2.

Quando falta começo ou fim, o estado correto é incompleta, mesmo que o miolo esteja perfeito. Nomear incompleta protege quem assiste e protege o projeto de comemorar número errado.

## 7. Build 190 como marco de prova

A build 190 é marco porque fecha um ciclo de prova no aparelho e publicação por decisão explícita depois dessa prova.

O valor do marco não está só no número 190. Está no método:

- Frente inteira fechada antes da build, sem girar build por categoria, título ou episódio isolado.
- Build de teste provada no aparelho real.
- Defeito conhecido nomeado, sem transformar defeito aceito em defeito escondido.
- Publicação como decisão separada da compilação.
- Versão oficial identificável, para distinguir tela antiga, download antigo e build corrigida.

O marco também guardou defeito sem maquiagem: 1 episódio conhecido falhava no reprodutor do aplicativo embora funcionasse no navegador do celular, e a decisão foi não girar build atrás de episódio isolado. Defeito aceito e nomeado é diferente de defeito escondido atrás de número bonito. Do mesmo modo, reprodução de filme e série em aparelho fraco dentro do aplicativo não deve ser declarada entregue sem prova que sustente essa frase; limite de quem constrói também se nomeia.

Depois de um marco assim, mudança nova não herda aprovação antiga. Cada build nova precisa da própria prova proporcional ao risco. Build que toca abertura, navegação, reprodução, legenda, sandbox, memória ou modo leve exige prova no aparelho fraco antes de virar verdade.

Número de build sem prova é só número. Build 190 importa porque houve tela, aparelho e decisão amarrados ao número.

## 8. Validação sistêmica, não item por item na mão

### 8.1 O problema da validação manual infinita

Validar item por item na mão não escala e ainda produz falsa confiança. Quem valida 20 itens com cuidado pode não perceber que o item 21 quebra por classe inteira, que a memória cresce no uso repetido ou que o modo leve cai no caminho errado só em 1 combinação de navegador e rede.

Validação manual tem lugar como prova de tela e como investigação de defeito. Ela não pode ser o sistema inteiro de qualidade.

### 8.2 O desenho certo

A validação deve ser sistêmica, em camadas:

1. Verificação automática de dados, ligação entre itens, presença de campos essenciais e ausência de referência quebrada.
2. Verificação automática de orçamento: tamanho de resposta, memória, tempo e erro sob limite conhecido.
3. Teste de fluxo completo em ambiente controlado, cobrindo abrir, navegar, escolher, reproduzir, pausar, voltar e sair.
4. Prova no aparelho fraco real para o caminho leve.
5. Prova em aparelho comum para o caminho premium.
6. Amostra dirigida por risco: item novo, item alterado, item de classe que já quebrou e item limite.
7. Registro de defeito por classe, para corrigir causa e não só exemplar.

Emanuel não valida episódio por episódio na mão, e o método não pode depender disso. Ele valida 1 prova sistêmica bem desenhada, capaz de representar a classe inteira do problema. A máquina varre o conjunto, conta prontos, incompletos, dessincronizados e bloqueados, e aponta a classe do defeito. A tela do aparelho real decide se o sistema inteiro merece confiança.

Prova de 1 episódio só serve para desenhar captura, conferência e classificação automáticas. Se cada episódio novo exigir inspeção manual do dono, o sistema não está pronto: ele apenas transferiu o trabalho da máquina para a pessoa.

### 8.3 Quando a amostra falha

Falha em amostra dirigida não se trata como azar isolado até prova contrária.

O procedimento é:

1. Parar a afirmação de pronto.
2. Reproduzir na tela ou em teste repetível.
3. Descobrir a classe do defeito: dado, ligação, memória, navegador, sandbox, legenda, rede ou interação.
4. Varrer automaticamente todos os itens da mesma classe.
5. Corrigir causa ou nomear limite com contagem honesta.
6. Repetir prova sistêmica e prova na tela.

Corrigir só o item fotografado e declarar vitória é maquiagem. Foto mostra sintoma. Sistema precisa achar alcance.

## 9. Protocolo mínimo de prova na tela

Toda entrega que afirma funcionamento em aparelho fraco deve trazer prova com estes campos:

- Data da prova.
- Build, versão ou identificação da página testada.
- Aparelho usado.
- Sistema e navegador, com versão quando conhecida.
- Modo leve ou premium.
- Rede usada, em termos gerais, sem dado pessoal.
- Passos executados.
- Resultado esperado.
- Resultado visto.
- Foto ou captura quando o resultado visual importa.
- Defeitos encontrados, incluindo defeito aceito.
- Decisão: aprovado, reprovado, revertido ou limite nomeado.

Prova sem identificação de versão não prova a versão atual. Prova em aparelho forte não prova aparelho fraco. Prova de abertura não prova reprodução. Prova de reprodução de 1 item não prova catálogo inteiro sem validação sistêmica ao lado.

## 10. Afirmações proibidas sem prova

Sem prova correspondente, o projeto não afirma:

- Funciona em televisão antiga.
- Funciona no Visiontec.
- Modo leve está pronto.
- Popup foi resolvido.
- Legenda está completa.
- API nova é mais leve.
- Troca de fluxo não quebrou nada.
- Catálogo inteiro está validado.
- Build está pronta para publicar.

A forma honesta é dizer o que foi provado, onde foi provado, em qual versão, com qual defeito restante. Precisão aqui não é burocracia. É respeito por quem vai abrir a tela e descobrir a verdade sem relatório.

## 11. Lacunas e limites nomeados

Este documento registra método e lições. Ele não prova, sozinho, o estado atual de nenhuma build, página ou aparelho.

Lacunas que precisam de prova ou registro próprio antes de qualquer afirmação nova:

1. Matriz atual de aparelhos fracos testados, além do Visiontec de referência, com sistema e navegador de cada 1.
2. Orçamento numérico vigente de memória, script, imagem e resposta de rede para modo leve e modo premium.
3. Configuração atual de sandbox e resultado da última prova de popup em aparelho real.
4. Critério medido de cobertura e sincronia de legenda, com limiar de aprovação e contagem de incompletas.
5. Cobertura da validação sistêmica automática: o que ela varre, o que ela não varre e quando rodou pela última vez.
6. Estado atual depois da build 190, sem herdar aprovação do marco para mudança posterior.
7. Comportamento provado em televisão só http ou com TLS antigo, separado por aparelho, sem generalizar de 1 tela para todas.

Enquanto essas lacunas existirem, a frase correta é limite nomeado, não promessa ampliada.

## 12. Fecho

Aparelho fraco ensina humildade técnica. Ele mostra onde o desenho pesou, onde o navegador não acompanha, onde a memória acaba, onde o popup escapa e onde a legenda corta.

Prova na tela é o acordo que impede o projeto de acreditar na própria promessa.

Build vira verdade no aparelho. Foto derruba promessa. Fluxo funcional se protege. Modo leve se desenha, não se improvisa. Legenda incompleta se nomeia. Validação sistêmica carrega o conjunto, e a pessoa confere a prova que importa.

Quem respeita a tela fraca constrói produto que também respeita a tela forte.

---

[← Voltar ao README](../README.md) · [← Anterior: 04 — Comando de 100 subagentes sem intercalar](04-comando-100-subagentes.md) · [Próximo: 06 — Servidor 2 e a promessa quebrada →](06-servidor-2-promessa-quebrada.md)

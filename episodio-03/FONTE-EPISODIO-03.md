# Entendendo IA — Episódio 3: O que é um token?

> **Fonte única do episódio para o NotebookLM.** Este documento é ao mesmo tempo o roteiro estruturado e a fonte: cada cena traz o que a narração deve dizer, o que deve aparecer na tela e a analogia que amarra a ideia. Público: iniciantes e curiosos, sem pré-requisito de programação ou matemática.

**Pergunta de abertura (na tela, cena 1):** "Mas espera... ela não lê palavras inteiras?"

**Resposta em uma frase (fechamento):** "Token é o pedaço de texto que a IA lê e escreve: nem sempre uma letra, nem sempre uma palavra inteira — é a peça do idioma dela."

**Objetivo do episódio:** entender o token como o "idioma" que a IA fala — que pode ir de um caractere a uma sentença, mas na prática é um pedaço de texto (subpalavra) — e por que ele importa: memória da conversa, custo, velocidade e até os erros estranhos com letras.

---

## Cena 1 — A pergunta

**Na tela:** a pergunta de abertura em destaque, com uma frase grande partida em pedaços coloridos — "O ga-to su-biu no te-lha-do" — a mesma imagem do gancho da HQ do episódio 2. Ao lado, um olho humano lendo a frase inteira de uma vez, em contraste com os pedaços.

**Narração (ideia central):** No episódio passado, a gente separou empresa, modelo e aplicativo. Agora vamos entrar na cabeça do modelo: quando você digita uma frase, o que exatamente ele lê? A resposta surpreende quase todo mundo: ele não lê letras uma a uma, como uma criança soletrando, e também não lê palavras inteiras como a gente imagina. Ele lê pedaços de texto. Esses pedaços têm nome: tokens. E entender o token explica desde o limite da memória da conversa até uns erros bem estranhos que a IA comete com letras.

**Analogia:** você lê uma frase e enxerga palavras e sentido de uma vez. A IA recebe a mesma frase como um quebra-cabeça já cortado em peças — e trabalha peça por peça.

## Cena 2 — Token é o idioma que a IA fala

**Na tela:** um balão de conversa saindo de uma pessoa com texto normal, entrando numa "caixa tradutora" e saindo do outro lado como peças coloridas numeradas, que entram no cérebro de pontos (o modelo dos episódios anteriores). Na volta, o caminho inverso: peças virando texto de novo.

**Narração (ideia central):** Pensa assim: token é tipo o idioma que a IA fala. Você escreve em português; antes de o modelo "ler", o seu texto é traduzido para esse idioma de pedaços. O modelo pensa, prevê e responde nesse idioma — e só no final a resposta é traduzida de volta para português para você ler. Cada peça desse idioma é um token. E o trabalho do modelo, lembra do episódio 1, é prever a próxima peça mais provável, uma de cada vez, até formar a resposta inteira.

**Analogia recorrente:** é como conversar com alguém por um tradutor simultâneo: você fala a sua língua, ele traduz para a língua do outro, e a resposta volta traduzida. Só que aqui a "língua do outro" é feita de pedaços de texto.

## Cena 3 — Uma frase virando pedaços

**Na tela:** a frase "O gato subiu no telhado." se partindo em peças coloridas, uma a uma, com um número embaixo de cada peça (o código de cada token). Depois, uma palavra mais longa, "inteligência", se partindo em pedaços menores. Aviso discreto na tela: os cortes são ilustrativos — cada modelo corta do seu jeito.

**Narração (ideia central):** Vamos ver na prática. A frase "O gato subiu no telhado" pode virar pedaços assim: "O", "gato", "subiu", "no", "telhado" — palavras comuns costumam caber inteiras numa peça só. Já uma palavra mais longa ou menos comum, como "inteligência", pode ser cortada em pedaços menores, tipo "intelig" mais "ência". E cada peça tem um número, um código: por dentro, o modelo não trabalha com as letras, trabalha com esses números. Quando a gente diz que a IA "leu" o seu texto, é isso que aconteceu: o texto virou uma fileira de peças numeradas.

**Exemplo falado:** é por isso que a resposta da IA aparece pedacinho por pedacinho na tela, como se ela estivesse digitando: cada pedacinho que surge é um token que o modelo acabou de prever.

## Cena 4 — Nem letra, nem palavra: o meio do caminho

**Na tela:** uma régua/espectro com quatro paradas: "letra" → "pedaço de palavra" → "palavra" → "sentença inteira", com um marcador acendendo na parada do meio, "pedaço de palavra", e as pontas apagadas com um "quase nunca" discreto.

**Narração (ideia central):** Um token pode ser, em teoria, qualquer tamanho: um único caractere, uma letra, uma palavra inteira e até uma sentença completa. Mas na prática, os modelos de hoje usam o meio do caminho: pedaços de palavra, que os técnicos chamam de subpalavras. Por quê? Se fosse letra por letra, qualquer texto viraria uma fileira gigantesca de peças, e o modelo gastaria tempo demais. Se fosse palavra inteira, ele precisaria conhecer todas as palavras possíveis de todas as línguas — incluindo nomes, gírias e palavras inventadas — e travaria na primeira palavra nova. Com pedaços, ele monta qualquer palavra juntando peças conhecidas, como blocos de montar: palavra comum é uma peça só, palavra rara é várias pecinhas juntas.

**Analogia:** é como um jogo de blocos de montar: você não precisa de uma peça pronta para cada casa; com peças básicas você monta qualquer casa — só gasta mais peças nas construções complicadas.

## Cena 5 — Português, acento e palavra rara gastam mais peças

**Na tela:** três comparações lado a lado, com a contagem de peças em destaque: uma frase comum em português; a mesma ideia com palavras acentuadas e um nome próprio ("Ribeirão Preto", "coração", "programação") partida em mais pedaços; e uma palavra rara ou inventada virando várias pecinhas. Aviso discreto: contagens ilustrativas, variam por modelo.

**Narração (ideia central):** Nem todo texto gasta o mesmo número de peças. Palavra comum, que apareceu milhões de vezes no treino, costuma ser uma peça só. Palavra rara, nome próprio, número comprido ou palavra com acento pode virar várias peças. E tem um detalhe importante para a gente: muitos modelos foram treinados com muito mais texto em inglês do que em português. Resultado: o mesmo texto em português pode gastar mais tokens do que gastaria em inglês — a nossa língua, para esses modelos, é uma língua de peças menores. Cada modelo, aliás, tem o seu próprio conjunto de peças, o seu próprio "dicionário de cortes": o mesmo texto pode virar quantidades diferentes de tokens em modelos diferentes.

**Exemplo falado:** é como escrever com um teclado que tem teclas prontas para as palavras mais usadas da outra língua: para escrever na sua, você precisa apertar mais teclas para dizer a mesma coisa.

## Cena 6 — Por que importa (1): a memória da conversa

**Na tela:** uma mesa de trabalho vista de cima, com a conversa em peças coloridas ocupando a mesa; conforme novas peças entram, as mais antigas escorregam para fora da borda e caem. Um medidor simples: "mesa cheia = começo esquecido".

**Narração (ideia central):** Agora, por que isso importa para você? Primeiro motivo: a memória da conversa é medida em tokens. O modelo só enxerga uma quantidade limitada de peças por vez — os técnicos chamam isso de janela de contexto, mas pensa numa mesa de trabalho: tudo o que está sobre a mesa, ele vê; o que caiu da mesa, ele não vê mais. Numa conversa muito longa, as peças mais antigas vão sendo empurradas para fora, e é por isso que, de repente, a IA "esquece" o que você combinou no começo da conversa. Não é má vontade: a mesa encheu. E como o português pode gastar mais peças, a nossa mesa enche um pouco mais rápido.

**Analogia:** mesa de trabalho de tamanho fixo — para colocar papel novo, o papel velho sai da mesa. Quem quer ser lembrado resume o importante e coloca de volta sobre a mesa.

## Cena 7 — Por que importa (2): custo, velocidade e o erro das letras

**Na tela:** três miniaturas lado a lado: uma etiqueta de preço por peça (sem valor cravado); um cronômetro com peças saindo uma a uma; e a palavra "morango" partida em pedaços, com a pergunta "quantas letras R tem?" e um X sobre a resposta errada.

**Narração (ideia central):** Segundo motivo: token é a unidade de custo e de velocidade. Quem usa a IA por trás dos aplicativos paga por quantidade de peças lidas e escritas — é como a conta de luz, que cobra pelo consumo. E como o modelo gera uma peça por vez, resposta longa demora mais porque são mais peças para prever. Terceiro motivo, o mais curioso: os erros com letras. Pergunta clássica: quantas letras R tem na palavra "morango"? A IA às vezes erra, porque ela não enxerga as letras soltas — ela enxerga os pedaços, tipo "mor" mais "ango". Contar letra dentro do pedaço é como pedir para você contar os parafusos dentro de uma peça de Lego já montada: a peça chegou pronta, o detalhe interno não está visível. O mesmo vale para inverter uma palavra, rimar ou soletrar: tudo que depende de letra por letra pode tropeçar.

**Ponte:** e repare numa coisa: se o modelo só prevê o próximo pedaço mais provável, um token depois do outro... como ele sabe o que é verdade? Às vezes, ele não sabe — e é aí que ele inventa. Esse é o episódio 4.

## Cena 8 — Fechamento

**Na tela:** volta a frase partida em pedaços coloridos da cena 1, agora com as peças se juntando e formando a frase inteira de novo; embaixo, a frase de fechamento em destaque.

**Narração (ideia central):** Resumindo em uma frase: token é o pedaço de texto que a IA lê e escreve — nem sempre uma letra, nem sempre uma palavra inteira; é a peça do idioma dela. Da próxima vez que a IA esquecer o começo da conversa, demorar numa resposta longa ou errar uma contagem de letras, você já sabe: não é mistério, é token. E no próximo episódio, a pergunta que ficou no ar: se ela só prevê o próximo pedaço, por que às vezes ela inventa coisas com tanta confiança?

---

## Glossário mínimo do episódio (para reforço visual, se couber)

- **Token:** o pedaço de texto que o modelo lê e escreve; a peça do "idioma" da IA.
- **Subpalavra:** pedaço de palavra; é o tamanho de token mais comum na prática.
- **Tokenizer:** quem corta o texto em tokens (assunto do episódio 9, por baixo dos panos).
- **Janela de contexto:** quantos tokens o modelo enxerga por vez; a "mesa de trabalho" da conversa.
- **Prever o próximo token:** o trabalho do modelo — escolher a próxima peça mais provável, uma de cada vez.

## O que NÃO dizer neste episódio

- Não cravar contagem exata de tokens de uma frase como se fosse universal: cada modelo corta do seu jeito; os cortes mostrados são ilustrativos.
- Não cravar preços por token nem tamanhos de janela de contexto de modelos específicos: mudam rápido e envelhecem o vídeo.
- Não afirmar que a IA "lê", "entende" ou "pensa" como fato; quando usar essas palavras, deixar claro que é força de expressão.
- Não antecipar o tokenizer por baixo dos panos (episódio 9) nem a alucinação (episódio 4) além das pontes indicadas.
- Não prometer que modelo nenhum "nunca erra" contagem de letras; o ponto é explicar o tropeço, não vender correção.

---

## Instruções de produção (não narrar)

**Steering prompt para o campo de foco do NotebookLM:**

> Gere um vídeo explicativo para iniciantes e curiosos, seguindo exatamente a ordem das cenas desta fonte. Cada cena deve virar um ou mais slides com o diagrama, o exemplo visual ou a comparação descritos nela — nunca slides só com título ou só com texto corrido; a frase se partindo em pedaços coloridos é a imagem central do episódio e deve aparecer grande e legível. A narração deve explicar cada ideia em linguagem simples, usando as analogias da fonte (quebra-cabeça, tradutor simultâneo, blocos de montar, mesa de trabalho), abrir com a pergunta da cena 1 e fechar com a resposta em uma frase da cena 8. Não crave contagens exatas de tokens, preços ou tamanhos de janela de contexto, e não acrescente conceitos de episódios futuros (tokenizer, alucinação) além das pontes indicadas.

**Configuração:** formato **Explicativo** (não Curta), estilo visual **Clássico**, **"Revisar notas para a produção" ligado** para conferir o plano antes de renderizar. Fonte única: este arquivo.

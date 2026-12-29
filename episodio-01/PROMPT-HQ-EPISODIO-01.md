# Entendendo IA — Episódio 1: prompt de história em quadrinhos (NotebookLM)

> **Atualização 29/12/2026:** o teste mostrou que prompt curto rende melhor
> que este prompt longo. Use o padrão enxuto em
> [`../PROMPT-HQ-PADRAO.md`](../PROMPT-HQ-PADRAO.md) (já preenchido para o
> Ep. 1, com frase de fechamento e gancho, sem travar estilo visual).
> Este arquivo fica como registro do teste.

> Prompt para testar o recurso de história em quadrinhos do NotebookLM, usando `FONTE-EPISODIO-01.md` como fonte. Personagem-guia: **o gato como fio condutor**, porque ele já amarra a cena 3 (reconhecer um gato não cabe numa regra) e a cena 7 ("O gato subiu no ___"), e dá humor sem precisar inventar um mascote novo.

## Prompt pronto para colar

```text
Crie uma história em quadrinhos completa, em português brasileiro, que explique o Episódio 1 da fonte ("O que é IA, afinal?") para iniciantes e curiosos, sem pressupor conhecimento de programação ou matemática. Use somente os fatos, exemplos e analogias da fonte; não invente conceitos de episódios futuros.

ESTRUTURA
- Conte a história em 12 a 16 quadros, seguindo exatamente a ordem das 8 cenas da fonte: (1) a pergunta de abertura; (2) programa comum segue regras escritas à mão; (3) reconhecer um gato não cabe numa listinha de regras; (4) a virada: aprender com exemplos, treino ajustando parâmetros como botões de volume, e o modelo respondendo com grau de certeza; (5) IA estreita, a que existe, versus IA geral, a dos filmes; (6) a IA já está no bolso da pessoa; (7) modelo de linguagem completando "O gato subiu no ___" com probabilidades; (8) fechamento com a resposta em uma frase e gancho para o episódio 2.
- Se o formato pedir páginas em vez de quadros soltos, distribua os quadros pelas páginas mantendo essa ordem e sem cortar nenhuma cena.

PERSONAGENS (consistentes em todos os quadros, mesmo rosto, roupa e cores)
- LIA, uma aprendiz curiosa: jovem adulta brasileira, pele morena, cabelo cacheado preto preso num coque, camiseta laranja, calça jeans escura e tênis branco. É ela quem faz as perguntas que o leitor faria.
- PIXEL, um gato laranja de olhos verdes e coleira preta com plaquinha redonda. Ele é o fio condutor da história: aparece na foto que o programa tenta reconhecer, nos exemplos de treino e na frase final "O gato subiu no ___". O Pixel não fala como gente; ele se expressa com miados, expressões e humor visual.
- Um pequeno robô de bancada, cinza metálico com detalhes laranja e uma antena com luzinha, que representa o sistema de IA sendo montado e treinado. Ele não é uma pessoa e não tem consciência: é uma máquina com botões de volume no peito.

ROTEIRO DOS QUADROS
1. Lia olhando para uma engrenagem gigante de um lado e um cérebro feito de pontos conectados do outro, com um ponto de interrogação entre os dois. Balão da Lia: "IA é um programa comum... ou uma coisa que aprende?"
2. Analogia visual: uma receita de bolo aberta ao lado de um cozinheiro experiente olhando o ponto da massa. Caixa de narração curta: "Receita manda. Cozinheiro reconhece."
3. Calculadora mostrando "2 + 2 = 4" e um semáforo trocando de cor; ao lado, fluxograma simples "SE isso → ENTÃO aquilo". Balão da Lia: "Programa comum segue regras escritas à mão."
4. Lia tentando escrever regras para reconhecer o Pixel numa foto: "tem quatro patas?", "tem bigode?", "é peludo?" — cada regra sendo riscada, com um cachorro e um gato sem pelo aparecendo como contraexemplos. Humor leve: o Pixel sentado sobre a lista de regras.
5. Uma criança apontando para o Pixel e dizendo "Gato!", enquanto Lia risca a última regra. Caixa de narração: "Ela aprendeu vendo exemplos."
6. Pilha de fotos rotuladas "gato" e "não gato" entrando no robô de bancada. Balão da Lia: "Então, em vez de regras... mostramos exemplos?"
7. Close no peito do robô: dezenas de botõezinhos de volume sendo girados pouquinho de cada vez, com setas laranja indicando o ajuste. Caixa de narração: "Treinar é girar milhões de botões até acertar."
8. O robô recebendo uma foto nova do Pixel, que ele nunca viu, e respondendo num visor: "gato — 92% de certeza". Pixel fazendo pose de modelo.
9. Tela dividida em duas: à esquerda, "IA estreita — a que existe", com ícones de traduzir, reconhecer rosto, recomendar filme e conversar; à direita, "IA geral — a dos filmes", com um robô pensante de cinema e um selo bem visível: "não existe hoje".
10. Lia segurando o celular, cercada de balõezinhos: teclado sugerindo a próxima palavra, mapa prevendo trânsito, fotos organizadas por rosto, loja recomendando produto e filtro segurando spam. Balão da Lia: "Eu já usava IA sem saber!"
11. Quadro de destaque: a frase "O gato subiu no ___" em letras grandes, com três barras de probabilidade: "telhado 61%", "muro 24%", "sofá 9%". O Pixel, no fundo, subindo justamente no telhado.
12. Lia explicando para o leitor, com o robô e o Pixel ao lado: "Ele não pensa como gente: prevê o pedaço mais provável da frase."
13. Quadro final de fechamento, com o diagrama em miniatura "exemplos → ajuste → modelo" e a frase em destaque, em letras grandes: "IA é um programa que, em vez de seguir só regras escritas à mão, aprende padrões a partir de exemplos."
14. Último quadro, gancho para o próximo episódio: Lia segurando dois crachás, um escrito "empresa" e outro "modelo", com cara de confusão divertida. Balão: "Mas espera... OpenAI é o ChatGPT?" Caixa de narração: "Isso é o episódio 2."

ESTILO VISUAL (obrigatório)
- História em quadrinhos 2D, traço limpo de HQ moderna, cores chapadas com sombras simples.
- Fundo escuro, quase preto, em todos os quadros; personagens e elementos principais bem iluminados, com contorno claro para destacar do fundo.
- Laranja vivo como cor de destaque: setas, números, probabilidades, o elemento principal de cada diagrama e os detalhes do robô e da camiseta da Lia.
- Contraste alto em tudo. Nada de fundo claro, nada de aquarela pálida, nada de fotorrealismo.
- Diagramas simples e grandes dentro dos quadros (fluxograma, barras de probabilidade, tela dividida), sempre legíveis.
- Balões de fala brancos ou claros, com texto preto, grande e legível, no máximo umas 12 palavras por balão. Caixas de narração poucas e curtas, só quando ajudarem. Humor leve, sem piada que distraia da explicação.
- Todo o texto dentro da HQ em português brasileiro, com ortografia correta. Confira cada palavra dos balões antes de finalizar; se um texto não couber legível, encurte a frase em vez de diminuir a letra.

FIDELIDADE
- Não afirme que a IA pensa, entende ou tem consciência. Se usar essas palavras, deixe claro que é força de expressão.
- Não apresente a IA geral como algo que já existe.
- Não antecipe token, dataset ou transformer; esses são dos próximos episódios.
- Termine obrigatoriamente com a resposta em uma frase do quadro 13 e o gancho do quadro 14.
```

## Como usar

1. No notebook do episódio, com `FONTE-EPISODIO-01.md` como fonte, abra o recurso de história em quadrinhos.
2. Cole o prompt acima no campo de instruções/foco.
3. Confira nos quadros gerados: ordem das cenas, texto dos balões (ortografia e legibilidade), consistência da Lia e do Pixel, e o fundo escuro com destaques laranja. Se algum quadro sair fora do padrão, peça para regenerar só ele, repetindo a descrição do personagem e do estilo.

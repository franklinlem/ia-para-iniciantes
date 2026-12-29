# Entendendo IA — Episódio 3: prompts para o NotebookLM

Dois prompts prontos para colar, um para os slides e um para o áudio, seguindo as 8 cenas de `FONTE-EPISODIO-03.md` e o padrão visual do canal.

## Configuração recomendada

- Formato: **Explicativo** (não Curta)
- Estilo visual: **Clássico**, com "Revisar notas para a produção" ligado
- Fonte única: `FONTE-EPISODIO-03.md` (só ela selecionada, sem as fontes dos episódios anteriores)

## Prompt de slides (campo de foco da apresentação)

```text
Monte a apresentação seguindo exatamente a ordem das 8 cenas da fonte, um slide por cena (ou por ideia, quando a cena tiver comparação ou diagrama em etapas). Padrão visual obrigatório: fundo escuro, quase preto; texto claro, grande e mínimo — só palavras-chave, nunca frases inteiras nem texto corrido; destaques, setas, números e o elemento principal de cada diagrama em laranja vivo. Nenhum slide pode ser só título ou só texto: todo slide precisa mostrar o diagrama, o exemplo visual ou a comparação descritos na cena (a frase "O gato subiu no telhado" partida em pedaços coloridos ao lado de um olho lendo a frase inteira; a caixa tradutora transformando texto em peças numeradas que entram no cérebro de pontos e voltam como texto; a frase se partindo peça por peça com um número embaixo de cada token e a palavra "inteligência" em pedaços menores; a régua letra → pedaço de palavra → palavra → sentença com o marcador no meio; as três comparações de contagem de peças com palavras acentuadas, nome próprio e palavra rara; a mesa de trabalho com as peças da conversa empurrando as mais antigas para fora da borda; as três miniaturas de custo por peça, cronômetro e a palavra "morango" partida em pedaços com a pergunta das letras R; o fechamento com as peças se juntando e formando a frase inteira de novo). As peças coloridas dos tokens são a imagem central do episódio: grandes, legíveis e com o corte entre elas bem visível. Use as analogias da fonte como imagem, não como texto: quebra-cabeça, tradutor simultâneo, blocos de montar, mesa de trabalho. Ícones simples e grandes, diagramas limpos com setas laranja, contraste alto em todos os slides. Se couber, feche com um slide de glossário mínimo (token, subpalavra, tokenizer, janela de contexto, prever o próximo token) no mesmo padrão escuro com destaques laranja.
```

## Prompt de áudio (campo de foco da narração)

```text
Gere a narração em português brasileiro, com tom de professor paciente falando com iniciantes e curiosos, sem pressupor conhecimento de programação ou matemática. Siga exatamente a ordem das 8 cenas da fonte: abra com a pergunta "Mas espera... ela não lê palavras inteiras?", desenvolva cada cena usando as analogias da fonte (quebra-cabeça cortado em peças, tradutor simultâneo, blocos de montar, mesa de trabalho que enche e empurra o papel velho para fora) e feche com a resposta em uma frase — "Token é o pedaço de texto que a IA lê e escreve: nem sempre uma letra, nem sempre uma palavra inteira — é a peça do idioma dela" — seguida da ponte para o episódio 4 (se o modelo só prevê o próximo pedaço mais provável, como ele sabe o que é verdade? às vezes ele não sabe, e é aí que inventa). Ritmo pausado, frases curtas, uma ideia por vez, repetindo a ideia central de cada cena antes de passar para a próxima. Traduza qualquer termo técnico na hora em que ele aparecer. Não invente fatos, exemplos ou números fora da fonte, não crave contagens exatas de tokens de frases, preços por token nem tamanhos de janela de contexto de modelos específicos, não antecipe conceitos de episódios futuros (tokenizer por baixo dos panos, alucinação) além das pontes indicadas, e não afirme que a IA lê, entende ou pensa como fato — se usar essas palavras, deixe claro que é força de expressão.
```

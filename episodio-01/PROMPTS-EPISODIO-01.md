# Entendendo IA — Episódio 1: prompts para o NotebookLM

Dois prompts prontos para colar, um para os slides e um para o áudio, seguindo as 8 cenas de `FONTE-EPISODIO-01.md` e o padrão visual do canal.

## Configuração recomendada

- Formato: **Explicativo** (não Curta)
- Estilo visual: **Clássico**, com "Revisar notas para a produção" ligado
- Fonte única: `FONTE-EPISODIO-01.md`

## Prompt de slides (campo de foco da apresentação)

```text
Monte a apresentação seguindo exatamente a ordem das 8 cenas da fonte, um slide por cena (ou por ideia, quando a cena tiver comparação ou diagrama em etapas). Padrão visual obrigatório: fundo escuro, quase preto; texto claro, grande e mínimo — só palavras-chave, nunca frases inteiras nem texto corrido; destaques, setas, números e o elemento principal de cada diagrama em laranja vivo. Nenhum slide pode ser só título ou só texto: todo slide precisa mostrar o diagrama, o exemplo visual ou a comparação descritos na cena (engrenagem × cérebro de pontos; fluxograma SE → ENTÃO com calculadora e semáforo; foto do gato com as regras sendo riscadas; exemplos → ajuste de padrões → modelo pronto; IA estreita × IA geral em duas colunas; celular no centro com balões de exemplos; "O gato subiu no ___" com barras de probabilidade; fechamento com o diagrama em miniatura e o mapa do curso em quatro blocos). Use as analogias da fonte como imagem, não como texto: receita × cozinheiro, botões de volume sendo girados, reconhecer o rosto da mãe. Ícones simples e grandes, diagramas limpos com setas laranja, contraste alto em todos os slides. Se couber, feche com um slide de glossário mínimo (regra, exemplo, treino, parâmetro, modelo, IA estreita, IA geral) no mesmo padrão escuro com destaques laranja.
```

## Prompt de áudio (campo de foco da narração)

```text
Gere a narração em português brasileiro, com tom de professor paciente falando com iniciantes e curiosos, sem pressupor conhecimento de programação ou matemática. Siga exatamente a ordem das 8 cenas da fonte: abra com a pergunta "O que é IA, afinal — um programa comum ou uma coisa que aprende?", desenvolva cada cena usando as analogias da fonte (receita × cozinheiro, reconhecer o rosto da mãe, botões de volume) e feche com a resposta em uma frase — "IA é um programa que, em vez de seguir só regras escritas à mão, aprende padrões a partir de exemplos" — seguida da ponte para o episódio 2 (a empresa que fabrica a IA não é a IA: OpenAI não é o ChatGPT, Google não é o Gemini). Ritmo pausado, frases curtas, uma ideia por vez, repetindo a ideia central de cada cena antes de passar para a próxima. Traduza qualquer termo técnico na hora em que ele aparecer. Não invente fatos, exemplos ou números fora da fonte, não antecipe conceitos de episódios futuros (token, dataset, transformer) além das pontes indicadas, e não afirme que a IA pensa, entende ou tem consciência — se usar essas palavras, deixe claro que é força de expressão. Não prometa IA geral nem que o modelo final do curso conversa como um modelo grande.
```

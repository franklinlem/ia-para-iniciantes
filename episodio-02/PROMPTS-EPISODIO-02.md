# Entendendo IA — Episódio 2: prompts para o NotebookLM

Dois prompts prontos para colar, um para os slides e um para o áudio, seguindo as 8 cenas de `FONTE-EPISODIO-02.md` e o padrão visual do canal.

## Configuração recomendada

- Formato: **Explicativo** (não Curta)
- Estilo visual: **Clássico**, com "Revisar notas para a produção" ligado
- Fonte única: `FONTE-EPISODIO-02.md`

## Prompt de slides (campo de foco da apresentação)

```text
Monte a apresentação seguindo exatamente a ordem das 8 cenas da fonte, um slide por cena (ou por ideia, quando a cena tiver comparação ou diagrama em etapas). Padrão visual obrigatório: fundo escuro, quase preto; texto claro, grande e mínimo — só palavras-chave, nunca frases inteiras nem texto corrido; destaques, setas, números e o elemento principal de cada diagrama em laranja vivo. Nenhum slide pode ser só título ou só texto: todo slide precisa mostrar o diagrama, o exemplo visual ou a comparação descritos na cena (dois crachás EMPRESA × MODELO com ponto de interrogação; diagrama em três blocos empresa → modelo → aplicativo; tabela visual empresa → modelo → aplicativo com as linhas OpenAI/GPT/ChatGPT, Google/Gemini, Anthropic/Claude, Meta/Llama e xAI/Grok; um modelo no centro com várias portas ao redor e o aplicativo trocando o motor por baixo; linha do tempo de gerações ao lado de três tamanhos de motor, do pequeno ao turbo; três tarefas apontando para tamanhos diferentes de modelo, com a balança velocidade/custo × capacidade; duas portas, modelo fechado × modelo aberto; fechamento com o diagrama em miniatura e uma frase partida em pedaços coloridos). Use as analogias da fonte como imagem, não como texto: montadora × motor × carro, caminhão indo à padaria, gerações de celular. Ícones simples e grandes, diagramas limpos com setas laranja, contraste alto em todos os slides. Se couber, feche com um slide de glossário mínimo (empresa, modelo, aplicativo, geração, tamanho, modelo fechado, modelo aberto) no mesmo padrão escuro com destaques laranja.
```

## Prompt de áudio (campo de foco da narração)

```text
Gere a narração em português brasileiro, com tom de professor paciente falando com iniciantes e curiosos, sem pressupor conhecimento de programação ou matemática. Siga exatamente a ordem das 8 cenas da fonte: abra com a pergunta "Mas espera... OpenAI é o ChatGPT?", desenvolva cada cena usando as analogias da fonte (montadora × motor × carro, caminhão para ir à padaria, gerações de celular) e feche com a resposta em uma frase — "Empresa não é modelo: a empresa fabrica, o modelo aprende e o aplicativo é só onde você conversa com ele" — seguida da ponte para o episódio 3 (o modelo não lê letras nem palavras inteiras como a gente imagina: ele lê pedaços, chamados tokens, o "idioma" que a IA fala). Ritmo pausado, frases curtas, uma ideia por vez, repetindo a ideia central de cada cena antes de passar para a próxima. Traduza qualquer termo técnico na hora em que ele aparecer. Não invente fatos, exemplos ou números fora da fonte, não faça ranking de empresas nem declare um melhor modelo, não crave preços, limites de plano ou datas de lançamento, não antecipe conceitos de episódios futuros (token, Hugging Face) além das pontes indicadas, e não afirme que a IA pensa, entende ou tem consciência — se usar essas palavras, deixe claro que é força de expressão.
```

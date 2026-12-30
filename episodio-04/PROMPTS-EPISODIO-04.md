# Entendendo IA — Episódio 4: prompts para o NotebookLM

Dois prompts prontos para colar, um para os slides e um para o áudio, seguindo as 8 cenas de `FONTE-EPISODIO-04.md` e o padrão visual do canal.

## Configuração recomendada

- Formato: **Explicativo** (não Curta)
- Estilo visual: **Clássico**, com "Revisar notas para a produção" ligado
- Fonte única: `FONTE-EPISODIO-04.md` (só ela selecionada, sem as fontes dos episódios anteriores)

## Prompt de slides (campo de foco da apresentação)

```text
Monte a apresentação seguindo exatamente a ordem das 8 cenas da fonte, um slide por cena (ou por ideia, quando a cena tiver comparação ou diagrama em etapas). Padrão visual obrigatório: fundo escuro, quase preto; texto claro, grande e mínimo — só palavras-chave, nunca frases inteiras nem texto corrido; destaques, setas, números e o elemento principal de cada diagrama em laranja vivo. Nenhum slide pode ser só título ou só texto: todo slide precisa mostrar o diagrama, o exemplo visual ou a comparação descritos na cena (o balão de conversa da IA respondendo com segurança com uma citação completa e o carimbo laranja "esse livro não existe"; a frase "O gato subiu no..." com três continuações em peças coloridas e barrinhas de probabilidade, a maior acesa em laranja, ao lado do autocompletar do celular; o termômetro de certeza no meio ao lado do balão firme, com a frase-chave "tom confiante ≠ certeza"; o quebra-cabeça quase montado com a peça de outra caixa encaixada à força no buraco e as três etiquetas de causa; os dois balões comparando mentira e alucinação; os ícones de sinais de alerta — calendário, número, aspas, placa de rua, corrente quebrada — com destaque sobre a palavra "específico"; os quatro cartões de proteção em sequência — lupa na fonte, documento entregue, balão "se não souber, diga", janela de conferência; o fechamento com o balão da cena 1 sob a lupa e o carimbo "conferido"). O balão confiante carimbado é a imagem central do episódio: grande, legível e de volta no fechamento. Use as analogias da fonte como imagem, não como texto: autocompletar turbinado, ator de jaleco, peça de quebra-cabeça de outra caixa, relógio atrasado, estagiário rápido. Ícones simples e grandes, diagramas limpos com setas laranja, contraste alto em todos os slides. Se couber, feche com um slide de glossário mínimo (alucinação, prever o próximo token, provável ≠ verdadeiro, tom confiante, data de corte, conferir a fonte) no mesmo padrão escuro com destaques laranja.
```

## Prompt de áudio (campo de foco da narração)

```text
Gere a narração em português brasileiro, com tom de professor paciente falando com iniciantes e curiosos, sem pressupor conhecimento de programação ou matemática. Siga exatamente a ordem das 8 cenas da fonte: abra com a pergunta "Mas espera... se ela só prevê o próximo pedaço, como ela sabe o que é verdade?", desenvolva cada cena usando as analogias da fonte (autocompletar turbinado, ator de jaleco que não é médico, peça de quebra-cabeça de outra caixa encaixada no buraco, relógio atrasado que não está enganando ninguém, estagiário brilhante e rápido cuja entrega você revisa antes de assinar) e feche com a resposta em uma frase — "A IA inventa porque ela não consulta a verdade: ela prevê o próximo pedaço mais provável — e o provável nem sempre é o verdadeiro" — seguida da ponte para o episódio 5 (fechamos o mapa; agora, como ela aprende, começando pela função, a máquina de transformar entrada em saída — mas como uma máquina assim aprende a conversar?). Ritmo pausado, frases curtas, uma ideia por vez, repetindo a ideia central de cada cena antes de passar para a próxima. Traduza qualquer termo técnico na hora em que ele aparecer. Não invente fatos, exemplos ou números fora da fonte, não crave taxas de erro, porcentagens de alucinação nem rankings de modelos, não trate alucinação como mentira intencional nem afirme que a IA quer, sabe ou percebe como fato — se usar essas palavras, deixe claro que é força de expressão —, não prometa que pedir fontes elimina o erro, e não antecipe conceitos de episódios futuros (função, machine learning, dataset) além da ponte indicada.
```

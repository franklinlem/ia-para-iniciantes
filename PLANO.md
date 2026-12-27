# Entendendo IA: do Zero ao Seu Primeiro Modelo — plano do curso

**Promessa:** entender o que acontece quando você conversa com uma IA — sem precisar programar, sem matemática pesada e sem cair nos mitos. Cada episódio responde uma pergunta que iniciantes e curiosos realmente fazem, com uma analogia visual e uma demonstração curta na tela. No final, quem acompanhar constrói e treina um LLM próprio pequeno no Google Colab.

**Formato:** 16 episódios curtos, 4 módulos. Linguagem de conversa, muito diagrama animado, código só como "espiada por baixo dos panos" e no projeto final guiado — nunca como pré-requisito para entender os conceitos. Cada episódio abre com a pergunta na tela e fecha com a resposta em uma frase.

## Módulo 1 — O mapa (o que é o quê)

1. **O que é IA, afinal?** — Objetivo: separar regra escrita à mão de padrão aprendido com exemplos.
2. **Empresa não é modelo** — Objetivo: desfazer a confusão entre quem fabrica, o modelo treinado e o aplicativo onde você conversa.
3. **O que é um token?** — Objetivo: entender o token como o "idioma" que a IA fala (de caractere a sentença; na prática, pedaços de texto) e por que ele importa.
4. **Por que ela "inventa" coisas?** — Objetivo: entender a alucinação como previsão do próximo pedaço mais provável, e como conferir respostas.

## Módulo 2 — Como ela aprende

5. **Função: a matemática por trás, sem medo** — Objetivo: ver função como máquina de transformar entrada em saída, que é tudo que o modelo faz.
6. **Machine learning em uma frase** — Objetivo: entender o ajuste de parâmetros a partir de exemplos, sem escrever as regras.
7. **Dataset: a comida do modelo** — Objetivo: saber de onde vêm os dados de treino e por que qualidade e viés aparecem nas respostas.
8. **Dicionário, enciclopédia ou livro de história: com o que treinar?** — Objetivo: entender por que nenhum isolado é ideal e o que realmente importa na escolha do corpus.
9. **Tokenizer por baixo dos panos** — Objetivo: ver como texto vira número antes de entrar no modelo.
10. **Como treina, passo a passo** — Objetivo: acompanhar o ciclo ler → chutar → errar → ajustar, e distinguir pré-treino, ajuste fino e RLHF.

## Módulo 3 — Por baixo dos panos (espiada guiada)

11. **Transformers: a ideia que mudou tudo** — Objetivo: entender a atenção ("olhar" as palavras anteriores) e por que ela permitiu escalar.
12. **PyTorch: onde os modelos nascem** — Objetivo: conhecer a ferramenta dos pesquisadores vendo um treino minúsculo rodar.
13. **Embeddings e busca por significado** — Objetivo: ver palavras como pontos num mapa, com ponte para o pgvector do curso de PostgreSQL.
14. **Hugging Face: o universo além do GPT** — Objetivo: descobrir modelos abertos, datasets e Spaces, e preparar o projeto final.

## Módulo 4 — Mão na massa: seu próprio LLM

15. **Construindo um LLM no Google Colab** — Objetivo: treinar um modelo pequeno estilo nanoGPT com corpus coerente, com expectativas honestas de escala.
16. **Gerando texto com o seu modelo (e os limites)** — Objetivo: gerar texto, testar temperatura, comparar com um modelo grande e fechar com uso responsável.

## Notas de produção

- Analogias recorrentes: token = peça de quebra-cabeça; parâmetro = botão de volume; treino = afinar instrumento; embedding = mapa de bairros; atenção = destacar com marca-texto as palavras que importam.
- O projeto final (eps. 15–16) usa só o navegador (Google Colab), sem instalar nada — e o corpus escolhido amarra com o ep. 8.
- Conecta com a playlist **Por Baixo dos Panos** e reaproveita a audiência dos cursos técnicos sem exigir código de ninguém.
- Os eps. 2 (empresa × modelo) e 3 (token) são os mais compartilháveis fora da bolha — candidatos a sair primeiro como vídeos avulsos de teste.

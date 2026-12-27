# Referências do curso

Fontes usadas para montar **Entendendo IA: do Zero ao Seu Primeiro Modelo**, organizadas por módulo. A ideia: o curso é montado a partir de fontes sólidas e verificáveis — quem quiser ir além encontra aqui o caminho.

## Módulo 1 — O mapa

- **Intro to Large Language Models** (Andrej Karpathy, palestra de 1h para público geral) — visão geral do que é um LLM, treino e uso: https://www.youtube.com/watch?v=zjkBMFhNj_g
- **tiktoken** (OpenAI) — o tokenizador BPE usado nos modelos da OpenAI; base da demonstração de tokens do ep. 3: https://github.com/openai/tiktoken

## Módulo 2 — Como ela aprende

- **Neural Networks: Zero to Hero** (Andrej Karpathy) — série que constrói redes neurais do zero, do micrograd ao GPT; referência de didática do curso: https://github.com/karpathy/nn-zero-to-hero
- **micrograd** (Andrej Karpathy) — motor de autograd em ~100 linhas; mostra como uma rede "aprende" (backpropagation) sem caixa-preta: https://github.com/karpathy/micrograd
- **3Blue1Brown — Neural Networks** — intuição visual de redes neurais, gradient descent e backpropagation: https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi
- **Let's build the GPT Tokenizer** (Andrej Karpathy) — BPE do zero e por que muitos comportamentos estranhos de LLM são, na verdade, do tokenizador: https://www.youtube.com/watch?v=zduSFxRajkE
- **Google Machine Learning Crash Course** — introdução estruturada e gratuita a machine learning: https://developers.google.com/machine-learning/crash-course

## Módulo 3 — Por baixo dos panos

- **Attention Is All You Need** (Vaswani et al., 2017) — o artigo que apresentou o transformer: https://arxiv.org/abs/1706.03762
- **PyTorch Tutorials** (documentação oficial) — tutoriais oficiais, do tensor ao treino de modelos: https://docs.pytorch.org/tutorials/
- **Hugging Face Course (LLM Course)** — curso gratuito oficial sobre LLMs, Transformers, Datasets, Tokenizers e o Hub: https://huggingface.co/docs/course/chapter1/1
- **Hugging Face Hub** — modelos, datasets e Spaces para testar no navegador: https://huggingface.co/models · https://huggingface.co/datasets · https://huggingface.co/spaces

## Módulo 4 — Mão na massa

- **nanoGPT** (Andrej Karpathy) — implementação simples e legível para treinar GPTs de porte médio; base do projeto final: https://github.com/karpathy/nanoGPT
- **Let's build GPT: from scratch, in code, spelled out** (Andrej Karpathy) — a aula que constrói o transformer linha a linha: https://www.youtube.com/watch?v=kCc8FmEb1nY
- **Google Colab** — notebooks gratuitos no navegador, com GPU; onde o projeto final roda: https://colab.research.google.com/
- **Project Gutenberg — obras em português** — corpus em domínio público para o treino do modelo pequeno (conferir a lei brasileira antes de republicar): https://www.gutenberg.org/browse/languages/pt

## Como as fontes são usadas

Cada episódio é montado a partir dessas referências: conceito explicado em linguagem simples, demonstração curta na tela e, quando há código, código testado e publicado neste repositório na pasta do episódio.

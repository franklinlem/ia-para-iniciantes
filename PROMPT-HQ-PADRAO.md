# Prompt padrão de HQ — Entendendo IA (NotebookLM)

Lição do Ep. 1 (29/12/2026): a HQ rende melhor com prompt curto — o
NotebookLM já lê a fonte, e prompt longo só engessa a história. O prompt
original do Franklin foi:

> Crie um história em quadrinhos para explicar os conceitos da fonte na
> sequencia do roteiro. Crie pelo menos uma imagem por cena.

O padrão abaixo mantém esse espírito (poucas linhas), corrige a gramática
sem mudar o sentido e acrescenta só o que faltou: o fechamento com a
resposta em uma frase do episódio e o gancho para o próximo. **Sem travar
estilo visual** — decisão do Franklin: na HQ, o estilo fica livre.

## Prompt genérico (qualquer episódio)

```text
Crie uma história em quadrinhos para explicar os conceitos da fonte na sequência do roteiro, com personagens e conversa de verdade. Crie pelo menos uma imagem por cena. Termine com a resposta em uma frase do episódio — "[FRASE DE FECHAMENTO]" — e um último quadro de gancho para o próximo episódio: [PERGUNTA QUE ABRE O EPISÓDIO SEGUINTE]
```

## Prompt preenchido — Episódio 1

```text
Crie uma história em quadrinhos para explicar os conceitos da fonte na sequência do roteiro, com personagens e conversa de verdade. Crie pelo menos uma imagem por cena. Termine com a resposta em uma frase do episódio — "IA é um programa que, em vez de seguir só regras escritas à mão, aprende padrões a partir de exemplos" — e um último quadro de gancho para o próximo episódio: a personagem confusa segurando dois crachás, "empresa" e "modelo", perguntando "Mas espera... OpenAI é o ChatGPT?"
```

## Uso

1. Suba a fonte do episódio (`FONTE-EPISODIO-XX.md`) no NotebookLM.
2. No recurso de história em quadrinhos, duração **médio**.
3. Cole o prompt preenchido com a frase de fechamento e o gancho do episódio.

# Gerenciador de tarefas todo.txt em Python

> Script em Python para organizar tarefas no formato todo.txt, pelo terminal, por uma interface gráfica ou por um bot no Telegram.

<p align="center">
  <img alt="Interface gráfica com as tarefas coloridas por prioridade e a lista de concluídas" src="./interface.png" width="70%">
</p>

## O que dá para fazer

- Adicionar uma ou várias tarefas, com data, hora, prioridade, contexto (`@`) e projeto (`+`).
- Usar `hoje`, `ontem`, `amanha` e `agora` no lugar da data ou da hora.
- Listar e filtrar por data, hora, prioridade, contexto ou projeto, com cores conforme a prioridade.
- Mudar a prioridade, remover ou concluir tarefas; as concluídas vão para o `done.txt`.
- Gerenciar as tarefas em uma interface gráfica.
- Enviar a lista por e-mail.
- Adicionar, listar, priorizar e remover tarefas por um bot no Telegram.

## Como foi feito

- Python, organizado em funções, sem orientação a objetos.
- Interface gráfica em Tkinter.
- Envio de e-mail com `smtplib` e bot com a biblioteca `telepot`.
- Tarefas guardadas em arquivos de texto no terminal e na interface gráfica; o bot do Telegram mantém a própria lista em memória.

## Contexto

Projeto da disciplina IF968, no Centro de Informática da UFPE, em 2019, para praticar funções, strings, listas, tuplas, dicionários e arquivos.

Autor: José Danilo.

[Ver o código no GitHub](https://github.com/JDaniloC/Projeto-IF968-2019.1)

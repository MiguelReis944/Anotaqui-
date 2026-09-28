# Regras do projeto

## Invariantes

- Todo estado do usuário vive no navegador dele e deve sobreviver ao recarregamento
  quando a persistência correspondente é usada.
- Operações de tarefa devem manter matéria, título, descrição, data e status coerentes.
- A interface não pode pressupor uma conta ou uma conexão com servidor.

## Restrições

É uma página estática sem backend, build, lint ou suíte de testes configurados. Mudanças
que introduzam Python, API ou armazenamento remoto alteram o produto e precisam de uma
decisão explícita.

## Regras de trabalho

Leia o código e este documento antes de assumir a descrição do README. Preserve o
formato das chaves de `localStorage` ao alterar a persistência.

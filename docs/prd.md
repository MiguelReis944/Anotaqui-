# Requisitos do produto

## Problema e pessoas usuárias

Estudantes precisam organizar tarefas, anotações e compromissos escolares em uma
interface simples no navegador.

## Escopo atual

`Anotaki!` é uma SPA estática que mantém tarefas, anotações em editor rico, horário de
aulas, boletim e um painel mensal com filtros e tema claro/escuro.

## Requisitos

- Criar, editar, concluir, excluir e filtrar tarefas por matéria, prazo e estado.
- Registrar anotações com Quill, grade semanal de aulas e tabela de notas.
- Persistir o estado no navegador e restaurá-lo ao reabrir a página.
- Exibir pendências, próximas tarefas, atrasos e calendário mensal.

## Critérios de aceitação e evidências

Os fluxos são implementados em `Anotaqui!.html` e `script.js`, com estado observável
nas chaves de `localStorage` descritas em `architecture.md`.

## Fora de escopo

Não há backend, contas, sincronização entre dispositivos, arquivos Markdown, CLI,
exportação PDF/HTML ou dependência de Python neste checkout.

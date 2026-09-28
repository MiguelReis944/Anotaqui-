# Arquitetura atual

## Componentes e limites

`Anotaqui!.html` compõe as telas; `style.css` define o tema e os componentes visuais;
`script.js` concentra estado, eventos, renderização, calendário e persistência; Quill
é carregado como editor rico no navegador.

## Fluxos de dados e controle

Eventos de formulário criam ou editam objetos de tarefa e atualizam a renderização.
Tarefas e progresso ficam em `anotakiSave`; horários ficam em `horarioAulas`; notas
ficam em `tabelaNotas`. O carregamento inicial restaura essas chaves e recalcula o
dashboard.

## Interfaces

As interfaces são DOM, callbacks `onclick` e `localStorage`. Não existe API HTTP ou
servidor. O formato persistido é JSON produzido pelo próprio JavaScript.

## Decisões técnicas vigentes

O produto permanece client-side e abre diretamente no navegador. A descrição antiga do
README sobre um app Python de notas Markdown foi corrigida pelo código real e pelo
resumo curado em `vault/team/projetos/Anotaqui.md`.

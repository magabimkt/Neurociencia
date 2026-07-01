# Neuro Sem Neura - Pós em Neurociência

Ambiente digital acadêmico e didático para estudar os materiais da pós-graduação em Neurociência e Comportamento Humano.

Esta versão preserva os materiais enviados e adiciona uma camada de estudo com:

- organização por disciplina;
- busca e filtros;
- progresso, favoritos e revisão;
- mini-aulas por módulo;
- flashcards e perguntas de estudo ativo;
- fontes confiáveis de apoio;
- sinalização de PDFs muito visuais ou com pouco texto extraível.

## Como abrir a prévia

Abra o arquivo `index.html` no navegador.

Para manter tudo funcionando, deixe a pasta inteira junto com o `index.html`, incluindo `files/`, `assets/` e os arquivos `.js`.

## Publicação no GitHub Pages

1. Crie um repositório no GitHub.
2. Envie o conteúdo desta pasta para o repositório.
3. No GitHub, abra `Settings > Pages`.
4. Em `Build and deployment`, escolha `Deploy from a branch`.
5. Selecione a branch principal e a pasta raiz.

## Atenção antes do push

O PDF grande de Autorregulação foi dividido em duas partes menores para caber no GitHub:

- `files/autorregulacao/ciencia-do-cerebro-parte-1.pdf`
- `files/autorregulacao/ciencia-do-cerebro-parte-2.pdf`

O arquivo original foi preservado fora da pasta publicável, em `work/large-originals/`.

## Estrutura

- `index.html`: entrada do app.
- `styles.css`: aparência e responsividade.
- `app.js`: interação, filtros, progresso e renderização dos guias.
- `materials.js`: índice dos materiais enviados.
- `enriched-content.js`: conteúdo didático enriquecido por disciplina.
- `visual-lessons.js`: notas e flashcards criados a partir de PDFs visuais.
- `learning-paths.js`: aulas e tópicos transformados em conteúdo didático nativo do PWA.
- `material-insights.js`: diagnóstico de densidade textual dos PDFs.
- `files/`: PDFs e DOCX preservados.
- `assets/`: ícones e identidade visual.

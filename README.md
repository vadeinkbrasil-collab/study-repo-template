# VadeInk — Repositório de Pacotes de Estudo (JSON)

Este diretório contém o repositório oficial de conteúdo didático consumido pelo plugin **LegisBrasil / VadeInk** (`https://github.com/vadeinkbrasil-collab/study-repo-template`):

```text
study-repo-template/
├── study_manifest.json
└── education/
    ├── cdc.json
    ├── clt.json
    ├── codigo_civil.json
    ├── codigo_penal.json
    ├── codigo_processo_civil.json
    ├── codigo_processo_penal.json
    ├── codigo_transito.json
    └── constituicao_federal.json
```

## Pacotes incluídos (82 artigos)
- **CF/88** (`constituicao_federal.json`) — 12 artigos
- **CLT** (`clt.json`) — 10 artigos
- **Código Penal** (`codigo_penal.json`) — 10 artigos
- **Código Civil** (`codigo_civil.json`) — 10 artigos
- **CPC/15** (`codigo_processo_civil.json`) — 10 artigos
- **CPP** (`codigo_processo_penal.json`) — 10 artigos
- **CDC** (`cdc.json`) — 10 artigos
- **CTB** (`codigo_transito.json`) — 10 artigos

## Schema de cada artigo (`education/<slug>.json`)
Cada chave dentro de `"articles"` corresponde exatamente ao número do artigo retornado por `Storage.getArticleNumber` (ex.: `"1"`, `"5"`, `"58"`):

- `summary`: resumo direto em 1 ou 2 frases.
- `points`: lista de blocos `{ "title": "...", "text": "..." }`.
- `examples`: lista de casos práticos `{ "title": "...", "scenario": "...", "application": "..." }`.
- `questions`: lista de flashcards `{ "question": "...", "answer": "..." }`.

## Como validar, atualizar o manifesto e publicar (no Windows)
Na pasta raiz do projeto (`LegisBrasil`), rode o script de sincronização antes de fazer commit e push:

```bash
python tools/sync_study_repo.py
cd study-repo-template
git add .
git commit -m "Atualiza pacotes de estudo"
git push
```

No Kindle (**↻ Atualizar Wi-Fi → Baixar pacotes de estudo (GitHub JSON)**), o plugin já aponta por padrão para `https://github.com/vadeinkbrasil-collab/study-repo-template`.

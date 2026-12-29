# VadeInk — Repositório de Pacotes de Estudo (JSON)

Este diretório contém o modelo pronto que deve ficar na **raiz** do repositório `https://github.com/vadeinkbrasil-collab/Vade-Ink`:

```text
Vade-Ink/
├── study_manifest.json
└── education/
    └── constituicao_federal.json
```

## Como publicar a partir desta pasta (no Windows)
Abra o terminal **dentro de `study-repo-template`** (e não na pasta `LegisBrasil` inteira) e execute:

```bash
git init
git add .
git commit -m "Primeiro commit: manifesto e estudo CF/88"
git branch -M main
git remote add origin https://github.com/vadeinkbrasil-collab/Vade-Ink.git
git push -u origin main
```

Depois disso, no Kindle (**↻ Atualizar Wi-Fi → 📚 Baixar pacotes de estudo**), o plugin já vem pré-configurado com `https://github.com/vadeinkbrasil-collab/Vade-Ink`.

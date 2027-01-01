# VetCare Clínica

Site estático pronto para subir no GitHub e publicar via **GitHub Pages** (sem etapa de build).

## Estrutura
```text
.
├── .github/workflows/pages.yml
├── index.html
├── public/assets/
├── .gitignore
└── README.md
```

## Como publicar no GitHub Pages
1. Crie um repositório no GitHub e faça push desta pasta.
2. Em **Settings → Pages → Build and deployment → Source**, selecione **GitHub Actions**.
3. O workflow em `.github/workflows/pages.yml` publica `index.html` e `public/` automaticamente em cada push na `main`.

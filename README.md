# Catálogo Apple — GitHub Pages

Site estático pronto para publicar gratuitamente no **GitHub Pages**.

## Como publicar pelo navegador (sem precisar usar terminal)

1. Acesse [github.com/new](https://github.com/new) e crie um repositório público (por exemplo, `catalogo-apple`).
2. Na tela inicial do repositório, clique em **uploading an existing file**.
3. Arraste **todo o conteúdo** desta pasta (ou descompacte `catalogo-apple-github-pages.zip` e arraste todos os arquivos e pastas de dentro, mantendo `.nojekyll`, `index.html`, `assets/`, `data/`, `scripts/` e `styles/`).
4. Clique em **Commit changes**.
5. Vá em **Settings → Pages**:
   - Em **Source**, selecione **Deploy from a branch**.
   - Em **Branch**, escolha **main** e a pasta **/ (root)** e clique em **Save**.
6. Em cerca de 1 minuto o link ficará no ar em `https://SEU-USUARIO.github.io/catalogo-apple/`.

## Como publicar via Git (se preferir pelo terminal)

```powershell
git remote add origin https://github.com/SEU-USUARIO/catalogo-apple.git
git push -u origin main
```

Depois ative **Settings → Pages → Branch: main / (root)**.

## Como atualizar preços depois

Edite o arquivo `data/catalog-data.js` direto pelo próprio editor do GitHub (ícone de lápis) e salve o commit — o site atualiza automaticamente em segundos.

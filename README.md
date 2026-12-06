# DoseCerta AI — Planejamento Alimentar Dark & IA

Aplicativo web profissional com **tema dark nativo**, experiência mobile-first (barra de navegação inferior estilo app), controle de porções por colheres/unidades, **trava rigorosa contra amendoim**, **Modo Refeitório** e **Assistente de IA** integrado (Google Gemini ou OpenAI).

## Arquivos incluídos
- `index.html` — Aplicativo completo (CSS e JS embutidos para carregar perfeitamente no GitHub Pages sem erros de caminho).
- `dieta.json` — Base estruturada das refeições, medidas caseiras e regras de segurança (você também pode exportar e importar novos arquivos `.json` dentro do app).
- `manifest.json` — Permite adicionar o app à tela inicial do celular como um aplicativo nativo (PWA).
- `.env.example` e `.gitignore` — Referência segura para versionamento no GitHub.

## Como publicar no GitHub Pages
1. Extraia o ZIP e envie **todos os arquivos da raiz** (`index.html`, `dieta.json`, `manifest.json`, `README.md`) para a raiz do seu repositório no GitHub.
2. Em **Settings > Pages**, selecione `main` e `/ (root)` e salve.
3. Abra o link no celular, clique em **IA / API** no topo e cole sua chave do Google Gemini ou OpenAI.

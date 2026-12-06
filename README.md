# NutriPlano IA — Planejamento Alimentar & Controle de Porções

Aplicativo web moderno e responsivo (mobile-first) para gerenciamento de dieta por medidas caseiras (colheres, conchas, fatias e unidades), com **trava automática contra alergia a amendoim**, **Modo Refeitório**, **Modo Escuro** e **Assistente de IA** integrado (Google Gemini ou OpenAI).

## Recursos Principais

- **Plano Diário Interativo**: Pré-treino, Almoço (Refeitório), Pós-treino e Ceia pré-carregados com barra de progresso diário, marcação de refeições concluídas e botão rápido *"Faltou ingrediente?"* em cada card.
- **Trava Anti-Amendoim**: Bloqueio automático em formulários e respostas da IA contra amendoim, pasta de amendoim, paçoca e derivados.
- **Montador de Prato (Modo Refeitório)**: Monte seu prato do dia escolhendo apenas o que há no refeitório da empresa, mantendo a proporção em colheres.
- **Guia de Medidas Caseiras**: Referência prática com equivalências e substituições seguras.
- **Assistente Nutricional IA**: Configure sua chave de API direto na interface (**Configurar IA**) para conversar, pedir trocas imediatas ou gerar novas refeições em JSON e salvá-las no plano com 1 clique.

## Como publicar no GitHub Pages

1. Faça upload de todos os arquivos deste pacote para o seu repositório no GitHub.
2. No repositório, acesse **Settings > Pages**.
3. Em **Branch**, selecione `main` e pasta `/ (root)` e salve.
4. O aplicativo ficará disponível online em poucos minutos sem precisar de build.

## Rodar localmente

```bash
npx serve .
```

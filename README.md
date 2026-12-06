# Plano Alimentar & IA — Controle de Porções

Aplicativo web prático (mobile-first) para gerenciamento de dieta com controle de porções por medidas caseiras (colheres, conchas, fatias e unidades), trava de segurança contra **alergia severa a amendoim**, adaptação para refeitório corporativo e assistente de **Inteligência Artificial** integrado.

## Funcionalidades

- **Plano Alimentar Pré-Configurado**:
  - **Pré-Treino**: 2 ovos cozidos + 2 fatias de pão de forma + 1 colher (sopa) de mel (alternativas: banana amassada com aveia ou apenas ovos cozidos).
  - **Almoço (Refeitório da Empresa)**: Arroz (3–4 colheres), Feijão (2–3 colheres / 1 concha), Proteína grelhada/cozida (1–2 porções) e Legumes/Verduras (metade do prato).
  - **Pós-Treino**: Whey com 1 fruta ou 2–3 ovos mexidos + 1 fatia de pão de forma (alternativa sem whey/iogurte: frango desfiado ou atum com pão).
  - **Ceia (Antes de Dormir)**: 2 ovos cozidos ou omelete leve com 2 ovos.
- **Trava Anti-Amendoim**: Bloqueio automático de termos relacionados a amendoim ao cadastrar novas refeições e selo visual de segurança.
- **Adicionar e Editar Refeições**: Crie novas refeições, edite porções e salve tudo localmente no navegador (`localStorage`).
- **IA Integrada (Gemini ou OpenAI)**: Configure sua chave de API direto nas configurações do app para pedir substituições na hora ou gerar novas refeições automaticamente em JSON e salvá-las com 1 clique.

## Como usar

### Opção 1: Direto no navegador / GitHub Pages
1. Faça upload dos arquivos deste repositório para o seu GitHub.
2. Ative o **GitHub Pages** em *Settings > Pages* (branch `main`, pasta `/ (root)`), ou abra `index.html` diretamente no navegador.

### Opção 2: Rodar localmente
```bash
npx serve .
```

## Como adicionar sua API de IA
1. Abra o aplicativo e clique em **Configurar IA** (ícone de engrenagem).
2. Escolha o provedor (**Google Gemini** recomendado ou **OpenAI / Compatível**).
3. Cole sua **API Key** (a chave fica salva apenas no `localStorage` do seu navegador).
4. Use a aba **Assistente IA** para conversar ou gerar novas refeições.

> **Aviso de Segurança**: Nunca suba sua API Key real para um repositório público do GitHub. Use o arquivo `.env.example` apenas como referência caso decida criar um backend próprio.

<p align="center">
  <img src="docs/logo_translator.png" alt="My Extension" width="150"/>


<h1 align="center">My Extension</h1>

<h3 align="center">Advanced Contextual Translation Browser Extension</h3>

[![Chrome Web Store](https://img.shields.io/badge/Chrome-Extension-4285F4?style=for-the-badge&logo=google-chrome&logoColor=white)](https://chrome.google.com/webstore)
[![Edge Add-ons](https://img.shields.io/badge/Edge-Extension-0078D4?style=for-the-badge&logo=microsoft-edge&logoColor=white)](https://microsoftedge.microsoft.com/addons)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)
[![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow?style=for-the-badge)]()

> **Translation that thinks with you.** Don't just translate words — understand technical concepts with real contextual depth, directly in your browser.
</p>
</div>

---

## 📋 Index

- [About the Project](#-sobre-o-projeto)
- [Features](#-funcionalidades)
- [Architecture & Technologies](#-arquitetura--tecnologias)
- [Prerequisites](#-pré-requisitos)
- [Installation](#-instalação)
- [How to Use](#-como-usar)
- [User Profiles](#-perfis-de-usuário)
- [Roadmap](#-roadmap)
- [Contributing](#-contribuindo)
- [License](#-licença)

---

## 🎯 About the Project

**Contextual-Translate-Extension** is a browser extension for Chrome and Edge that redefines what it means to "translate" technical content on the web. While traditional tools convert word for word, this extension acts as a **linguistic intelligence orchestrator** — understanding domain, context, and technical level to deliver not just a translation, but a **real understanding** of what is being read

### O problema que resolvemos

| Tradução Convencional | Murilo Ferrari Menezes |
|---|---|
| `hook` → "gancho" | `hook` → "Padrão do React para usar estado em componentes funcionais" |
| `payload` → "carga útil" | `payload` → "Dados transmitidos no corpo de uma requisição HTTP" |
| Traduz. | Explica, contextualiza e ensina. |

---

## ✨ Funcionalidades

### 🧠 1. Tradução Semântica com Camada de Explicação
> *Core Feature — o coração da extensão*

Mais do que traduzir, a extensão **explica o significado no contexto** em que o termo aparece.

**Como funciona:**
1. Selecione ou passe o mouse sobre qualquer termo na página
2. Um painel inteligente é exibido com:
   - ✅ **Tradução** — a conversão linguística precisa
   - 💡 **Explicação contextual** — o que o termo significa *neste* contexto específico
   - 🔬 **Exemplo aplicado** — uso real em código, frase ou cenário
   - 📊 **Nível técnico** — `Iniciante` / `Intermediário` / `Avançado`

```
Termo selecionado: "debounce"

┌────────────────────────────────────────────────────┐
│  🔤 Tradução: "debounce" (sem tradução direta)     
│  💡 Contexto: Técnica de otimização em JS que      
│     atrasa a execução de uma função até que o        
│     usuário pare de disparar eventos.          
│  🔬 Exemplo: useDebounce(search, 500ms)         
│  📊 Nível: Intermediário                          
└────────────────────────────────────────────────────┘
```

---

### 📚 2. Glossário Inteligente Adaptativo
> *Memória de aprendizado personalizada*

A extensão **aprende com você** ao longo do tempo, adaptando traduções com base no seu histórico e preferências.

**Capacidades:**
- 💾 **Salve termos** com suas próprias anotações e definições preferidas
- 🏷️ **Glossários por domínio** — organize seu vocabulário por área (ex: Programação, Medicina, Finanças, Jurídico)
- 🔁 **Traduções preferidas** — defina como *você* quer que um termo seja traduzido
- 🤖 **Sugestões automáticas** — a extensão sugere termos relevantes com base nos sites que você navega
- 📤 **Exportação** — exporte seu glossário em `.JSON` ou `.CSV` para uso externo

> **Insight estratégico:** Quanto mais você usa, mais a extensão se torna sua. O glossário personalizado é seu diferencial permanente.

---

### ⚙️ 3. Multi-Motor com Roteamento Inteligente
> *O orquestrador por baixo do capô*

A extensão integra múltiplos motores de tradução e decide automaticamente qual usar — equilibrando velocidade, custo e profundidade.

| Motor | Uso ideal | Quando é acionado |
|---|---|---|
| 🟦 **Google Translate** | Textos simples e rápidos | Conteúdo geral, alta velocidade |
| 🟪 **DeepL** | Precisão linguística elevada | Textos formais, documentação |
| 🟩 **OpenAI (GPT)** | Contexto técnico e explicação | Termos especializados, código, jargões |

**Comportamento automático:**
```
Texto detectado
     │
     ├── Simples / cotidiano  ──→  Google (velocidade)
     ├── Formal / literário   ──→  DeepL (qualidade)
     └── Técnico / código     ──→  OpenAI (inteligência)
```

O usuário também pode **alternar manualmente** o motor preferido a qualquer momento nas configurações.

---

## 🏗️ Arquitetura & Tecnologias

> *As tecnologias definitivas serão definidas durante a fase de especificação técnica. As sugestões abaixo refletem o stack recomendado para o escopo do projeto.*

### Stack Sugerido

```
📦 Extensão (Frontend)
├── TypeScript          — tipagem segura e manutenibilidade
├── React + Vite        — UI do painel de tradução
├── Tailwind CSS        — estilização rápida e consistente
└── Chrome Extensions Manifest V3

🔌 Integrações de API
├── OpenAI API          — tradução contextual e explicações
├── DeepL API           — tradução de alta qualidade
└── Google Cloud Translation API — tradução de alta velocidade

🗄️ Armazenamento
├── chrome.storage.sync — glossário sincronizado entre dispositivos
└── IndexedDB           — histórico e cache local

🔧 Tooling
├── ESLint + Prettier   — qualidade de código
├── Vitest              — testes unitários
└── Webpack / Vite      — bundling da extensão
```

---

## 📦 Pré-requisitos

Antes de instalar ou contribuir com o projeto, certifique-se de ter:

- **Navegador compatível:**
  - Google Chrome versão `114+`
  - Microsoft Edge versão `114+` (baseado em Chromium)
- **Para desenvolvimento:**
  - [Node.js](https://nodejs.org/) `v18+`
  - [npm](https://www.npmjs.com/) `v9+` ou [pnpm](https://pnpm.io/) `v8+`
  - **Chaves de API** dos serviços utilizados (OpenAI, DeepL, Google Cloud)

---

## 🚀 Instalação

### Opção A — Instalação para Usuário Final (em breve)

> A extensão será publicada na Chrome Web Store e na Microsoft Edge Add-ons. Quando disponível:

1. Acesse a loja da extensão pelo link no topo deste README
2. Clique em **"Adicionar ao Chrome"** ou **"Obter"** no Edge
3. Confirme as permissões solicitadas
4. O ícone da extensão aparecerá na barra de ferramentas

---

### Opção B — Build Local (para desenvolvedores)

```bash
# 1. Clone o repositório
git clone https://github.com/seu-usuario/murilo-ferrari-menezes.git
cd murilo-ferrari-menezes

# 2. Instale as dependências
npm install

# 3. Configure as variáveis de ambiente
cp .env.example .env
# Edite o arquivo .env com suas chaves de API

# 4. Build de desenvolvimento
npm run dev

# 5. Build de produção
npm run build
```

**Carregando no navegador (modo desenvolvedor):**

```
Chrome / Edge:
1. Acesse chrome://extensions  (ou edge://extensions)
2. Ative o "Modo do desenvolvedor" (canto superior direito)
3. Clique em "Carregar sem compactação"
4. Selecione a pasta /dist gerada pelo build
```

---

## 🧭 Como Usar

### Tradução rápida de um termo

1. Navegue até qualquer página em idioma estrangeiro
2. **Selecione** o texto ou **passe o mouse** sobre um termo
3. O painel de tradução aparecerá automaticamente
4. Explore as abas: **Tradução**, **Contexto**, **Exemplos**

### Salvando um termo no Glossário

1. No painel de tradução, clique em **"Salvar no Glossário"**
2. Escolha o domínio (ex: `Programação`)
3. Adicione anotações opcionais
4. O termo ficará disponível em **Extensão → Meu Glossário**

### Configurando o motor de tradução

1. Clique no ícone da extensão na barra de ferramentas
2. Acesse **Configurações → Motores de Tradução**
3. Defina o motor padrão ou ative o **Roteamento Automático**

---

## 👥 Perfis de Usuário

A extensão foi desenhada para três perfis principais:

### 👨‍💻 Desenvolvedor de Software
**Dor:** Documentações técnicas em inglês com jargões de frameworks, bibliotecas e padrões de arquitetura.
**Caso de uso:** Lendo a documentação do React, seleciona `useCallback` e recebe não apenas a tradução, mas uma explicação de quando e por que usar o hook com exemplos de código.

### 🎓 Estudante / Pesquisador
**Dor:** Artigos acadêmicos em inglês com terminologia científica densa.
**Caso de uso:** Lendo um paper de Machine Learning, seleciona `gradient descent` e recebe explicação contextualizada ao nível do texto lido (básico vs. avançado).

### 🏢 Profissional de Negócios
**Dor:** Relatórios corporativos, contratos e comunicações internacionais com termos jurídicos e financeiros.
**Caso de uso:** Revisando um contrato em inglês, seleciona `indemnification clause` e recebe tradução jurídica precisa com nota sobre implicações práticas.

---

## 🗺️ Roadmap

```
v0.1 — MVP
 ✅ Tradução básica via seleção de texto
 ✅ Integração com um motor (OpenAI)
 ✅ Painel popup com tradução + explicação

v0.2 — Glossário
 🔲 Salvar e organizar termos por domínio
 🔲 Exportação de glossário (JSON/CSV)
 🔲 Sincronização entre dispositivos

v0.3 — Multi-Motor
 🔲 Integração DeepL e Google Translate
 🔲 Roteamento automático por tipo de conteúdo
 🔲 Seleção manual de motor por usuário

v1.0 — Lançamento Público
 🔲 Publicação na Chrome Web Store
 🔲 Publicação na Edge Add-ons Store
 🔲 Onboarding interativo para novos usuários
 🔲 Suporte a múltiplos idiomas de destino
```

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Para contribuir:

1. Faça um **fork** do projeto
2. Crie uma branch para sua feature: `git checkout -b feature/minha-feature`
3. Faça commit das suas alterações: `git commit -m 'feat: adiciona minha feature'`
4. Faça push para a branch: `git push origin feature/minha-feature`
5. Abra um **Pull Request**

> Por favor, leia o arquivo [CONTRIBUTING.md](./CONTRIBUTING.md) antes de contribuir.

---

## 📄 Licença

Este projeto está licenciado sob a **MIT License** — veja o arquivo [LICENSE](./LICENSE) para detalhes.

---

<div align="center">

Feito com 🧠 e ☕ por **Murilo Ferrari Menezes**

*"Não traduzimos palavras. Traduzimos entendimento."*

</div>

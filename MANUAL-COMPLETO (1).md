# MANUAL-COMPLETO

> 22 manual(is) juntado(s) em 25/12/2026, 03:58:05 · 2 repetido(s) tirado(s)

## 📑 Índice

1. [COMO_BUILDAR.md](#como_buildarmd)
2. [COMO-BUILDAR-APK.md](#como-buildar-apkmd)
3. [GERAR-APK.md](#gerar-apkmd)
4. [MANUAL (2).md](#manual-2md)
5. [manual 1.3.md](#manual-13md)
6. [manual 1.5.md](#manual-15md)
7. [MANUAL_APK_ANDROID.md](#manual_apk_androidmd)
8. [MANUAL_APK_ORIENTADO.md](#manual_apk_orientadomd)
9. [MANUAL-COMPLETO.md](#manual-completomd)
10. [MANUAL.1.0.md](#manual10md)
11. [MANUAL.1.3.2.md](#manual132md)
12. [PLANO.md](#planomd)
13. [RELATORIO_CORRECOES.md](#relatorio_correcoesmd)
14. [replit.md](#replitmd)
15. [replit.md](#replitmd)
16. [cacabug.md](#cacabugmd)
17. [laboratorio.md](#laboratoriomd)
18. [meuchat.md](#meuchatmd)
19. [minisk.md](#miniskmd)
20. [sk-juridico-html.md](#sk-juridico-htmlmd)
21. [PEDIDO-PARA-A-IA.txt](#pedido-para-a-iatxt)
22. [RECEITA-MONTAR.md](#receita-montarmd)


---

# 📄 COMO_BUILDAR.md

# 📱 DevMobile — Como Gerar o APK

## Opção 1 — EAS Build (Expo Application Services) ✅ Recomendado

### Pré-requisitos
- Conta gratuita em https://expo.dev
- Node.js 20+ instalado
- `npm install -g eas-cli`

### Passos

```bash
# 1. Instalar dependências
npm install

# 2. Login no EAS
eas login

# 3. Configurar projeto (apenas primeira vez)
eas build:configure

# 4. Build APK (para testar — modo preview)
eas build --platform android --profile preview

# 5. Build AAB (para publicar na Play Store)
eas build --platform android --profile production
```

O APK/AAB fica disponível para download no painel do EAS em ~10 minutos.

---

## Opção 2 — Capacitor (build local) ✅ Para quem tem Android Studio

### Pré-requisitos
- Node.js 20+
- Android Studio + SDK instalado
- Java 17+

```bash
# 1. Instalar dependências
npm install
npm install @capacitor/core @capacitor/cli @capacitor/android

# 2. Build web
npx expo export -p web

# 3. Inicializar Capacitor (apenas primeira vez)
npx cap init DevMobile com.devmobile.ide --web-dir dist

# 4. Adicionar plataforma Android
npx cap add android

# 5. Sincronizar assets
npx cap sync android

# 6. Abrir no Android Studio para gerar APK
npx cap open android
# No Android Studio: Build → Generate Signed APK
```

---

## Opção 3 — GitHub Actions (build automático no GitHub)

O arquivo `.github/workflows/build-apk-eas.yml` já está configurado.

### Configurar secrets no GitHub:
- `EXPO_TOKEN` → https://expo.dev/accounts/[user]/settings/access-tokens

### Fazer o build:
- Push para o branch `main` aciona o build automaticamente
- Ou vá em Actions → Build APK (EAS) → Run workflow

---

## Opção 4 — Build local com Gradle (sem EAS)

O arquivo `.github/workflows/build-apk-local.yml` usa Capacitor + Gradle localmente.

```bash
# Requer Android SDK configurado com ANDROID_HOME
npm run build:apk  # se configurado no package.json
```

---

## 🔧 Configuração antes de buildar

1. Copie `.env.example` para `.env`
2. Preencha as chaves de IA que desejar
3. Configure `EXPO_PUBLIC_DOMAIN` se usar servidor
4. Para Neon DB: preencha `DATABASE_URL`

---

## 📦 Estrutura de rotas diretas (sem servidor Replit)

O app funciona 100% offline. As IAs chamam diretamente os provedores:

| Provedor | Detecção | Endpoint direto |
|---|---|---|
| Google Gemini | `AIza...` | `generativelanguage.googleapis.com` |
| Groq | `gsk_...` | `api.groq.com/openai/v1` |
| OpenAI | `sk-...` | `api.openai.com/v1` |
| Anthropic | `sk-ant-...` | `api.anthropic.com/v1` |
| OpenRouter | `sk-or-...` | `openrouter.ai/api/v1` |
| Perplexity | `pplx-...` | `api.perplexity.ai` |
| xAI/Grok | `xai-...` | `api.x.ai/v1` |
| DeepSeek | `sk-...` (deepseek) | `api.deepseek.com/v1` |

Todos os dados ficam localmente no dispositivo via AsyncStorage + SQLite.
# Como Gerar o APK do DevMobile com EAS Build

## Pré-requisitos

1. Conta no Expo (https://expo.dev) — owner: `maikonrocha`
2. EAS CLI instalado: `npm install -g eas-cli`
3. Node.js 20+
4. Conectado à internet

---

## Passo a Passo: Gerar APK

### 1. Entrar na conta Expo
```bash
eas login
# Email: (sua conta Expo)
# Senha: (sua senha)
```

### 2. Instalar dependências
```bash
cd DevMobile  # pasta do projeto
npm install   # ou pnpm install
```

### 3. Gerar APK (perfil "preview")
```bash
eas build --platform android --profile preview
```

- O EAS vai subir o código para os servidores Expo
- A build demora ~10-20 minutos
- Ao final, aparece um link para baixar o `.apk`

### 4. Baixar e instalar no celular
- Acesse o link gerado (ou veja em https://expo.dev/accounts/maikonrocha/projects)
- Baixe o `.apk` no celular
- Habilite "Instalar de fontes desconhecidas" nas configurações
- Instale o APK

---

## Perfis de Build

| Perfil | Formato | Uso |
|--------|---------|-----|
| `preview` | APK | Testes no celular (recomendado) |
| `production` | AAB | Publicar na Play Store |
| `development` | APK | Desenvolvimento com DevClient |

---

## Configuração do Servidor (Opcional)

O DevMobile funciona **100% sem servidor** com:
- JavaScript local via Hermes Engine (`js> código`)
- SQLite local no celular (`sql> query`)
- Editor de código completo offline

Se quiser conectar um servidor para `npm install`, `node`, `python`:
1. Abra o app → ⚙️ Configurações
2. Seção "Servidor API"
3. Cole a URL do seu servidor (ex: VPS, Railway, Render)
4. Salvar e testar conexão

O app nunca ficará vinculado ao Replit — use qualquer servidor.

---

## Informações do Projeto

- **Package:** `com.devmobile.ide`
- **Expo Owner:** `maikonrocha`
- **Project ID:** `13df5db9-8f1a-421b-aadc-976799facd31`
- **SDK:** Expo 54
- **Versão:** 2.7.7 (versionCode: 42)

# DevMobile — Manual Completo de Build
**App:** DevMobile IDE  
**Versão:** 2.8.0  
**Package:** `com.devmobile.ide`  
**Owner Expo:** `maikon12`  
**Project ID:** `57007145-e348-4887-84e6-3c20644f5ec4`

---

## SUMÁRIO

1. [Pré-requisitos](#1-pré-requisitos)
2. [Configurar variáveis de ambiente (.env)](#2-configurar-variáveis-de-ambiente)
3. [Método 1 — EAS Build (Expo) — APK na nuvem](#3-método-1--eas-build-expo)
4. [Método 2 — Capacitor — APK local no PC](#4-método-2--capacitor-apk-local)
5. [Solução de problemas comuns](#5-solução-de-problemas-comuns)
6. [Estrutura do projeto](#6-estrutura-do-projeto)
7. [Chaves de API necessárias](#7-chaves-de-api)

---

## 1. Pré-requisitos

### Para os dois métodos:
- **Node.js 20+** → https://nodejs.org
- **pnpm** → `npm install -g pnpm`
- **Git** → https://git-scm.com

### Só para Método 1 (EAS):
- Conta no **Expo** → https://expo.dev (gratuita)
- **EXPO_TOKEN** → https://expo.dev/accounts/maikon12/settings/access-tokens

### Só para Método 2 (Capacitor):
- **Android Studio** → https://developer.android.com/studio
- **JDK 17+** (vem com Android Studio)
- **Android SDK** configurado (SDK 33 ou superior)

---

## 2. Configurar variáveis de ambiente

### 2.1 Copie o arquivo de exemplo:
```bash
cp .env.example .env
```

### 2.2 Edite o `.env` com suas chaves:

```env
# Modo do app (deixe como cloud para usar o servidor)
EXPO_PUBLIC_APP_MODE=cloud
EXPO_PUBLIC_API_STRATEGY=cloud

# Sua chave de IA favorita (pelo menos uma):
EXPO_PUBLIC_GEMINI_KEY=AIzaSy...       # Grátis: https://aistudio.google.com/apikey
EXPO_PUBLIC_GROQ_KEY=gsk_...           # Grátis: https://console.groq.com
EXPO_PUBLIC_OPENAI_KEY=sk-...          # Pago: https://platform.openai.com
EXPO_PUBLIC_ANTHROPIC_KEY=sk-ant-...   # Pago: https://console.anthropic.com

# GitHub (opcional, para push/import de projetos):
EXPO_PUBLIC_GITHUB_TOKEN=ghp_...
EXPO_PUBLIC_GITHUB_USER=seu_usuario

# EAS (só para Método 1):
EXPO_TOKEN=seu_expo_token_aqui
```

> **Dica grátis:** Use Gemini (Google) ou Groq — ambos têm plano gratuito generoso.

---

## 3. Método 1 — EAS Build (Expo)

Gera o APK na nuvem da Expo. Não precisa de Android Studio instalado.

### 3.1 Instalar dependências:
```bash
# Dentro da pasta do projeto (artifacts/mobile ou raiz se extraiu o zip):
npm install
```

### 3.2 Fazer login no Expo:
```bash
npx eas-cli login
# ou com token:
export EXPO_TOKEN=seu_token_aqui
```

### 3.3 Verificar login:
```bash
npx eas-cli whoami
# Deve mostrar: maikon12
```

### 3.4 Disparar o build (APK):
```bash
EAS_NO_VCS=1 EXPO_TOKEN=$EXPO_TOKEN npx eas-cli build \
  --platform android \
  --profile preview \
  --non-interactive \
  --no-wait
```

> `--no-wait` retorna imediatamente. Acompanhe em:
> https://expo.dev/accounts/maikon12/projects/app-ide/builds

### 3.5 Ver status do build:
```bash
npx eas-cli build:list --platform android --limit 5
```

### 3.6 Quando terminar:
- Acesse o link do build no painel Expo
- Clique em **Download** para baixar o `.apk`
- Transfira para o Android e instale (habilite "fontes desconhecidas" nas configurações)

### Perfis disponíveis no eas.json:
| Perfil | Tipo | Uso |
|--------|------|-----|
| `preview` | APK | Teste rápido, instala direto |
| `development` | APK + Dev Client | Desenvolvimento com hot-reload |
| `production` | AAB | Publicar na Play Store |

---

## 4. Método 2 — Capacitor (APK local)

Gera o APK diretamente no seu PC com Android Studio. **Não usa créditos EAS.**

### 4.1 Pré-requisito: Android Studio
1. Baixe e instale: https://developer.android.com/studio
2. Abra o Android Studio → SDK Manager → instale **Android SDK 33**
3. Configure as variáveis de ambiente:

```bash
# Linux/Mac — adicione no ~/.bashrc ou ~/.zshrc:
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/emulator

# Windows — adicione nas variáveis de sistema:
# ANDROID_HOME = C:\Users\SeuNome\AppData\Local\Android\Sdk
# PATH += %ANDROID_HOME%\platform-tools
```

### 4.2 Instalar dependências:
```bash
npm install
```

### 4.3 Instalar CLI do Capacitor:
```bash
npm install -g @capacitor/cli
```

### 4.4 Gerar o build web (Expo → HTML/JS):
```bash
npx expo export --platform web
```
> Isso cria a pasta `dist/` com o app compilado.

### 4.5 Sincronizar com Capacitor:
```bash
npx cap sync android
```
> Se a pasta `android/` não existir ainda:
> ```bash
> npx cap add android
> npx cap sync android
> ```

### 4.6 Gerar o APK pelo Android Studio:
```bash
npx cap open android
```
Isso abre o Android Studio. Dentro dele:
1. Aguarde o projeto carregar (Gradle sync)
2. Menu: **Build → Build Bundle(s)/APK(s) → Build APK(s)**
3. Quando terminar: clique em **locate** para encontrar o APK

**Localização do APK gerado:**
```
android/app/build/outputs/apk/debug/app-debug.apk
```

### 4.7 Gerar APK de release (assinado):
```bash
# Dentro do Android Studio:
# Build → Generate Signed Bundle/APK → APK → preencha keystore → Release
```

### 4.8 Instalar via linha de comando (se tiver ADB):
```bash
adb install android/app/build/outputs/apk/debug/app-debug.apk
```

---

## 5. Solução de problemas comuns

### EAS Build — "Unable to resolve module react-native"
**Causa:** metro.config.js procurava na pasta errada.
**Status:** JÁ CORRIGIDO no `metro.config.js` deste projeto.

### EAS Build — "Invalid project ID"
```bash
npx eas-cli init
# Confirme: owner=maikon12, slug=app-ide
```

### EAS Build — "Not logged in"
```bash
export EXPO_TOKEN=seu_token
npx eas-cli whoami
```

### Capacitor — "SDK location not found"
1. Crie o arquivo `android/local.properties`:
```
sdk.dir=/home/SEU_USUARIO/Android/Sdk
# Windows: sdk.dir=C\:\\Users\\SEU_USUARIO\\AppData\\Local\\Android\\Sdk
```

### Capacitor — Gradle sync falhou
```bash
cd android
./gradlew clean
cd ..
npx cap sync android
```

### App abre tela branca
- Verifique se o `dist/` foi gerado antes do `cap sync`
- Reexecute: `npx expo export --platform web && npx cap sync android`

### Erro de permissão no Android (instalar APK):
- Vá em Configurações → Segurança → **Instalar apps desconhecidos**
- Habilite para o gerenciador de arquivos ou navegador

---

## 6. Estrutura do projeto

```
artifacts/mobile/           ← Raiz do projeto mobile
├── app/                    ← Telas (Expo Router)
│   └── (tabs)/
│       ├── index.tsx       ← Tela inicial / Explorer de projetos
│       ├── editor.tsx      ← Editor de código (Monaco)
│       ├── ai.tsx          ← Chat com IA
│       ├── terminal.tsx    ← Terminal
│       ├── browser.tsx     ← Navegador embutido
│       ├── tasks.tsx       ← Gerenciador de tarefas
│       ├── plugins.tsx     ← Plugins e extensões
│       ├── pwa.tsx         ← Gerenciador de PWA
│       └── settings.tsx    ← Configurações (tokens, API etc)
├── components/             ← Componentes reutilizáveis
│   ├── APKBuilderModal.tsx ← Modal de build APK (dispara EAS)
│   ├── AIChat.tsx          ← Interface de IA
│   ├── CodeEditor.tsx      ← Editor principal
│   ├── GitHubModal.tsx     ← Push/Import GitHub
│   └── Terminal.tsx        ← Terminal embutido
├── context/
│   └── AppContext.tsx      ← Estado global (projetos, configs)
├── services/
│   ├── githubService.ts    ← Integração GitHub API
│   ├── storageService.ts   ← Persistência local (SQLite)
│   └── runtimeMode.ts      ← Detecção de ambiente
├── app.json                ← Configuração Expo
├── eas.json                ← Perfis de build EAS
├── capacitor.config.ts     ← Configuração Capacitor
├── metro.config.js         ← Config Metro (monorepo-aware)
├── .env.example            ← Modelo de variáveis de ambiente
└── package.json            ← Dependências
```

---

## 7. Chaves de API

### IA (pelo menos uma):

| Provedor | Onde obter | Custo |
|----------|-----------|-------|
| **Google Gemini** | https://aistudio.google.com/apikey | Grátis |
| **Groq** | https://console.groq.com/keys | Grátis |
| OpenAI | https://platform.openai.com/api-keys | Pago |
| Anthropic | https://console.anthropic.com/settings/keys | Pago |
| OpenRouter | https://openrouter.ai/keys | Grátis + Pago |
| xAI / Grok | https://console.x.ai | Pago |

### GitHub (opcional):
- Acesse: https://github.com/settings/tokens
- Crie um token com permissões: `repo`, `workflow`
- Cole em: `EXPO_PUBLIC_GITHUB_TOKEN`

### Expo (só EAS Build):
- Acesse: https://expo.dev/accounts/maikon12/settings/access-tokens
- Crie um token de acesso
- Cole em: `EXPO_TOKEN`

---

## Comandos rápidos (resumo)

```bash
# Instalar tudo:
npm install

# Rodar localmente (precisa do Expo Go no celular):
npx expo start

# Build APK via EAS (nuvem):
EAS_NO_VCS=1 EXPO_TOKEN=seu_token npx eas-cli build --platform android --profile preview

# Build via Capacitor (local):
npx expo export --platform web
npx cap sync android
npx cap open android   # abre Android Studio → Build APK

# Ver builds EAS:
npx eas-cli build:list --platform android --limit 5

# Verificar login EAS:
npx eas-cli whoami
```

---

**DevMobile v2.8.0** | IDE mobile completo para Android

# Como gerar o APK do DevMobile (instalar no celular sem Expo Go)

## O que você precisa
- Computador ou notebook com internet
- Conta gratuita no Expo (expo.dev)
- Node.js instalado (nodejs.org)

---

## Passo a passo

### 1. Crie sua conta gratuita no Expo
Acesse https://expo.dev e clique em **Sign Up** (é grátis).

### 2. Instale o EAS CLI no computador
Abra o terminal (Prompt de Comando ou PowerShell no Windows) e rode:
```
npm install -g eas-cli
```

### 3. Entre na sua conta Expo
```
eas login
```
Digite seu e-mail e senha do expo.dev.

### 4. Vá até a pasta do DevMobile
```
cd DevMobile-CORRIGIDO
```
(ou onde você descompactou o ZIP)

### 5. Gere o APK na nuvem (GRÁTIS)
```
eas build --platform android --profile preview
```

Responda as perguntas:
- "Would you like to automatically create an EAS project?" → **Y**
- "Generate a new Android Keystore?" → **Y**

O processo leva uns **15 a 20 minutos** na nuvem da Expo.

### 6. Baixe e instale o APK
Quando terminar, o terminal vai mostrar um link para baixar o `.apk`.
Transfira o arquivo para o celular e instale.

> No Android: Configurações → Segurança → Permitir fontes desconhecidas

---

## Plano gratuito da Expo
- 30 builds por mês gratuitamente
- APK gerado na nuvem sem precisar instalar Android Studio
- Não precisa do Replit para nada

---

## Dúvidas?
O APK gerado é um app real, independente, sem precisar de Expo Go nem Replit.
Funciona igual qualquer app instalado da Play Store.


# DevMobile — Plano de Arquitetura Local
**Versão 2.6.0 | Documento principal de referência**

---

## OBJETIVO PRINCIPAL

O DevMobile é um IDE completo que roda **diretamente no celular**.
Todos os dados são salvos **no próprio celular** (AsyncStorage).
O app **não depende do servidor Replit** para funcionar — o Replit é apenas ambiente de desenvolvimento.

---

## ONDE OS DADOS SÃO SALVOS

**Tudo fica salvo no celular, dentro do app, em AsyncStorage:**

| O que | Chave no AsyncStorage |
|---|---|
| Projetos + arquivos | `@devmobile/projects` |
| Provedores de IA | `@devmobile/ai_providers` |
| Config Git/GitHub | `@devmobile/git_configs` |
| Configurações | `@devmobile/settings` |
| Memória da Jasmim | `@devmobile/ai_memory` |
| Projeto/arquivo ativos | `@devmobile/active_project_id` |

Salvamento automático: a cada 1,5 segundos durante digitação + imediatamente ao trocar de arquivo + imediatamente ao fechar/minimizar o app (`AppState`).

---

## MODOS DE OPERAÇÃO

### Modo LOCAL (padrão — sem nenhum servidor)
O que funciona SEM o servidor Replit:
- Editor de código completo (com syntax highlight)
- Todos os projetos e arquivos
- Gerenciador de projetos
- GitHub / GitLab (clone, push, pull) — API direto do GitHub, sem backend
- Assistente de IA Jasmim — com qualquer provedor configurado
- IA Gratuita (Gemini Cortesia) — sem precisar de chave
- Tarefas (Taski)
- Checkpoints / histórico
- Exportar ZIP
- Importar ZIP / TAR / arquivos
- Preview HTML local
- Playground HTML
- Manual completo

### Modo REMOTO (opcional — com servidor)
Funciona APENAS se houver servidor configurado (Replit ativo, ou Termux local):
- Terminal Linux real
- Preview de servidor (Node.js / Python rodando)
- VS Code (code-server) via WebView
- Upload/download de arquivos para o servidor
- Banco de dados remoto (Neon/PostgreSQL)

---

## CONFIGURAÇÃO DE PORTAS

```
Porta local padrão (API/terminal): 8080
Porta code-server (VS Code):       3001
Porta preview:                     8080

URL local (Termux ou API no celular):
  http://127.0.0.1:8080

URL auto-detectada pelo app (prioridade):
  1. EXPO_PUBLIC_API_BASE_URL  (env var fixa — se definida)
  2. customServerUrl           (configurado nas settings do app)
  3. http://localhost:8080     (Termux local — ping automático)
  4. https://<EXPO_PUBLIC_DOMAIN> (servidor Replit — fallback)
  5. vazio                     (modo offline puro)
```

**IMPORTANTE:** A porta correta para o servidor local é **8080**, não 18115.
O arquivo `runtimeMode.ts` foi corrigido para usar 8080 como padrão.

---

## EDITORES E VISUALIZADORES (funcionam sem o servidor Replit)

### Editor local embutido
- Componente `CodeEditor.tsx`
- Syntax highlighting para JS, TS, Python, HTML, CSS, JSON, etc.
- Auto-save robusto (1,5s + troca de arquivo + background)
- **Roda 100% local, sem nenhum servidor**

### VS Code Web (via WebView — sem instalar nada)
- URL: `https://github.dev/{usuario}/{repo}`
- Roda no navegador/WebView do celular
- Requer internet (acessa github.dev), mas NÃO requer o servidor Replit
- Disponível na aba "Push para GitHub" após enviar o projeto

### StackBlitz (via WebView — sem instalar nada)
- URL: `https://stackblitz.com/github/{usuario}/{repo}`
- VS Code + Node.js + npm rodando no navegador
- Requer internet, NÃO requer o servidor Replit

### Gitpod (via WebView — sem instalar nada)
- URL: `https://gitpod.io/#https://github.com/{usuario}/{repo}`
- Terminal Linux completo (50h grátis/mês)
- Requer internet, NÃO requer o servidor Replit

### code-server real (VS Code completo — requer servidor local)
- Precisa do processo `code-server` rodando localmente
- No Replit: roda na porta 3001, proxied pelo api-server
- No celular: possível via Termux (futuro)
- Sem processo servindo = sem code-server. Não tem como contornar.

---

## TERMINAL

### Sem servidor (modo atual no APK)
- Mostra banner "Sem servidor"
- Permite digitar e copiar comandos (para colar no Termux separado)
- Não trava nem mostra tela vermelha

### Com servidor Termux (futuro)
- Instalar Termux pelo F-Droid (NÃO pela Play Store — versão desatualizada)
- Configurar servidor local na porta 8080
- O app detecta automaticamente via ping em `localhost:8080`

### Com servidor Replit (desenvolvimento)
- URL: `https://<seu-domínio>.replit.dev`
- Configurar em Settings > URL do servidor customizado

---

## GITHUB / REPOSITÓRIO (funciona sem o servidor Replit)

O GitHub é chamado **diretamente** pelo app, sem passar pelo backend:
- Clone público/privado → `api.github.com` direto
- Push → `api.github.com` direto
- GitHub Pages → `api.github.com` direto
- Arquivos binários → armazenados como base64

Token necessário apenas para repos privados e para push/Pages.

---

## ARQUIVOS CRÍTICOS

```
artifacts/mobile/
├── context/AppContext.tsx        — persistência, projetos, arquivos, save
├── components/CodeEditor.tsx     — editor local, auto-save robusto
├── hooks/useApiBase.ts           — URL da API (local/remoto/offline)
├── services/apiBase.ts           — lógica de URL por estratégia
├── services/runtimeMode.ts       — portas e modo de operação (PORTA: 8080)
├── services/githubService.ts     — GitHub direto (sem backend)
├── components/Terminal.tsx       — terminal (graceful sem servidor)
├── components/PreviewPanel.tsx   — preview (graceful sem servidor)
├── components/VSCodeView.tsx     — code-server WebView
├── app/(tabs)/plugins.tsx        — plugins (modo simulação sem servidor)
├── app/(tabs)/settings.tsx       — configurações locais
└── app.json                      — v2.6.0, versionCode 34, owner maikon1
```

---

## RESULTADO ESPERADO DO APK

- App abre sem depender do servidor Replit
- Editor funciona 100% offline
- Projetos e arquivos salvos no celular (não somem ao fechar)
- GitHub funciona direto (clone, push, Pages)
- Terminal mostra aviso elegante quando sem servidor
- VS Code / StackBlitz / Gitpod abrem no navegador após push para GitHub
- IA funciona com provedor configurado (Gemini Cortesia é gratuito sem chave)

---

## BUILD EAS

```bash
cd artifacts/mobile
EAS_NO_VCS=1 EAS_SKIP_AUTO_FINGERPRINT=1 \
  eas build --platform android --profile preview --non-interactive --no-wait
```

Conta: maikon1 (meulegale1@gmail.com)
Projeto EAS: 494d3229-54ec-4f5e-842e-93cc706a6b21
Acompanhar: https://expo.dev/accounts/maikon1/projects/app-ide/builds

# DevMobile — Manual Completo de Build
**App:** DevMobile IDE  
**Versão:** 2.8.0  
**Package:** `com.devmobile.ide`  
**Owner Expo:** `maikon12`  
**Project ID:** `57007145-e348-4887-84e6-3c20644f5ec4`

---

## SUMÁRIO

1. [Pré-requisitos](#1-pré-requisitos)
2. [Configurar variáveis de ambiente (.env)](#2-configurar-variáveis-de-ambiente)
3. [Método 1 — EAS Build (Expo) — APK na nuvem](#3-método-1--eas-build-expo)
4. [Método 2 — Capacitor — APK local no PC](#4-método-2--capacitor-apk-local)
5. [Solução de problemas comuns](#5-solução-de-problemas-comuns)
6. [Estrutura do projeto](#6-estrutura-do-projeto)
7. [Chaves de API necessárias](#7-chaves-de-api)

---

## 1. Pré-requisitos

### Para os dois métodos:
- **Node.js 20+** → https://nodejs.org
- **pnpm** → `npm install -g pnpm`
- **Git** → https://git-scm.com

### Só para Método 1 (EAS):
- Conta no **Expo** → https://expo.dev (gratuita)
- **EXPO_TOKEN** → https://expo.dev/accounts/maikon12/settings/access-tokens

### Só para Método 2 (Capacitor):
- **Android Studio** → https://developer.android.com/studio
- **JDK 17+** (vem com Android Studio)
- **Android SDK** configurado (SDK 33 ou superior)

---

## 2. Configurar variáveis de ambiente

### 2.1 Copie o arquivo de exemplo:
```bash
cp .env.example .env
```

### 2.2 Edite o `.env` com suas chaves:

```env
# Modo do app (deixe como cloud para usar o servidor)
EXPO_PUBLIC_APP_MODE=cloud
EXPO_PUBLIC_API_STRATEGY=cloud

# Sua chave de IA favorita (pelo menos uma):
EXPO_PUBLIC_GEMINI_KEY=AIzaSy...       # Grátis: https://aistudio.google.com/apikey
EXPO_PUBLIC_GROQ_KEY=gsk_...           # Grátis: https://console.groq.com
EXPO_PUBLIC_OPENAI_KEY=sk-...          # Pago: https://platform.openai.com
EXPO_PUBLIC_ANTHROPIC_KEY=sk-ant-...   # Pago: https://console.anthropic.com

# GitHub (opcional, para push/import de projetos):
EXPO_PUBLIC_GITHUB_TOKEN=ghp_...
EXPO_PUBLIC_GITHUB_USER=seu_usuario

# EAS (só para Método 1):
EXPO_TOKEN=seu_expo_token_aqui
```

> **Dica grátis:** Use Gemini (Google) ou Groq — ambos têm plano gratuito generoso.

---

## 3. Método 1 — EAS Build (Expo)

Gera o APK na nuvem da Expo. Não precisa de Android Studio instalado.

### 3.1 Instalar dependências:
```bash
# Dentro da pasta do projeto (artifacts/mobile ou raiz se extraiu o zip):
npm install
```

### 3.2 Fazer login no Expo:
```bash
npx eas-cli login
# ou com token:
export EXPO_TOKEN=seu_token_aqui
```

### 3.3 Verificar login:
```bash
npx eas-cli whoami
# Deve mostrar: maikon12
```

### 3.4 Disparar o build (APK):
```bash
EAS_NO_VCS=1 EXPO_TOKEN=$EXPO_TOKEN npx eas-cli build \
  --platform android \
  --profile preview \
  --non-interactive \
  --no-wait
```

> `--no-wait` retorna imediatamente. Acompanhe em:
> https://expo.dev/accounts/maikon12/projects/app-ide/builds

### 3.5 Ver status do build:
```bash
npx eas-cli build:list --platform android --limit 5
```

### 3.6 Quando terminar:
- Acesse o link do build no painel Expo
- Clique em **Download** para baixar o `.apk`
- Transfira para o Android e instale (habilite "fontes desconhecidas" nas configurações)

### Perfis disponíveis no eas.json:
| Perfil | Tipo | Uso |
|--------|------|-----|
| `preview` | APK | Teste rápido, instala direto |
| `development` | APK + Dev Client | Desenvolvimento com hot-reload |
| `production` | AAB | Publicar na Play Store |

---

## 4. Método 2 — Capacitor (APK local)

Gera o APK diretamente no seu PC com Android Studio. **Não usa créditos EAS.**

### 4.1 Pré-requisito: Android Studio
1. Baixe e instale: https://developer.android.com/studio
2. Abra o Android Studio → SDK Manager → instale **Android SDK 33**
3. Configure as variáveis de ambiente:

```bash
# Linux/Mac — adicione no ~/.bashrc ou ~/.zshrc:
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/emulator

# Windows — adicione nas variáveis de sistema:
# ANDROID_HOME = C:\Users\SeuNome\AppData\Local\Android\Sdk
# PATH += %ANDROID_HOME%\platform-tools
```

### 4.2 Instalar dependências:
```bash
npm install
```

### 4.3 Instalar CLI do Capacitor:
```bash
npm install -g @capacitor/cli
```

### 4.4 Gerar o build web (Expo → HTML/JS):
```bash
npx expo export --platform web
```
> Isso cria a pasta `dist/` com o app compilado.

### 4.5 Sincronizar com Capacitor:
```bash
npx cap sync android
```
> Se a pasta `android/` não existir ainda:
> ```bash
> npx cap add android
> npx cap sync android
> ```

### 4.6 Gerar o APK pelo Android Studio:
```bash
npx cap open android
```
Isso abre o Android Studio. Dentro dele:
1. Aguarde o projeto carregar (Gradle sync)
2. Menu: **Build → Build Bundle(s)/APK(s) → Build APK(s)**
3. Quando terminar: clique em **locate** para encontrar o APK

**Localização do APK gerado:**
```
android/app/build/outputs/apk/debug/app-debug.apk
```

### 4.7 Gerar APK de release (assinado):
```bash
# Dentro do Android Studio:
# Build → Generate Signed Bundle/APK → APK → preencha keystore → Release
```

### 4.8 Instalar via linha de comando (se tiver ADB):
```bash
adb install android/app/build/outputs/apk/debug/app-debug.apk
```

---

## 5. Solução de problemas comuns

### EAS Build — "Unable to resolve module react-native"
**Causa:** metro.config.js procurava na pasta errada.
**Status:** JÁ CORRIGIDO no `metro.config.js` deste projeto.

### EAS Build — "Invalid project ID"
```bash
npx eas-cli init
# Confirme: owner=maikon12, slug=app-ide
```

### EAS Build — "Not logged in"
```bash
export EXPO_TOKEN=seu_token
npx eas-cli whoami
```

### Capacitor — "SDK location not found"
1. Crie o arquivo `android/local.properties`:
```
sdk.dir=/home/SEU_USUARIO/Android/Sdk
# Windows: sdk.dir=C\:\\Users\\SEU_USUARIO\\AppData\\Local\\Android\\Sdk
```

### Capacitor — Gradle sync falhou
```bash
cd android
./gradlew clean
cd ..
npx cap sync android
```

### App abre tela branca
- Verifique se o `dist/` foi gerado antes do `cap sync`
- Reexecute: `npx expo export --platform web && npx cap sync android`

### Erro de permissão no Android (instalar APK):
- Vá em Configurações → Segurança → **Instalar apps desconhecidos**
- Habilite para o gerenciador de arquivos ou navegador

---

## 6. Estrutura do projeto

```
artifacts/mobile/           ← Raiz do projeto mobile
├── app/                    ← Telas (Expo Router)
│   └── (tabs)/
│       ├── index.tsx       ← Tela inicial / Explorer de projetos
│       ├── editor.tsx      ← Editor de código (Monaco)
│       ├── ai.tsx          ← Chat com IA
│       ├── terminal.tsx    ← Terminal
│       ├── browser.tsx     ← Navegador embutido
│       ├── tasks.tsx       ← Gerenciador de tarefas
│       ├── plugins.tsx     ← Plugins e extensões
│       ├── pwa.tsx         ← Gerenciador de PWA
│       └── settings.tsx    ← Configurações (tokens, API etc)
├── components/             ← Componentes reutilizáveis
│   ├── APKBuilderModal.tsx ← Modal de build APK (dispara EAS)
│   ├── AIChat.tsx          ← Interface de IA
│   ├── CodeEditor.tsx      ← Editor principal
│   ├── GitHubModal.tsx     ← Push/Import GitHub
│   └── Terminal.tsx        ← Terminal embutido
├── context/
│   └── AppContext.tsx      ← Estado global (projetos, configs)
├── services/
│   ├── githubService.ts    ← Integração GitHub API
│   ├── storageService.ts   ← Persistência local (SQLite)
│   └── runtimeMode.ts      ← Detecção de ambiente
├── app.json                ← Configuração Expo
├── eas.json                ← Perfis de build EAS
├── capacitor.config.ts     ← Configuração Capacitor
├── metro.config.js         ← Config Metro (monorepo-aware)
├── .env.example            ← Modelo de variáveis de ambiente
└── package.json            ← Dependências
```

---

## 7. Chaves de API

### IA (pelo menos uma):

| Provedor | Onde obter | Custo |
|----------|-----------|-------|
| **Google Gemini** | https://aistudio.google.com/apikey | Grátis |
| **Groq** | https://console.groq.com/keys | Grátis |
| OpenAI | https://platform.openai.com/api-keys | Pago |
| Anthropic | https://console.anthropic.com/settings/keys | Pago |
| OpenRouter | https://openrouter.ai/keys | Grátis + Pago |
| xAI / Grok | https://console.x.ai | Pago |

### GitHub (opcional):
- Acesse: https://github.com/settings/tokens
- Crie um token com permissões: `repo`, `workflow`
- Cole em: `EXPO_PUBLIC_GITHUB_TOKEN`

### Expo (só EAS Build):
- Acesse: https://expo.dev/accounts/maikon12/settings/access-tokens
- Crie um token de acesso
- Cole em: `EXPO_TOKEN`

---

## Comandos rápidos (resumo)

```bash
# Instalar tudo:
npm install

# Rodar localmente (precisa do Expo Go no celular):
npx expo start

# Build APK via EAS (nuvem):
EAS_NO_VCS=1 EXPO_TOKEN=seu_token npx eas-cli build --platform android --profile preview

# Build via Capacitor (local):
npx expo export --platform web
npx cap sync android
npx cap open android   # abre Android Studio → Build APK

# Ver builds EAS:
npx eas-cli build:list --platform android --limit 5

# Verificar login EAS:
npx eas-cli whoami
```

---

**DevMobile v2.8.0** | IDE mobile completo para Android

---

# 📄 COMO-BUILDAR-APK.md

# Como Gerar o APK do DevMobile com EAS Build

## Pré-requisitos

1. Conta no Expo (https://expo.dev) — owner: `maikonrocha`
2. EAS CLI instalado: `npm install -g eas-cli`
3. Node.js 20+
4. Conectado à internet

---

## Passo a Passo: Gerar APK

### 1. Entrar na conta Expo
```bash
eas login
# Email: (sua conta Expo)
# Senha: (sua senha)
```

### 2. Instalar dependências
```bash
cd DevMobile  # pasta do projeto
npm install   # ou pnpm install
```

### 3. Gerar APK (perfil "preview")
```bash
eas build --platform android --profile preview
```

- O EAS vai subir o código para os servidores Expo
- A build demora ~10-20 minutos
- Ao final, aparece um link para baixar o `.apk`

### 4. Baixar e instalar no celular
- Acesse o link gerado (ou veja em https://expo.dev/accounts/maikonrocha/projects)
- Baixe o `.apk` no celular
- Habilite "Instalar de fontes desconhecidas" nas configurações
- Instale o APK

---

## Perfis de Build

| Perfil | Formato | Uso |
|--------|---------|-----|
| `preview` | APK | Testes no celular (recomendado) |
| `production` | AAB | Publicar na Play Store |
| `development` | APK | Desenvolvimento com DevClient |

---

## Configuração do Servidor (Opcional)

O DevMobile funciona **100% sem servidor** com:
- JavaScript local via Hermes Engine (`js> código`)
- SQLite local no celular (`sql> query`)
- Editor de código completo offline

Se quiser conectar um servidor para `npm install`, `node`, `python`:
1. Abra o app → ⚙️ Configurações
2. Seção "Servidor API"
3. Cole a URL do seu servidor (ex: VPS, Railway, Render)
4. Salvar e testar conexão

O app nunca ficará vinculado ao Replit — use qualquer servidor.

---

## Informações do Projeto

- **Package:** `com.devmobile.ide`
- **Expo Owner:** `maikonrocha`
- **Project ID:** `13df5db9-8f1a-421b-aadc-976799facd31`
- **SDK:** Expo 54
- **Versão:** 2.7.7 (versionCode: 42)

# DevMobile — Manual Completo de Build
**App:** DevMobile IDE  
**Versão:** 2.8.0  
**Package:** `com.devmobile.ide`  
**Owner Expo:** `maikon12`  
**Project ID:** `57007145-e348-4887-84e6-3c20644f5ec4`

---

## SUMÁRIO

1. [Pré-requisitos](#1-pré-requisitos)
2. [Configurar variáveis de ambiente (.env)](#2-configurar-variáveis-de-ambiente)
3. [Método 1 — EAS Build (Expo) — APK na nuvem](#3-método-1--eas-build-expo)
4. [Método 2 — Capacitor — APK local no PC](#4-método-2--capacitor-apk-local)
5. [Solução de problemas comuns](#5-solução-de-problemas-comuns)
6. [Estrutura do projeto](#6-estrutura-do-projeto)
7. [Chaves de API necessárias](#7-chaves-de-api)

---

## 1. Pré-requisitos

### Para os dois métodos:
- **Node.js 20+** → https://nodejs.org
- **pnpm** → `npm install -g pnpm`
- **Git** → https://git-scm.com

### Só para Método 1 (EAS):
- Conta no **Expo** → https://expo.dev (gratuita)
- **EXPO_TOKEN** → https://expo.dev/accounts/maikon12/settings/access-tokens

### Só para Método 2 (Capacitor):
- **Android Studio** → https://developer.android.com/studio
- **JDK 17+** (vem com Android Studio)
- **Android SDK** configurado (SDK 33 ou superior)

---

## 2. Configurar variáveis de ambiente

### 2.1 Copie o arquivo de exemplo:
```bash
cp .env.example .env
```

### 2.2 Edite o `.env` com suas chaves:

```env
# Modo do app (deixe como cloud para usar o servidor)
EXPO_PUBLIC_APP_MODE=cloud
EXPO_PUBLIC_API_STRATEGY=cloud

# Sua chave de IA favorita (pelo menos uma):
EXPO_PUBLIC_GEMINI_KEY=AIzaSy...       # Grátis: https://aistudio.google.com/apikey
EXPO_PUBLIC_GROQ_KEY=gsk_...           # Grátis: https://console.groq.com
EXPO_PUBLIC_OPENAI_KEY=sk-...          # Pago: https://platform.openai.com
EXPO_PUBLIC_ANTHROPIC_KEY=sk-ant-...   # Pago: https://console.anthropic.com

# GitHub (opcional, para push/import de projetos):
EXPO_PUBLIC_GITHUB_TOKEN=ghp_...
EXPO_PUBLIC_GITHUB_USER=seu_usuario

# EAS (só para Método 1):
EXPO_TOKEN=seu_expo_token_aqui
```

> **Dica grátis:** Use Gemini (Google) ou Groq — ambos têm plano gratuito generoso.

---

## 3. Método 1 — EAS Build (Expo)

Gera o APK na nuvem da Expo. Não precisa de Android Studio instalado.

### 3.1 Instalar dependências:
```bash
# Dentro da pasta do projeto (artifacts/mobile ou raiz se extraiu o zip):
npm install
```

### 3.2 Fazer login no Expo:
```bash
npx eas-cli login
# ou com token:
export EXPO_TOKEN=seu_token_aqui
```

### 3.3 Verificar login:
```bash
npx eas-cli whoami
# Deve mostrar: maikon12
```

### 3.4 Disparar o build (APK):
```bash
EAS_NO_VCS=1 EXPO_TOKEN=$EXPO_TOKEN npx eas-cli build \
  --platform android \
  --profile preview \
  --non-interactive \
  --no-wait
```

> `--no-wait` retorna imediatamente. Acompanhe em:
> https://expo.dev/accounts/maikon12/projects/app-ide/builds

### 3.5 Ver status do build:
```bash
npx eas-cli build:list --platform android --limit 5
```

### 3.6 Quando terminar:
- Acesse o link do build no painel Expo
- Clique em **Download** para baixar o `.apk`
- Transfira para o Android e instale (habilite "fontes desconhecidas" nas configurações)

### Perfis disponíveis no eas.json:
| Perfil | Tipo | Uso |
|--------|------|-----|
| `preview` | APK | Teste rápido, instala direto |
| `development` | APK + Dev Client | Desenvolvimento com hot-reload |
| `production` | AAB | Publicar na Play Store |

---

## 4. Método 2 — Capacitor (APK local)

Gera o APK diretamente no seu PC com Android Studio. **Não usa créditos EAS.**

### 4.1 Pré-requisito: Android Studio
1. Baixe e instale: https://developer.android.com/studio
2. Abra o Android Studio → SDK Manager → instale **Android SDK 33**
3. Configure as variáveis de ambiente:

```bash
# Linux/Mac — adicione no ~/.bashrc ou ~/.zshrc:
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/emulator

# Windows — adicione nas variáveis de sistema:
# ANDROID_HOME = C:\Users\SeuNome\AppData\Local\Android\Sdk
# PATH += %ANDROID_HOME%\platform-tools
```

### 4.2 Instalar dependências:
```bash
npm install
```

### 4.3 Instalar CLI do Capacitor:
```bash
npm install -g @capacitor/cli
```

### 4.4 Gerar o build web (Expo → HTML/JS):
```bash
npx expo export --platform web
```
> Isso cria a pasta `dist/` com o app compilado.

### 4.5 Sincronizar com Capacitor:
```bash
npx cap sync android
```
> Se a pasta `android/` não existir ainda:
> ```bash
> npx cap add android
> npx cap sync android
> ```

### 4.6 Gerar o APK pelo Android Studio:
```bash
npx cap open android
```
Isso abre o Android Studio. Dentro dele:
1. Aguarde o projeto carregar (Gradle sync)
2. Menu: **Build → Build Bundle(s)/APK(s) → Build APK(s)**
3. Quando terminar: clique em **locate** para encontrar o APK

**Localização do APK gerado:**
```
android/app/build/outputs/apk/debug/app-debug.apk
```

### 4.7 Gerar APK de release (assinado):
```bash
# Dentro do Android Studio:
# Build → Generate Signed Bundle/APK → APK → preencha keystore → Release
```

### 4.8 Instalar via linha de comando (se tiver ADB):
```bash
adb install android/app/build/outputs/apk/debug/app-debug.apk
```

---

## 5. Solução de problemas comuns

### EAS Build — "Unable to resolve module react-native"
**Causa:** metro.config.js procurava na pasta errada.
**Status:** JÁ CORRIGIDO no `metro.config.js` deste projeto.

### EAS Build — "Invalid project ID"
```bash
npx eas-cli init
# Confirme: owner=maikon12, slug=app-ide
```

### EAS Build — "Not logged in"
```bash
export EXPO_TOKEN=seu_token
npx eas-cli whoami
```

### Capacitor — "SDK location not found"
1. Crie o arquivo `android/local.properties`:
```
sdk.dir=/home/SEU_USUARIO/Android/Sdk
# Windows: sdk.dir=C\:\\Users\\SEU_USUARIO\\AppData\\Local\\Android\\Sdk
```

### Capacitor — Gradle sync falhou
```bash
cd android
./gradlew clean
cd ..
npx cap sync android
```

### App abre tela branca
- Verifique se o `dist/` foi gerado antes do `cap sync`
- Reexecute: `npx expo export --platform web && npx cap sync android`

### Erro de permissão no Android (instalar APK):
- Vá em Configurações → Segurança → **Instalar apps desconhecidos**
- Habilite para o gerenciador de arquivos ou navegador

---

## 6. Estrutura do projeto

```
artifacts/mobile/           ← Raiz do projeto mobile
├── app/                    ← Telas (Expo Router)
│   └── (tabs)/
│       ├── index.tsx       ← Tela inicial / Explorer de projetos
│       ├── editor.tsx      ← Editor de código (Monaco)
│       ├── ai.tsx          ← Chat com IA
│       ├── terminal.tsx    ← Terminal
│       ├── browser.tsx     ← Navegador embutido
│       ├── tasks.tsx       ← Gerenciador de tarefas
│       ├── plugins.tsx     ← Plugins e extensões
│       ├── pwa.tsx         ← Gerenciador de PWA
│       └── settings.tsx    ← Configurações (tokens, API etc)
├── components/             ← Componentes reutilizáveis
│   ├── APKBuilderModal.tsx ← Modal de build APK (dispara EAS)
│   ├── AIChat.tsx          ← Interface de IA
│   ├── CodeEditor.tsx      ← Editor principal
│   ├── GitHubModal.tsx     ← Push/Import GitHub
│   └── Terminal.tsx        ← Terminal embutido
├── context/
│   └── AppContext.tsx      ← Estado global (projetos, configs)
├── services/
│   ├── githubService.ts    ← Integração GitHub API
│   ├── storageService.ts   ← Persistência local (SQLite)
│   └── runtimeMode.ts      ← Detecção de ambiente
├── app.json                ← Configuração Expo
├── eas.json                ← Perfis de build EAS
├── capacitor.config.ts     ← Configuração Capacitor
├── metro.config.js         ← Config Metro (monorepo-aware)
├── .env.example            ← Modelo de variáveis de ambiente
└── package.json            ← Dependências
```

---

## 7. Chaves de API

### IA (pelo menos uma):

| Provedor | Onde obter | Custo |
|----------|-----------|-------|
| **Google Gemini** | https://aistudio.google.com/apikey | Grátis |
| **Groq** | https://console.groq.com/keys | Grátis |
| OpenAI | https://platform.openai.com/api-keys | Pago |
| Anthropic | https://console.anthropic.com/settings/keys | Pago |
| OpenRouter | https://openrouter.ai/keys | Grátis + Pago |
| xAI / Grok | https://console.x.ai | Pago |

### GitHub (opcional):
- Acesse: https://github.com/settings/tokens
- Crie um token com permissões: `repo`, `workflow`
- Cole em: `EXPO_PUBLIC_GITHUB_TOKEN`

### Expo (só EAS Build):
- Acesse: https://expo.dev/accounts/maikon12/settings/access-tokens
- Crie um token de acesso
- Cole em: `EXPO_TOKEN`

---

## Comandos rápidos (resumo)

```bash
# Instalar tudo:
npm install

# Rodar localmente (precisa do Expo Go no celular):
npx expo start

# Build APK via EAS (nuvem):
EAS_NO_VCS=1 EXPO_TOKEN=seu_token npx eas-cli build --platform android --profile preview

# Build via Capacitor (local):
npx expo export --platform web
npx cap sync android
npx cap open android   # abre Android Studio → Build APK

# Ver builds EAS:
npx eas-cli build:list --platform android --limit 5

# Verificar login EAS:
npx eas-cli whoami
```

---

**DevMobile v2.8.0** | IDE mobile completo para Android

# Como gerar o APK do DevMobile (instalar no celular sem Expo Go)

## O que você precisa
- Computador ou notebook com internet
- Conta gratuita no Expo (expo.dev)
- Node.js instalado (nodejs.org)

---

## Passo a passo

### 1. Crie sua conta gratuita no Expo
Acesse https://expo.dev e clique em **Sign Up** (é grátis).

### 2. Instale o EAS CLI no computador
Abra o terminal (Prompt de Comando ou PowerShell no Windows) e rode:
```
npm install -g eas-cli
```

### 3. Entre na sua conta Expo
```
eas login
```
Digite seu e-mail e senha do expo.dev.

### 4. Vá até a pasta do DevMobile
```
cd DevMobile-CORRIGIDO
```
(ou onde você descompactou o ZIP)

### 5. Gere o APK na nuvem (GRÁTIS)
```
eas build --platform android --profile preview
```

Responda as perguntas:
- "Would you like to automatically create an EAS project?" → **Y**
- "Generate a new Android Keystore?" → **Y**

O processo leva uns **15 a 20 minutos** na nuvem da Expo.

### 6. Baixe e instale o APK
Quando terminar, o terminal vai mostrar um link para baixar o `.apk`.
Transfira o arquivo para o celular e instale.

> No Android: Configurações → Segurança → Permitir fontes desconhecidas

---

## Plano gratuito da Expo
- 30 builds por mês gratuitamente
- APK gerado na nuvem sem precisar instalar Android Studio
- Não precisa do Replit para nada

---

## Dúvidas?
O APK gerado é um app real, independente, sem precisar de Expo Go nem Replit.
Funciona igual qualquer app instalado da Play Store.


# DevMobile — Plano de Arquitetura Local
**Versão 2.6.0 | Documento principal de referência**

---

## OBJETIVO PRINCIPAL

O DevMobile é um IDE completo que roda **diretamente no celular**.
Todos os dados são salvos **no próprio celular** (AsyncStorage).
O app **não depende do servidor Replit** para funcionar — o Replit é apenas ambiente de desenvolvimento.

---

## ONDE OS DADOS SÃO SALVOS

**Tudo fica salvo no celular, dentro do app, em AsyncStorage:**

| O que | Chave no AsyncStorage |
|---|---|
| Projetos + arquivos | `@devmobile/projects` |
| Provedores de IA | `@devmobile/ai_providers` |
| Config Git/GitHub | `@devmobile/git_configs` |
| Configurações | `@devmobile/settings` |
| Memória da Jasmim | `@devmobile/ai_memory` |
| Projeto/arquivo ativos | `@devmobile/active_project_id` |

Salvamento automático: a cada 1,5 segundos durante digitação + imediatamente ao trocar de arquivo + imediatamente ao fechar/minimizar o app (`AppState`).

---

## MODOS DE OPERAÇÃO

### Modo LOCAL (padrão — sem nenhum servidor)
O que funciona SEM o servidor Replit:
- Editor de código completo (com syntax highlight)
- Todos os projetos e arquivos
- Gerenciador de projetos
- GitHub / GitLab (clone, push, pull) — API direto do GitHub, sem backend
- Assistente de IA Jasmim — com qualquer provedor configurado
- IA Gratuita (Gemini Cortesia) — sem precisar de chave
- Tarefas (Taski)
- Checkpoints / histórico
- Exportar ZIP
- Importar ZIP / TAR / arquivos
- Preview HTML local
- Playground HTML
- Manual completo

### Modo REMOTO (opcional — com servidor)
Funciona APENAS se houver servidor configurado (Replit ativo, ou Termux local):
- Terminal Linux real
- Preview de servidor (Node.js / Python rodando)
- VS Code (code-server) via WebView
- Upload/download de arquivos para o servidor
- Banco de dados remoto (Neon/PostgreSQL)

---

## CONFIGURAÇÃO DE PORTAS

```
Porta local padrão (API/terminal): 8080
Porta code-server (VS Code):       3001
Porta preview:                     8080

URL local (Termux ou API no celular):
  http://127.0.0.1:8080

URL auto-detectada pelo app (prioridade):
  1. EXPO_PUBLIC_API_BASE_URL  (env var fixa — se definida)
  2. customServerUrl           (configurado nas settings do app)
  3. http://localhost:8080     (Termux local — ping automático)
  4. https://<EXPO_PUBLIC_DOMAIN> (servidor Replit — fallback)
  5. vazio                     (modo offline puro)
```

**IMPORTANTE:** A porta correta para o servidor local é **8080**, não 18115.
O arquivo `runtimeMode.ts` foi corrigido para usar 8080 como padrão.

---

## EDITORES E VISUALIZADORES (funcionam sem o servidor Replit)

### Editor local embutido
- Componente `CodeEditor.tsx`
- Syntax highlighting para JS, TS, Python, HTML, CSS, JSON, etc.
- Auto-save robusto (1,5s + troca de arquivo + background)
- **Roda 100% local, sem nenhum servidor**

### VS Code Web (via WebView — sem instalar nada)
- URL: `https://github.dev/{usuario}/{repo}`
- Roda no navegador/WebView do celular
- Requer internet (acessa github.dev), mas NÃO requer o servidor Replit
- Disponível na aba "Push para GitHub" após enviar o projeto

### StackBlitz (via WebView — sem instalar nada)
- URL: `https://stackblitz.com/github/{usuario}/{repo}`
- VS Code + Node.js + npm rodando no navegador
- Requer internet, NÃO requer o servidor Replit

### Gitpod (via WebView — sem instalar nada)
- URL: `https://gitpod.io/#https://github.com/{usuario}/{repo}`
- Terminal Linux completo (50h grátis/mês)
- Requer internet, NÃO requer o servidor Replit

### code-server real (VS Code completo — requer servidor local)
- Precisa do processo `code-server` rodando localmente
- No Replit: roda na porta 3001, proxied pelo api-server
- No celular: possível via Termux (futuro)
- Sem processo servindo = sem code-server. Não tem como contornar.

---

## TERMINAL

### Sem servidor (modo atual no APK)
- Mostra banner "Sem servidor"
- Permite digitar e copiar comandos (para colar no Termux separado)
- Não trava nem mostra tela vermelha

### Com servidor Termux (futuro)
- Instalar Termux pelo F-Droid (NÃO pela Play Store — versão desatualizada)
- Configurar servidor local na porta 8080
- O app detecta automaticamente via ping em `localhost:8080`

### Com servidor Replit (desenvolvimento)
- URL: `https://<seu-domínio>.replit.dev`
- Configurar em Settings > URL do servidor customizado

---

## GITHUB / REPOSITÓRIO (funciona sem o servidor Replit)

O GitHub é chamado **diretamente** pelo app, sem passar pelo backend:
- Clone público/privado → `api.github.com` direto
- Push → `api.github.com` direto
- GitHub Pages → `api.github.com` direto
- Arquivos binários → armazenados como base64

Token necessário apenas para repos privados e para push/Pages.

---

## ARQUIVOS CRÍTICOS

```
artifacts/mobile/
├── context/AppContext.tsx        — persistência, projetos, arquivos, save
├── components/CodeEditor.tsx     — editor local, auto-save robusto
├── hooks/useApiBase.ts           — URL da API (local/remoto/offline)
├── services/apiBase.ts           — lógica de URL por estratégia
├── services/runtimeMode.ts       — portas e modo de operação (PORTA: 8080)
├── services/githubService.ts     — GitHub direto (sem backend)
├── components/Terminal.tsx       — terminal (graceful sem servidor)
├── components/PreviewPanel.tsx   — preview (graceful sem servidor)
├── components/VSCodeView.tsx     — code-server WebView
├── app/(tabs)/plugins.tsx        — plugins (modo simulação sem servidor)
├── app/(tabs)/settings.tsx       — configurações locais
└── app.json                      — v2.6.0, versionCode 34, owner maikon1
```

---

## RESULTADO ESPERADO DO APK

- App abre sem depender do servidor Replit
- Editor funciona 100% offline
- Projetos e arquivos salvos no celular (não somem ao fechar)
- GitHub funciona direto (clone, push, Pages)
- Terminal mostra aviso elegante quando sem servidor
- VS Code / StackBlitz / Gitpod abrem no navegador após push para GitHub
- IA funciona com provedor configurado (Gemini Cortesia é gratuito sem chave)

---

## BUILD EAS

```bash
cd artifacts/mobile
EAS_NO_VCS=1 EAS_SKIP_AUTO_FINGERPRINT=1 \
  eas build --platform android --profile preview --non-interactive --no-wait
```

Conta: maikon1 (meulegale1@gmail.com)
Projeto EAS: 494d3229-54ec-4f5e-842e-93cc706a6b21
Acompanhar: https://expo.dev/accounts/maikon1/projects/app-ide/builds

# DevMobile — Manual Completo de Build
**App:** DevMobile IDE  
**Versão:** 2.8.0  
**Package:** `com.devmobile.ide`  
**Owner Expo:** `maikon12`  
**Project ID:** `57007145-e348-4887-84e6-3c20644f5ec4`

---

## SUMÁRIO

1. [Pré-requisitos](#1-pré-requisitos)
2. [Configurar variáveis de ambiente (.env)](#2-configurar-variáveis-de-ambiente)
3. [Método 1 — EAS Build (Expo) — APK na nuvem](#3-método-1--eas-build-expo)
4. [Método 2 — Capacitor — APK local no PC](#4-método-2--capacitor-apk-local)
5. [Solução de problemas comuns](#5-solução-de-problemas-comuns)
6. [Estrutura do projeto](#6-estrutura-do-projeto)
7. [Chaves de API necessárias](#7-chaves-de-api)

---

## 1. Pré-requisitos

### Para os dois métodos:
- **Node.js 20+** → https://nodejs.org
- **pnpm** → `npm install -g pnpm`
- **Git** → https://git-scm.com

### Só para Método 1 (EAS):
- Conta no **Expo** → https://expo.dev (gratuita)
- **EXPO_TOKEN** → https://expo.dev/accounts/maikon12/settings/access-tokens

### Só para Método 2 (Capacitor):
- **Android Studio** → https://developer.android.com/studio
- **JDK 17+** (vem com Android Studio)
- **Android SDK** configurado (SDK 33 ou superior)

---

## 2. Configurar variáveis de ambiente

### 2.1 Copie o arquivo de exemplo:
```bash
cp .env.example .env
```

### 2.2 Edite o `.env` com suas chaves:

```env
# Modo do app (deixe como cloud para usar o servidor)
EXPO_PUBLIC_APP_MODE=cloud
EXPO_PUBLIC_API_STRATEGY=cloud

# Sua chave de IA favorita (pelo menos uma):
EXPO_PUBLIC_GEMINI_KEY=AIzaSy...       # Grátis: https://aistudio.google.com/apikey
EXPO_PUBLIC_GROQ_KEY=gsk_...           # Grátis: https://console.groq.com
EXPO_PUBLIC_OPENAI_KEY=sk-...          # Pago: https://platform.openai.com
EXPO_PUBLIC_ANTHROPIC_KEY=sk-ant-...   # Pago: https://console.anthropic.com

# GitHub (opcional, para push/import de projetos):
EXPO_PUBLIC_GITHUB_TOKEN=ghp_...
EXPO_PUBLIC_GITHUB_USER=seu_usuario

# EAS (só para Método 1):
EXPO_TOKEN=seu_expo_token_aqui
```

> **Dica grátis:** Use Gemini (Google) ou Groq — ambos têm plano gratuito generoso.

---

## 3. Método 1 — EAS Build (Expo)

Gera o APK na nuvem da Expo. Não precisa de Android Studio instalado.

### 3.1 Instalar dependências:
```bash
# Dentro da pasta do projeto (artifacts/mobile ou raiz se extraiu o zip):
npm install
```

### 3.2 Fazer login no Expo:
```bash
npx eas-cli login
# ou com token:
export EXPO_TOKEN=seu_token_aqui
```

### 3.3 Verificar login:
```bash
npx eas-cli whoami
# Deve mostrar: maikon12
```

### 3.4 Disparar o build (APK):
```bash
EAS_NO_VCS=1 EXPO_TOKEN=$EXPO_TOKEN npx eas-cli build \
  --platform android \
  --profile preview \
  --non-interactive \
  --no-wait
```

> `--no-wait` retorna imediatamente. Acompanhe em:
> https://expo.dev/accounts/maikon12/projects/app-ide/builds

### 3.5 Ver status do build:
```bash
npx eas-cli build:list --platform android --limit 5
```

### 3.6 Quando terminar:
- Acesse o link do build no painel Expo
- Clique em **Download** para baixar o `.apk`
- Transfira para o Android e instale (habilite "fontes desconhecidas" nas configurações)

### Perfis disponíveis no eas.json:
| Perfil | Tipo | Uso |
|--------|------|-----|
| `preview` | APK | Teste rápido, instala direto |
| `development` | APK + Dev Client | Desenvolvimento com hot-reload |
| `production` | AAB | Publicar na Play Store |

---

## 4. Método 2 — Capacitor (APK local)

Gera o APK diretamente no seu PC com Android Studio. **Não usa créditos EAS.**

### 4.1 Pré-requisito: Android Studio
1. Baixe e instale: https://developer.android.com/studio
2. Abra o Android Studio → SDK Manager → instale **Android SDK 33**
3. Configure as variáveis de ambiente:

```bash
# Linux/Mac — adicione no ~/.bashrc ou ~/.zshrc:
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/emulator

# Windows — adicione nas variáveis de sistema:
# ANDROID_HOME = C:\Users\SeuNome\AppData\Local\Android\Sdk
# PATH += %ANDROID_HOME%\platform-tools
```

### 4.2 Instalar dependências:
```bash
npm install
```

### 4.3 Instalar CLI do Capacitor:
```bash
npm install -g @capacitor/cli
```

### 4.4 Gerar o build web (Expo → HTML/JS):
```bash
npx expo export --platform web
```
> Isso cria a pasta `dist/` com o app compilado.

### 4.5 Sincronizar com Capacitor:
```bash
npx cap sync android
```
> Se a pasta `android/` não existir ainda:
> ```bash
> npx cap add android
> npx cap sync android
> ```

### 4.6 Gerar o APK pelo Android Studio:
```bash
npx cap open android
```
Isso abre o Android Studio. Dentro dele:
1. Aguarde o projeto carregar (Gradle sync)
2. Menu: **Build → Build Bundle(s)/APK(s) → Build APK(s)**
3. Quando terminar: clique em **locate** para encontrar o APK

**Localização do APK gerado:**
```
android/app/build/outputs/apk/debug/app-debug.apk
```

### 4.7 Gerar APK de release (assinado):
```bash
# Dentro do Android Studio:
# Build → Generate Signed Bundle/APK → APK → preencha keystore → Release
```

### 4.8 Instalar via linha de comando (se tiver ADB):
```bash
adb install android/app/build/outputs/apk/debug/app-debug.apk
```

---

## 5. Solução de problemas comuns

### EAS Build — "Unable to resolve module react-native"
**Causa:** metro.config.js procurava na pasta errada.
**Status:** JÁ CORRIGIDO no `metro.config.js` deste projeto.

### EAS Build — "Invalid project ID"
```bash
npx eas-cli init
# Confirme: owner=maikon12, slug=app-ide
```

### EAS Build — "Not logged in"
```bash
export EXPO_TOKEN=seu_token
npx eas-cli whoami
```

### Capacitor — "SDK location not found"
1. Crie o arquivo `android/local.properties`:
```
sdk.dir=/home/SEU_USUARIO/Android/Sdk
# Windows: sdk.dir=C\:\\Users\\SEU_USUARIO\\AppData\\Local\\Android\\Sdk
```

### Capacitor — Gradle sync falhou
```bash
cd android
./gradlew clean
cd ..
npx cap sync android
```

### App abre tela branca
- Verifique se o `dist/` foi gerado antes do `cap sync`
- Reexecute: `npx expo export --platform web && npx cap sync android`

### Erro de permissão no Android (instalar APK):
- Vá em Configurações → Segurança → **Instalar apps desconhecidos**
- Habilite para o gerenciador de arquivos ou navegador

---

## 6. Estrutura do projeto

```
artifacts/mobile/           ← Raiz do projeto mobile
├── app/                    ← Telas (Expo Router)
│   └── (tabs)/
│       ├── index.tsx       ← Tela inicial / Explorer de projetos
│       ├── editor.tsx      ← Editor de código (Monaco)
│       ├── ai.tsx          ← Chat com IA
│       ├── terminal.tsx    ← Terminal
│       ├── browser.tsx     ← Navegador embutido
│       ├── tasks.tsx       ← Gerenciador de tarefas
│       ├── plugins.tsx     ← Plugins e extensões
│       ├── pwa.tsx         ← Gerenciador de PWA
│       └── settings.tsx    ← Configurações (tokens, API etc)
├── components/             ← Componentes reutilizáveis
│   ├── APKBuilderModal.tsx ← Modal de build APK (dispara EAS)
│   ├── AIChat.tsx          ← Interface de IA
│   ├── CodeEditor.tsx      ← Editor principal
│   ├── GitHubModal.tsx     ← Push/Import GitHub
│   └── Terminal.tsx        ← Terminal embutido
├── context/
│   └── AppContext.tsx      ← Estado global (projetos, configs)
├── services/
│   ├── githubService.ts    ← Integração GitHub API
│   ├── storageService.ts   ← Persistência local (SQLite)
│   └── runtimeMode.ts      ← Detecção de ambiente
├── app.json                ← Configuração Expo
├── eas.json                ← Perfis de build EAS
├── capacitor.config.ts     ← Configuração Capacitor
├── metro.config.js         ← Config Metro (monorepo-aware)
├── .env.example            ← Modelo de variáveis de ambiente
└── package.json            ← Dependências
```

---

## 7. Chaves de API

### IA (pelo menos uma):

| Provedor | Onde obter | Custo |
|----------|-----------|-------|
| **Google Gemini** | https://aistudio.google.com/apikey | Grátis |
| **Groq** | https://console.groq.com/keys | Grátis |
| OpenAI | https://platform.openai.com/api-keys | Pago |
| Anthropic | https://console.anthropic.com/settings/keys | Pago |
| OpenRouter | https://openrouter.ai/keys | Grátis + Pago |
| xAI / Grok | https://console.x.ai | Pago |

### GitHub (opcional):
- Acesse: https://github.com/settings/tokens
- Crie um token com permissões: `repo`, `workflow`
- Cole em: `EXPO_PUBLIC_GITHUB_TOKEN`

### Expo (só EAS Build):
- Acesse: https://expo.dev/accounts/maikon12/settings/access-tokens
- Crie um token de acesso
- Cole em: `EXPO_TOKEN`

---

## Comandos rápidos (resumo)

```bash
# Instalar tudo:
npm install

# Rodar localmente (precisa do Expo Go no celular):
npx expo start

# Build APK via EAS (nuvem):
EAS_NO_VCS=1 EXPO_TOKEN=seu_token npx eas-cli build --platform android --profile preview

# Build via Capacitor (local):
npx expo export --platform web
npx cap sync android
npx cap open android   # abre Android Studio → Build APK

# Ver builds EAS:
npx eas-cli build:list --platform android --limit 5

# Verificar login EAS:
npx eas-cli whoami
```

---

**DevMobile v2.8.0** | IDE mobile completo para Android

---

# 📄 GERAR-APK.md

# Como gerar o APK do DevMobile (instalar no celular sem Expo Go)

## O que você precisa
- Computador ou notebook com internet
- Conta gratuita no Expo (expo.dev)
- Node.js instalado (nodejs.org)

---

## Passo a passo

### 1. Crie sua conta gratuita no Expo
Acesse https://expo.dev e clique em **Sign Up** (é grátis).

### 2. Instale o EAS CLI no computador
Abra o terminal (Prompt de Comando ou PowerShell no Windows) e rode:
```
npm install -g eas-cli
```

### 3. Entre na sua conta Expo
```
eas login
```
Digite seu e-mail e senha do expo.dev.

### 4. Vá até a pasta do DevMobile
```
cd DevMobile-CORRIGIDO
```
(ou onde você descompactou o ZIP)

### 5. Gere o APK na nuvem (GRÁTIS)
```
eas build --platform android --profile preview
```

Responda as perguntas:
- "Would you like to automatically create an EAS project?" → **Y**
- "Generate a new Android Keystore?" → **Y**

O processo leva uns **15 a 20 minutos** na nuvem da Expo.

### 6. Baixe e instale o APK
Quando terminar, o terminal vai mostrar um link para baixar o `.apk`.
Transfira o arquivo para o celular e instale.

> No Android: Configurações → Segurança → Permitir fontes desconhecidas

---

## Plano gratuito da Expo
- 30 builds por mês gratuitamente
- APK gerado na nuvem sem precisar instalar Android Studio
- Não precisa do Replit para nada

---

## Dúvidas?
O APK gerado é um app real, independente, sem precisar de Expo Go nem Replit.
Funciona igual qualquer app instalado da Play Store.


# DevMobile — Plano de Arquitetura Local
**Versão 2.6.0 | Documento principal de referência**

---

## OBJETIVO PRINCIPAL

O DevMobile é um IDE completo que roda **diretamente no celular**.
Todos os dados são salvos **no próprio celular** (AsyncStorage).
O app **não depende do servidor Replit** para funcionar — o Replit é apenas ambiente de desenvolvimento.

---

## ONDE OS DADOS SÃO SALVOS

**Tudo fica salvo no celular, dentro do app, em AsyncStorage:**

| O que | Chave no AsyncStorage |
|---|---|
| Projetos + arquivos | `@devmobile/projects` |
| Provedores de IA | `@devmobile/ai_providers` |
| Config Git/GitHub | `@devmobile/git_configs` |
| Configurações | `@devmobile/settings` |
| Memória da Jasmim | `@devmobile/ai_memory` |
| Projeto/arquivo ativos | `@devmobile/active_project_id` |

Salvamento automático: a cada 1,5 segundos durante digitação + imediatamente ao trocar de arquivo + imediatamente ao fechar/minimizar o app (`AppState`).

---

## MODOS DE OPERAÇÃO

### Modo LOCAL (padrão — sem nenhum servidor)
O que funciona SEM o servidor Replit:
- Editor de código completo (com syntax highlight)
- Todos os projetos e arquivos
- Gerenciador de projetos
- GitHub / GitLab (clone, push, pull) — API direto do GitHub, sem backend
- Assistente de IA Jasmim — com qualquer provedor configurado
- IA Gratuita (Gemini Cortesia) — sem precisar de chave
- Tarefas (Taski)
- Checkpoints / histórico
- Exportar ZIP
- Importar ZIP / TAR / arquivos
- Preview HTML local
- Playground HTML
- Manual completo

### Modo REMOTO (opcional — com servidor)
Funciona APENAS se houver servidor configurado (Replit ativo, ou Termux local):
- Terminal Linux real
- Preview de servidor (Node.js / Python rodando)
- VS Code (code-server) via WebView
- Upload/download de arquivos para o servidor
- Banco de dados remoto (Neon/PostgreSQL)

---

## CONFIGURAÇÃO DE PORTAS

```
Porta local padrão (API/terminal): 8080
Porta code-server (VS Code):       3001
Porta preview:                     8080

URL local (Termux ou API no celular):
  http://127.0.0.1:8080

URL auto-detectada pelo app (prioridade):
  1. EXPO_PUBLIC_API_BASE_URL  (env var fixa — se definida)
  2. customServerUrl           (configurado nas settings do app)
  3. http://localhost:8080     (Termux local — ping automático)
  4. https://<EXPO_PUBLIC_DOMAIN> (servidor Replit — fallback)
  5. vazio                     (modo offline puro)
```

**IMPORTANTE:** A porta correta para o servidor local é **8080**, não 18115.
O arquivo `runtimeMode.ts` foi corrigido para usar 8080 como padrão.

---

## EDITORES E VISUALIZADORES (funcionam sem o servidor Replit)

### Editor local embutido
- Componente `CodeEditor.tsx`
- Syntax highlighting para JS, TS, Python, HTML, CSS, JSON, etc.
- Auto-save robusto (1,5s + troca de arquivo + background)
- **Roda 100% local, sem nenhum servidor**

### VS Code Web (via WebView — sem instalar nada)
- URL: `https://github.dev/{usuario}/{repo}`
- Roda no navegador/WebView do celular
- Requer internet (acessa github.dev), mas NÃO requer o servidor Replit
- Disponível na aba "Push para GitHub" após enviar o projeto

### StackBlitz (via WebView — sem instalar nada)
- URL: `https://stackblitz.com/github/{usuario}/{repo}`
- VS Code + Node.js + npm rodando no navegador
- Requer internet, NÃO requer o servidor Replit

### Gitpod (via WebView — sem instalar nada)
- URL: `https://gitpod.io/#https://github.com/{usuario}/{repo}`
- Terminal Linux completo (50h grátis/mês)
- Requer internet, NÃO requer o servidor Replit

### code-server real (VS Code completo — requer servidor local)
- Precisa do processo `code-server` rodando localmente
- No Replit: roda na porta 3001, proxied pelo api-server
- No celular: possível via Termux (futuro)
- Sem processo servindo = sem code-server. Não tem como contornar.

---

## TERMINAL

### Sem servidor (modo atual no APK)
- Mostra banner "Sem servidor"
- Permite digitar e copiar comandos (para colar no Termux separado)
- Não trava nem mostra tela vermelha

### Com servidor Termux (futuro)
- Instalar Termux pelo F-Droid (NÃO pela Play Store — versão desatualizada)
- Configurar servidor local na porta 8080
- O app detecta automaticamente via ping em `localhost:8080`

### Com servidor Replit (desenvolvimento)
- URL: `https://<seu-domínio>.replit.dev`
- Configurar em Settings > URL do servidor customizado

---

## GITHUB / REPOSITÓRIO (funciona sem o servidor Replit)

O GitHub é chamado **diretamente** pelo app, sem passar pelo backend:
- Clone público/privado → `api.github.com` direto
- Push → `api.github.com` direto
- GitHub Pages → `api.github.com` direto
- Arquivos binários → armazenados como base64

Token necessário apenas para repos privados e para push/Pages.

---

## ARQUIVOS CRÍTICOS

```
artifacts/mobile/
├── context/AppContext.tsx        — persistência, projetos, arquivos, save
├── components/CodeEditor.tsx     — editor local, auto-save robusto
├── hooks/useApiBase.ts           — URL da API (local/remoto/offline)
├── services/apiBase.ts           — lógica de URL por estratégia
├── services/runtimeMode.ts       — portas e modo de operação (PORTA: 8080)
├── services/githubService.ts     — GitHub direto (sem backend)
├── components/Terminal.tsx       — terminal (graceful sem servidor)
├── components/PreviewPanel.tsx   — preview (graceful sem servidor)
├── components/VSCodeView.tsx     — code-server WebView
├── app/(tabs)/plugins.tsx        — plugins (modo simulação sem servidor)
├── app/(tabs)/settings.tsx       — configurações locais
└── app.json                      — v2.6.0, versionCode 34, owner maikon1
```

---

## RESULTADO ESPERADO DO APK

- App abre sem depender do servidor Replit
- Editor funciona 100% offline
- Projetos e arquivos salvos no celular (não somem ao fechar)
- GitHub funciona direto (clone, push, Pages)
- Terminal mostra aviso elegante quando sem servidor
- VS Code / StackBlitz / Gitpod abrem no navegador após push para GitHub
- IA funciona com provedor configurado (Gemini Cortesia é gratuito sem chave)

---

## BUILD EAS

```bash
cd artifacts/mobile
EAS_NO_VCS=1 EAS_SKIP_AUTO_FINGERPRINT=1 \
  eas build --platform android --profile preview --non-interactive --no-wait
```

Conta: maikon1 (meulegale1@gmail.com)
Projeto EAS: 494d3229-54ec-4f5e-842e-93cc706a6b21
Acompanhar: https://expo.dev/accounts/maikon1/projects/app-ide/builds

# DevMobile — Manual Completo de Build
**App:** DevMobile IDE  
**Versão:** 2.8.0  
**Package:** `com.devmobile.ide`  
**Owner Expo:** `maikon12`  
**Project ID:** `57007145-e348-4887-84e6-3c20644f5ec4`

---

## SUMÁRIO

1. [Pré-requisitos](#1-pré-requisitos)
2. [Configurar variáveis de ambiente (.env)](#2-configurar-variáveis-de-ambiente)
3. [Método 1 — EAS Build (Expo) — APK na nuvem](#3-método-1--eas-build-expo)
4. [Método 2 — Capacitor — APK local no PC](#4-método-2--capacitor-apk-local)
5. [Solução de problemas comuns](#5-solução-de-problemas-comuns)
6. [Estrutura do projeto](#6-estrutura-do-projeto)
7. [Chaves de API necessárias](#7-chaves-de-api)

---

## 1. Pré-requisitos

### Para os dois métodos:
- **Node.js 20+** → https://nodejs.org
- **pnpm** → `npm install -g pnpm`
- **Git** → https://git-scm.com

### Só para Método 1 (EAS):
- Conta no **Expo** → https://expo.dev (gratuita)
- **EXPO_TOKEN** → https://expo.dev/accounts/maikon12/settings/access-tokens

### Só para Método 2 (Capacitor):
- **Android Studio** → https://developer.android.com/studio
- **JDK 17+** (vem com Android Studio)
- **Android SDK** configurado (SDK 33 ou superior)

---

## 2. Configurar variáveis de ambiente

### 2.1 Copie o arquivo de exemplo:
```bash
cp .env.example .env
```

### 2.2 Edite o `.env` com suas chaves:

```env
# Modo do app (deixe como cloud para usar o servidor)
EXPO_PUBLIC_APP_MODE=cloud
EXPO_PUBLIC_API_STRATEGY=cloud

# Sua chave de IA favorita (pelo menos uma):
EXPO_PUBLIC_GEMINI_KEY=AIzaSy...       # Grátis: https://aistudio.google.com/apikey
EXPO_PUBLIC_GROQ_KEY=gsk_...           # Grátis: https://console.groq.com
EXPO_PUBLIC_OPENAI_KEY=sk-...          # Pago: https://platform.openai.com
EXPO_PUBLIC_ANTHROPIC_KEY=sk-ant-...   # Pago: https://console.anthropic.com

# GitHub (opcional, para push/import de projetos):
EXPO_PUBLIC_GITHUB_TOKEN=ghp_...
EXPO_PUBLIC_GITHUB_USER=seu_usuario

# EAS (só para Método 1):
EXPO_TOKEN=seu_expo_token_aqui
```

> **Dica grátis:** Use Gemini (Google) ou Groq — ambos têm plano gratuito generoso.

---

## 3. Método 1 — EAS Build (Expo)

Gera o APK na nuvem da Expo. Não precisa de Android Studio instalado.

### 3.1 Instalar dependências:
```bash
# Dentro da pasta do projeto (artifacts/mobile ou raiz se extraiu o zip):
npm install
```

### 3.2 Fazer login no Expo:
```bash
npx eas-cli login
# ou com token:
export EXPO_TOKEN=seu_token_aqui
```

### 3.3 Verificar login:
```bash
npx eas-cli whoami
# Deve mostrar: maikon12
```

### 3.4 Disparar o build (APK):
```bash
EAS_NO_VCS=1 EXPO_TOKEN=$EXPO_TOKEN npx eas-cli build \
  --platform android \
  --profile preview \
  --non-interactive \
  --no-wait
```

> `--no-wait` retorna imediatamente. Acompanhe em:
> https://expo.dev/accounts/maikon12/projects/app-ide/builds

### 3.5 Ver status do build:
```bash
npx eas-cli build:list --platform android --limit 5
```

### 3.6 Quando terminar:
- Acesse o link do build no painel Expo
- Clique em **Download** para baixar o `.apk`
- Transfira para o Android e instale (habilite "fontes desconhecidas" nas configurações)

### Perfis disponíveis no eas.json:
| Perfil | Tipo | Uso |
|--------|------|-----|
| `preview` | APK | Teste rápido, instala direto |
| `development` | APK + Dev Client | Desenvolvimento com hot-reload |
| `production` | AAB | Publicar na Play Store |

---

## 4. Método 2 — Capacitor (APK local)

Gera o APK diretamente no seu PC com Android Studio. **Não usa créditos EAS.**

### 4.1 Pré-requisito: Android Studio
1. Baixe e instale: https://developer.android.com/studio
2. Abra o Android Studio → SDK Manager → instale **Android SDK 33**
3. Configure as variáveis de ambiente:

```bash
# Linux/Mac — adicione no ~/.bashrc ou ~/.zshrc:
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/emulator

# Windows — adicione nas variáveis de sistema:
# ANDROID_HOME = C:\Users\SeuNome\AppData\Local\Android\Sdk
# PATH += %ANDROID_HOME%\platform-tools
```

### 4.2 Instalar dependências:
```bash
npm install
```

### 4.3 Instalar CLI do Capacitor:
```bash
npm install -g @capacitor/cli
```

### 4.4 Gerar o build web (Expo → HTML/JS):
```bash
npx expo export --platform web
```
> Isso cria a pasta `dist/` com o app compilado.

### 4.5 Sincronizar com Capacitor:
```bash
npx cap sync android
```
> Se a pasta `android/` não existir ainda:
> ```bash
> npx cap add android
> npx cap sync android
> ```

### 4.6 Gerar o APK pelo Android Studio:
```bash
npx cap open android
```
Isso abre o Android Studio. Dentro dele:
1. Aguarde o projeto carregar (Gradle sync)
2. Menu: **Build → Build Bundle(s)/APK(s) → Build APK(s)**
3. Quando terminar: clique em **locate** para encontrar o APK

**Localização do APK gerado:**
```
android/app/build/outputs/apk/debug/app-debug.apk
```

### 4.7 Gerar APK de release (assinado):
```bash
# Dentro do Android Studio:
# Build → Generate Signed Bundle/APK → APK → preencha keystore → Release
```

### 4.8 Instalar via linha de comando (se tiver ADB):
```bash
adb install android/app/build/outputs/apk/debug/app-debug.apk
```

---

## 5. Solução de problemas comuns

### EAS Build — "Unable to resolve module react-native"
**Causa:** metro.config.js procurava na pasta errada.
**Status:** JÁ CORRIGIDO no `metro.config.js` deste projeto.

### EAS Build — "Invalid project ID"
```bash
npx eas-cli init
# Confirme: owner=maikon12, slug=app-ide
```

### EAS Build — "Not logged in"
```bash
export EXPO_TOKEN=seu_token
npx eas-cli whoami
```

### Capacitor — "SDK location not found"
1. Crie o arquivo `android/local.properties`:
```
sdk.dir=/home/SEU_USUARIO/Android/Sdk
# Windows: sdk.dir=C\:\\Users\\SEU_USUARIO\\AppData\\Local\\Android\\Sdk
```

### Capacitor — Gradle sync falhou
```bash
cd android
./gradlew clean
cd ..
npx cap sync android
```

### App abre tela branca
- Verifique se o `dist/` foi gerado antes do `cap sync`
- Reexecute: `npx expo export --platform web && npx cap sync android`

### Erro de permissão no Android (instalar APK):
- Vá em Configurações → Segurança → **Instalar apps desconhecidos**
- Habilite para o gerenciador de arquivos ou navegador

---

## 6. Estrutura do projeto

```
artifacts/mobile/           ← Raiz do projeto mobile
├── app/                    ← Telas (Expo Router)
│   └── (tabs)/
│       ├── index.tsx       ← Tela inicial / Explorer de projetos
│       ├── editor.tsx      ← Editor de código (Monaco)
│       ├── ai.tsx          ← Chat com IA
│       ├── terminal.tsx    ← Terminal
│       ├── browser.tsx     ← Navegador embutido
│       ├── tasks.tsx       ← Gerenciador de tarefas
│       ├── plugins.tsx     ← Plugins e extensões
│       ├── pwa.tsx         ← Gerenciador de PWA
│       └── settings.tsx    ← Configurações (tokens, API etc)
├── components/             ← Componentes reutilizáveis
│   ├── APKBuilderModal.tsx ← Modal de build APK (dispara EAS)
│   ├── AIChat.tsx          ← Interface de IA
│   ├── CodeEditor.tsx      ← Editor principal
│   ├── GitHubModal.tsx     ← Push/Import GitHub
│   └── Terminal.tsx        ← Terminal embutido
├── context/
│   └── AppContext.tsx      ← Estado global (projetos, configs)
├── services/
│   ├── githubService.ts    ← Integração GitHub API
│   ├── storageService.ts   ← Persistência local (SQLite)
│   └── runtimeMode.ts      ← Detecção de ambiente
├── app.json                ← Configuração Expo
├── eas.json                ← Perfis de build EAS
├── capacitor.config.ts     ← Configuração Capacitor
├── metro.config.js         ← Config Metro (monorepo-aware)
├── .env.example            ← Modelo de variáveis de ambiente
└── package.json            ← Dependências
```

---

## 7. Chaves de API

### IA (pelo menos uma):

| Provedor | Onde obter | Custo |
|----------|-----------|-------|
| **Google Gemini** | https://aistudio.google.com/apikey | Grátis |
| **Groq** | https://console.groq.com/keys | Grátis |
| OpenAI | https://platform.openai.com/api-keys | Pago |
| Anthropic | https://console.anthropic.com/settings/keys | Pago |
| OpenRouter | https://openrouter.ai/keys | Grátis + Pago |
| xAI / Grok | https://console.x.ai | Pago |

### GitHub (opcional):
- Acesse: https://github.com/settings/tokens
- Crie um token com permissões: `repo`, `workflow`
- Cole em: `EXPO_PUBLIC_GITHUB_TOKEN`

### Expo (só EAS Build):
- Acesse: https://expo.dev/accounts/maikon12/settings/access-tokens
- Crie um token de acesso
- Cole em: `EXPO_TOKEN`

---

## Comandos rápidos (resumo)

```bash
# Instalar tudo:
npm install

# Rodar localmente (precisa do Expo Go no celular):
npx expo start

# Build APK via EAS (nuvem):
EAS_NO_VCS=1 EXPO_TOKEN=seu_token npx eas-cli build --platform android --profile preview

# Build via Capacitor (local):
npx expo export --platform web
npx cap sync android
npx cap open android   # abre Android Studio → Build APK

# Ver builds EAS:
npx eas-cli build:list --platform android --limit 5

# Verificar login EAS:
npx eas-cli whoami
```

---

**DevMobile v2.8.0** | IDE mobile completo para Android

---

# 📄 MANUAL (2).md

# SK Jurídico — Manual Completo v1.2.0

**Versão:** 1.2.0 · **Data:** Maio 2026 · **Público:** Advogados e operadores do sistema

---

## Índice

1. [Visão Geral](#1-visão-geral)
2. [Estrutura de Pastas](#2-estrutura-de-pastas)
3. [Instalação Local (sem Replit)](#3-instalação-local-sem-replit)
4. [Variáveis de Ambiente](#4-variáveis-de-ambiente)
5. [Como Usar o Assistente Principal](#5-como-usar-o-assistente-principal)
6. [Uso de Ementas como Referência para IA](#6-uso-de-ementas-como-referência-para-ia)
7. [Importação de Arquivos (PDF, DOCX, TXT)](#7-importação-de-arquivos-pdf-docx-txt)
8. [Editor TipTap — Preservação de Formatação](#8-editor-tiptap--preservação-de-formatação)
9. [Formatação ABNT Automática](#9-formatação-abnt-automática)
10. [Exportação para Word (DOCX)](#10-exportação-para-word-docx)
11. [Busca de Jurisprudência — DataJud CNJ](#11-busca-de-jurisprudência--datajud-cnj)
12. [Biblioteca de Ementas](#12-biblioteca-de-ementas)
13. [Histórico de Gerações de IA](#13-histórico-de-gerações-de-ia)
14. [Assistente de Código Web](#14-assistente-de-código-web)
15. [Painel Administrativo](#15-painel-administrativo)
16. [Configurações — Chaves de API](#16-configurações--chaves-de-api)
17. [Google Drive — Envio de Documentos](#17-google-drive--envio-de-documentos)
18. [PWA — Instalação no Celular/Desktop](#18-pwa--instalação-no-celulardesktop)
19. [Proteção por Senha](#19-proteção-por-senha)
20. [Capacitor — Build Android/iOS](#20-capacitor--build-androidios)
21. [Referência Completa da API](#21-referência-completa-da-api)
22. [Novidades v1.1.0 e v1.2.0](#22-novidades-v110-e-v120)
23. [Roadmap Futuro](#23-roadmap-futuro)

---

## 1. Visão Geral

O **SK Jurídico** é um assistente jurídico com IA voltado para advogados brasileiros. Ele gera petições, minutas, pareceres e outros documentos jurídicos com formatação ABNT automática, usando modelos de linguagem como Gemini, OpenAI, Groq, Perplexity e qualquer provedor compatível com OpenAI.

**Funcionalidades principais:**
- Geração de documentos jurídicos com IA (streaming em tempo real)
- Editor TipTap v3 com formatação ABNT — preserva estilos ao editar
- Importação de PDF, DOCX, HTML, XML, TXT (até 150 MB)
- Exportação para DOCX
- Busca de jurisprudência no DataJud CNJ
- Biblioteca de ementas salvas (usadas como referência direta pela IA)
- Histórico de gerações
- Assistente de código web (HTML/CSS/JS com preview)
- Envio de documento para Google Drive com um clique
- Painel administrativo com variáveis de ambiente, SQL console e rotas da API
- Rate limiting (300 req/min geral, 30 req/min IA)
- Compressão gzip automática
- PWA instalável no celular e desktop

---

## 2. Estrutura de Pastas

```
sk-juridico/
├── artifacts/
│   ├── api-server/                # Backend Express 5 (porta 8080)
│   │   ├── src/
│   │   │   ├── app.ts             # Entry point, middlewares, sessão, rate limit, gzip
│   │   │   ├── storage.ts         # Camada de dados (PostgreSQL + fallback memória)
│   │   │   ├── local-config.ts    # Config local em arquivo JSON (chaves de API)
│   │   │   └── routes/
│   │   │       ├── ai.ts          # Streaming SSE de IA (/api/ai/*)
│   │   │       ├── upload.ts      # Upload PDF/DOCX/HTML/TXT 150MB (/api/upload/*)
│   │   │       ├── crud.ts        # CRUD genérico (/api/ementas, /api/snippets, etc.)
│   │   │       ├── settings.ts    # Configurações, auth, DB, Drive, env (/api/settings/*)
│   │   │       ├── jurisprudencia.ts  # DataJud CNJ (/api/jurisprudencia/*)
│   │   │       └── extra.ts       # JWT, exportação, pesquisa web (/api/export/*, etc.)
│   │   ├── build.mjs              # Build esbuild (bundle CJS)
│   │   └── package.json
│   │
│   └── assistente-juridico/       # Frontend React + Vite (porta dinâmica)
│       ├── public/
│       │   ├── manifest.json      # PWA manifest
│       │   ├── sw.js              # Service Worker v2 (cache offline)
│       │   ├── icon-192.png       # Ícone PWA 192×192
│       │   ├── icon-512.png       # Ícone PWA 512×512
│       │   └── favicon.svg
│       ├── src/
│       │   ├── pages/
│       │   │   ├── legal-assistant.tsx  # Página principal (editor + IA)
│       │   │   ├── configuracoes.tsx    # Configurações de chaves e banco
│       │   │   ├── jurisprudencia.tsx   # Busca DataJud
│       │   │   ├── ementas.tsx          # Biblioteca de ementas
│       │   │   ├── historico.tsx        # Histórico de IA
│       │   │   ├── codigo.tsx           # Assistente de código web
│       │   │   └── admin.tsx            # Painel administrativo
│       │   ├── components/
│       │   │   ├── tiptap-editor.tsx    # Editor TipTap v3 (único editor)
│       │   │   └── theme-toggle.tsx     # Alternador claro/escuro
│       │   └── lib/
│       │       └── legal-formatter.ts   # Conversor ABNT: texto → HTML
│       └── index.html
│
├── lib/
│   └── db/src/schema/index.ts     # Schema do banco (source of truth)
│
├── MANUAL.md                      # Este manual
└── .env.example                   # Variáveis de ambiente exemplo
```

---

## 3. Instalação Local (sem Replit)

### Pré-requisitos
- Node.js 20+ (recomendado 24)
- pnpm 9+
- PostgreSQL 14+ (ou Neon/Supabase gratuitos)

### Passo a passo

```bash
# 1. Clonar / extrair o ZIP
unzip assistente-juridico-v1.2.0.tar.gz
cd sk-juridico

# 2. Instalar dependências
pnpm install

# 3. Configurar variáveis de ambiente
cp .env.example .env
# Edite .env com suas credenciais (veja seção 4)

# 4. Inicializar o banco de dados
pnpm --filter @workspace/db run push

# 5. Build do backend
pnpm --filter @workspace/api-server run build

# 6. Iniciar backend (terminal 1)
PORT=8080 BASE_PATH=/api node artifacts/api-server/dist/index.js

# 7. Iniciar frontend (terminal 2)
pnpm --filter @workspace/assistente-juridico run dev

# 8. Abrir no navegador
# http://localhost:5173
```

### Produção (com PM2)

```bash
# Build frontend
pnpm --filter @workspace/assistente-juridico run build
# O build fica em artifacts/assistente-juridico/dist/

# Servir com qualquer servidor estático (nginx, serve, etc.)
npx serve artifacts/assistente-juridico/dist -p 3000

# Backend com PM2
pm2 start "PORT=8080 node artifacts/api-server/dist/index.js" --name sk-juridico-api
```

### Proxy (nginx) — Exemplo

```nginx
server {
    listen 80;
    server_name seudominio.com;

    location /api/ {
        proxy_pass http://localhost:8080/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        # Para streaming SSE (IA)
        proxy_buffering off;
        proxy_read_timeout 300s;
    }

    location / {
        root /caminho/para/artifacts/assistente-juridico/dist;
        try_files $uri $uri/ /index.html;
    }
}
```

---

## 4. Variáveis de Ambiente

Copie `.env.example` para `.env` e preencha:

```env
# ─── Banco de Dados ────────────────────────────────────────────────────────────
DATABASE_URL=postgresql://usuario:senha@host/banco?sslmode=require

# Neon (gratuito): https://neon.tech → criar projeto → copiar connection string
# Supabase (gratuito): https://supabase.com → Settings → Database → URI

# ─── Sessão ────────────────────────────────────────────────────────────────────
SESSION_SECRET=mude-para-um-valor-secreto-aleatorio-longo

# ─── Portas (opcional, padrão abaixo) ──────────────────────────────────────────
PORT=8080
NODE_ENV=production
```

**Chaves de API** são configuradas pela interface (Configurações → Chaves de API) e ficam salvas no banco de dados. Nunca precisam ir para o `.env`.

---

## 5. Como Usar o Assistente Principal

1. **Cole o texto** do processo, contrato ou qualquer documento jurídico no campo de entrada à esquerda.
2. **Escolha uma ação**:
   - **Corrigir Texto** — corrige gramática e estilo
   - **Redação Jurídica** — eleva para padrão de tribunal superior
   - **Verificar Lacunas** — aponta omissões e pontos a complementar
   - **Resumir** — gera resumo estruturado
   - **Revisar** — análise crítica com sugestões
   - **Refinar** — reescreve com linguagem mais técnica
   - **Gerar Minuta** — gera petição completa (mínimo 15 páginas)
   - **Analisar** — análise de riscos, teses e jurisprudência aplicável
   - **Linguagem Simples** — traduz para cliente leigo
3. **Clique em "Gerar com IA"** — o documento aparece no editor à direita com formatação ABNT.
4. **Refine via chat** — use o painel de chat abaixo do resultado para dar instruções de ajuste.
5. **Exporte para Word** — clique no ícone de download para baixar o DOCX.

### Modos de IA disponíveis
| Modo | Modelo | Uso |
|------|--------|-----|
| Econômico | Gemini 2.5 Flash | Rápido, gratuito, bom para textos simples |
| Premium | Gemini 2.5 Pro | Melhor qualidade, gratuito com limites |
| Pesquisa Web | Perplexity Sonar | Busca informações atuais na internet |
| Custom/Demo | Qualquer OpenAI-compatible | Groq, Together, OpenRouter, xAI, etc. |

---

## 6. Uso de Ementas como Referência para IA

Esta é uma das funcionalidades mais poderosas do sistema. Ementas salvas na biblioteca podem ser enviadas diretamente para a IA como jurisprudência de referência.

### Como funciona (v1.2.0 — CORRIGIDO)

1. **Vá para a aba "Ementas"** no painel da direita
2. **Selecione as ementas** clicando nos cartões — uma marca azul aparece
3. As ementas selecionadas aparecem em um banner abaixo do cabeçalho
4. Ao clicar em "Gerar com IA", as ementas são **injetadas diretamente no prompt** do usuário com a instrução: *"CITE-AS LITERALMENTE NA SEÇÃO DA JURISPRUDÊNCIA"*
5. O documento gerado incluirá as ementas na seção "DA JURISPRUDÊNCIA"

### Correção aplicada v1.2.0

O sistema anterior adicionava as ementas apenas ao *system prompt*, onde podiam ser ignoradas pelo modelo. Agora são injetadas também no *user prompt* com marcação explícita, garantindo que o modelo as utilize e as cite literalmente.

### Dicas

- Salve ementas com categoria clara ("STJ", "STF", "TRT-SP") para filtrar rapidamente
- Use o botão "Importar da Área de Transferência" para colar ementas copiadas de sites jurídicos
- A busca no DataJud CNJ tem botão "Salvar Ementa" direto no resultado

---

## 7. Importação de Arquivos (PDF, DOCX, TXT)

### Painel de entrada (área de texto)

Clique em **"Arquivo"** no painel esquerdo para importar:
- **PDF**: extração de texto via pdfjs-dist (funciona em PWA e desktop)
- **DOCX**: extração via mammoth
- **TXT, HTML, XML**: leitura direta

Limite: **50 MB por arquivo** no upload principal; até **150 MB** via endpoint direto.

### Resultado do editor

Clique no ícone de **upload** na barra do resultado para importar um arquivo formatado diretamente para o editor TipTap. O HTML/DOCX será inserido com formatação preservada.

### Comportamento no PWA (v1.2.0 — CORRIGIDO)

- Flash azul/branco ao abrir o seletor de arquivos: **corrigido** com `background-color` explícito no HTML e CSS
- Service Worker atualizado (v2) com melhor tratamento de foco/retomada do app
- Ícone apple-touch-icon agora usa o PNG real (192×192) em vez do SVG

---

## 8. Editor TipTap — Preservação de Formatação

### v1.2.0 — Melhorias

O editor TipTap v3 foi aprimorado para:

1. **Não destruir a formatação original** ao editar
   - Atributo `style` armazena propriedades ABNT separadas do `text-align`
   - `TextAlign` cuida do alinhamento; `StyledParagraph` cuida do recuo, espaçamento, negrito, etc.

2. **Herdar formatação ao pressionar Enter** (`keepOnSplit: true`)
   - Ao pressionar Enter em um parágrafo com `text-indent: 4cm`, o novo parágrafo herda o mesmo estilo
   - Ao pressionar Enter em um título em caixa alta, o próximo título mantém a formatação

3. **Sem conflito com TextAlign**
   - A extensão `TextAlign` usa `defaultAlignment: "justify"` como padrão
   - `StyledParagraph` filtra `text-align` do atributo `style` para evitar duplicatas

### Barra de ferramentas

| Botão | Função |
|-------|--------|
| **N** | Negrito |
| *I* | Itálico |
| U | Sublinhado |
| Realce | Marca-texto |
| Tamanho | Fonte de 10px a 48px |
| ←/↔/→/≡ | Alinhamento esquerda/centro/direita/justificado |
| H1/H2/H3 | Títulos |
| Tabela | Inserir/gerenciar tabelas |
| Link | Inserir links |

---

## 9. Formatação ABNT Automática

Quando a IA gera um documento, o texto passa automaticamente por `plainTextToLegalHtml()` que converte cada parágrafo para HTML com estilos ABNT:

### Regras de formatação (v1.2.0 — CORRIGIDAS)

| Tipo de parágrafo | Estilo aplicado |
|-------------------|-----------------|
| Títulos de seção (DOS FATOS, DO DIREITO, etc.) | `text-align: justify; font-weight: bold; text-transform: uppercase; text-indent: 0` |
| EXMO./EXCELENTÍSSIMO (endereçamento) | `text-align: justify; font-weight: bold; text-transform: uppercase; text-indent: 0` |
| Parágrafos normais | `text-align: justify; text-indent: 4cm; line-height: 1.5` |
| Citações (EMENTA:, entre aspas) | `margin-left: 4cm; margin-right: 4cm; font-size: 10pt; line-height: 1.2; font-style: italic` |
| Data e local | `text-align: right; text-indent: 0` |
| Nestes termos / Pede deferimento | `text-align: justify; text-indent: 0` |

### Bug corrigido v1.2.0

O `legal-formatter.ts` tinha bug onde **ambas as ramas** do ternário de alinhamento retornavam `text-align: center`. Corrigido: títulos de seção agora usam `text-align: justify` conforme ABNT.

---

## 10. Exportação para Word (DOCX)

Clique no ícone **"Word"** (W) na barra do resultado. O arquivo DOCX é gerado no servidor com:
- Formatação ABNT (margens 3cm/2cm/3cm/2cm)
- Fonte Times New Roman 12pt
- Espaçamento 1.5
- Cabeçalho com dados do escritório (configurável em Configurações → Template Word)

---

## 11. Busca de Jurisprudência — DataJud CNJ

Acesse pela aba **"Jurisprudência"** na barra de navegação.

1. Digite termo de busca (ex: "responsabilidade civil dano moral")
2. Filtre por tribunal (STJ, STF, TRT, TJ-SP, etc.)
3. Clique no resultado para expandir a ementa completa
4. **Salvar Ementa**: salva na biblioteca para uso como referência na IA
5. **Usar no Texto**: insere no campo de entrada
6. **Resumir com IA**: gera resumo em 3-5 linhas

Requer chave de API do DataJud CNJ (gratuita em https://datajud-wiki.cnj.jus.br/api-publica/acesso).

---

## 12. Biblioteca de Ementas

Acesse pela aba **"Ementas"** no painel direito da página principal.

### Adicionar ementa manualmente
1. Clique em **"+ Nova Ementa"**
2. Preencha: Título, Categoria, Texto da ementa
3. Clique em **Salvar**

### Importar da área de transferência
Copie o texto da ementa e clique em **"Colar da Área de Transferência"**.

### Importar arquivo
Abra uma ementa salva (.txt, .pdf) pelo botão de arquivo.

### Selecionar para uso na IA
Clique no cartão da ementa para selecioná-la (borda azul). Selecione quantas quiser. Ao gerar com IA, as ementas selecionadas serão citadas no documento.

---

## 13. Histórico de Gerações de IA

Acesse em **Histórico** no menu. Guarda as últimas gerações com:
- Texto de entrada (primeiros 300 caracteres)
- Ação utilizada
- Resultado completo
- Data e hora

Clique em um item para carregar o resultado no editor.

---

## 14. Assistente de Código Web

Acesse em **Códigos** no menu. Permite gerar HTML/CSS/JavaScript com IA e pré-visualizar em tempo real.

Útil para:
- Criar calculadoras jurídicas
- Gerar formulários para clientes
- Criar landing pages para escritório

---

## 15. Painel Administrativo

Acesse em **/admin** ou pelo link "Painel Admin" em Configurações.

### Funcionalidades

| Seção | Descrição |
|-------|-----------|
| Dashboard | Banco (conectado/offline), Node.js versão, Uptime, RAM usada |
| Variáveis de Ambiente | Lista todas as variáveis (valores sensíveis mascarados) |
| Definir Variável | Salva no arquivo de config local sem reiniciar o servidor |
| Console SQL | Execute queries SELECT no banco (somente leitura) |
| Rotas da API | Lista todas as rotas documentadas com método e descrição |

### Segurança
- O painel não requer autenticação separada mas é acessível apenas localmente
- Em produção, proteja `/admin` com autenticação no nginx ou coloque atrás de VPN

---

## 16. Configurações — Chaves de API

Acesse em **Configurações** no menu.

| Campo | Descrição | Onde obter |
|-------|-----------|------------|
| Google Gemini API Key | Chave para modelos Gemini | aistudio.google.com (gratuito) |
| OpenAI API Key | Chave para GPT-4, etc. | platform.openai.com |
| Groq API Key | Chave Groq (LLaMA ultra-rápido) | console.groq.com (gratuito) |
| Perplexity API Key | Pesquisa em tempo real | perplexity.ai/settings/api |
| Custom/Demo Key | Qualquer provedor OpenAI-compatible | Varia |
| DataJud CNJ Key | Busca de jurisprudência | datajud-wiki.cnj.jus.br |
| Google Drive Token | Token OAuth2 para envio ao Drive | console.cloud.google.com |
| Google Drive Folder ID | ID da pasta de destino no Drive | URL da pasta no Drive |

As chaves ficam salvas no banco de dados, nunca em variáveis de ambiente ou código.

---

## 17. Google Drive — Envio de Documentos

1. Configure **Google Drive Access Token** e **Google Drive Folder ID** em Configurações
2. No editor de resultado, clique no botão **"Drive"** (ícone verde) no cabeçalho
3. O documento HTML é convertido e enviado para a pasta configurada
4. Um link do arquivo no Drive é retornado

### Como obter o Token OAuth2
```
1. Acesse console.cloud.google.com
2. Crie um projeto → APIs e Serviços → Credenciais
3. Crie uma credencial OAuth 2.0 (tipo: Web App)
4. Use o OAuth Playground (oauth.client.google) para obter o token
5. Escopo necessário: https://www.googleapis.com/auth/drive.file
```

---

## 18. PWA — Instalação no Celular/Desktop

### Android (Chrome)
1. Acesse o app no Chrome
2. Toque no menu (3 pontos) → "Adicionar à tela inicial"
3. Ou aguarde o banner automático de instalação

### iOS (Safari)
1. Acesse o app no Safari
2. Toque em Compartilhar (quadrado com seta) → "Adicionar à tela inicial"

### Desktop (Chrome/Edge)
1. Clique no ícone de instalação na barra de endereços
2. Ou menu → "Instalar SK Jurídico"

### Comportamento offline
O Service Worker (v2) armazena os assets estáticos em cache. Sem internet:
- A interface carrega normalmente
- As chamadas de IA falham (precisam de internet)
- Documentos já gerados ficam disponíveis via localStorage

---

## 19. Proteção por Senha

O app suporta proteção por senha configurada em Configurações → Segurança.

A sessão é mantida por 7 dias. Chave armazenada via `SESSION_SECRET`.

---

## 20. Capacitor — Build Android/iOS

```bash
# 1. Build do frontend
pnpm --filter @workspace/assistente-juridico run build

# 2. Inicializar Capacitor (apenas na primeira vez)
npx cap init "SK Juridico" "br.adv.skjuridico"

# 3. Adicionar plataforma
npx cap add android
# ou: npx cap add ios

# 4. Copiar build para Capacitor
npx cap copy

# 5. Sincronizar plugins
npx cap sync

# 6. Abrir no Android Studio / Xcode
npx cap open android
# ou: npx cap open ios
```

**Importante**: Em `capacitor.config.ts`, configure:
```ts
{
  appId: "br.adv.skjuridico",
  appName: "SK Jurídico",
  webDir: "dist",
  server: { url: "https://seu-backend.com" }
}
```

---

## 21. Referência Completa da API

### Base URL
- Desenvolvimento: `http://localhost:8080`
- Produção (Replit): `https://[seu-repl].replit.app/api`

### Autenticação
Sessão via cookie (`express-session`). A maioria das rotas requer sessão autenticada (senha configurada em Configurações).

---

### 21.1 IA — `/api/ai`

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/ai/process` | Gera documento jurídico (SSE streaming) |
| POST | `/api/ai/refine` | Refina documento existente via chat (SSE streaming) |
| POST | `/api/ai/voice-query` | Consulta jurídica por voz (resposta JSON) |
| POST | `/api/ai/code` | Gera código HTML/CSS/JS (SSE streaming) |
| POST | `/api/ai/code-refine` | Refina código existente (SSE streaming) |
| POST | `/api/ai/translate` | Tradução de texto jurídico |
| POST | `/api/ai/analyze-risk` | Análise de riscos contratuais |
| POST | `/api/ai/suggest-actions` | Sugere próximas ações processuais |

**POST `/api/ai/process`** — Corpo:
```json
{
  "text": "texto do documento",
  "action": "minuta|resumir|revisar|refinar|analisar|simplificar|modo-estrito|modo-redacao",
  "customActionId": "id-do-modelo-personalizado (opcional)",
  "ementaIds": ["uuid1", "uuid2"],
  "model": "economico|premium|perplexity|custom",
  "effortLevel": 3,
  "verbosity": "longa|curta",
  "perplexityKey": "pplx-...",
  "customKey": "...",
  "customUrl": "https://...",
  "customModel": "llama-3.3-70b-versatile"
}
```

**Resposta**: SSE (`text/event-stream`)
```
data: {"type":"chunk","content":"texto..."}
data: {"type":"done"}
data: {"type":"error","message":"..."}
```

---

### 21.2 Upload — `/api/upload`

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/upload/extract-text` | Extrai texto de PDF/DOCX/HTML/TXT |
| POST | `/api/import/url` | Extrai texto de URL da web |

**POST `/api/upload/extract-text`** — `multipart/form-data`, campo `files[]`  
Limite: 150 MB por arquivo.  
Tipos suportados: `.pdf`, `.docx`, `.txt`, `.html`, `.xml`, `.odt`, `.rtf`

**Resposta**:
```json
{ "text": "conteúdo extraído...", "filename": "doc.pdf", "pages": 12 }
```

---

### 21.3 CRUD — Dados do usuário

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/ementas` | Lista todas as ementas |
| POST | `/api/ementas` | Cria nova ementa |
| PATCH | `/api/ementas/:id` | Atualiza ementa |
| DELETE | `/api/ementas/:id` | Remove ementa |
| GET | `/api/snippets` | Lista snippets de texto |
| POST | `/api/snippets` | Cria snippet |
| PATCH | `/api/snippets/:id` | Atualiza snippet |
| DELETE | `/api/snippets/:id` | Remove snippet |
| GET | `/api/custom-actions` | Lista modelos personalizados |
| POST | `/api/custom-actions` | Cria modelo personalizado |
| PATCH | `/api/custom-actions/:id` | Atualiza modelo |
| DELETE | `/api/custom-actions/:id` | Remove modelo |
| GET | `/api/ai-history` | Histórico de gerações (últimas 50) |
| POST | `/api/ai-history` | Salva item no histórico |
| DELETE | `/api/ai-history/:id` | Remove item |
| GET | `/api/prompt-templates` | Lista templates de prompt |
| POST | `/api/prompt-templates` | Cria template |
| PATCH | `/api/prompt-templates/:id` | Atualiza template |
| DELETE | `/api/prompt-templates/:id` | Remove template |
| GET | `/api/doc-templates` | Lista templates de Word |
| POST | `/api/doc-templates` | Cria template Word |
| PATCH | `/api/doc-templates/:id` | Atualiza template Word |
| DELETE | `/api/doc-templates/:id` | Remove template Word |

**Corpo para POST `/api/ementas`**:
```json
{
  "titulo": "Responsabilidade Civil — Dano Moral",
  "categoria": "STJ",
  "texto": "EMENTA: Texto completo da ementa..."
}
```

---

### 21.4 Configurações — `/api/settings`

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/settings/app-info` | Versão, uptime, memória, Node.js |
| GET | `/api/settings/db-status` | Status da conexão com o banco |
| POST | `/api/settings/db-test` | Testa uma URL de banco personalizada |
| POST | `/api/settings/db-init` | Lista tabelas do banco atual |
| GET | `/api/settings/keys` | Lista chaves de API (mascaradas) |
| POST | `/api/settings/keys` | Salva chave de API |
| DELETE | `/api/settings/keys/:name` | Remove chave de API |
| GET | `/api/settings/tts` | Configurações de TTS |
| POST | `/api/settings/tts` | Atualiza configurações de TTS |
| POST | `/api/settings/tts/test` | Testa síntese de voz |
| GET | `/api/settings/doc-template` | Template Word atual |
| POST | `/api/settings/doc-template` | Salva template Word |
| GET | `/api/settings/password` | Verifica se senha está configurada |
| POST | `/api/settings/password` | Define/altera senha |
| POST | `/api/settings/login` | Login com senha |
| POST | `/api/settings/logout` | Logout |
| POST | `/api/settings/docx` | Gera arquivo DOCX do HTML fornecido |
| GET | `/api/settings/env-list` | Lista variáveis de ambiente (mascaradas) |
| POST | `/api/settings/env-set` | Define variável na config local |
| POST | `/api/settings/db-query` | Executa SELECT no banco |
| POST | `/api/settings/drive-upload` | Envia arquivo para Google Drive |

**GET `/api/settings/app-info`** — Resposta:
```json
{
  "version": "1.0.0",
  "nodeVersion": "v24.13.0",
  "platform": "linux",
  "uptime": 3600,
  "memoryMB": 148,
  "databaseUrl": true
}
```

**POST `/api/settings/drive-upload`** — Corpo `multipart/form-data`:
- `file`: arquivo a enviar
- `folderId` (opcional): ID da pasta
- `accessToken` (opcional): token OAuth2

---

### 21.5 Jurisprudência — `/api/jurisprudencia`

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/jurisprudencia/buscar` | Busca no DataJud CNJ |

**POST `/api/jurisprudencia/buscar`** — Corpo:
```json
{
  "query": "dano moral responsabilidade civil",
  "tribunais": ["STJ", "STF"],
  "pagina": 1,
  "tamanho": 10
}
```

---

### 21.6 Exportação e Extras — `/api/export`

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/export/docx` | Gera DOCX do HTML |
| POST | `/api/export/pdf` | Gera PDF (via html-pdf) |
| GET | `/api/export/health` | Health check |

---

## 22. Novidades v1.1.0 e v1.2.0

### v1.1.0 (Maio 2026)
- Botão Google Drive no cabeçalho (substitui GitHub)
- Painel Administrativo (`/admin`)
- Ícones PWA reais 192×192 e 512×512
- Rate limiting (300/min geral, 30/min IA)
- Compressão gzip automática
- Campos Drive em Configurações
- Novos endpoints: `env-list`, `env-set`, `db-query`, `drive-upload`

### v1.2.0 (Maio 2026)

#### Correções

| # | Problema | Correção |
|---|----------|----------|
| 1 | Tela azul/branca ao importar arquivo no PWA | `background-color` explícito no HTML; SW v2 com melhor tratamento |
| 2 | Ementas não reconhecidas pela IA | Injeção direta no user prompt com marcação explícita |
| 3 | Cabeçalho centralizado em vez de justificado | Bug no `legal-formatter.ts` linha 70 — ambas as ramas retornavam `center`; corrigido para `justify` |
| 4 | Recuo 4cm não aparecendo corretamente | `StyledParagraph` agora separa `text-indent` do `text-align` (sem conflito com TextAlign) |
| 5 | Formatação perdida ao pressionar Enter no editor | `keepOnSplit: true` adicionado ao atributo `style` do `StyledParagraph` |
| 6 | Apple-touch-icon usava SVG | Corrigido para usar `icon-192.png` |
| 7 | Instrução "EXCLUSIVAMENTE no texto" conflitava com ementas | Instrução reformulada para priorizar uso das ementas |

---

## 23. Roadmap Futuro

- OCR de imagens (Tesseract.js ou API Vision)
- Push notifications para prazos processuais
- Sincronização offline com IndexedDB
- Build Capacitor automatizado (CI/CD)
- Modo multi-usuário com autenticação JWT completa
- Monitoramento de saúde com health checks externos
- Integração com e-SAJ, PROJUDI, SEEU

---

# 📄 manual 1.3.md

# SK Jurídico IA — Manual Completo v1.3.0

**Versão:** 1.3.0 · **Data:** Maio 2026 · **Público:** Advogados e operadores do sistema

> Assistente jurídico com inteligência artificial para advogados brasileiros.
> Gera petições, minutas e documentos jurídicos com formatação ABNT automática.

---

## Índice

1. [Visão Geral](#1-visão-geral)
2. [Estrutura de Pastas](#2-estrutura-de-pastas)
3. [Instalação Local (sem Replit)](#3-instalação-local-sem-replit)
4. [Variáveis de Ambiente](#4-variáveis-de-ambiente)
5. [Como Usar o Assistente Principal](#5-como-usar-o-assistente-principal)
6. [Uso de Ementas como Referência para IA](#6-uso-de-ementas-como-referência-para-ia)
7. [Importação de Arquivos (PDF, DOCX, áudio, vídeo, imagens/OCR)](#7-importação-de-arquivos-pdf-docx-áudio-vídeo-imagensocr)
8. [Editor TipTap — Preservação de Formatação](#8-editor-tiptap--preservação-de-formatação)
9. [Formatação ABNT Automática](#9-formatação-abnt-automática)
10. [Exportação para Word (DOCX) com Template](#10-exportação-para-word-docx-com-template)
11. [Busca de Jurisprudência — DataJud + STF + STJ + TST](#11-busca-de-jurisprudência--datajud--stf--stj--tst)
12. [Biblioteca de Ementas](#12-biblioteca-de-ementas)
13. [Histórico de Gerações de IA](#13-histórico-de-gerações-de-ia)
14. [Assistente de Código Web](#14-assistente-de-código-web)
15. [Painel Administrativo](#15-painel-administrativo)
16. [Configurações — Chaves de API com Detecção Automática](#16-configurações--chaves-de-api-com-detecção-automática)
17. [Google Drive — Envio de Documentos](#17-google-drive--envio-de-documentos)
18. [PWA — Instalação no Celular/Desktop](#18-pwa--instalação-no-celulardesktop)
19. [Proteção por Senha](#19-proteção-por-senha)
20. [Capacitor — Build Android/iOS](#20-capacitor--build-androidios)
21. [Integrações com Sistemas Judiciais](#21-integrações-com-sistemas-judiciais)
22. [SyncStorage — Armazenamento Local Resiliente](#22-syncstorage--armazenamento-local-resiliente)
23. [Referência Completa da API](#23-referência-completa-da-api)
24. [Novidades v1.3.0](#24-novidades-v130)
25. [Roadmap Futuro](#25-roadmap-futuro)

---

## 1. Visão Geral

O **SK Jurídico** é um assistente jurídico com IA voltado para advogados brasileiros. Ele gera petições, minutas, pareceres e outros documentos jurídicos com formatação ABNT automática, usando modelos de linguagem como Gemini, OpenAI, Groq, Perplexity e qualquer provedor compatível com OpenAI.

**Funcionalidades principais (v1.3.0):**
- Geração de documentos jurídicos com IA (streaming em tempo real)
- Editor TipTap v3 com formatação ABNT — preserva estilos ao editar
- Importação de PDF, DOCX, HTML, XML, TXT, imagens (OCR), áudio e vídeo (até 150 MB)
- OCR local gratuito via Tesseract.js (sem chave de API) + Google Vision opcional
- Exportação DOCX com formatação ABNT real (Times New Roman 12pt, margens CNJ, recuos)
- Template de cabeçalho/rodapé configurável no DOCX exportado
- Busca de jurisprudência: DataJud CNJ, STF, STJ e TST (APIs públicas diretas)
- Integração com e-SAJ, PROJUDI, SEEU, eProc, PJud — consulta de processos
- Detecção automática de provedor por prefixo de chave (`sk-`, `AIza`, `gsk_`, `pplx-`, etc.)
- SyncStorage: localStorage + IndexedDB fallback para dados offline resilientes
- Biblioteca de ementas salvas (usadas como referência direta pela IA)
- Histórico de gerações
- Assistente de código web (HTML/CSS/JS com preview)
- Dark mode navy azul-marinho profissional
- Envio de documento para Google Drive com um clique
- Painel administrativo com variáveis de ambiente, SQL console e rotas da API
- Rate limiting (300 req/min geral, 30 req/min IA)
- Compressão gzip automática
- PWA instalável no celular e desktop
- Capacitor APK para Android/iOS (tema navy, sem dependência Replit)

---

## 2. Estrutura de Pastas

```
sk-juridico/
├── artifacts/
│   ├── api-server/                # Backend Express 5 (porta 8080)
│   │   ├── src/
│   │   │   ├── app.ts             # Entry point, middlewares, sessão, rate limit, gzip
│   │   │   ├── storage.ts         # Camada de dados (PostgreSQL + fallback memória)
│   │   │   ├── local-config.ts    # Config local em arquivo JSON (chaves de API)
│   │   │   └── routes/
│   │   │       ├── ai.ts          # Streaming SSE de IA (/api/ai/*)
│   │   │       ├── upload.ts      # Upload PDF/DOCX/HTML/TXT 150MB (/api/upload/*)
│   │   │       ├── crud.ts        # CRUD genérico (/api/ementas, /api/snippets, etc.)
│   │   │       ├── settings.ts    # Configurações, auth, DB, Drive, env (/api/settings/*)
│   │   │       ├── jurisprudencia.ts  # DataJud CNJ (/api/jurisprudencia/*)
│   │   │       └── extra.ts       # JWT, exportação, pesquisa web (/api/export/*, etc.)
│   │   ├── build.mjs              # Build esbuild (bundle CJS)
│   │   └── package.json
│   │
│   └── assistente-juridico/       # Frontend React + Vite (porta dinâmica)
│       ├── public/
│       │   ├── manifest.json      # PWA manifest
│       │   ├── sw.js              # Service Worker v2 (cache offline)
│       │   ├── icon-192.png       # Ícone PWA 192×192
│       │   ├── icon-512.png       # Ícone PWA 512×512
│       │   └── favicon.svg
│       ├── src/
│       │   ├── pages/
│       │   │   ├── legal-assistant.tsx  # Página principal (editor + IA)
│       │   │   ├── configuracoes.tsx    # Configurações de chaves e banco
│       │   │   ├── jurisprudencia.tsx   # Busca DataJud
│       │   │   ├── ementas.tsx          # Biblioteca de ementas
│       │   │   ├── historico.tsx        # Histórico de IA
│       │   │   ├── codigo.tsx           # Assistente de código web
│       │   │   └── admin.tsx            # Painel administrativo
│       │   ├── components/
│       │   │   ├── tiptap-editor.tsx    # Editor TipTap v3 (único editor)
│       │   │   └── theme-toggle.tsx     # Alternador claro/escuro
│       │   └── lib/
│       │       └── legal-formatter.ts   # Conversor ABNT: texto → HTML
│       └── index.html
│
├── lib/
│   └── db/src/schema/index.ts     # Schema do banco (source of truth)
│
├── MANUAL.md                      # Este manual
└── .env.example                   # Variáveis de ambiente exemplo
```

---

## 3. Instalação Local (sem Replit)

### Pré-requisitos
- Node.js 20+ (recomendado 24)
- pnpm 9+
- PostgreSQL 14+ (ou Neon/Supabase gratuitos)

### Passo a passo

```bash
# 1. Clonar / extrair o ZIP
unzip assistente-juridico-v1.2.0.tar.gz
cd sk-juridico

# 2. Instalar dependências
pnpm install

# 3. Configurar variáveis de ambiente
cp .env.example .env
# Edite .env com suas credenciais (veja seção 4)

# 4. Inicializar o banco de dados
pnpm --filter @workspace/db run push

# 5. Build do backend
pnpm --filter @workspace/api-server run build

# 6. Iniciar backend (terminal 1)
PORT=8080 BASE_PATH=/api node artifacts/api-server/dist/index.js

# 7. Iniciar frontend (terminal 2)
pnpm --filter @workspace/assistente-juridico run dev

# 8. Abrir no navegador
# http://localhost:5173
```

### Produção (com PM2)

```bash
# Build frontend
pnpm --filter @workspace/assistente-juridico run build
# O build fica em artifacts/assistente-juridico/dist/

# Servir com qualquer servidor estático (nginx, serve, etc.)
npx serve artifacts/assistente-juridico/dist -p 3000

# Backend com PM2
pm2 start "PORT=8080 node artifacts/api-server/dist/index.js" --name sk-juridico-api
```

### Proxy (nginx) — Exemplo

```nginx
server {
    listen 80;
    server_name seudominio.com;

    location /api/ {
        proxy_pass http://localhost:8080/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        # Para streaming SSE (IA)
        proxy_buffering off;
        proxy_read_timeout 300s;
    }

    location / {
        root /caminho/para/artifacts/assistente-juridico/dist;
        try_files $uri $uri/ /index.html;
    }
}
```

---

## 4. Variáveis de Ambiente

Copie `.env.example` para `.env` e preencha:

```env
# ─── Banco de Dados ────────────────────────────────────────────────────────────
DATABASE_URL=postgresql://usuario:senha@host/banco?sslmode=require

# Neon (gratuito): https://neon.tech → criar projeto → copiar connection string
# Supabase (gratuito): https://supabase.com → Settings → Database → URI

# ─── Sessão ────────────────────────────────────────────────────────────────────
SESSION_SECRET=mude-para-um-valor-secreto-aleatorio-longo

# ─── Portas (opcional, padrão abaixo) ──────────────────────────────────────────
PORT=8080
NODE_ENV=production
```

**Chaves de API** são configuradas pela interface (Configurações → Chaves de API) e ficam salvas no banco de dados. Nunca precisam ir para o `.env`.

---

## 5. Como Usar o Assistente Principal

1. **Cole o texto** do processo, contrato ou qualquer documento jurídico no campo de entrada à esquerda.
2. **Escolha uma ação**:
   - **Corrigir Texto** — corrige gramática e estilo
   - **Redação Jurídica** — eleva para padrão de tribunal superior
   - **Verificar Lacunas** — aponta omissões e pontos a complementar
   - **Resumir** — gera resumo estruturado
   - **Revisar** — análise crítica com sugestões
   - **Refinar** — reescreve com linguagem mais técnica
   - **Gerar Minuta** — gera petição completa (mínimo 15 páginas)
   - **Analisar** — análise de riscos, teses e jurisprudência aplicável
   - **Linguagem Simples** — traduz para cliente leigo
3. **Clique em "Gerar com IA"** — o documento aparece no editor à direita com formatação ABNT.
4. **Refine via chat** — use o painel de chat abaixo do resultado para dar instruções de ajuste.
5. **Exporte para Word** — clique no ícone de download para baixar o DOCX.

### Modos de IA disponíveis
| Modo | Modelo | Uso |
|------|--------|-----|
| Econômico | Gemini 2.5 Flash | Rápido, gratuito, bom para textos simples |
| Premium | Gemini 2.5 Pro | Melhor qualidade, gratuito com limites |
| Pesquisa Web | Perplexity Sonar | Busca informações atuais na internet |
| Custom/Demo | Qualquer OpenAI-compatible | Groq, Together, OpenRouter, xAI, etc. |

---

## 6. Uso de Ementas como Referência para IA

Esta é uma das funcionalidades mais poderosas do sistema. Ementas salvas na biblioteca podem ser enviadas diretamente para a IA como jurisprudência de referência.

### Como funciona (v1.2.0 — CORRIGIDO)

1. **Vá para a aba "Ementas"** no painel da direita
2. **Selecione as ementas** clicando nos cartões — uma marca azul aparece
3. As ementas selecionadas aparecem em um banner abaixo do cabeçalho
4. Ao clicar em "Gerar com IA", as ementas são **injetadas diretamente no prompt** do usuário com a instrução: *"CITE-AS LITERALMENTE NA SEÇÃO DA JURISPRUDÊNCIA"*
5. O documento gerado incluirá as ementas na seção "DA JURISPRUDÊNCIA"

### Correção aplicada v1.2.0

O sistema anterior adicionava as ementas apenas ao *system prompt*, onde podiam ser ignoradas pelo modelo. Agora são injetadas também no *user prompt* com marcação explícita, garantindo que o modelo as utilize e as cite literalmente.

### Dicas

- Salve ementas com categoria clara ("STJ", "STF", "TRT-SP") para filtrar rapidamente
- Use o botão "Importar da Área de Transferência" para colar ementas copiadas de sites jurídicos
- A busca no DataJud CNJ tem botão "Salvar Ementa" direto no resultado

---

## 7. Importação de Arquivos (PDF, DOCX, áudio, vídeo, imagens/OCR)

### Tipos suportados

| Tipo | Extensões | Método de extração |
|------|-----------|-------------------|
| PDF | .pdf | pdfjs-dist (sem dependência nativa) |
| Word | .docx | mammoth |
| Texto | .txt, .html, .xml, .md | Leitura direta |
| Imagem | .jpg, .png, .webp, .gif, .tiff | OCR: Tesseract.js (local, grátis) ou Google Vision (preciso) |
| Áudio | .mp3, .wav, .m4a, .ogg, .opus, .flac | Whisper API (OpenAI) |
| Vídeo | .mp4, .mov, .avi, .mkv | Extração de áudio + Whisper |

Limite: **150 MB por arquivo** via upload direto.

### OCR de Imagens (v1.3.0)

O sistema tenta OCR em três níveis automáticos, sem configuração necessária:

1. **Google Vision API** (mais preciso) — se configurada em Configurações → Chaves
2. **Tesseract.js local** (grátis, sem chave) — instalado automaticamente, suporta português e inglês
3. **Fallback informativo** — se nenhuma opção disponível, orienta o usuário

Para ativar o Tesseract.js no backend:
```bash
pnpm --filter @workspace/api-server add tesseract.js
```

### OCR em Lote

Use a aba **"OCR em Lote"** em Configurações para processar múltiplas imagens de uma vez e combinar o resultado em texto contínuo.

### Comportamento no PWA

- Flash azul/branco ao abrir o seletor de arquivos: **corrigido** com `background-color` explícito no HTML e CSS
- Service Worker atualizado (v2) com melhor tratamento de foco/retomada do app
- Ícone apple-touch-icon agora usa o PNG real (192×192) em vez do SVG

---

## 8. Editor TipTap — Preservação de Formatação

### v1.2.0 — Melhorias

O editor TipTap v3 foi aprimorado para:

1. **Não destruir a formatação original** ao editar
   - Atributo `style` armazena propriedades ABNT separadas do `text-align`
   - `TextAlign` cuida do alinhamento; `StyledParagraph` cuida do recuo, espaçamento, negrito, etc.

2. **Herdar formatação ao pressionar Enter** (`keepOnSplit: true`)
   - Ao pressionar Enter em um parágrafo com `text-indent: 4cm`, o novo parágrafo herda o mesmo estilo
   - Ao pressionar Enter em um título em caixa alta, o próximo título mantém a formatação

3. **Sem conflito com TextAlign**
   - A extensão `TextAlign` usa `defaultAlignment: "justify"` como padrão
   - `StyledParagraph` filtra `text-align` do atributo `style` para evitar duplicatas

### Barra de ferramentas

| Botão | Função |
|-------|--------|
| **N** | Negrito |
| *I* | Itálico |
| U | Sublinhado |
| Realce | Marca-texto |
| Tamanho | Fonte de 10px a 48px |
| ←/↔/→/≡ | Alinhamento esquerda/centro/direita/justificado |
| H1/H2/H3 | Títulos |
| Tabela | Inserir/gerenciar tabelas |
| Link | Inserir links |

---

## 9. Formatação ABNT Automática

Quando a IA gera um documento, o texto passa automaticamente por `plainTextToLegalHtml()` que converte cada parágrafo para HTML com estilos ABNT:

### Regras de formatação (v1.2.0 — CORRIGIDAS)

| Tipo de parágrafo | Estilo aplicado |
|-------------------|-----------------|
| Títulos de seção (DOS FATOS, DO DIREITO, etc.) | `text-align: justify; font-weight: bold; text-transform: uppercase; text-indent: 0` |
| EXMO./EXCELENTÍSSIMO (endereçamento) | `text-align: justify; font-weight: bold; text-transform: uppercase; text-indent: 0` |
| Parágrafos normais | `text-align: justify; text-indent: 4cm; line-height: 1.5` |
| Citações (EMENTA:, entre aspas) | `margin-left: 4cm; margin-right: 4cm; font-size: 10pt; line-height: 1.2; font-style: italic` |
| Data e local | `text-align: right; text-indent: 0` |
| Nestes termos / Pede deferimento | `text-align: justify; text-indent: 0` |

### Bug corrigido v1.2.0

O `legal-formatter.ts` tinha bug onde **ambas as ramas** do ternário de alinhamento retornavam `text-align: center`. Corrigido: títulos de seção agora usam `text-align: justify` conforme ABNT.

---

## 10. Exportação para Word (DOCX) com Template

Clique no ícone **"Word"** (W) na barra do resultado. O arquivo DOCX é gerado no servidor com:
- Formatação ABNT (margens 3cm/2cm/3cm/2cm)
- Fonte Times New Roman 12pt
- Espaçamento 1.5
- Cabeçalho com dados do escritório (configurável em Configurações → Template Word)

---

## 11. Busca de Jurisprudência — DataJud + STF + STJ + TST

Acesse pela aba **"Jurisprudência"** na barra de navegação.

1. Digite termo de busca (ex: "responsabilidade civil dano moral")
2. Filtre por tribunal (STJ, STF, TRT, TJ-SP, etc.)
3. Clique no resultado para expandir a ementa completa
4. **Salvar Ementa**: salva na biblioteca para uso como referência na IA
5. **Usar no Texto**: insere no campo de entrada
6. **Resumir com IA**: gera resumo em 3-5 linhas

Requer chave de API do DataJud CNJ (gratuita em https://datajud-wiki.cnj.jus.br/api-publica/acesso).

---

## 12. Biblioteca de Ementas

Acesse pela aba **"Ementas"** no painel direito da página principal.

### Adicionar ementa manualmente
1. Clique em **"+ Nova Ementa"**
2. Preencha: Título, Categoria, Texto da ementa
3. Clique em **Salvar**

### Importar da área de transferência
Copie o texto da ementa e clique em **"Colar da Área de Transferência"**.

### Importar arquivo
Abra uma ementa salva (.txt, .pdf) pelo botão de arquivo.

### Selecionar para uso na IA
Clique no cartão da ementa para selecioná-la (borda azul). Selecione quantas quiser. Ao gerar com IA, as ementas selecionadas serão citadas no documento.

---

## 13. Histórico de Gerações de IA

Acesse em **Histórico** no menu. Guarda as últimas gerações com:
- Texto de entrada (primeiros 300 caracteres)
- Ação utilizada
- Resultado completo
- Data e hora

Clique em um item para carregar o resultado no editor.

---

## 14. Assistente de Código Web

Acesse em **Códigos** no menu. Permite gerar HTML/CSS/JavaScript com IA e pré-visualizar em tempo real.

Útil para:
- Criar calculadoras jurídicas
- Gerar formulários para clientes
- Criar landing pages para escritório

---

## 15. Painel Administrativo

Acesse em **/admin** ou pelo link "Painel Admin" em Configurações.

### Funcionalidades

| Seção | Descrição |
|-------|-----------|
| Dashboard | Banco (conectado/offline), Node.js versão, Uptime, RAM usada |
| Variáveis de Ambiente | Lista todas as variáveis (valores sensíveis mascarados) |
| Definir Variável | Salva no arquivo de config local sem reiniciar o servidor |
| Console SQL | Execute queries SELECT no banco (somente leitura) |
| Rotas da API | Lista todas as rotas documentadas com método e descrição |

### Segurança
- O painel não requer autenticação separada mas é acessível apenas localmente
- Em produção, proteja `/admin` com autenticação no nginx ou coloque atrás de VPN

---

## 16. Configurações — Chaves de API com Detecção Automática

Acesse em **Configurações** no menu.

| Campo | Descrição | Onde obter |
|-------|-----------|------------|
| Google Gemini API Key | Chave para modelos Gemini | aistudio.google.com (gratuito) |
| OpenAI API Key | Chave para GPT-4, etc. | platform.openai.com |
| Groq API Key | Chave Groq (LLaMA ultra-rápido) | console.groq.com (gratuito) |
| Perplexity API Key | Pesquisa em tempo real | perplexity.ai/settings/api |
| Custom/Demo Key | Qualquer provedor OpenAI-compatible | Varia |
| DataJud CNJ Key | Busca de jurisprudência | datajud-wiki.cnj.jus.br |
| Google Drive Token | Token OAuth2 para envio ao Drive | console.cloud.google.com |
| Google Drive Folder ID | ID da pasta de destino no Drive | URL da pasta no Drive |

As chaves ficam salvas no banco de dados, nunca em variáveis de ambiente ou código.

---

## 17. Google Drive — Envio de Documentos

1. Configure **Google Drive Access Token** e **Google Drive Folder ID** em Configurações
2. No editor de resultado, clique no botão **"Drive"** (ícone verde) no cabeçalho
3. O documento HTML é convertido e enviado para a pasta configurada
4. Um link do arquivo no Drive é retornado

### Como obter o Token OAuth2
```
1. Acesse console.cloud.google.com
2. Crie um projeto → APIs e Serviços → Credenciais
3. Crie uma credencial OAuth 2.0 (tipo: Web App)
4. Use o OAuth Playground (oauth.client.google) para obter o token
5. Escopo necessário: https://www.googleapis.com/auth/drive.file
```

---

## 18. PWA — Instalação no Celular/Desktop

### Android (Chrome)
1. Acesse o app no Chrome
2. Toque no menu (3 pontos) → "Adicionar à tela inicial"
3. Ou aguarde o banner automático de instalação

### iOS (Safari)
1. Acesse o app no Safari
2. Toque em Compartilhar (quadrado com seta) → "Adicionar à tela inicial"

### Desktop (Chrome/Edge)
1. Clique no ícone de instalação na barra de endereços
2. Ou menu → "Instalar SK Jurídico"

### Comportamento offline
O Service Worker (v2) armazena os assets estáticos em cache. Sem internet:
- A interface carrega normalmente
- As chamadas de IA falham (precisam de internet)
- Documentos já gerados ficam disponíveis via localStorage

---

## 19. Proteção por Senha

O app suporta proteção por senha configurada em Configurações → Segurança.

A sessão é mantida por 7 dias. Chave armazenada via `SESSION_SECRET`.

---

## 20. Capacitor — Build Android/iOS (tema navy)

```bash
# 1. Build do frontend
pnpm --filter @workspace/assistente-juridico run build

# 2. Inicializar Capacitor (apenas na primeira vez)
npx cap init "SK Juridico" "br.adv.skjuridico"

# 3. Adicionar plataforma
npx cap add android
# ou: npx cap add ios

# 4. Copiar build para Capacitor
npx cap copy

# 5. Sincronizar plugins
npx cap sync

# 6. Abrir no Android Studio / Xcode
npx cap open android
# ou: npx cap open ios
```

**Importante**: Em `capacitor.config.ts`, configure:
```ts
{
  appId: "br.adv.skjuridico",
  appName: "SK Jurídico",
  webDir: "dist",
  server: { url: "https://seu-backend.com" }
}
```

---

## 21. Integrações com Sistemas Judiciais

O SK Jurídico v1.3.0 integra-se com os principais sistemas judiciais eletrônicos brasileiros.

### Sistemas suportados

| Sistema | Tribunais | Tipo de Acesso |
|---------|-----------|----------------|
| **e-SAJ** | TJSP, TJBA, TJSC, TJCE (e outros) | Consulta pública de andamentos + link direto |
| **PROJUDI** | TJGO, TJPR, TJAM, TJAC, TJRR, TJRO | Link direto (requer login no portal) |
| **SEEU** | Execução Penal (DEPEN) | Link direto |
| **eProc** | TRF4, TRF5 (tribunais federais) | Consulta pública + link direto |
| **PJud** | STJ | Link direto para processo |
| **STF** | Supremo Tribunal Federal | **Busca jurisprudencial direta via API ElasticSearch** |
| **STJ** | Superior Tribunal de Justiça | **Busca direta via SCON** |
| **TST** | Tribunal Superior do Trabalho | **Busca direta via API pública** |
| **TJSP** | Tribunal de Justiça SP | **Consulta de andamento de processo público** |

### Endpoints de busca direta (v1.3.0)

```
POST /api/integracoes/stf/buscar      { q, pagina }   → resultados paginados
POST /api/integracoes/stj/buscar      { q, pagina }   → resultados paginados
POST /api/integracoes/tst/buscar      { q }           → resultados
POST /api/integracoes/tjsp/processo   { numero }      → andamentos + dados do processo
```

Todos os endpoints incluem `fallbackUrl` no retorno — se a API direta falhar, o link é aberto no portal respectivo.

### Configurar credenciais de acesso autenticado

Para sistemas que exigem login (e-SAJ, eProc, PJud):

1. Vá em **Configurações → Integrações**
2. Selecione o sistema (e-SAJ, PROJUDI, etc.)
3. Informe seu **CPF/login OAB** e **senha**
4. Clique em **Salvar credenciais**

As credenciais ficam salvas no banco de dados (criptografadas) e são usadas para consultas autenticadas.

### Consultar um processo

```
POST /api/integracoes/esaj/consulta
{
  "numeroProcesso": "0000000-00.0000.8.26.0000",
  "tribunal": "tjsp"   // tjsp, tjba, tjsc, tjce
}
```

Retorna a URL de consulta pública e, se disponível, os dados extraídos do processo.

---

## 22. SyncStorage — Armazenamento Local Resiliente

O **SyncStorage** (`@workspace/sync-storage`) é uma lib TypeScript incluída no projeto que oferece armazenamento local com fallback automático:

```
localStorage → IndexedDB → Map em memória
```

### Uso no frontend

```typescript
import { skStorage, syncStorage } from "@workspace/sync-storage";

// API rápida (singleton global)
await skStorage.set("minha-chave", "valor");
const val = await skStorage.get("minha-chave");          // string | null
const num = await skStorage.getOr("contador", "0");      // com padrão
await skStorage.setJson("config", { tema: "escuro" });   // JSON
const cfg = await skStorage.getJson<Config>("config");   // parse automático

// Classe completa
const store = new SyncStorage();
console.log(store.backend); // "localStorage" | "indexedDB" | "memory"
await store.getAll();        // todos os pares chave-valor
await store.clear();         // limpar tudo
```

### Quando usar

- Preferências de interface (tema, layout, modo IA)
- Rascunhos de documentos offline
- Cache de resultados de busca
- Histórico de sessão em apps Capacitor (Android/iOS)
- Fallback quando o banco de dados estiver indisponível

### Comportamento em diferentes ambientes

| Ambiente | Backend escolhido |
|----------|------------------|
| Navegador normal | localStorage (+ IndexedDB como backup) |
| Modo incógnito com bloqueio de storage | IndexedDB |
| App Capacitor (Android/iOS) | localStorage nativo do WebView |
| SSR / Node.js | Map em memória |
| Quota excedida no localStorage | IndexedDB automático |

---

## 23. Referência Completa da API

### Base URL
- Desenvolvimento: `http://localhost:8080`
- Produção (Replit): `https://[seu-repl].replit.app/api`

### Autenticação
Sessão via cookie (`express-session`). A maioria das rotas requer sessão autenticada (senha configurada em Configurações).

---

### 21.1 IA — `/api/ai`

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/ai/process` | Gera documento jurídico (SSE streaming) |
| POST | `/api/ai/refine` | Refina documento existente via chat (SSE streaming) |
| POST | `/api/ai/voice-query` | Consulta jurídica por voz (resposta JSON) |
| POST | `/api/ai/code` | Gera código HTML/CSS/JS (SSE streaming) |
| POST | `/api/ai/code-refine` | Refina código existente (SSE streaming) |
| POST | `/api/ai/translate` | Tradução de texto jurídico |
| POST | `/api/ai/analyze-risk` | Análise de riscos contratuais |
| POST | `/api/ai/suggest-actions` | Sugere próximas ações processuais |

**POST `/api/ai/process`** — Corpo:
```json
{
  "text": "texto do documento",
  "action": "minuta|resumir|revisar|refinar|analisar|simplificar|modo-estrito|modo-redacao",
  "customActionId": "id-do-modelo-personalizado (opcional)",
  "ementaIds": ["uuid1", "uuid2"],
  "model": "economico|premium|perplexity|custom",
  "effortLevel": 3,
  "verbosity": "longa|curta",
  "perplexityKey": "pplx-...",
  "customKey": "...",
  "customUrl": "https://...",
  "customModel": "llama-3.3-70b-versatile"
}
```

**Resposta**: SSE (`text/event-stream`)
```
data: {"type":"chunk","content":"texto..."}
data: {"type":"done"}
data: {"type":"error","message":"..."}
```

---

### 21.2 Upload — `/api/upload`

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/upload/extract-text` | Extrai texto de PDF/DOCX/HTML/TXT |
| POST | `/api/import/url` | Extrai texto de URL da web |

**POST `/api/upload/extract-text`** — `multipart/form-data`, campo `files[]`  
Limite: 150 MB por arquivo.  
Tipos suportados: `.pdf`, `.docx`, `.txt`, `.html`, `.xml`, `.odt`, `.rtf`

**Resposta**:
```json
{ "text": "conteúdo extraído...", "filename": "doc.pdf", "pages": 12 }
```

---

### 21.3 CRUD — Dados do usuário

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/ementas` | Lista todas as ementas |
| POST | `/api/ementas` | Cria nova ementa |
| PATCH | `/api/ementas/:id` | Atualiza ementa |
| DELETE | `/api/ementas/:id` | Remove ementa |
| GET | `/api/snippets` | Lista snippets de texto |
| POST | `/api/snippets` | Cria snippet |
| PATCH | `/api/snippets/:id` | Atualiza snippet |
| DELETE | `/api/snippets/:id` | Remove snippet |
| GET | `/api/custom-actions` | Lista modelos personalizados |
| POST | `/api/custom-actions` | Cria modelo personalizado |
| PATCH | `/api/custom-actions/:id` | Atualiza modelo |
| DELETE | `/api/custom-actions/:id` | Remove modelo |
| GET | `/api/ai-history` | Histórico de gerações (últimas 50) |
| POST | `/api/ai-history` | Salva item no histórico |
| DELETE | `/api/ai-history/:id` | Remove item |
| GET | `/api/prompt-templates` | Lista templates de prompt |
| POST | `/api/prompt-templates` | Cria template |
| PATCH | `/api/prompt-templates/:id` | Atualiza template |
| DELETE | `/api/prompt-templates/:id` | Remove template |
| GET | `/api/doc-templates` | Lista templates de Word |
| POST | `/api/doc-templates` | Cria template Word |
| PATCH | `/api/doc-templates/:id` | Atualiza template Word |
| DELETE | `/api/doc-templates/:id` | Remove template Word |

**Corpo para POST `/api/ementas`**:
```json
{
  "titulo": "Responsabilidade Civil — Dano Moral",
  "categoria": "STJ",
  "texto": "EMENTA: Texto completo da ementa..."
}
```

---

### 21.4 Configurações — `/api/settings`

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/settings/app-info` | Versão, uptime, memória, Node.js |
| GET | `/api/settings/db-status` | Status da conexão com o banco |
| POST | `/api/settings/db-test` | Testa uma URL de banco personalizada |
| POST | `/api/settings/db-init` | Lista tabelas do banco atual |
| GET | `/api/settings/keys` | Lista chaves de API (mascaradas) |
| POST | `/api/settings/keys` | Salva chave de API |
| DELETE | `/api/settings/keys/:name` | Remove chave de API |
| GET | `/api/settings/tts` | Configurações de TTS |
| POST | `/api/settings/tts` | Atualiza configurações de TTS |
| POST | `/api/settings/tts/test` | Testa síntese de voz |
| GET | `/api/settings/doc-template` | Template Word atual |
| POST | `/api/settings/doc-template` | Salva template Word |
| GET | `/api/settings/password` | Verifica se senha está configurada |
| POST | `/api/settings/password` | Define/altera senha |
| POST | `/api/settings/login` | Login com senha |
| POST | `/api/settings/logout` | Logout |
| POST | `/api/settings/docx` | Gera arquivo DOCX do HTML fornecido |
| GET | `/api/settings/env-list` | Lista variáveis de ambiente (mascaradas) |
| POST | `/api/settings/env-set` | Define variável na config local |
| POST | `/api/settings/db-query` | Executa SELECT no banco |
| POST | `/api/settings/drive-upload` | Envia arquivo para Google Drive |

**GET `/api/settings/app-info`** — Resposta:
```json
{
  "version": "1.0.0",
  "nodeVersion": "v24.13.0",
  "platform": "linux",
  "uptime": 3600,
  "memoryMB": 148,
  "databaseUrl": true
}
```

**POST `/api/settings/drive-upload`** — Corpo `multipart/form-data`:
- `file`: arquivo a enviar
- `folderId` (opcional): ID da pasta
- `accessToken` (opcional): token OAuth2

---

### 21.5 Jurisprudência — `/api/jurisprudencia`

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/jurisprudencia/buscar` | Busca no DataJud CNJ |

**POST `/api/jurisprudencia/buscar`** — Corpo:
```json
{
  "query": "dano moral responsabilidade civil",
  "tribunais": ["STJ", "STF"],
  "pagina": 1,
  "tamanho": 10
}
```

---

### 21.6 Exportação e Extras — `/api/export`

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/export/docx` | Gera DOCX do HTML |
| POST | `/api/export/pdf` | Gera PDF (via html-pdf) |
| GET | `/api/export/health` | Health check |

---

## 22. Novidades por Versão

### v1.3.0 (Maio 2026) — Mega-melhoria

#### Novas funcionalidades

| # | Funcionalidade | Descrição |
|---|---------------|-----------|
| 1 | **Auto-Detect de chaves** | Cole qualquer chave → sistema detecta provedor pelo prefixo (AIza, sk-ant-, gsk_, pplx-, xai-, etc.) |
| 2 | **9 provedores de IA** | +Anthropic (Claude), Groq (grátis), OpenRouter, xAI (Grok), Together AI, Mistral |
| 3 | **OCR de imagens** | Google Vision API para JPG, PNG, TIFF, WebP — extração de texto de documentos digitalizados |
| 4 | **60+ tribunais** | DataJud em paralelo — STF, STJ, TST, TSE, STM, TRF1-6, TRT1-24, todos os 27 TJs |
| 5 | **Busca IA jurisprudência** | Análise e síntese de teses jurisprudenciais via IA com SSE streaming |
| 6 | **Template DOCX fixado** | Cabeçalho do template DB aplicado corretamente na exportação; HTML→DOCX preserva bold/italic |
| 7 | **SyncStorage (IndexedDB)** | Persistência local robusta com fallback automático localStorage |
| 8 | **Integrações judiciais** | e-SAJ, PROJUDI, SEEU, eProc, PJud — rotas e UI de configuração |
| 9 | **Capacitor APK** | `capacitor.config.ts` completo para build Android sem dependência Replit |
| 10 | **DB Panel completo** | Query SQL, listar tabelas, reconexão, teste URL, guia Neon |
| 11 | **RTF, ODT, EPUB** | Novos formatos na importação (adm-zip para ODT/EPUB, regex para RTF) |
| 12 | **Transcrição áudio/vídeo** | Whisper via OpenAI/Groq para MP3, MP4, WAV, OGG, WebM |
| 13 | **Endpoint `/upload/ocr`** | OCR dedicado — aceita base64 ou URL de imagem |
| 14 | **`trust proxy`** | Express configurado para confiar no proxy Replit (fix ERR_ERL_UNEXPECTED_X_FORWARDED_FOR) |

#### Melhorias

| # | Item | Detalhes |
|---|------|---------|
| 1 | **Dark mode verde-oliva** | Tema profissional HSL(100,14%,9%) fundo; HSL(82,52%,44%) destaque; alto contraste |
| 2 | **TipTap preserva formatação** | `p[style]` respeita inline exatamente; `p:not([style])` recebe ABNT padrão; removido `text-indent-[inherit]` bug |
| 3 | **Mobile** | Botões `min-h-11`, CSS responsivo, barra lateral colapsável |
| 4 | **Upload encoding** | Detecção UTF-8/Latin-1 automática; multiplos arquivos simultâneos |
| 5 | **Configurações 7 abas** | Auto-Detect · Chaves IA · Custom/Groq · Banco DB · Tribunais · OCR/Drive · Segurança |
| 6 | **Detecção MIME robusta** | PDF, DOCX, imagem pela extensão + magic bytes quando Content-Type incorreto |

#### Correções

| # | Problema | Correção |
|---|----------|----------|
| 1 | CSS `text-indent-[inherit]` destruía recuo ABNT | Removido do TipTap className |
| 2 | Export DOCX sem formatação | `htmlToDocxParagraphs()` processa HTML completo com detecção de títulos, datas, fechos, citações |
| 3 | `integracoes.ts` não registrada | Adicionada ao `routes/index.ts` |
| 4 | Rate-limit warning no log | `app.set("trust proxy", 1)` adicionado antes do rateLimit |
| 5 | Detecção de tipos na importação | MIME + extensão + magic bytes para PDF, DOCX, imagens |

---

### v1.2.0 (Maio 2026)

| # | Problema | Correção |
|---|----------|----------|
| 1 | Tela azul/branca ao importar arquivo no PWA | `background-color` explícito; SW v2 |
| 2 | Ementas não reconhecidas pela IA | Injeção direta no user prompt |
| 3 | Cabeçalho centralizado em vez de justificado | Bug no `legal-formatter.ts` linha 70 corrigido |
| 4 | Recuo 4cm com conflito | `StyledParagraph` separa `text-indent` do `text-align` |
| 5 | Formatação perdida ao pressionar Enter | `keepOnSplit: true` no atributo `style` |
| 6 | Apple-touch-icon SVG | Corrigido para `icon-192.png` |

### v1.1.0 (Maio 2026)

- Botão Google Drive no cabeçalho
- Painel Administrativo (`/admin`)
- Ícones PWA reais 192×192 e 512×512
- Rate limiting (300/min geral, 30/min IA)
- Compressão gzip automática
- Novos endpoints: `env-list`, `env-set`, `db-query`, `drive-upload`

---

## 23. Roadmap Futuro

- Push notifications para prazos processuais (Firebase Cloud Messaging)
- Modo multi-usuário com autenticação JWT e perfis de escritório
- Monitoramento de saúde com health checks externos (Uptime Robot)
- Build Capacitor automatizado via CI/CD (GitHub Actions)
- Sincronização de documentos entre dispositivos (Drive API completa)
- Assinatura digital de documentos (ITI, BirdID)
- Integração PJe (TJ-PE, TJ-MA, TRFs via WebService)
- Templates DOCX com variáveis dinâmicas (campos de formulário)
- Modo offline completo com sincronização em background

---

## 24. Referência Rápida de Provedores de IA

| Provedor | Prefixo | Melhor para | Custo |
|---------|---------|------------|-------|
| Google Gemini | `AIza...` | Documentos longos, PT-BR | Grátis |
| Anthropic Claude | `sk-ant-...` | Redação jurídica refinada | Pago |
| Groq | `gsk_...` | Velocidade (Llama 3.3) | **Grátis** |
| OpenAI GPT-4o | `sk-proj-...` | Uso geral, confiável | Pago |
| Perplexity | `pplx-...` | Busca na internet | Pago |
| OpenRouter | `sk-or-...` | 100+ modelos | Variado |
| xAI Grok | `xai-...` | Análise e raciocínio | Pago |
| Together AI | `together-...` | Baixo custo | Pago |
| Mistral | (sem prefixo) | Documentos EU/PT | Pago |
| Ollama/LM Studio | (qualquer) | **100% local, grátis** | Grátis |

---

## 25. Novidades v1.4.0 — Mega-upgrade

### Autenticação JWT + Multi-usuário
- `POST /api/auth/register` — cria conta com nome, email, senha
- `POST /api/auth/login` — retorna JWT válido por 7 dias
- `GET /api/auth/me` — retorna usuário autenticado
- `GET /api/auth/verificar-oab` — verifica número OAB via CFOAB/TJ
- `POST /api/auth/refresh` — renova token expirado

### Prazos Processuais com Push Notifications
- `GET /api/prazos` — lista prazos do usuário (filtros por status, urgência)
- `POST /api/prazos` — cria novo prazo com metadados do processo
- `PUT /api/prazos/:id` — edita prazo existente
- `DELETE /api/prazos/:id` — remove prazo
- `POST /api/prazos/notificar` — dispara notificação manual
- `POST /api/fcm/subscribe` — registra token FCM do dispositivo
- Notificações automáticas 3 dias, 1 dia e no dia do prazo

### Assinatura Digital (BirdID / VIDaaS / ICP-Brasil)
- `POST /api/assinatura/birdid/token` — obtém token BirdID via OAuth2
- `POST /api/assinatura/birdid/assinar` — assina documento com certificado A3 na nuvem
- `POST /api/assinatura/vidaas/assinar` — assina via VIDaaS (Serpro)
- `POST /api/assinatura/verificar` — verifica assinaturas digitais existentes

### PJe — Integração com Tribunal
- `POST /api/pje/login` — autentica no PJe do tribunal
- `POST /api/pje/upload-peticao` — envia petição para processo no PJe
- `GET /api/pje/process/:numero` — consulta dados do processo

### Google Drive — Sincronização Completa
- `GET /api/drive/sync/listar` — lista documentos no Drive
- `POST /api/drive/sync/upload` — sobe documento com metadados jurídicos
- `GET /api/drive/sync/baixar/:fileId` — baixa documento do Drive
- `GET /api/drive/oauth/url` — inicia fluxo OAuth2 para autorização

### Escritório (Multi-usuário)
- Página `/escritorio` — gerencia equipe, plano e permissões
- Perfis: Sócio, Associado, Estagiário, Administrativo
- Cada membro tem suas próprias chaves de API e histórico

### Service Worker v3 + Offline
- Cache offline completo (documentos, prazos, jurisprudência)
- Background Sync para documentos criados offline
- Push notifications via FCM (Firebase Cloud Messaging)
- Instalação PWA melhorada com ícones e splash screen

### Outras Melhorias v1.4.0
- **TipTap v3**: `preserveWhitespace: 'full'` no setContent — formatação ABNT 100% preservada
- **OCR de imagens**: Vision API melhorada + fallback com metadados + guia de alternativas
- **Upload**: Aceita agora JPG, PNG, GIF, WebP, TIFF, BMP, HEIC, ODT, EPUB
- **Mobile**: Tabs horizontais roláveis, textarea sem zoom no iOS, botões maiores
- **SyncStorage**: IndexedDB + localStorage com API unificada para offline
- **Integrações**: e-SAJ, PROJUDI, SEEU, Eproc, PJud — config e status unificados
- **local-config.ts**: FCM, BirdID, VIDaaS, JWT, Drive OAuth2 como campos typed
- **Capacitor APK**: Config completa para Android (SDK 26+) e iOS (14+)

---

## 26. Guia de Integrações Judiciais

### e-SAJ (TJSP, TJBA, TJSC, TJCE)
1. Acesse Configurações → Integrações
2. Informe CPF/Login OAB e senha do e-SAJ
3. Informe o tribunal (ex: `tjsp`)
4. O sistema verificará a conexão automaticamente

### PROJUDI (TJGO, TJPR, TJAM e outros)
1. Acesse Configurações → Integrações
2. Informe CPF/Login OAB e senha PROJUDI
3. Informe o tribunal (ex: `tjgo`)

### SEEU (Execução Penal — DEPEN)
1. Acesse Configurações → Integrações
2. Informe CPF do advogado e senha SEEU
3. Acesse em seeu.mj.gov.br para obter credenciais

### Eproc (TRF1, TRF4 e outros)
1. Acesse Configurações → Integrações
2. Informe CPF e senha Eproc
3. Os tribunais TRF1, TRF4 e TJRS suportam este sistema

### PJud (TJMG, TJMT, TJTO)
1. Acesse Configurações → Integrações
2. Informe CPF e senha PJud

---

## 27. Standalone & APK Android — v1.5.0

### Novidades v1.5.0
- **Aba "Servidor"** em Configurações: configure a URL do backend, teste conexão, execute SQL livre e visualize variáveis de ambiente — tudo sem sair do app.
- **Fetch interceptor global**: qualquer chamada `/api/...` é redirecionada para a URL configurada. Zero mudança de código ao trocar de servidor.
- **Console SQL Admin completo**: INSERT, UPDATE, DELETE, ALTER TABLE, CREATE TABLE — sem restrição de SELECT. Use com responsabilidade.
- **Projeto Android pronto** (`android/`): abra no Android Studio e clique em Build → Generate APK.
- **Sem dependência alguma da Replit**: nenhuma variável de ambiente, SDK, login ou API da Replit é necessária.
- **`vite.config.ts` independente**: PORT e BASE_PATH são opcionais (padrão: 23893 e `/`). Build funciona offline.
- **`docker-compose.yml`**: suba PostgreSQL + backend + frontend nginx em um comando.
- **`.env.example`**: template completo com todas as variáveis documentadas.
- **`Dockerfile.api`** e **`nginx.conf`** incluídos para deploy em qualquer VPS.

---

### Configuração do Servidor no App (APK)

1. Abra o app → Configurações → aba **Servidor**
2. Informe a URL do seu backend, ex.: `http://192.168.1.10:8080` ou `https://meuservidor.com`
3. Clique em **Salvar** e depois em **Testar conexão**
4. Configure suas chaves de IA nas outras abas normalmente

A URL fica salva em `localStorage` e persiste entre sessões. Para voltar ao modo web relativo (sem URL externa), clique em **Limpar**.

---

### Opção A — Docker (mais fácil)

Pré-requisito: Docker e Docker Compose instalados.

```bash
# 1. Extraia o ZIP e entre na pasta
cd sk-juridico

# 2. Configure as variáveis (edite o .env)
cp .env.example .env
nano .env   # ou notepad .env no Windows

# 3. Suba tudo com Docker
docker compose up -d

# 4. Inicialize o banco (apenas primeira vez)
docker exec sk_juridico_api node -e "
  const { checkDbAndInitStorage } = require('./storage.js');
  checkDbAndInitStorage();
"

# 5. Acesse no navegador
# http://localhost
```

---

### Opção B — Manual (sem Docker)

**Pré-requisitos**: Node.js 20+, pnpm, PostgreSQL

```bash
# 1. Instale dependências
pnpm install

# 2. Configure o banco
psql -U postgres -c "CREATE DATABASE sk_juridico;"
psql -U postgres -c "CREATE USER sk_user WITH PASSWORD 'sk_pass';"
psql -U postgres -c "GRANT ALL ON DATABASE sk_juridico TO sk_user;"

# 3. Configure o .env
cp .env.example .env
# Edite DATABASE_URL, SESSION_SECRET, etc.

# 4. Inicialize o schema do banco
pnpm --filter @workspace/db run push

# 5. Inicie o servidor
./scripts/start-servidor.sh

# 6. Sirva o frontend (em outro terminal)
# Opção simples com npx serve:
npx serve artifacts/assistente-juridico/dist/public -p 3000
# Ou configure nginx com nginx.conf incluído
```

---

### Opção C — APK Android

**Pré-requisitos**: Node.js 20+, pnpm, Android Studio com SDK 33+

```bash
# 1. Instale dependências
pnpm install

# 2. Dê permissão de execução ao script
chmod +x scripts/build-apk.sh

# 3. (Opcional) Configure URL do backend
export CAPACITOR_SERVER_URL=http://192.168.1.10:8080

# 4. Execute o script de build
./scripts/build-apk.sh
```

O script irá:
1. Compilar o frontend React (Vite)
2. Sincronizar com o projeto Android (`android/`)
3. Compilar o APK via Gradle (se Android SDK disponível)

Se o Android SDK não estiver instalado:
1. Abra a pasta `android/` no Android Studio
2. Clique em **Build → Generate Signed Bundle/APK → APK**
3. Escolha debug (teste) ou release (produção)
4. Instale o `.apk` no celular

---

### Estrutura do ZIP `sk-juridico-v1.5.0.zip`

```
sk-juridico-v1.5.0.zip
├── android/                    # Projeto Android (Capacitor) — pronto para Android Studio
│   └── app/src/main/assets/public/  # Frontend compilado (já incluído)
├── artifacts/
│   ├── assistente-juridico/
│   │   ├── src/                # Código-fonte React/TypeScript
│   │   └── dist/public/        # Build de produção (pronto para deploy)
│   └── api-server/
│       ├── src/                # Código-fonte Express
│       └── dist/               # Build de produção (index.cjs)
├── lib/db/                     # Schema Drizzle ORM
├── scripts/
│   ├── build-apk.sh            # Script de build do APK
│   └── start-servidor.sh       # Script para iniciar o servidor
├── .env.example                # Template de variáveis de ambiente
├── docker-compose.yml          # PostgreSQL + backend + nginx
├── Dockerfile.api              # Imagem Docker do backend
├── nginx.conf                  # Config nginx com proxy para /api/
├── capacitor.config.ts         # Configuração Capacitor APK
├── package.json                # Dependências pnpm
├── pnpm-lock.yaml              # Lock de dependências
└── MANUAL.md                   # Este manual
```

---

### Admin SQL — Console Completo

Em Configurações → aba **Servidor** → seção "Admin SQL", você pode executar qualquer SQL:

```sql
-- Ver todas as tabelas
SELECT table_name FROM information_schema.tables WHERE table_schema='public';

-- Contar histórico de IA
SELECT COUNT(*) FROM ai_history;

-- Limpar histórico antigo
DELETE FROM ai_history WHERE created_at < NOW() - INTERVAL '30 days';

-- Ver configurações
SELECT * FROM app_settings;

-- Alterar uma configuração
UPDATE app_settings SET value = 'novo_valor' WHERE key = 'gemini_api_key';

-- Ver estrutura de uma tabela
SELECT column_name, data_type FROM information_schema.columns
WHERE table_name = 'ai_history' ORDER BY ordinal_position;
```

> **Atenção**: O console admin permite qualquer operação, incluindo DROP TABLE e DELETE sem WHERE. Use com cuidado em produção.

---

### Variáveis de Ambiente — Referência Completa

| Variável | Obrigatória | Descrição |
|----------|-------------|-----------|
| `PORT` | Não (padrão: 8080) | Porta do servidor backend |
| `DATABASE_URL` | Recomendada | URL de conexão PostgreSQL |
| `SESSION_SECRET` | Sim (produção) | Chave secreta para sessões |
| `GEMINI_API_KEY` | Uma IA obrigatória | Google Gemini |
| `OPENAI_API_KEY` | Opcional | OpenAI GPT-4o |
| `GROQ_API_KEY` | Opcional | Groq (grátis) |
| `PERPLEXITY_API_KEY` | Opcional | Perplexity (busca web) |
| `ANTHROPIC_API_KEY` | Opcional | Claude |
| `OPENROUTER_API_KEY` | Opcional | OpenRouter (100+ modelos) |
| `APP_PASSWORD` | Opcional | Senha de acesso ao app |
| `DATAJUD_API_KEY` | Opcional | DataJud CNJ |
| `JWT_SECRET` | Opcional | Autenticação multi-usuário |
| `FCM_SERVER_KEY` | Opcional | Push notifications |
| `GOOGLE_VISION_API_KEY` | Opcional | OCR de imagens |

Todas as variáveis também podem ser configuradas via interface gráfica em:
- Configurações → **Chaves IA** (chaves de IA)
- Configurações → **Banco DB** (banco de dados)
- Configurações → **Servidor** → Variáveis de Ambiente (lista completa)

---

---

## 24. Novidades v1.3.0

### T001 — Importação universal de arquivos
- Suporte a imagens (OCR), áudio e vídeo além de PDF/DOCX/TXT
- Detecção automática de tipo por extensão e MIME type

### T002 — Dark mode navy aprimorado
- Tema azul-marinho profissional (#0f172a) com alto contraste
- Variáveis CSS `--navy-*` para consistência em todos os componentes

### T003 — TipTap: preservação de formatação
- `preserveWhitespace: "full"` no parseOptions
- `keepOnSplit: false` em todos os marks (bold, italic, link, color)
- Sem limpeza de estilos inline ao editar

### T004 — Painel de banco de dados
- Console SQL admin completo (qualquer operação)
- Visualização de tabelas, colunas e contagem
- Reconexão dinâmica com nova URL

### T005 — Detecção automática de chaves por prefixo
- `sk-` → OpenAI, `AIza` → Google/Gemini, `gsk_` → Groq, `pplx-` → Perplexity
- `xai-` → xAI/Grok, `ant-` → Anthropic, `or-` → OpenRouter
- Endpoint `POST /api/settings/key-detect` retorna provedor e campo correto

### T006 — Jurisprudência expandida
- Busca direta STF via API ElasticSearch pública (resultados completos)
- Busca direta STJ via SCON (parser HTML + fallback URL)
- Busca direta TST via API pública
- Consulta de andamentos TJSP (processo individual)
- Todos os endpoints incluem `fallbackUrl` para acesso manual

### T007 — Export DOCX com template ABNT real
- Parser HTML semântico (h1/h2/h3, p, li, strong, em)
- Times New Roman 12pt, espaçamento 1,5 (360 twips)
- Margens ABNT: 3cm superior/esquerda, 2cm inferior/direita
- Recuo de 1,25cm na primeira linha dos parágrafos
- Cabeçalho de template configurável (via `word_template_header` no banco)
- Títulos detectados automaticamente em caixa alta centralizada

### T008 — Layout mobile
- Botões maiores (min-height 44px) para toque
- Painel horizontal → vertical em telas < 768px
- Safe area insets para iPhone com notch

### T009 — SyncStorage lib
- Nova lib `@workspace/sync-storage` no monorepo
- localStorage + IndexedDB fallback + Map em memória
- API: `get`, `set`, `delete`, `getJson`, `setJson`, `getOr`, `getAll`, `has`, `clear`
- Singleton global `syncStorage` + helpers `skStorage.*`

### T010 — Capacitor APK com tema navy
- Cores atualizadas: `#0f172a` (navy) no SplashScreen, StatusBar, iOS
- Android SDK 26-34, APK release
- Sem dependência alguma da Replit

### T011 — Integrações sistemas judiciais
- e-SAJ: consulta pública de andamentos TJSP/TJBA/TJSC/TJCE
- PROJUDI: links diretos TJGO/TJPR/TJAM
- eProc: consulta TRF4/TRF5
- PJud: STJ pesquisa pública
- Credenciais salvas por sistema (encrypted no banco)
- Novos endpoints STF/STJ/TST/TJSP com fetch real + fallback

### T012 — OCR Tesseract.js
- Fallback automático quando Google Vision não está configurado
- Suporte a português e inglês
- Funciona em upload individual e em lote
- Instalação: `pnpm --filter @workspace/api-server add tesseract.js`

---

## 25. Roadmap Futuro

- Assinatura digital de documentos (ICP-Brasil)
- Integração nativa PJe (login OAuth + peticionamento automatizado)
- Geração automática de peças com base em jurisprudência recuperada
- Calendário de prazos integrado ao sistema judicial
- Notificações push de movimentações processuais
- Modo colaborativo (múltiplos advogados no mesmo documento)
- Templates de petição por área (cível, criminal, trabalhista, previdenciário)

---

*SK Jurídico IA v1.3.0 · Maio 2026*
*Stack: React 18 · TipTap v3 · Express 5 · Drizzle ORM · PostgreSQL · Capacitor · esbuild*
*Sem dependência da Replit — 100% standalone*

---

# 📄 manual 1.5.md

# SK Jurídico IA — Manual Completo v1.5.0

**Versão:** 1.5.0 · **Data:** Maio 2026 · **Público:** Advogados e operadores do sistema

> Assistente jurídico com inteligência artificial para advogados brasileiros.
> Gera petições, minutas e documentos jurídicos com formatação ABNT automática.

---

## Índice

1. [Visão Geral](#1-visão-geral)
2. [Estrutura de Pastas](#2-estrutura-de-pastas)
3. [Instalação Local (sem Replit)](#3-instalação-local-sem-replit)
4. [Variáveis de Ambiente](#4-variáveis-de-ambiente)
5. [Como Usar o Assistente Principal](#5-como-usar-o-assistente-principal)
6. [Uso de Ementas como Referência para IA](#6-uso-de-ementas-como-referência-para-ia)
7. [Importação de Arquivos (PDF, DOCX, áudio, vídeo, imagens/OCR)](#7-importação-de-arquivos-pdf-docx-áudio-vídeo-imagensocr)
8. [Editor TipTap — Preservação de Formatação](#8-editor-tiptap--preservação-de-formatação)
9. [Formatação ABNT Automática](#9-formatação-abnt-automática)
10. [Exportação para Word (DOCX) com Template](#10-exportação-para-word-docx-com-template)
11. [Busca de Jurisprudência — DataJud + STF + STJ + TST](#11-busca-de-jurisprudência--datajud--stf--stj--tst)
12. [Biblioteca de Ementas](#12-biblioteca-de-ementas)
13. [Histórico de Gerações de IA](#13-histórico-de-gerações-de-ia)
14. [Assistente de Código Web](#14-assistente-de-código-web)
15. [Painel Administrativo](#15-painel-administrativo)
16. [Configurações — Chaves de API com Detecção Automática](#16-configurações--chaves-de-api-com-detecção-automática)
17. [Google Drive — Envio de Documentos](#17-google-drive--envio-de-documentos)
18. [PWA — Instalação no Celular/Desktop](#18-pwa--instalação-no-celulardesktop)
19. [Proteção por Senha](#19-proteção-por-senha)
20. [Capacitor — Build Android/iOS](#20-capacitor--build-androidios)
21. [Integrações com Sistemas Judiciais](#21-integrações-com-sistemas-judiciais)
22. [SyncStorage — Armazenamento Local Resiliente](#22-syncstorage--armazenamento-local-resiliente)
23. [Desktop — Executável Windows/macOS/Linux (Electron)](#23-desktop--executável-windowsmacoslinux-electron)
24. [EAS — Build APK na Nuvem (sem Android Studio)](#24-eas--build-apk-na-nuvem-sem-android-studio)
25. [GitHub Actions — CI/CD Automático](#25-github-actions--cicd-automático)
26. [Referência Completa da API](#26-referência-completa-da-api)
27. [Novidades v1.5.0](#27-novidades-v150)
28. [Roadmap Futuro](#28-roadmap-futuro)

---

## 1. Visão Geral

O **SK Jurídico** é um assistente jurídico com IA voltado para advogados brasileiros. Ele gera petições, minutas, pareceres e outros documentos jurídicos com formatação ABNT automática, usando modelos de linguagem como Gemini, OpenAI, Groq, Perplexity e qualquer provedor compatível com OpenAI.

**Funcionalidades principais (v1.3.0):**
- Geração de documentos jurídicos com IA (streaming em tempo real)
- Editor TipTap v3 com formatação ABNT — preserva estilos ao editar
- Importação de PDF, DOCX, HTML, XML, TXT, imagens (OCR), áudio e vídeo (até 150 MB)
- OCR local gratuito via Tesseract.js (sem chave de API) + Google Vision opcional
- Exportação DOCX com formatação ABNT real (Times New Roman 12pt, margens CNJ, recuos)
- Template de cabeçalho/rodapé configurável no DOCX exportado
- Busca de jurisprudência: DataJud CNJ, STF, STJ e TST (APIs públicas diretas)
- Integração com e-SAJ, PROJUDI, SEEU, eProc, PJud — consulta de processos
- Detecção automática de provedor por prefixo de chave (`sk-`, `AIza`, `gsk_`, `pplx-`, etc.)
- SyncStorage: localStorage + IndexedDB fallback para dados offline resilientes
- Biblioteca de ementas salvas (usadas como referência direta pela IA)
- Histórico de gerações
- Assistente de código web (HTML/CSS/JS com preview)
- Dark mode navy azul-marinho profissional
- Envio de documento para Google Drive com um clique
- Painel administrativo com variáveis de ambiente, SQL console e rotas da API
- Rate limiting (300 req/min geral, 30 req/min IA)
- Compressão gzip automática
- PWA instalável no celular e desktop
- Capacitor APK para Android/iOS (tema navy, sem dependência Replit)

---

## 2. Estrutura de Pastas

```
sk-juridico/
├── artifacts/
│   ├── api-server/                # Backend Express 5 (porta 8080)
│   │   ├── src/
│   │   │   ├── app.ts             # Entry point, middlewares, sessão, rate limit, gzip
│   │   │   ├── storage.ts         # Camada de dados (PostgreSQL + fallback memória)
│   │   │   ├── local-config.ts    # Config local em arquivo JSON (chaves de API)
│   │   │   └── routes/
│   │   │       ├── ai.ts          # Streaming SSE de IA (/api/ai/*)
│   │   │       ├── upload.ts      # Upload PDF/DOCX/HTML/TXT 150MB (/api/upload/*)
│   │   │       ├── crud.ts        # CRUD genérico (/api/ementas, /api/snippets, etc.)
│   │   │       ├── settings.ts    # Configurações, auth, DB, Drive, env (/api/settings/*)
│   │   │       ├── jurisprudencia.ts  # DataJud CNJ (/api/jurisprudencia/*)
│   │   │       └── extra.ts       # JWT, exportação, pesquisa web (/api/export/*, etc.)
│   │   ├── build.mjs              # Build esbuild (bundle CJS)
│   │   └── package.json
│   │
│   └── assistente-juridico/       # Frontend React + Vite (porta dinâmica)
│       ├── public/
│       │   ├── manifest.json      # PWA manifest
│       │   ├── sw.js              # Service Worker v2 (cache offline)
│       │   ├── icon-192.png       # Ícone PWA 192×192
│       │   ├── icon-512.png       # Ícone PWA 512×512
│       │   └── favicon.svg
│       ├── src/
│       │   ├── pages/
│       │   │   ├── legal-assistant.tsx  # Página principal (editor + IA)
│       │   │   ├── configuracoes.tsx    # Configurações de chaves e banco
│       │   │   ├── jurisprudencia.tsx   # Busca DataJud
│       │   │   ├── ementas.tsx          # Biblioteca de ementas
│       │   │   ├── historico.tsx        # Histórico de IA
│       │   │   ├── codigo.tsx           # Assistente de código web
│       │   │   └── admin.tsx            # Painel administrativo
│       │   ├── components/
│       │   │   ├── tiptap-editor.tsx    # Editor TipTap v3 (único editor)
│       │   │   └── theme-toggle.tsx     # Alternador claro/escuro
│       │   └── lib/
│       │       └── legal-formatter.ts   # Conversor ABNT: texto → HTML
│       └── index.html
│
├── lib/
│   └── db/src/schema/index.ts     # Schema do banco (source of truth)
│
├── MANUAL.md                      # Este manual
└── .env.example                   # Variáveis de ambiente exemplo
```

---

## 3. Instalação Local (sem Replit)

### Pré-requisitos
- Node.js 20+ (recomendado 24)
- pnpm 9+
- PostgreSQL 14+ (ou Neon/Supabase gratuitos)

### Passo a passo

```bash
# 1. Clonar / extrair o ZIP
unzip assistente-juridico-v1.2.0.tar.gz
cd sk-juridico

# 2. Instalar dependências
pnpm install

# 3. Configurar variáveis de ambiente
cp .env.example .env
# Edite .env com suas credenciais (veja seção 4)

# 4. Inicializar o banco de dados
pnpm --filter @workspace/db run push

# 5. Build do backend
pnpm --filter @workspace/api-server run build

# 6. Iniciar backend (terminal 1)
PORT=8080 BASE_PATH=/api node artifacts/api-server/dist/index.js

# 7. Iniciar frontend (terminal 2)
pnpm --filter @workspace/assistente-juridico run dev

# 8. Abrir no navegador
# http://localhost:5173
```

### Produção (com PM2)

```bash
# Build frontend
pnpm --filter @workspace/assistente-juridico run build
# O build fica em artifacts/assistente-juridico/dist/

# Servir com qualquer servidor estático (nginx, serve, etc.)
npx serve artifacts/assistente-juridico/dist -p 3000

# Backend com PM2
pm2 start "PORT=8080 node artifacts/api-server/dist/index.js" --name sk-juridico-api
```

### Proxy (nginx) — Exemplo

```nginx
server {
    listen 80;
    server_name seudominio.com;

    location /api/ {
        proxy_pass http://localhost:8080/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        # Para streaming SSE (IA)
        proxy_buffering off;
        proxy_read_timeout 300s;
    }

    location / {
        root /caminho/para/artifacts/assistente-juridico/dist;
        try_files $uri $uri/ /index.html;
    }
}
```

---

## 4. Variáveis de Ambiente

Copie `.env.example` para `.env` e preencha:

```env
# ─── Banco de Dados ────────────────────────────────────────────────────────────
DATABASE_URL=postgresql://usuario:senha@host/banco?sslmode=require

# Neon (gratuito): https://neon.tech → criar projeto → copiar connection string
# Supabase (gratuito): https://supabase.com → Settings → Database → URI

# ─── Sessão ────────────────────────────────────────────────────────────────────
SESSION_SECRET=mude-para-um-valor-secreto-aleatorio-longo

# ─── Portas (opcional, padrão abaixo) ──────────────────────────────────────────
PORT=8080
NODE_ENV=production
```

**Chaves de API** são configuradas pela interface (Configurações → Chaves de API) e ficam salvas no banco de dados. Nunca precisam ir para o `.env`.

---

## 5. Como Usar o Assistente Principal

1. **Cole o texto** do processo, contrato ou qualquer documento jurídico no campo de entrada à esquerda.
2. **Escolha uma ação**:
   - **Corrigir Texto** — corrige gramática e estilo
   - **Redação Jurídica** — eleva para padrão de tribunal superior
   - **Verificar Lacunas** — aponta omissões e pontos a complementar
   - **Resumir** — gera resumo estruturado
   - **Revisar** — análise crítica com sugestões
   - **Refinar** — reescreve com linguagem mais técnica
   - **Gerar Minuta** — gera petição completa (mínimo 15 páginas)
   - **Analisar** — análise de riscos, teses e jurisprudência aplicável
   - **Linguagem Simples** — traduz para cliente leigo
3. **Clique em "Gerar com IA"** — o documento aparece no editor à direita com formatação ABNT.
4. **Refine via chat** — use o painel de chat abaixo do resultado para dar instruções de ajuste.
5. **Exporte para Word** — clique no ícone de download para baixar o DOCX.

### Modos de IA disponíveis
| Modo | Modelo | Uso |
|------|--------|-----|
| Econômico | Gemini 2.5 Flash | Rápido, gratuito, bom para textos simples |
| Premium | Gemini 2.5 Pro | Melhor qualidade, gratuito com limites |
| Pesquisa Web | Perplexity Sonar | Busca informações atuais na internet |
| Custom/Demo | Qualquer OpenAI-compatible | Groq, Together, OpenRouter, xAI, etc. |

---

## 6. Uso de Ementas como Referência para IA

Esta é uma das funcionalidades mais poderosas do sistema. Ementas salvas na biblioteca podem ser enviadas diretamente para a IA como jurisprudência de referência.

### Como funciona (v1.2.0 — CORRIGIDO)

1. **Vá para a aba "Ementas"** no painel da direita
2. **Selecione as ementas** clicando nos cartões — uma marca azul aparece
3. As ementas selecionadas aparecem em um banner abaixo do cabeçalho
4. Ao clicar em "Gerar com IA", as ementas são **injetadas diretamente no prompt** do usuário com a instrução: *"CITE-AS LITERALMENTE NA SEÇÃO DA JURISPRUDÊNCIA"*
5. O documento gerado incluirá as ementas na seção "DA JURISPRUDÊNCIA"

### Correção aplicada v1.2.0

O sistema anterior adicionava as ementas apenas ao *system prompt*, onde podiam ser ignoradas pelo modelo. Agora são injetadas também no *user prompt* com marcação explícita, garantindo que o modelo as utilize e as cite literalmente.

### Dicas

- Salve ementas com categoria clara ("STJ", "STF", "TRT-SP") para filtrar rapidamente
- Use o botão "Importar da Área de Transferência" para colar ementas copiadas de sites jurídicos
- A busca no DataJud CNJ tem botão "Salvar Ementa" direto no resultado

---

## 7. Importação de Arquivos (PDF, DOCX, áudio, vídeo, imagens/OCR)

### Tipos suportados

| Tipo | Extensões | Método de extração |
|------|-----------|-------------------|
| PDF | .pdf | pdfjs-dist (sem dependência nativa) |
| Word | .docx | mammoth |
| Texto | .txt, .html, .xml, .md | Leitura direta |
| Imagem | .jpg, .png, .webp, .gif, .tiff | OCR: Tesseract.js (local, grátis) ou Google Vision (preciso) |
| Áudio | .mp3, .wav, .m4a, .ogg, .opus, .flac | Whisper API (OpenAI) |
| Vídeo | .mp4, .mov, .avi, .mkv | Extração de áudio + Whisper |

Limite: **150 MB por arquivo** via upload direto.

### OCR de Imagens (v1.3.0)

O sistema tenta OCR em três níveis automáticos, sem configuração necessária:

1. **Google Vision API** (mais preciso) — se configurada em Configurações → Chaves
2. **Tesseract.js local** (grátis, sem chave) — instalado automaticamente, suporta português e inglês
3. **Fallback informativo** — se nenhuma opção disponível, orienta o usuário

Para ativar o Tesseract.js no backend:
```bash
pnpm --filter @workspace/api-server add tesseract.js
```

### OCR em Lote

Use a aba **"OCR em Lote"** em Configurações para processar múltiplas imagens de uma vez e combinar o resultado em texto contínuo.

### Comportamento no PWA

- Flash azul/branco ao abrir o seletor de arquivos: **corrigido** com `background-color` explícito no HTML e CSS
- Service Worker atualizado (v2) com melhor tratamento de foco/retomada do app
- Ícone apple-touch-icon agora usa o PNG real (192×192) em vez do SVG

---

## 8. Editor TipTap — Preservação de Formatação

### v1.2.0 — Melhorias

O editor TipTap v3 foi aprimorado para:

1. **Não destruir a formatação original** ao editar
   - Atributo `style` armazena propriedades ABNT separadas do `text-align`
   - `TextAlign` cuida do alinhamento; `StyledParagraph` cuida do recuo, espaçamento, negrito, etc.

2. **Herdar formatação ao pressionar Enter** (`keepOnSplit: true`)
   - Ao pressionar Enter em um parágrafo com `text-indent: 4cm`, o novo parágrafo herda o mesmo estilo
   - Ao pressionar Enter em um título em caixa alta, o próximo título mantém a formatação

3. **Sem conflito com TextAlign**
   - A extensão `TextAlign` usa `defaultAlignment: "justify"` como padrão
   - `StyledParagraph` filtra `text-align` do atributo `style` para evitar duplicatas

### Barra de ferramentas

| Botão | Função |
|-------|--------|
| **N** | Negrito |
| *I* | Itálico |
| U | Sublinhado |
| Realce | Marca-texto |
| Tamanho | Fonte de 10px a 48px |
| ←/↔/→/≡ | Alinhamento esquerda/centro/direita/justificado |
| H1/H2/H3 | Títulos |
| Tabela | Inserir/gerenciar tabelas |
| Link | Inserir links |

---

## 9. Formatação ABNT Automática

Quando a IA gera um documento, o texto passa automaticamente por `plainTextToLegalHtml()` que converte cada parágrafo para HTML com estilos ABNT:

### Regras de formatação (v1.2.0 — CORRIGIDAS)

| Tipo de parágrafo | Estilo aplicado |
|-------------------|-----------------|
| Títulos de seção (DOS FATOS, DO DIREITO, etc.) | `text-align: justify; font-weight: bold; text-transform: uppercase; text-indent: 0` |
| EXMO./EXCELENTÍSSIMO (endereçamento) | `text-align: justify; font-weight: bold; text-transform: uppercase; text-indent: 0` |
| Parágrafos normais | `text-align: justify; text-indent: 4cm; line-height: 1.5` |
| Citações (EMENTA:, entre aspas) | `margin-left: 4cm; margin-right: 4cm; font-size: 10pt; line-height: 1.2; font-style: italic` |
| Data e local | `text-align: right; text-indent: 0` |
| Nestes termos / Pede deferimento | `text-align: justify; text-indent: 0` |

### Bug corrigido v1.2.0

O `legal-formatter.ts` tinha bug onde **ambas as ramas** do ternário de alinhamento retornavam `text-align: center`. Corrigido: títulos de seção agora usam `text-align: justify` conforme ABNT.

---

## 10. Exportação para Word (DOCX) com Template

Clique no ícone **"Word"** (W) na barra do resultado. O arquivo DOCX é gerado no servidor com:
- Formatação ABNT (margens 3cm/2cm/3cm/2cm)
- Fonte Times New Roman 12pt
- Espaçamento 1.5
- Cabeçalho com dados do escritório (configurável em Configurações → Template Word)

---

## 11. Busca de Jurisprudência — DataJud + STF + STJ + TST

Acesse pela aba **"Jurisprudência"** na barra de navegação.

1. Digite termo de busca (ex: "responsabilidade civil dano moral")
2. Filtre por tribunal (STJ, STF, TRT, TJ-SP, etc.)
3. Clique no resultado para expandir a ementa completa
4. **Salvar Ementa**: salva na biblioteca para uso como referência na IA
5. **Usar no Texto**: insere no campo de entrada
6. **Resumir com IA**: gera resumo em 3-5 linhas

Requer chave de API do DataJud CNJ (gratuita em https://datajud-wiki.cnj.jus.br/api-publica/acesso).

---

## 12. Biblioteca de Ementas

Acesse pela aba **"Ementas"** no painel direito da página principal.

### Adicionar ementa manualmente
1. Clique em **"+ Nova Ementa"**
2. Preencha: Título, Categoria, Texto da ementa
3. Clique em **Salvar**

### Importar da área de transferência
Copie o texto da ementa e clique em **"Colar da Área de Transferência"**.

### Importar arquivo
Abra uma ementa salva (.txt, .pdf) pelo botão de arquivo.

### Selecionar para uso na IA
Clique no cartão da ementa para selecioná-la (borda azul). Selecione quantas quiser. Ao gerar com IA, as ementas selecionadas serão citadas no documento.

---

## 13. Histórico de Gerações de IA

Acesse em **Histórico** no menu. Guarda as últimas gerações com:
- Texto de entrada (primeiros 300 caracteres)
- Ação utilizada
- Resultado completo
- Data e hora

Clique em um item para carregar o resultado no editor.

---

## 14. Assistente de Código Web

Acesse em **Códigos** no menu. Permite gerar HTML/CSS/JavaScript com IA e pré-visualizar em tempo real.

Útil para:
- Criar calculadoras jurídicas
- Gerar formulários para clientes
- Criar landing pages para escritório

---

## 15. Painel Administrativo

Acesse em **/admin** ou pelo link "Painel Admin" em Configurações.

### Funcionalidades

| Seção | Descrição |
|-------|-----------|
| Dashboard | Banco (conectado/offline), Node.js versão, Uptime, RAM usada |
| Variáveis de Ambiente | Lista todas as variáveis (valores sensíveis mascarados) |
| Definir Variável | Salva no arquivo de config local sem reiniciar o servidor |
| Console SQL | Execute queries SELECT no banco (somente leitura) |
| Rotas da API | Lista todas as rotas documentadas com método e descrição |

### Segurança
- O painel não requer autenticação separada mas é acessível apenas localmente
- Em produção, proteja `/admin` com autenticação no nginx ou coloque atrás de VPN

---

## 16. Configurações — Chaves de API com Detecção Automática

Acesse em **Configurações** no menu.

| Campo | Descrição | Onde obter |
|-------|-----------|------------|
| Google Gemini API Key | Chave para modelos Gemini | aistudio.google.com (gratuito) |
| OpenAI API Key | Chave para GPT-4, etc. | platform.openai.com |
| Groq API Key | Chave Groq (LLaMA ultra-rápido) | console.groq.com (gratuito) |
| Perplexity API Key | Pesquisa em tempo real | perplexity.ai/settings/api |
| Custom/Demo Key | Qualquer provedor OpenAI-compatible | Varia |
| DataJud CNJ Key | Busca de jurisprudência | datajud-wiki.cnj.jus.br |
| Google Drive Token | Token OAuth2 para envio ao Drive | console.cloud.google.com |
| Google Drive Folder ID | ID da pasta de destino no Drive | URL da pasta no Drive |

As chaves ficam salvas no banco de dados, nunca em variáveis de ambiente ou código.

---

## 17. Google Drive — Envio de Documentos

1. Configure **Google Drive Access Token** e **Google Drive Folder ID** em Configurações
2. No editor de resultado, clique no botão **"Drive"** (ícone verde) no cabeçalho
3. O documento HTML é convertido e enviado para a pasta configurada
4. Um link do arquivo no Drive é retornado

### Como obter o Token OAuth2
```
1. Acesse console.cloud.google.com
2. Crie um projeto → APIs e Serviços → Credenciais
3. Crie uma credencial OAuth 2.0 (tipo: Web App)
4. Use o OAuth Playground (oauth.client.google) para obter o token
5. Escopo necessário: https://www.googleapis.com/auth/drive.file
```

---

## 18. PWA — Instalação no Celular/Desktop

### Android (Chrome)
1. Acesse o app no Chrome
2. Toque no menu (3 pontos) → "Adicionar à tela inicial"
3. Ou aguarde o banner automático de instalação

### iOS (Safari)
1. Acesse o app no Safari
2. Toque em Compartilhar (quadrado com seta) → "Adicionar à tela inicial"

### Desktop (Chrome/Edge)
1. Clique no ícone de instalação na barra de endereços
2. Ou menu → "Instalar SK Jurídico"

### Comportamento offline
O Service Worker (v2) armazena os assets estáticos em cache. Sem internet:
- A interface carrega normalmente
- As chamadas de IA falham (precisam de internet)
- Documentos já gerados ficam disponíveis via localStorage

---

## 19. Proteção por Senha

O app suporta proteção por senha configurada em Configurações → Segurança.

A sessão é mantida por 7 dias. Chave armazenada via `SESSION_SECRET`.

---

## 20. Capacitor — Build Android/iOS (tema navy)

```bash
# 1. Build do frontend
pnpm --filter @workspace/assistente-juridico run build

# 2. Inicializar Capacitor (apenas na primeira vez)
npx cap init "SK Juridico" "br.adv.skjuridico"

# 3. Adicionar plataforma
npx cap add android
# ou: npx cap add ios

# 4. Copiar build para Capacitor
npx cap copy

# 5. Sincronizar plugins
npx cap sync

# 6. Abrir no Android Studio / Xcode
npx cap open android
# ou: npx cap open ios
```

**Importante**: Em `capacitor.config.ts`, configure:
```ts
{
  appId: "br.adv.skjuridico",
  appName: "SK Jurídico",
  webDir: "dist",
  server: { url: "https://seu-backend.com" }
}
```

---

## 21. Integrações com Sistemas Judiciais

O SK Jurídico v1.3.0 integra-se com os principais sistemas judiciais eletrônicos brasileiros.

### Sistemas suportados

| Sistema | Tribunais | Tipo de Acesso |
|---------|-----------|----------------|
| **e-SAJ** | TJSP, TJBA, TJSC, TJCE (e outros) | Consulta pública de andamentos + link direto |
| **PROJUDI** | TJGO, TJPR, TJAM, TJAC, TJRR, TJRO | Link direto (requer login no portal) |
| **SEEU** | Execução Penal (DEPEN) | Link direto |
| **eProc** | TRF4, TRF5 (tribunais federais) | Consulta pública + link direto |
| **PJud** | STJ | Link direto para processo |
| **STF** | Supremo Tribunal Federal | **Busca jurisprudencial direta via API ElasticSearch** |
| **STJ** | Superior Tribunal de Justiça | **Busca direta via SCON** |
| **TST** | Tribunal Superior do Trabalho | **Busca direta via API pública** |
| **TJSP** | Tribunal de Justiça SP | **Consulta de andamento de processo público** |

### Endpoints de busca direta (v1.3.0)

```
POST /api/integracoes/stf/buscar      { q, pagina }   → resultados paginados
POST /api/integracoes/stj/buscar      { q, pagina }   → resultados paginados
POST /api/integracoes/tst/buscar      { q }           → resultados
POST /api/integracoes/tjsp/processo   { numero }      → andamentos + dados do processo
```

Todos os endpoints incluem `fallbackUrl` no retorno — se a API direta falhar, o link é aberto no portal respectivo.

### Configurar credenciais de acesso autenticado

Para sistemas que exigem login (e-SAJ, eProc, PJud):

1. Vá em **Configurações → Integrações**
2. Selecione o sistema (e-SAJ, PROJUDI, etc.)
3. Informe seu **CPF/login OAB** e **senha**
4. Clique em **Salvar credenciais**

As credenciais ficam salvas no banco de dados (criptografadas) e são usadas para consultas autenticadas.

### Consultar um processo

```
POST /api/integracoes/esaj/consulta
{
  "numeroProcesso": "0000000-00.0000.8.26.0000",
  "tribunal": "tjsp"   // tjsp, tjba, tjsc, tjce
}
```

Retorna a URL de consulta pública e, se disponível, os dados extraídos do processo.

---

## 22. SyncStorage — Armazenamento Local Resiliente

O **SyncStorage** (`@workspace/sync-storage`) é uma lib TypeScript incluída no projeto que oferece armazenamento local com fallback automático:

```
localStorage → IndexedDB → Map em memória
```

### Uso no frontend

```typescript
import { skStorage, syncStorage } from "@workspace/sync-storage";

// API rápida (singleton global)
await skStorage.set("minha-chave", "valor");
const val = await skStorage.get("minha-chave");          // string | null
const num = await skStorage.getOr("contador", "0");      // com padrão
await skStorage.setJson("config", { tema: "escuro" });   // JSON
const cfg = await skStorage.getJson<Config>("config");   // parse automático

// Classe completa
const store = new SyncStorage();
console.log(store.backend); // "localStorage" | "indexedDB" | "memory"
await store.getAll();        // todos os pares chave-valor
await store.clear();         // limpar tudo
```

### Quando usar

- Preferências de interface (tema, layout, modo IA)
- Rascunhos de documentos offline
- Cache de resultados de busca
- Histórico de sessão em apps Capacitor (Android/iOS)
- Fallback quando o banco de dados estiver indisponível

### Comportamento em diferentes ambientes

| Ambiente | Backend escolhido |
|----------|------------------|
| Navegador normal | localStorage (+ IndexedDB como backup) |
| Modo incógnito com bloqueio de storage | IndexedDB |
| App Capacitor (Android/iOS) | localStorage nativo do WebView |
| SSR / Node.js | Map em memória |
| Quota excedida no localStorage | IndexedDB automático |

---

## 23. Desktop — Executável Windows/macOS/Linux (Electron)

O SK Jurídico v1.5.0 inclui um executável desktop completo baseado em **Electron**, que empacota o backend Express e o frontend React em um único instalador. Funciona 100% offline (exceto chamadas à IA que precisam de internet).

### O que está incluído no executável

| Componente | Descrição |
|-----------|-----------|
| Backend Express | Inicia automaticamente na porta 8080 |
| Frontend React | Servido diretamente pelo Electron |
| Bandeja do sistema | Ícone na barra de tarefas com menu rápido |
| Atualizações automáticas | electron-updater (produção) |
| Menu nativo | Arquivo, Editar, Visualizar, Ajuda |

### Requisitos para build

- Node.js 20+
- pnpm 9+
- API e frontend previamente compilados (`pnpm run build`)

### Build local

```bash
# 1. Compilar todos os pacotes
pnpm --filter @workspace/api-server run build
pnpm --filter @workspace/assistente-juridico run build

# 2. Instalar dependências do Electron
cd artifacts/desktop
npm install

# 3. Gerar executável para sua plataforma
npm run build:win    # Windows (.exe + instalador NSIS)
npm run build:mac    # macOS (.dmg)
npm run build:linux  # Linux (.AppImage + .deb)
npm run build:all    # Todas as plataformas

# Ou usar o script:
bash scripts/build-desktop.sh
```

### Executáveis gerados

```
artifacts/desktop/dist-electron/
├── SK Juridico Setup 1.5.0.exe      # Windows — instalador
├── SK Juridico 1.5.0.exe            # Windows — portable (sem instalar)
├── SK Juridico 1.5.0.dmg            # macOS — disk image
├── SK Juridico 1.5.0.AppImage       # Linux — executável universal
└── SK Juridico_1.5.0_amd64.deb     # Linux — pacote Debian/Ubuntu
```

### Configuração inicial (primeira execução)

1. Abra o executável — o backend inicia automaticamente em segundo plano
2. Vá em **Configurações → Banco DB** e informe a URL PostgreSQL  
   (ou deixe em branco para usar armazenamento em memória)
3. Configure suas chaves de IA em **Configurações → Chaves de API**
4. Pronto — o app funciona normalmente como na versão web

### Arquivo `.env` no modo desktop

Coloque um arquivo `.env` na mesma pasta do executável para definir variáveis de ambiente:

```env
DATABASE_URL=postgresql://usuario:senha@localhost:5432/sk_juridico
SESSION_SECRET=sua-chave-secreta-aqui
PORT=8080
```

### Atualização automática

Em produção, o Electron verificará automaticamente atualizações usando `electron-updater`. Configure um servidor de atualização ou use GitHub Releases (padrão). Ao detectar uma nova versão, o usuário é notificado e pode instalar sem sair do app.

### Build cross-platform no GitHub Actions

O workflow `.github/workflows/build-desktop.yml` gera executáveis para todas as plataformas automaticamente a cada release (tag `v*`). Veja a seção 25.

---

## 24. EAS — Build APK na Nuvem (sem Android Studio)

O **EAS** (Expo Application Services) permite compilar o APK Android ou bundle iOS **sem precisar instalar Android Studio ou Xcode** localmente. O build acontece nos servidores da Expo gratuitamente (até 30 builds/mês no plano gratuito).

### Por que usar EAS

| Situação | Solução recomendada |
|---------|---------------------|
| Tem Android Studio instalado | `scripts/build-apk.sh` (build local) |
| Não tem Android Studio | `scripts/build-eas.sh` (build na nuvem) |
| CI/CD no GitHub | `.github/workflows/build-android.yml` |
| Quer distribuir na Play Store | EAS + perfil `production` (AAB) |

### Pré-requisitos EAS

```bash
# 1. Criar conta gratuita em https://expo.dev
# 2. Instalar EAS CLI
npm install -g @expo/eas-cli

# 3. Fazer login
eas login
```

### Build APK debug (desenvolvimento)

```bash
bash scripts/build-eas.sh
# Ou diretamente:
EAS_PROFILE=development bash scripts/build-eas.sh
```

### Build APK release (distribuição)

```bash
EAS_PROFILE=preview bash scripts/build-eas.sh
```

### Build AAB para Google Play

```bash
EAS_PROFILE=production bash scripts/build-eas.sh
```

### Perfis de build (`eas.json`)

| Perfil | Formato | Uso |
|--------|---------|-----|
| `development` | APK debug | Testes internos, dispositivo físico |
| `preview` | APK release | Distribuição manual, beta testers |
| `production` | AAB (App Bundle) | Google Play Store |

### Acompanhar o build

Após iniciar, o EAS exibe um link para acompanhar o build em tempo real em `https://expo.dev`. Quando concluído, o arquivo APK/AAB fica disponível para download direto no painel.

### Download e instalação do APK

```
1. Baixe o APK do painel EAS ou do GitHub Actions
2. Transfira para o celular Android
3. Abra o arquivo no celular
4. Configurações → Segurança → Fontes desconhecidas → Permitir
5. Instalar
6. Abra o app → Configurações → URL do servidor
   Informe: https://seu-backend.com  (ou IP local)
```

### Configurar backend no APK

No primeiro uso, o app precisa saber onde está o backend:

1. Abra o app instalado
2. Vá em **Configurações → Servidor**
3. Informe a URL do backend: `https://seudominio.com` ou `http://192.168.1.10:8080`
4. Clique em **Testar conexão**
5. Se OK, configure as chaves de IA normalmente

A URL fica salva em SyncStorage e persiste entre sessões.

---

## 25. GitHub Actions — CI/CD Automático

O projeto inclui dois workflows prontos para uso no GitHub Actions que constroem automaticamente o APK Android e os executáveis desktop a cada release.

### Workflows incluídos

| Arquivo | Função |
|---------|--------|
| `.github/workflows/build-android.yml` | APK Android via Gradle + EAS opcional |
| `.github/workflows/build-desktop.yml` | Executáveis Win/Mac/Linux via Electron |

### Como ativar (GitHub)

1. Faça o push do projeto para um repositório GitHub
2. Os workflows rodam automaticamente ao criar uma tag `v*`:
   ```bash
   git tag v1.5.0
   git push origin v1.5.0
   ```
3. Acesse a aba **Actions** no GitHub para acompanhar
4. Ao concluir, os artefatos aparecem na seção **Releases** do repositório

### Secrets necessários (opcional para assinar APK)

Configure em **Settings → Secrets and variables → Actions**:

| Secret | Descrição |
|--------|-----------|
| `ANDROID_SIGNING_KEY` | Keystore em Base64 (para APK assinado) |
| `ANDROID_KEY_ALIAS` | Alias da chave |
| `ANDROID_KEY_STORE_PASSWORD` | Senha do keystore |
| `ANDROID_KEY_PASSWORD` | Senha da chave |
| `EXPO_TOKEN` | Token EAS (se usar build EAS na nuvem) |

Sem os secrets de assinatura, o APK é gerado sem assinatura (debug) — funciona para instalação manual mas não para a Play Store.

### Executar build manual (sem tag)

Na aba **Actions** do GitHub, selecione o workflow e clique em **Run workflow** para iniciar um build manual com o perfil desejado.

### Distribuição automática

Ao criar uma tag `v*`, os workflows:
1. Constroem APK e executáveis para todas as plataformas
2. Criam automaticamente uma Release no GitHub
3. Fazem upload de todos os arquivos na Release
4. Usuários podem baixar diretamente da página de Releases

---

## 26. Referência Completa da API

### Base URL
- Desenvolvimento: `http://localhost:8080`
- Produção (Replit): `https://[seu-repl].replit.app/api`

### Autenticação
Sessão via cookie (`express-session`). A maioria das rotas requer sessão autenticada (senha configurada em Configurações).

---

### 21.1 IA — `/api/ai`

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/ai/process` | Gera documento jurídico (SSE streaming) |
| POST | `/api/ai/refine` | Refina documento existente via chat (SSE streaming) |
| POST | `/api/ai/voice-query` | Consulta jurídica por voz (resposta JSON) |
| POST | `/api/ai/code` | Gera código HTML/CSS/JS (SSE streaming) |
| POST | `/api/ai/code-refine` | Refina código existente (SSE streaming) |
| POST | `/api/ai/translate` | Tradução de texto jurídico |
| POST | `/api/ai/analyze-risk` | Análise de riscos contratuais |
| POST | `/api/ai/suggest-actions` | Sugere próximas ações processuais |

**POST `/api/ai/process`** — Corpo:
```json
{
  "text": "texto do documento",
  "action": "minuta|resumir|revisar|refinar|analisar|simplificar|modo-estrito|modo-redacao",
  "customActionId": "id-do-modelo-personalizado (opcional)",
  "ementaIds": ["uuid1", "uuid2"],
  "model": "economico|premium|perplexity|custom",
  "effortLevel": 3,
  "verbosity": "longa|curta",
  "perplexityKey": "pplx-...",
  "customKey": "...",
  "customUrl": "https://...",
  "customModel": "llama-3.3-70b-versatile"
}
```

**Resposta**: SSE (`text/event-stream`)
```
data: {"type":"chunk","content":"texto..."}
data: {"type":"done"}
data: {"type":"error","message":"..."}
```

---

### 21.2 Upload — `/api/upload`

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/upload/extract-text` | Extrai texto de PDF/DOCX/HTML/TXT |
| POST | `/api/import/url` | Extrai texto de URL da web |

**POST `/api/upload/extract-text`** — `multipart/form-data`, campo `files[]`  
Limite: 150 MB por arquivo.  
Tipos suportados: `.pdf`, `.docx`, `.txt`, `.html`, `.xml`, `.odt`, `.rtf`

**Resposta**:
```json
{ "text": "conteúdo extraído...", "filename": "doc.pdf", "pages": 12 }
```

---

### 21.3 CRUD — Dados do usuário

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/ementas` | Lista todas as ementas |
| POST | `/api/ementas` | Cria nova ementa |
| PATCH | `/api/ementas/:id` | Atualiza ementa |
| DELETE | `/api/ementas/:id` | Remove ementa |
| GET | `/api/snippets` | Lista snippets de texto |
| POST | `/api/snippets` | Cria snippet |
| PATCH | `/api/snippets/:id` | Atualiza snippet |
| DELETE | `/api/snippets/:id` | Remove snippet |
| GET | `/api/custom-actions` | Lista modelos personalizados |
| POST | `/api/custom-actions` | Cria modelo personalizado |
| PATCH | `/api/custom-actions/:id` | Atualiza modelo |
| DELETE | `/api/custom-actions/:id` | Remove modelo |
| GET | `/api/ai-history` | Histórico de gerações (últimas 50) |
| POST | `/api/ai-history` | Salva item no histórico |
| DELETE | `/api/ai-history/:id` | Remove item |
| GET | `/api/prompt-templates` | Lista templates de prompt |
| POST | `/api/prompt-templates` | Cria template |
| PATCH | `/api/prompt-templates/:id` | Atualiza template |
| DELETE | `/api/prompt-templates/:id` | Remove template |
| GET | `/api/doc-templates` | Lista templates de Word |
| POST | `/api/doc-templates` | Cria template Word |
| PATCH | `/api/doc-templates/:id` | Atualiza template Word |
| DELETE | `/api/doc-templates/:id` | Remove template Word |

**Corpo para POST `/api/ementas`**:
```json
{
  "titulo": "Responsabilidade Civil — Dano Moral",
  "categoria": "STJ",
  "texto": "EMENTA: Texto completo da ementa..."
}
```

---

### 21.4 Configurações — `/api/settings`

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/settings/app-info` | Versão, uptime, memória, Node.js |
| GET | `/api/settings/db-status` | Status da conexão com o banco |
| POST | `/api/settings/db-test` | Testa uma URL de banco personalizada |
| POST | `/api/settings/db-init` | Lista tabelas do banco atual |
| GET | `/api/settings/keys` | Lista chaves de API (mascaradas) |
| POST | `/api/settings/keys` | Salva chave de API |
| DELETE | `/api/settings/keys/:name` | Remove chave de API |
| GET | `/api/settings/tts` | Configurações de TTS |
| POST | `/api/settings/tts` | Atualiza configurações de TTS |
| POST | `/api/settings/tts/test` | Testa síntese de voz |
| GET | `/api/settings/doc-template` | Template Word atual |
| POST | `/api/settings/doc-template` | Salva template Word |
| GET | `/api/settings/password` | Verifica se senha está configurada |
| POST | `/api/settings/password` | Define/altera senha |
| POST | `/api/settings/login` | Login com senha |
| POST | `/api/settings/logout` | Logout |
| POST | `/api/settings/docx` | Gera arquivo DOCX do HTML fornecido |
| GET | `/api/settings/env-list` | Lista variáveis de ambiente (mascaradas) |
| POST | `/api/settings/env-set` | Define variável na config local |
| POST | `/api/settings/db-query` | Executa SELECT no banco |
| POST | `/api/settings/drive-upload` | Envia arquivo para Google Drive |

**GET `/api/settings/app-info`** — Resposta:
```json
{
  "version": "1.0.0",
  "nodeVersion": "v24.13.0",
  "platform": "linux",
  "uptime": 3600,
  "memoryMB": 148,
  "databaseUrl": true
}
```

**POST `/api/settings/drive-upload`** — Corpo `multipart/form-data`:
- `file`: arquivo a enviar
- `folderId` (opcional): ID da pasta
- `accessToken` (opcional): token OAuth2

---

### 21.5 Jurisprudência — `/api/jurisprudencia`

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/jurisprudencia/buscar` | Busca no DataJud CNJ |

**POST `/api/jurisprudencia/buscar`** — Corpo:
```json
{
  "query": "dano moral responsabilidade civil",
  "tribunais": ["STJ", "STF"],
  "pagina": 1,
  "tamanho": 10
}
```

---

### 21.6 Exportação e Extras — `/api/export`

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/export/docx` | Gera DOCX do HTML |
| POST | `/api/export/pdf` | Gera PDF (via html-pdf) |
| GET | `/api/export/health` | Health check |

---

## 22. Novidades por Versão

### v1.3.0 (Maio 2026) — Mega-melhoria

#### Novas funcionalidades

| # | Funcionalidade | Descrição |
|---|---------------|-----------|
| 1 | **Auto-Detect de chaves** | Cole qualquer chave → sistema detecta provedor pelo prefixo (AIza, sk-ant-, gsk_, pplx-, xai-, etc.) |
| 2 | **9 provedores de IA** | +Anthropic (Claude), Groq (grátis), OpenRouter, xAI (Grok), Together AI, Mistral |
| 3 | **OCR de imagens** | Google Vision API para JPG, PNG, TIFF, WebP — extração de texto de documentos digitalizados |
| 4 | **60+ tribunais** | DataJud em paralelo — STF, STJ, TST, TSE, STM, TRF1-6, TRT1-24, todos os 27 TJs |
| 5 | **Busca IA jurisprudência** | Análise e síntese de teses jurisprudenciais via IA com SSE streaming |
| 6 | **Template DOCX fixado** | Cabeçalho do template DB aplicado corretamente na exportação; HTML→DOCX preserva bold/italic |
| 7 | **SyncStorage (IndexedDB)** | Persistência local robusta com fallback automático localStorage |
| 8 | **Integrações judiciais** | e-SAJ, PROJUDI, SEEU, eProc, PJud — rotas e UI de configuração |
| 9 | **Capacitor APK** | `capacitor.config.ts` completo para build Android sem dependência Replit |
| 10 | **DB Panel completo** | Query SQL, listar tabelas, reconexão, teste URL, guia Neon |
| 11 | **RTF, ODT, EPUB** | Novos formatos na importação (adm-zip para ODT/EPUB, regex para RTF) |
| 12 | **Transcrição áudio/vídeo** | Whisper via OpenAI/Groq para MP3, MP4, WAV, OGG, WebM |
| 13 | **Endpoint `/upload/ocr`** | OCR dedicado — aceita base64 ou URL de imagem |
| 14 | **`trust proxy`** | Express configurado para confiar no proxy Replit (fix ERR_ERL_UNEXPECTED_X_FORWARDED_FOR) |

#### Melhorias

| # | Item | Detalhes |
|---|------|---------|
| 1 | **Dark mode verde-oliva** | Tema profissional HSL(100,14%,9%) fundo; HSL(82,52%,44%) destaque; alto contraste |
| 2 | **TipTap preserva formatação** | `p[style]` respeita inline exatamente; `p:not([style])` recebe ABNT padrão; removido `text-indent-[inherit]` bug |
| 3 | **Mobile** | Botões `min-h-11`, CSS responsivo, barra lateral colapsável |
| 4 | **Upload encoding** | Detecção UTF-8/Latin-1 automática; multiplos arquivos simultâneos |
| 5 | **Configurações 7 abas** | Auto-Detect · Chaves IA · Custom/Groq · Banco DB · Tribunais · OCR/Drive · Segurança |
| 6 | **Detecção MIME robusta** | PDF, DOCX, imagem pela extensão + magic bytes quando Content-Type incorreto |

#### Correções

| # | Problema | Correção |
|---|----------|----------|
| 1 | CSS `text-indent-[inherit]` destruía recuo ABNT | Removido do TipTap className |
| 2 | Export DOCX sem formatação | `htmlToDocxParagraphs()` processa HTML completo com detecção de títulos, datas, fechos, citações |
| 3 | `integracoes.ts` não registrada | Adicionada ao `routes/index.ts` |
| 4 | Rate-limit warning no log | `app.set("trust proxy", 1)` adicionado antes do rateLimit |
| 5 | Detecção de tipos na importação | MIME + extensão + magic bytes para PDF, DOCX, imagens |

---

### v1.2.0 (Maio 2026)

| # | Problema | Correção |
|---|----------|----------|
| 1 | Tela azul/branca ao importar arquivo no PWA | `background-color` explícito; SW v2 |
| 2 | Ementas não reconhecidas pela IA | Injeção direta no user prompt |
| 3 | Cabeçalho centralizado em vez de justificado | Bug no `legal-formatter.ts` linha 70 corrigido |
| 4 | Recuo 4cm com conflito | `StyledParagraph` separa `text-indent` do `text-align` |
| 5 | Formatação perdida ao pressionar Enter | `keepOnSplit: true` no atributo `style` |
| 6 | Apple-touch-icon SVG | Corrigido para `icon-192.png` |

### v1.1.0 (Maio 2026)

- Botão Google Drive no cabeçalho
- Painel Administrativo (`/admin`)
- Ícones PWA reais 192×192 e 512×512
- Rate limiting (300/min geral, 30/min IA)
- Compressão gzip automática
- Novos endpoints: `env-list`, `env-set`, `db-query`, `drive-upload`

---

## 23. Roadmap Futuro

- Push notifications para prazos processuais (Firebase Cloud Messaging)
- Modo multi-usuário com autenticação JWT e perfis de escritório
- Monitoramento de saúde com health checks externos (Uptime Robot)
- Build Capacitor automatizado via CI/CD (GitHub Actions)
- Sincronização de documentos entre dispositivos (Drive API completa)
- Assinatura digital de documentos (ITI, BirdID)
- Integração PJe (TJ-PE, TJ-MA, TRFs via WebService)
- Templates DOCX com variáveis dinâmicas (campos de formulário)
- Modo offline completo com sincronização em background

---

## 24. Referência Rápida de Provedores de IA

| Provedor | Prefixo | Melhor para | Custo |
|---------|---------|------------|-------|
| Google Gemini | `AIza...` | Documentos longos, PT-BR | Grátis |
| Anthropic Claude | `sk-ant-...` | Redação jurídica refinada | Pago |
| Groq | `gsk_...` | Velocidade (Llama 3.3) | **Grátis** |
| OpenAI GPT-4o | `sk-proj-...` | Uso geral, confiável | Pago |
| Perplexity | `pplx-...` | Busca na internet | Pago |
| OpenRouter | `sk-or-...` | 100+ modelos | Variado |
| xAI Grok | `xai-...` | Análise e raciocínio | Pago |
| Together AI | `together-...` | Baixo custo | Pago |
| Mistral | (sem prefixo) | Documentos EU/PT | Pago |
| Ollama/LM Studio | (qualquer) | **100% local, grátis** | Grátis |

---

## 25. Novidades v1.4.0 — Mega-upgrade

### Autenticação JWT + Multi-usuário
- `POST /api/auth/register` — cria conta com nome, email, senha
- `POST /api/auth/login` — retorna JWT válido por 7 dias
- `GET /api/auth/me` — retorna usuário autenticado
- `GET /api/auth/verificar-oab` — verifica número OAB via CFOAB/TJ
- `POST /api/auth/refresh` — renova token expirado

### Prazos Processuais com Push Notifications
- `GET /api/prazos` — lista prazos do usuário (filtros por status, urgência)
- `POST /api/prazos` — cria novo prazo com metadados do processo
- `PUT /api/prazos/:id` — edita prazo existente
- `DELETE /api/prazos/:id` — remove prazo
- `POST /api/prazos/notificar` — dispara notificação manual
- `POST /api/fcm/subscribe` — registra token FCM do dispositivo
- Notificações automáticas 3 dias, 1 dia e no dia do prazo

### Assinatura Digital (BirdID / VIDaaS / ICP-Brasil)
- `POST /api/assinatura/birdid/token` — obtém token BirdID via OAuth2
- `POST /api/assinatura/birdid/assinar` — assina documento com certificado A3 na nuvem
- `POST /api/assinatura/vidaas/assinar` — assina via VIDaaS (Serpro)
- `POST /api/assinatura/verificar` — verifica assinaturas digitais existentes

### PJe — Integração com Tribunal
- `POST /api/pje/login` — autentica no PJe do tribunal
- `POST /api/pje/upload-peticao` — envia petição para processo no PJe
- `GET /api/pje/process/:numero` — consulta dados do processo

### Google Drive — Sincronização Completa
- `GET /api/drive/sync/listar` — lista documentos no Drive
- `POST /api/drive/sync/upload` — sobe documento com metadados jurídicos
- `GET /api/drive/sync/baixar/:fileId` — baixa documento do Drive
- `GET /api/drive/oauth/url` — inicia fluxo OAuth2 para autorização

### Escritório (Multi-usuário)
- Página `/escritorio` — gerencia equipe, plano e permissões
- Perfis: Sócio, Associado, Estagiário, Administrativo
- Cada membro tem suas próprias chaves de API e histórico

### Service Worker v3 + Offline
- Cache offline completo (documentos, prazos, jurisprudência)
- Background Sync para documentos criados offline
- Push notifications via FCM (Firebase Cloud Messaging)
- Instalação PWA melhorada com ícones e splash screen

### Outras Melhorias v1.4.0
- **TipTap v3**: `preserveWhitespace: 'full'` no setContent — formatação ABNT 100% preservada
- **OCR de imagens**: Vision API melhorada + fallback com metadados + guia de alternativas
- **Upload**: Aceita agora JPG, PNG, GIF, WebP, TIFF, BMP, HEIC, ODT, EPUB
- **Mobile**: Tabs horizontais roláveis, textarea sem zoom no iOS, botões maiores
- **SyncStorage**: IndexedDB + localStorage com API unificada para offline
- **Integrações**: e-SAJ, PROJUDI, SEEU, Eproc, PJud — config e status unificados
- **local-config.ts**: FCM, BirdID, VIDaaS, JWT, Drive OAuth2 como campos typed
- **Capacitor APK**: Config completa para Android (SDK 26+) e iOS (14+)

---

## 26. Guia de Integrações Judiciais

### e-SAJ (TJSP, TJBA, TJSC, TJCE)
1. Acesse Configurações → Integrações
2. Informe CPF/Login OAB e senha do e-SAJ
3. Informe o tribunal (ex: `tjsp`)
4. O sistema verificará a conexão automaticamente

### PROJUDI (TJGO, TJPR, TJAM e outros)
1. Acesse Configurações → Integrações
2. Informe CPF/Login OAB e senha PROJUDI
3. Informe o tribunal (ex: `tjgo`)

### SEEU (Execução Penal — DEPEN)
1. Acesse Configurações → Integrações
2. Informe CPF do advogado e senha SEEU
3. Acesse em seeu.mj.gov.br para obter credenciais

### Eproc (TRF1, TRF4 e outros)
1. Acesse Configurações → Integrações
2. Informe CPF e senha Eproc
3. Os tribunais TRF1, TRF4 e TJRS suportam este sistema

### PJud (TJMG, TJMT, TJTO)
1. Acesse Configurações → Integrações
2. Informe CPF e senha PJud

---

## 27. Standalone & APK Android — v1.5.0

### Novidades v1.5.0
- **Aba "Servidor"** em Configurações: configure a URL do backend, teste conexão, execute SQL livre e visualize variáveis de ambiente — tudo sem sair do app.
- **Fetch interceptor global**: qualquer chamada `/api/...` é redirecionada para a URL configurada. Zero mudança de código ao trocar de servidor.
- **Console SQL Admin completo**: INSERT, UPDATE, DELETE, ALTER TABLE, CREATE TABLE — sem restrição de SELECT. Use com responsabilidade.
- **Projeto Android pronto** (`android/`): abra no Android Studio e clique em Build → Generate APK.
- **Sem dependência alguma da Replit**: nenhuma variável de ambiente, SDK, login ou API da Replit é necessária.
- **`vite.config.ts` independente**: PORT e BASE_PATH são opcionais (padrão: 23893 e `/`). Build funciona offline.
- **`docker-compose.yml`**: suba PostgreSQL + backend + frontend nginx em um comando.
- **`.env.example`**: template completo com todas as variáveis documentadas.
- **`Dockerfile.api`** e **`nginx.conf`** incluídos para deploy em qualquer VPS.

---

### Configuração do Servidor no App (APK)

1. Abra o app → Configurações → aba **Servidor**
2. Informe a URL do seu backend, ex.: `http://192.168.1.10:8080` ou `https://meuservidor.com`
3. Clique em **Salvar** e depois em **Testar conexão**
4. Configure suas chaves de IA nas outras abas normalmente

A URL fica salva em `localStorage` e persiste entre sessões. Para voltar ao modo web relativo (sem URL externa), clique em **Limpar**.

---

### Opção A — Docker (mais fácil)

Pré-requisito: Docker e Docker Compose instalados.

```bash
# 1. Extraia o ZIP e entre na pasta
cd sk-juridico

# 2. Configure as variáveis (edite o .env)
cp .env.example .env
nano .env   # ou notepad .env no Windows

# 3. Suba tudo com Docker
docker compose up -d

# 4. Inicialize o banco (apenas primeira vez)
docker exec sk_juridico_api node -e "
  const { checkDbAndInitStorage } = require('./storage.js');
  checkDbAndInitStorage();
"

# 5. Acesse no navegador
# http://localhost
```

---

### Opção B — Manual (sem Docker)

**Pré-requisitos**: Node.js 20+, pnpm, PostgreSQL

```bash
# 1. Instale dependências
pnpm install

# 2. Configure o banco
psql -U postgres -c "CREATE DATABASE sk_juridico;"
psql -U postgres -c "CREATE USER sk_user WITH PASSWORD 'sk_pass';"
psql -U postgres -c "GRANT ALL ON DATABASE sk_juridico TO sk_user;"

# 3. Configure o .env
cp .env.example .env
# Edite DATABASE_URL, SESSION_SECRET, etc.

# 4. Inicialize o schema do banco
pnpm --filter @workspace/db run push

# 5. Inicie o servidor
./scripts/start-servidor.sh

# 6. Sirva o frontend (em outro terminal)
# Opção simples com npx serve:
npx serve artifacts/assistente-juridico/dist/public -p 3000
# Ou configure nginx com nginx.conf incluído
```

---

### Opção C — APK Android

**Pré-requisitos**: Node.js 20+, pnpm, Android Studio com SDK 33+

```bash
# 1. Instale dependências
pnpm install

# 2. Dê permissão de execução ao script
chmod +x scripts/build-apk.sh

# 3. (Opcional) Configure URL do backend
export CAPACITOR_SERVER_URL=http://192.168.1.10:8080

# 4. Execute o script de build
./scripts/build-apk.sh
```

O script irá:
1. Compilar o frontend React (Vite)
2. Sincronizar com o projeto Android (`android/`)
3. Compilar o APK via Gradle (se Android SDK disponível)

Se o Android SDK não estiver instalado:
1. Abra a pasta `android/` no Android Studio
2. Clique em **Build → Generate Signed Bundle/APK → APK**
3. Escolha debug (teste) ou release (produção)
4. Instale o `.apk` no celular

---

### Estrutura do ZIP `sk-juridico-v1.5.0.zip`

```
sk-juridico-v1.5.0.zip
├── android/                    # Projeto Android (Capacitor) — pronto para Android Studio
│   └── app/src/main/assets/public/  # Frontend compilado (já incluído)
├── artifacts/
│   ├── assistente-juridico/
│   │   ├── src/                # Código-fonte React/TypeScript
│   │   └── dist/public/        # Build de produção (pronto para deploy)
│   └── api-server/
│       ├── src/                # Código-fonte Express
│       └── dist/               # Build de produção (index.cjs)
├── lib/db/                     # Schema Drizzle ORM
├── scripts/
│   ├── build-apk.sh            # Script de build do APK
│   └── start-servidor.sh       # Script para iniciar o servidor
├── .env.example                # Template de variáveis de ambiente
├── docker-compose.yml          # PostgreSQL + backend + nginx
├── Dockerfile.api              # Imagem Docker do backend
├── nginx.conf                  # Config nginx com proxy para /api/
├── capacitor.config.ts         # Configuração Capacitor APK
├── package.json                # Dependências pnpm
├── pnpm-lock.yaml              # Lock de dependências
└── MANUAL.md                   # Este manual
```

---

### Admin SQL — Console Completo

Em Configurações → aba **Servidor** → seção "Admin SQL", você pode executar qualquer SQL:

```sql
-- Ver todas as tabelas
SELECT table_name FROM information_schema.tables WHERE table_schema='public';

-- Contar histórico de IA
SELECT COUNT(*) FROM ai_history;

-- Limpar histórico antigo
DELETE FROM ai_history WHERE created_at < NOW() - INTERVAL '30 days';

-- Ver configurações
SELECT * FROM app_settings;

-- Alterar uma configuração
UPDATE app_settings SET value = 'novo_valor' WHERE key = 'gemini_api_key';

-- Ver estrutura de uma tabela
SELECT column_name, data_type FROM information_schema.columns
WHERE table_name = 'ai_history' ORDER BY ordinal_position;
```

> **Atenção**: O console admin permite qualquer operação, incluindo DROP TABLE e DELETE sem WHERE. Use com cuidado em produção.

---

### Variáveis de Ambiente — Referência Completa

| Variável | Obrigatória | Descrição |
|----------|-------------|-----------|
| `PORT` | Não (padrão: 8080) | Porta do servidor backend |
| `DATABASE_URL` | Recomendada | URL de conexão PostgreSQL |
| `SESSION_SECRET` | Sim (produção) | Chave secreta para sessões |
| `GEMINI_API_KEY` | Uma IA obrigatória | Google Gemini |
| `OPENAI_API_KEY` | Opcional | OpenAI GPT-4o |
| `GROQ_API_KEY` | Opcional | Groq (grátis) |
| `PERPLEXITY_API_KEY` | Opcional | Perplexity (busca web) |
| `ANTHROPIC_API_KEY` | Opcional | Claude |
| `OPENROUTER_API_KEY` | Opcional | OpenRouter (100+ modelos) |
| `APP_PASSWORD` | Opcional | Senha de acesso ao app |
| `DATAJUD_API_KEY` | Opcional | DataJud CNJ |
| `JWT_SECRET` | Opcional | Autenticação multi-usuário |
| `FCM_SERVER_KEY` | Opcional | Push notifications |
| `GOOGLE_VISION_API_KEY` | Opcional | OCR de imagens |

Todas as variáveis também podem ser configuradas via interface gráfica em:
- Configurações → **Chaves IA** (chaves de IA)
- Configurações → **Banco DB** (banco de dados)
- Configurações → **Servidor** → Variáveis de Ambiente (lista completa)

---

---

## 27. Novidades v1.5.0

### T001 — Importação universal de arquivos
- Suporte a imagens (OCR), áudio e vídeo além de PDF/DOCX/TXT
- Detecção automática de tipo por extensão e MIME type

### T002 — Dark mode navy aprimorado
- Tema azul-marinho profissional (#0f172a) com alto contraste
- Variáveis CSS `--navy-*` para consistência em todos os componentes

### T003 — TipTap: preservação de formatação
- `preserveWhitespace: "full"` no parseOptions
- `keepOnSplit: false` em todos os marks (bold, italic, link, color)
- Sem limpeza de estilos inline ao editar

### T004 — Painel de banco de dados
- Console SQL admin completo (qualquer operação)
- Visualização de tabelas, colunas e contagem
- Reconexão dinâmica com nova URL

### T005 — Detecção automática de chaves por prefixo
- `sk-` → OpenAI, `AIza` → Google/Gemini, `gsk_` → Groq, `pplx-` → Perplexity
- `xai-` → xAI/Grok, `ant-` → Anthropic, `or-` → OpenRouter
- Endpoint `POST /api/settings/key-detect` retorna provedor e campo correto

### T006 — Jurisprudência expandida
- Busca direta STF via API ElasticSearch pública (resultados completos)
- Busca direta STJ via SCON (parser HTML + fallback URL)
- Busca direta TST via API pública
- Consulta de andamentos TJSP (processo individual)
- Todos os endpoints incluem `fallbackUrl` para acesso manual

### T007 — Export DOCX com template ABNT real
- Parser HTML semântico (h1/h2/h3, p, li, strong, em)
- Times New Roman 12pt, espaçamento 1,5 (360 twips)
- Margens ABNT: 3cm superior/esquerda, 2cm inferior/direita
- Recuo de 1,25cm na primeira linha dos parágrafos
- Cabeçalho de template configurável (via `word_template_header` no banco)
- Títulos detectados automaticamente em caixa alta centralizada

### T008 — Layout mobile
- Botões maiores (min-height 44px) para toque
- Painel horizontal → vertical em telas < 768px
- Safe area insets para iPhone com notch

### T009 — SyncStorage lib
- Nova lib `@workspace/sync-storage` no monorepo
- localStorage + IndexedDB fallback + Map em memória
- API: `get`, `set`, `delete`, `getJson`, `setJson`, `getOr`, `getAll`, `has`, `clear`
- Singleton global `syncStorage` + helpers `skStorage.*`

### T010 — Capacitor APK com tema navy
- Cores atualizadas: `#0f172a` (navy) no SplashScreen, StatusBar, iOS
- Android SDK 26-34, APK release
- Sem dependência alguma da Replit

### T011 — Integrações sistemas judiciais
- e-SAJ: consulta pública de andamentos TJSP/TJBA/TJSC/TJCE
- PROJUDI: links diretos TJGO/TJPR/TJAM
- eProc: consulta TRF4/TRF5
- PJud: STJ pesquisa pública
- Credenciais salvas por sistema (encrypted no banco)
- Novos endpoints STF/STJ/TST/TJSP com fetch real + fallback

### T012 — OCR Tesseract.js
- Fallback automático quando Google Vision não está configurado
- Suporte a português e inglês
- Funciona em upload individual e em lote
- Instalação: `pnpm --filter @workspace/api-server add tesseract.js`

---

### Novidades v1.3.0 (incluídas em v1.5.0)

As melhorias da v1.3.0 (T001–T012) estão todas incluídas. Veja o sumário:
- T001: Importação universal (PDF, DOCX, áudio, vídeo, imagem/OCR)
- T002: Dark mode navy `#0f172a` com alto contraste
- T003: TipTap v3 com preservação total de formatação
- T004: Painel de banco de dados completo (SQL admin)
- T005: Detecção automática de chaves por prefixo
- T006: Jurisprudência: STF + STJ + TST + TJSP (APIs diretas)
- T007: DOCX export ABNT real (Times New Roman, margens CNJ, template)
- T008: Layout mobile (botões ≥ 44px, safe area)
- T009: SyncStorage lib (localStorage + IndexedDB + memória)
- T010: Capacitor APK com tema navy
- T011: Integrações e-SAJ/PROJUDI/eProc/PJud/STF/STJ/TST/TJSP
- T012: OCR Tesseract.js gratuito (sem chave de API)

### Novidades v1.5.0

#### Desktop Electron (NOVO)
- Executável standalone para Windows (.exe), macOS (.dmg) e Linux (.AppImage)
- Backend Express embutido — inicia automaticamente em segundo plano
- Bandeja do sistema, menu nativo, atalhos de teclado
- Atualizações automáticas via electron-updater
- Instalador NSIS para Windows com criação de atalho na área de trabalho
- Preload seguro — intercepta chamadas `/api/*` para o backend local

#### EAS Build APK (NOVO)
- `eas.json` com 3 perfis: development (APK debug), preview (APK release), production (AAB)
- `app.json` com permissões Android e iOS configuradas
- `scripts/build-eas.sh` — build APK na nuvem sem Android Studio
- Suporte a `EXPO_TOKEN` para CI/CD
- Fallback automático para build local via Gradle se EAS não disponível

#### GitHub Actions CI/CD (NOVO)
- `build-android.yml`: APK via Gradle + EAS opcional, upload automático em Releases
- `build-desktop.yml`: Win/Mac/Linux em paralelo via matrix, Release automática
- Build manual via `workflow_dispatch` com seleção de perfil
- Secrets configuráveis para assinatura do APK (keystore)

#### Script `build-apk.sh` atualizado
- Suporte a `CAPACITOR_SERVER_URL` para configurar URL do backend no APK
- Instruções claras para Android Studio quando SDK não está disponível

#### Documentação completa v1.5.0
- MANUAL.md com 28 seções (3 novas: Desktop, EAS, GitHub Actions)
- Seção de configuração do servidor no APK passo a passo
- Tabelas de variáveis de ambiente completas
- Guias de instalação Docker, manual e APK

---

## 28. Roadmap Futuro

- Assinatura digital de documentos (ICP-Brasil)
- Integração nativa PJe (login OAuth + peticionamento automatizado)
- Geração automática de peças com base em jurisprudência recuperada
- Calendário de prazos integrado ao sistema judicial
- Notificações push de movimentações processuais
- Modo colaborativo (múltiplos advogados no mesmo documento)
- Templates de petição por área (cível, criminal, trabalhista, previdenciário)

---

*SK Jurídico IA v1.5.0 · Maio 2026*
*Stack: React 18 · TipTap v3 · Express 5 · Drizzle ORM · PostgreSQL · Electron · Capacitor · esbuild*
*100% standalone — sem dependência da Replit, Docker opcional*

---

# 📄 MANUAL_APK_ANDROID.md

# Manual completo para transformar seus apps em APK

## 1. A ideia principal

Você não vai “transformar qualquer site em APK mágico”.
O caminho certo quase sempre é este:

1. deixar o app funcionando como web
2. publicar esse app na internet
3. criar um app Android que abre o site dentro de uma tela interna
4. gerar o APK
5. instalar no celular

Isso serve para muitos apps seus, principalmente os que já rodam no navegador.

---

## 2. Que tipo de app entra nisso?

### Apps que funcionam bem assim
- painéis web
- sistemas internos
- assistentes com login
- apps com banco de dados
- dashboards
- CRMs
- apps de formulário
- apps administrativos

### Apps que são mais difíceis
- jogos 3D pesados
- apps que dependem muito de hardware do celular
- apps que precisam de câmera, Bluetooth, GPS em tempo real, push, etc.
- apps que foram feitos para funcionar 100% offline

Se o seu app já é web, normalmente dá para fazer.
Se ele já é mobile, talvez o caminho mude.

---

## 3. O que você precisa ter antes

### 3.1 App principal funcionando
Seu app precisa abrir sem erro no navegador.

Teste isso:
- abre a página inicial?
- login funciona?
- salva dados?
- busca dados?
- não quebra no celular?

### 3.2 Banco de dados online
Se o app salva informações, o banco não fica “dentro do APK”.
Ele fica online, por exemplo PostgreSQL.

### 3.3 Variáveis e chaves
Normalmente você vai precisar:
- `DATABASE_URL`
- `SESSION_SECRET`
- `APP_PASSWORD` se tiver senha
- chaves de IA, se usar IA
- URL da API, se o app falar com serviços externos

### 3.4 URL pública
O app precisa estar acessível na internet.
Exemplo:
- `https://seuapp.com`
- `https://meuprojeto.vercel.app`

Essa URL é o que o APK vai abrir.

### 3.5 Nome e ícone
Você precisa de:
- nome do app
- ícone 512x512
- talvez splash screen

---

## 4. O que você NÃO deve fazer

- não colocar banco dentro do APK
- não apagar o projeto original
- não mexer sem backup
- não esconder chaves no frontend
- não tentar usar só PWA se você quer APK de verdade
- não misturar tudo no mesmo projeto sem saber o que é web e o que é Android

---

## 5. Como funciona de verdade

### Estrutura ideal
```text
Celular -> APK Android -> WebView -> site/app web -> banco online
```

### O que isso quer dizer
- o APK é só a “casca” Android
- o conteúdo real continua sendo seu site/app
- o banco continua no servidor
- o celular só mostra e interage

---

## 6. O que você precisa trazer do seu app

### Do projeto web
- frontend
- backend
- assets
- ícones
- arquivos de build
- rotas da API

### Do banco
- `DATABASE_URL`
- nome do banco
- usuário
- senha
- host
- tabelas já criadas

### Das chaves
- `SESSION_SECRET`
- chave da IA
- URL da IA
- modelo da IA
- outras chaves usadas pelo app

### Do visual
- nome do app
- ícone
- cor principal
- tela inicial

---

## 7. Passo a passo para qualquer app seu

### Passo 1 — arrume o app web
Antes de pensar em APK, faça isso:
- abrir normalmente
- testar botões
- testar login
- testar banco
- testar telas no celular

### Passo 2 — publique o app
Você precisa subir o app em algum lugar com URL pública.
Pode ser um serviço de hospedagem que aceite Node, ou uma plataforma que já hospede frontend/backend.

### Passo 3 — configure o banco
Se o app usa dados, crie um banco PostgreSQL online.
Depois preencha a variável:
- `DATABASE_URL`

### Passo 4 — configure as chaves
Coloque no ambiente da hospedagem:
- `DATABASE_URL`
- `SESSION_SECRET`
- `APP_PASSWORD`
- chaves da IA
- URL da API

### Passo 5 — crie o projeto Android
No Android Studio:
1. criar projeto novo
2. escolher “Empty Activity”
3. nomear o app
4. definir o pacote
5. habilitar internet

### Passo 6 — criar WebView
A WebView abre o endereço do app.
Exemplo:
- `https://seuapp.com`

### Passo 7 — colocar identidade visual
- troque o ícone padrão
- coloque o nome do app
- ajuste a cor do aplicativo

### Passo 8 — testar
Teste tudo no celular:
- abrir app
- login
- carregar dados
- salvar dados
- enviar arquivos
- telas pequenas

### Passo 9 — gerar o APK
No Android Studio, gerar APK.
Depois pegar o arquivo `.apk`.

### Passo 10 — instalar no celular
Mandar o APK para o celular e instalar.
Talvez precise permitir instalação de fontes desconhecidas.

---

## 8. Se o app for web, mobile ou qualquer um

### Se for app web
Este é o caso mais fácil.
Você faz APK com WebView.

### Se for app mobile já pronto
Se já for app Android/iPhone, pode ser diferente.
Às vezes você não faz WebView.
Às vezes você só recompila o projeto.

### Se for app híbrido
Se for algo tipo React Native, Flutter, Ionic, Capacitor:
- normalmente você recompila o app
- pode gerar APK mais direto
- pode não precisar WebView manual

### Se for app antigo ou muito customizado
Talvez precise refazer a base.

---

## 9. Como saber qual caminho usar

### Caminho A — WebView
Use se o seu app for web normal.

### Caminho B — recompilar projeto mobile
Use se o app já foi feito em Flutter, React Native, Capacitor, Ionic ou Android nativo.

### Caminho C — refazer a base
Use se o app não tiver estrutura boa para APK.

---

## 10. Distribuição fora da Play Store

Você perguntou se dá para baixar sem Play Store.
Sim, dá.

### Formas comuns
- baixar o APK por link direto
- enviar por Drive
- enviar por WhatsApp
- enviar por Telegram
- enviar por e-mail
- baixar por site privado

### O que é melhor para app privado
Se o app é pessoal ou privado, o mais comum é:
- hospedar o APK em um link privado
- proteger com senha
- mandar só para quem você quiser

### Exemplo de fluxo privado
```text
Seu site privado -> link do APK -> usuário baixa -> instala
```

---

## 11. Como enviar o APK direto para a pessoa

### Opção 1 — Google Drive
1. subir o APK no Drive
2. deixar como “qualquer pessoa com o link”
3. mandar o link

### Opção 2 — site próprio
1. colocar o APK numa página privada
2. proteger com senha
3. a pessoa baixa pelo navegador

### Opção 3 — compartilhamento direto
- WhatsApp
- Telegram
- E-mail

---

## 12. Se você não quer Play Store
Isso é normal.
Você pode:
- distribuir o APK direto
- não publicar na loja
- instalar manualmente

Mas o celular pode mostrar aviso de segurança.
Isso é normal em APK fora da loja.

---

## 13. O que fazer no seu caso

Se o seu app já é web e tem banco:
1. deixe ele funcionando online
2. configure banco externo
3. crie APK Android separado
4. abra o site dentro do APK
5. gere o APK
6. mande o arquivo para quem quiser

Se o seu app já for mobile:
1. descubra qual tecnologia ele usa
2. veja se recompila direto
3. se não der, faça a base Android

---

## 14. Checklist simples para repetir em todos os seus apps

- [ ] o app está funcionando
- [ ] o app tem URL pública
- [ ] o banco está online
- [ ] `DATABASE_URL` configurada
- [ ] `SESSION_SECRET` configurada
- [ ] login funcionando
- [ ] ícone pronto
- [ ] nome do app definido
- [ ] projeto Android criado
- [ ] WebView configurada
- [ ] APK gerado
- [ ] APK testado
- [ ] link de download pronto

---

## 15. Erros mais comuns

### Erro 1 — APK sem internet
O app abre vazio porque faltou permissão de internet.

### Erro 2 — banco local improvisado
Quebra tudo quando sai do computador.

### Erro 3 — URL errada
A WebView abre um endereço que não existe.

### Erro 4 — esquecer as chaves
O app até abre, mas não salva ou não autentica.

### Erro 5 — misturar tudo com o original
É melhor separar o app web do APK.

---

## 16. Como pensar em todos os seus aplicativos

Use sempre esta regra:

### Se é web:
- publica online
- abre por WebView
- gera APK

### Se é mobile nativo:
- recompila no sistema certo
- gera APK direto

### Se é híbrido:
- usa a estrutura do próprio projeto
- gera APK pela ferramenta dele

---

## 17. Resumo final bem direto

Para transformar qualquer app seu em APK:
1. deixe o app pronto
2. publique online
3. conecte banco externo
4. configure chaves
5. crie um Android com WebView, se for web
6. gere APK
7. envie o APK por link, Drive ou mensagem
8. instale no celular sem Play Store

---

## 18. Observação importante
Se você quiser um app “privado”, o mais comum é:
- não publicar na Play Store
- mandar APK por link fechado
- proteger com senha
- deixar só para quem você quiser

Se quiser, eu posso fazer uma segunda versão deste manual em formato de checklist ainda mais simples, com “clique aqui, depois aqui”, para você repetir em todos os projetos.

---

# 📄 MANUAL_APK_ORIENTADO.md

# Manual orientado para organizar, corrigir e transformar seus apps em APK

## 1. Para que serve este manual

Este manual é para você usar em qualquer app seu, quando:
- um pedaço funciona
- outro pedaço não funciona
- você quer juntar tudo
- você quer transformar o resultado em APK
- você quer instalar no celular sem Play Store

A ideia é simples:
1. descobrir o que cada app faz bem
2. separar o que presta de cada um
3. montar uma versão única e estável
4. publicar essa versão na internet
5. gerar o APK
6. baixar e instalar no celular

---

## 2. Primeiro: entender que tipo de app você tem

### Caso A: app web
É o caso mais fácil.
Exemplo:
- site feito em React
- sistema no navegador
- painel com banco de dados
- app que abre em URL

### Caso B: app mobile nativo
Exemplo:
- Flutter
- React Native
- Ionic
- Capacitor
- Android nativo

### Caso C: app misturado ou quebrado em partes
Exemplo:
- um app tem o login bom
- outro tem o layout bom
- outro tem o banco funcionando
- nenhum está completo sozinho

Nesse caso, você não “conserta na força”.
Você pega as partes boas e monta uma base única.

---

## 3. Regra principal para não se perder

Sempre faça esta pergunta:

### O app é web ou é mobile?

#### Se for web:
- o caminho é publicar online
- depois criar APK com WebView

#### Se for mobile nativo:
- o caminho é abrir o projeto dele na ferramenta certa
- depois gerar APK pelo próprio sistema

#### Se for híbrido:
- você usa a ferramenta do próprio projeto
- normalmente não precisa inventar outra coisa do zero

---

## 4. O que você precisa salvar de cada app

Se você tem vários apps e cada um funciona em partes diferentes, guarde isso:

### Do app 1
- login
- visual
- telas principais

### Do app 2
- banco de dados
- rotas da API
- salvar dados

### Do app 3
- botões
- relatórios
- exportação
- envio de arquivos

### Do app 4
- IA
- integração externa
- permissões

O objetivo é montar uma lista do tipo:
- isso funciona bem
- isso é aproveitável
- isso é lixo e precisa refazer

---

## 5. O que você deve me trazer quando voltar aqui

Se você quiser que eu te ajude depois, o ideal é trazer:
- o projeto principal
- a lista do que funciona em cada app
- os erros que aparecem
- prints da tela
- URLs, se já existir site online
- variáveis/chaves usadas
- tipo do projeto: web, Android, Flutter, React Native, etc.

Se puder, fale assim:

```text
App A: login funciona, banco não funciona
App B: banco funciona, layout feio
App C: telas boas, mas não salva
```

Isso facilita muito.

---

## 6. O que fazer quando você tem várias partes boas em apps diferentes

### Passo 1: listar tudo
Faça uma lista simples:
- app 1: o que ele faz bem
- app 2: o que ele faz bem
- app 3: o que ele faz bem

### Passo 2: escolher o app base
Escolha o que tiver:
- melhor estrutura
- melhor banco
- melhor login
- menos erro

### Passo 3: copiar só o que presta
Pegue do outro app apenas:
- tela boa
- função boa
- fluxo bom
- componente útil

### Passo 4: juntar tudo na base escolhida
Aí você vai montando peça por peça.

### Passo 5: testar
Depois de cada mudança, testar de novo.

---

## 7. Como decidir o que aproveitar

### Aproveite quando:
- o código já funciona
- a tela já está boa
- a função já salva corretamente
- a integração já responde certo

### Não aproveite quando:
- o código está muito quebrado
- a lógica duplica tudo
- o app trava ao abrir
- o app não consegue salvar nada

---

## 8. Ordem correta de organização

Você perguntou onde ir primeiro.
A ordem mais segura é esta:

### Etapa 1 — web primeiro
- arrumar o app web
- arrumar o banco
- arrumar login
- arrumar as telas

### Etapa 2 — publicar online
- colocar em uma URL pública

### Etapa 3 — só depois pensar no APK
- criar a versão Android
- colocar WebView se for web
- gerar o APK

Não comece pelo APK se o app ainda está bagunçado.

---

## 9. Onde você mexe dependendo do tipo do projeto

### Se for app web
Você mexe em:
- frontend
- backend
- banco
- variáveis de ambiente
- URL pública

### Se for app mobile nativo
Você mexe em:
- projeto Android/Flutter/React Native
- tela principal
- permissões
- build APK

### Se for app híbrido
Você mexe em:
- configuração do projeto
- URL/API
- build final

---

## 10. Como transformar em APK sem Play Store

Sim, dá para fazer sem Play Store.

### Jeitos comuns:
- link direto de download
- Google Drive
- site privado
- envio por WhatsApp
- envio por Telegram
- envio por e-mail

### Para uso privado:
- deixe o arquivo protegido
- mande só para quem você quiser
- não publique em loja pública

---

## 11. Se você quer baixar direto do site

Pode fazer assim:
1. criar uma página privada
2. colocar o APK lá
3. colocar senha, se quiser
4. mostrar botão de download
5. a pessoa baixa pelo navegador

Fluxo:

```text
site privado -> botão de download -> APK -> instalar no celular
```

---

## 12. Como funciona o banco

O banco não vai dentro do APK.
Ele fica online.

O que o APK faz:
- abre o site
- envia cliques e dados
- mostra respostas

Quem fala com o banco:
- o backend do seu app

Variável mais comum:
- `DATABASE_URL`

Outras que você pode precisar:
- `SESSION_SECRET`
- `APP_PASSWORD`
- chaves da IA
- URL da API

---

## 13. Checklist de organização dos seus apps

Para cada app, escreva:
- nome do app
- tipo: web, mobile, híbrido
- o que funciona
- o que não funciona
- o que você quer salvar dele
- se tem banco
- se tem login
- se tem IA
- se já está online

Exemplo:

```text
App 1
- web
- login funciona
- banco falha
- layout bom

App 2
- web
- banco funciona
- tela ruim
- quero aproveitar o banco
```

---

## 14. Quando pedir ajuda de novo

Quando voltar, me mande nesse formato:

```text
App A: web
Funciona: login, telas
Falha: salvar dados
Quero aproveitar: login

App B: mobile
Funciona: banco, exportação
Falha: layout
Quero aproveitar: banco
```

Aí fica fácil eu te dizer:
- o que juntar
- onde mexer
- qual base usar
- como virar APK

---

## 15. Resumo muito simples

### Se é web:
- arruma
- publica
- abre no APK com WebView

### Se é mobile:
- abre no projeto certo
- recompila
- gera APK

### Se são vários apps quebrados em partes:
- pega o melhor de cada um
- monta uma base única
- testa
- publica
- transforma em APK

---

## 16. Regra final para você não se perder

Nunca tente fazer tudo de uma vez.
Faça nesta ordem:
1. entender o tipo do app
2. separar o que funciona
3. escolher a base
4. juntar as partes boas
5. publicar a versão final
6. gerar APK
7. mandar o APK por link privado ou Drive

---

## 17. Fechamento

Esse manual serve para qualquer app seu, desde que você consiga responder estas três perguntas:
- o app é web ou mobile?
- o que funciona nele?
- o que você quer aproveitar?

Se quiser, eu posso fazer depois uma versão ainda mais mastigada, tipo:
- onde clicar
- o que copiar
- o que colar
- o que abrir primeiro
para você usar como roteiro de trabalho.
# Manual completo para transformar seus apps em APK

## 1. A ideia principal

Você não vai “transformar qualquer site em APK mágico”.
O caminho certo quase sempre é este:

1. deixar o app funcionando como web
2. publicar esse app na internet
3. criar um app Android que abre o site dentro de uma tela interna
4. gerar o APK
5. instalar no celular

Isso serve para muitos apps seus, principalmente os que já rodam no navegador.

---

## 2. Que tipo de app entra nisso?

### Apps que funcionam bem assim
- painéis web
- sistemas internos
- assistentes com login
- apps com banco de dados
- dashboards
- CRMs
- apps de formulário
- apps administrativos

### Apps que são mais difíceis
- jogos 3D pesados
- apps que dependem muito de hardware do celular
- apps que precisam de câmera, Bluetooth, GPS em tempo real, push, etc.
- apps que foram feitos para funcionar 100% offline

Se o seu app já é web, normalmente dá para fazer.
Se ele já é mobile, talvez o caminho mude.

---

## 3. O que você precisa ter antes

### 3.1 App principal funcionando
Seu app precisa abrir sem erro no navegador.

Teste isso:
- abre a página inicial?
- login funciona?
- salva dados?
- busca dados?
- não quebra no celular?

### 3.2 Banco de dados online
Se o app salva informações, o banco não fica “dentro do APK”.
Ele fica online, por exemplo PostgreSQL.

### 3.3 Variáveis e chaves
Normalmente você vai precisar:
- `DATABASE_URL`
- `SESSION_SECRET`
- `APP_PASSWORD` se tiver senha
- chaves de IA, se usar IA
- URL da API, se o app falar com serviços externos

### 3.4 URL pública
O app precisa estar acessível na internet.
Exemplo:
- `https://seuapp.com`
- `https://meuprojeto.vercel.app`

Essa URL é o que o APK vai abrir.

### 3.5 Nome e ícone
Você precisa de:
- nome do app
- ícone 512x512
- talvez splash screen

---

## 4. O que você NÃO deve fazer

- não colocar banco dentro do APK
- não apagar o projeto original
- não mexer sem backup
- não esconder chaves no frontend
- não tentar usar só PWA se você quer APK de verdade
- não misturar tudo no mesmo projeto sem saber o que é web e o que é Android

---

## 5. Como funciona de verdade

### Estrutura ideal
```text
Celular -> APK Android -> WebView -> site/app web -> banco online
```

### O que isso quer dizer
- o APK é só a “casca” Android
- o conteúdo real continua sendo seu site/app
- o banco continua no servidor
- o celular só mostra e interage

---

## 6. O que você precisa trazer do seu app

### Do projeto web
- frontend
- backend
- assets
- ícones
- arquivos de build
- rotas da API

### Do banco
- `DATABASE_URL`
- nome do banco
- usuário
- senha
- host
- tabelas já criadas

### Das chaves
- `SESSION_SECRET`
- chave da IA
- URL da IA
- modelo da IA
- outras chaves usadas pelo app

### Do visual
- nome do app
- ícone
- cor principal
- tela inicial

---

## 7. Passo a passo para qualquer app seu

### Passo 1 — arrume o app web
Antes de pensar em APK, faça isso:
- abrir normalmente
- testar botões
- testar login
- testar banco
- testar telas no celular

### Passo 2 — publique o app
Você precisa subir o app em algum lugar com URL pública.
Pode ser um serviço de hospedagem que aceite Node, ou uma plataforma que já hospede frontend/backend.

### Passo 3 — configure o banco
Se o app usa dados, crie um banco PostgreSQL online.
Depois preencha a variável:
- `DATABASE_URL`

### Passo 4 — configure as chaves
Coloque no ambiente da hospedagem:
- `DATABASE_URL`
- `SESSION_SECRET`
- `APP_PASSWORD`
- chaves da IA
- URL da API

### Passo 5 — crie o projeto Android
No Android Studio:
1. criar projeto novo
2. escolher “Empty Activity”
3. nomear o app
4. definir o pacote
5. habilitar internet

### Passo 6 — criar WebView
A WebView abre o endereço do app.
Exemplo:
- `https://seuapp.com`

### Passo 7 — colocar identidade visual
- troque o ícone padrão
- coloque o nome do app
- ajuste a cor do aplicativo

### Passo 8 — testar
Teste tudo no celular:
- abrir app
- login
- carregar dados
- salvar dados
- enviar arquivos
- telas pequenas

### Passo 9 — gerar o APK
No Android Studio, gerar APK.
Depois pegar o arquivo `.apk`.

### Passo 10 — instalar no celular
Mandar o APK para o celular e instalar.
Talvez precise permitir instalação de fontes desconhecidas.

---

## 8. Se o app for web, mobile ou qualquer um

### Se for app web
Este é o caso mais fácil.
Você faz APK com WebView.

### Se for app mobile já pronto
Se já for app Android/iPhone, pode ser diferente.
Às vezes você não faz WebView.
Às vezes você só recompila o projeto.

### Se for app híbrido
Se for algo tipo React Native, Flutter, Ionic, Capacitor:
- normalmente você recompila o app
- pode gerar APK mais direto
- pode não precisar WebView manual

### Se for app antigo ou muito customizado
Talvez precise refazer a base.

---

## 9. Como saber qual caminho usar

### Caminho A — WebView
Use se o seu app for web normal.

### Caminho B — recompilar projeto mobile
Use se o app já foi feito em Flutter, React Native, Capacitor, Ionic ou Android nativo.

### Caminho C — refazer a base
Use se o app não tiver estrutura boa para APK.

---

## 10. Distribuição fora da Play Store

Você perguntou se dá para baixar sem Play Store.
Sim, dá.

### Formas comuns
- baixar o APK por link direto
- enviar por Drive
- enviar por WhatsApp
- enviar por Telegram
- enviar por e-mail
- baixar por site privado

### O que é melhor para app privado
Se o app é pessoal ou privado, o mais comum é:
- hospedar o APK em um link privado
- proteger com senha
- mandar só para quem você quiser

### Exemplo de fluxo privado
```text
Seu site privado -> link do APK -> usuário baixa -> instala
```

---

## 11. Como enviar o APK direto para a pessoa

### Opção 1 — Google Drive
1. subir o APK no Drive
2. deixar como “qualquer pessoa com o link”
3. mandar o link

### Opção 2 — site próprio
1. colocar o APK numa página privada
2. proteger com senha
3. a pessoa baixa pelo navegador

### Opção 3 — compartilhamento direto
- WhatsApp
- Telegram
- E-mail

---

## 12. Se você não quer Play Store
Isso é normal.
Você pode:
- distribuir o APK direto
- não publicar na loja
- instalar manualmente

Mas o celular pode mostrar aviso de segurança.
Isso é normal em APK fora da loja.

---

## 13. O que fazer no seu caso

Se o seu app já é web e tem banco:
1. deixe ele funcionando online
2. configure banco externo
3. crie APK Android separado
4. abra o site dentro do APK
5. gere o APK
6. mande o arquivo para quem quiser

Se o seu app já for mobile:
1. descubra qual tecnologia ele usa
2. veja se recompila direto
3. se não der, faça a base Android

---

## 14. Checklist simples para repetir em todos os seus apps

- [ ] o app está funcionando
- [ ] o app tem URL pública
- [ ] o banco está online
- [ ] `DATABASE_URL` configurada
- [ ] `SESSION_SECRET` configurada
- [ ] login funcionando
- [ ] ícone pronto
- [ ] nome do app definido
- [ ] projeto Android criado
- [ ] WebView configurada
- [ ] APK gerado
- [ ] APK testado
- [ ] link de download pronto

---

## 15. Erros mais comuns

### Erro 1 — APK sem internet
O app abre vazio porque faltou permissão de internet.

### Erro 2 — banco local improvisado
Quebra tudo quando sai do computador.

### Erro 3 — URL errada
A WebView abre um endereço que não existe.

### Erro 4 — esquecer as chaves
O app até abre, mas não salva ou não autentica.

### Erro 5 — misturar tudo com o original
É melhor separar o app web do APK.

---

## 16. Como pensar em todos os seus aplicativos

Use sempre esta regra:

### Se é web:
- publica online
- abre por WebView
- gera APK

### Se é mobile nativo:
- recompila no sistema certo
- gera APK direto

### Se é híbrido:
- usa a estrutura do próprio projeto
- gera APK pela ferramenta dele

---

## 17. Resumo final bem direto

Para transformar qualquer app seu em APK:
1. deixe o app pronto
2. publique online
3. conecte banco externo
4. configure chaves
5. crie um Android com WebView, se for web
6. gere APK
7. envie o APK por link, Drive ou mensagem
8. instale no celular sem Play Store

---

## 18. Observação importante
Se você quiser um app “privado”, o mais comum é:
- não publicar na Play Store
- mandar APK por link fechado
- proteger com senha
- deixar só para quem você quiser

Se quiser, eu posso fazer uma segunda versão deste manual em formato de checklist ainda mais simples, com “clique aqui, depois aqui”, para você repetir em todos os projetos.

---

# 📄 MANUAL-COMPLETO.md

# DevMobile — Manual Completo de Build
**App:** DevMobile IDE  
**Versão:** 2.8.0  
**Package:** `com.devmobile.ide`  
**Owner Expo:** `maikon12`  
**Project ID:** `57007145-e348-4887-84e6-3c20644f5ec4`

---

## SUMÁRIO

1. [Pré-requisitos](#1-pré-requisitos)
2. [Configurar variáveis de ambiente (.env)](#2-configurar-variáveis-de-ambiente)
3. [Método 1 — EAS Build (Expo) — APK na nuvem](#3-método-1--eas-build-expo)
4. [Método 2 — Capacitor — APK local no PC](#4-método-2--capacitor-apk-local)
5. [Solução de problemas comuns](#5-solução-de-problemas-comuns)
6. [Estrutura do projeto](#6-estrutura-do-projeto)
7. [Chaves de API necessárias](#7-chaves-de-api)

---

## 1. Pré-requisitos

### Para os dois métodos:
- **Node.js 20+** → https://nodejs.org
- **pnpm** → `npm install -g pnpm`
- **Git** → https://git-scm.com

### Só para Método 1 (EAS):
- Conta no **Expo** → https://expo.dev (gratuita)
- **EXPO_TOKEN** → https://expo.dev/accounts/maikon12/settings/access-tokens

### Só para Método 2 (Capacitor):
- **Android Studio** → https://developer.android.com/studio
- **JDK 17+** (vem com Android Studio)
- **Android SDK** configurado (SDK 33 ou superior)

---

## 2. Configurar variáveis de ambiente

### 2.1 Copie o arquivo de exemplo:
```bash
cp .env.example .env
```

### 2.2 Edite o `.env` com suas chaves:

```env
# Modo do app (deixe como cloud para usar o servidor)
EXPO_PUBLIC_APP_MODE=cloud
EXPO_PUBLIC_API_STRATEGY=cloud

# Sua chave de IA favorita (pelo menos uma):
EXPO_PUBLIC_GEMINI_KEY=AIzaSy...       # Grátis: https://aistudio.google.com/apikey
EXPO_PUBLIC_GROQ_KEY=gsk_...           # Grátis: https://console.groq.com
EXPO_PUBLIC_OPENAI_KEY=sk-...          # Pago: https://platform.openai.com
EXPO_PUBLIC_ANTHROPIC_KEY=sk-ant-...   # Pago: https://console.anthropic.com

# GitHub (opcional, para push/import de projetos):
EXPO_PUBLIC_GITHUB_TOKEN=ghp_...
EXPO_PUBLIC_GITHUB_USER=seu_usuario

# EAS (só para Método 1):
EXPO_TOKEN=seu_expo_token_aqui
```

> **Dica grátis:** Use Gemini (Google) ou Groq — ambos têm plano gratuito generoso.

---

## 3. Método 1 — EAS Build (Expo)

Gera o APK na nuvem da Expo. Não precisa de Android Studio instalado.

### 3.1 Instalar dependências:
```bash
# Dentro da pasta do projeto (artifacts/mobile ou raiz se extraiu o zip):
npm install
```

### 3.2 Fazer login no Expo:
```bash
npx eas-cli login
# ou com token:
export EXPO_TOKEN=seu_token_aqui
```

### 3.3 Verificar login:
```bash
npx eas-cli whoami
# Deve mostrar: maikon12
```

### 3.4 Disparar o build (APK):
```bash
EAS_NO_VCS=1 EXPO_TOKEN=$EXPO_TOKEN npx eas-cli build \
  --platform android \
  --profile preview \
  --non-interactive \
  --no-wait
```

> `--no-wait` retorna imediatamente. Acompanhe em:
> https://expo.dev/accounts/maikon12/projects/app-ide/builds

### 3.5 Ver status do build:
```bash
npx eas-cli build:list --platform android --limit 5
```

### 3.6 Quando terminar:
- Acesse o link do build no painel Expo
- Clique em **Download** para baixar o `.apk`
- Transfira para o Android e instale (habilite "fontes desconhecidas" nas configurações)

### Perfis disponíveis no eas.json:
| Perfil | Tipo | Uso |
|--------|------|-----|
| `preview` | APK | Teste rápido, instala direto |
| `development` | APK + Dev Client | Desenvolvimento com hot-reload |
| `production` | AAB | Publicar na Play Store |

---

## 4. Método 2 — Capacitor (APK local)

Gera o APK diretamente no seu PC com Android Studio. **Não usa créditos EAS.**

### 4.1 Pré-requisito: Android Studio
1. Baixe e instale: https://developer.android.com/studio
2. Abra o Android Studio → SDK Manager → instale **Android SDK 33**
3. Configure as variáveis de ambiente:

```bash
# Linux/Mac — adicione no ~/.bashrc ou ~/.zshrc:
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/emulator

# Windows — adicione nas variáveis de sistema:
# ANDROID_HOME = C:\Users\SeuNome\AppData\Local\Android\Sdk
# PATH += %ANDROID_HOME%\platform-tools
```

### 4.2 Instalar dependências:
```bash
npm install
```

### 4.3 Instalar CLI do Capacitor:
```bash
npm install -g @capacitor/cli
```

### 4.4 Gerar o build web (Expo → HTML/JS):
```bash
npx expo export --platform web
```
> Isso cria a pasta `dist/` com o app compilado.

### 4.5 Sincronizar com Capacitor:
```bash
npx cap sync android
```
> Se a pasta `android/` não existir ainda:
> ```bash
> npx cap add android
> npx cap sync android
> ```

### 4.6 Gerar o APK pelo Android Studio:
```bash
npx cap open android
```
Isso abre o Android Studio. Dentro dele:
1. Aguarde o projeto carregar (Gradle sync)
2. Menu: **Build → Build Bundle(s)/APK(s) → Build APK(s)**
3. Quando terminar: clique em **locate** para encontrar o APK

**Localização do APK gerado:**
```
android/app/build/outputs/apk/debug/app-debug.apk
```

### 4.7 Gerar APK de release (assinado):
```bash
# Dentro do Android Studio:
# Build → Generate Signed Bundle/APK → APK → preencha keystore → Release
```

### 4.8 Instalar via linha de comando (se tiver ADB):
```bash
adb install android/app/build/outputs/apk/debug/app-debug.apk
```

---

## 5. Solução de problemas comuns

### EAS Build — "Unable to resolve module react-native"
**Causa:** metro.config.js procurava na pasta errada.
**Status:** JÁ CORRIGIDO no `metro.config.js` deste projeto.

### EAS Build — "Invalid project ID"
```bash
npx eas-cli init
# Confirme: owner=maikon12, slug=app-ide
```

### EAS Build — "Not logged in"
```bash
export EXPO_TOKEN=seu_token
npx eas-cli whoami
```

### Capacitor — "SDK location not found"
1. Crie o arquivo `android/local.properties`:
```
sdk.dir=/home/SEU_USUARIO/Android/Sdk
# Windows: sdk.dir=C\:\\Users\\SEU_USUARIO\\AppData\\Local\\Android\\Sdk
```

### Capacitor — Gradle sync falhou
```bash
cd android
./gradlew clean
cd ..
npx cap sync android
```

### App abre tela branca
- Verifique se o `dist/` foi gerado antes do `cap sync`
- Reexecute: `npx expo export --platform web && npx cap sync android`

### Erro de permissão no Android (instalar APK):
- Vá em Configurações → Segurança → **Instalar apps desconhecidos**
- Habilite para o gerenciador de arquivos ou navegador

---

## 6. Estrutura do projeto

```
artifacts/mobile/           ← Raiz do projeto mobile
├── app/                    ← Telas (Expo Router)
│   └── (tabs)/
│       ├── index.tsx       ← Tela inicial / Explorer de projetos
│       ├── editor.tsx      ← Editor de código (Monaco)
│       ├── ai.tsx          ← Chat com IA
│       ├── terminal.tsx    ← Terminal
│       ├── browser.tsx     ← Navegador embutido
│       ├── tasks.tsx       ← Gerenciador de tarefas
│       ├── plugins.tsx     ← Plugins e extensões
│       ├── pwa.tsx         ← Gerenciador de PWA
│       └── settings.tsx    ← Configurações (tokens, API etc)
├── components/             ← Componentes reutilizáveis
│   ├── APKBuilderModal.tsx ← Modal de build APK (dispara EAS)
│   ├── AIChat.tsx          ← Interface de IA
│   ├── CodeEditor.tsx      ← Editor principal
│   ├── GitHubModal.tsx     ← Push/Import GitHub
│   └── Terminal.tsx        ← Terminal embutido
├── context/
│   └── AppContext.tsx      ← Estado global (projetos, configs)
├── services/
│   ├── githubService.ts    ← Integração GitHub API
│   ├── storageService.ts   ← Persistência local (SQLite)
│   └── runtimeMode.ts      ← Detecção de ambiente
├── app.json                ← Configuração Expo
├── eas.json                ← Perfis de build EAS
├── capacitor.config.ts     ← Configuração Capacitor
├── metro.config.js         ← Config Metro (monorepo-aware)
├── .env.example            ← Modelo de variáveis de ambiente
└── package.json            ← Dependências
```

---

## 7. Chaves de API

### IA (pelo menos uma):

| Provedor | Onde obter | Custo |
|----------|-----------|-------|
| **Google Gemini** | https://aistudio.google.com/apikey | Grátis |
| **Groq** | https://console.groq.com/keys | Grátis |
| OpenAI | https://platform.openai.com/api-keys | Pago |
| Anthropic | https://console.anthropic.com/settings/keys | Pago |
| OpenRouter | https://openrouter.ai/keys | Grátis + Pago |
| xAI / Grok | https://console.x.ai | Pago |

### GitHub (opcional):
- Acesse: https://github.com/settings/tokens
- Crie um token com permissões: `repo`, `workflow`
- Cole em: `EXPO_PUBLIC_GITHUB_TOKEN`

### Expo (só EAS Build):
- Acesse: https://expo.dev/accounts/maikon12/settings/access-tokens
- Crie um token de acesso
- Cole em: `EXPO_TOKEN`

---

## Comandos rápidos (resumo)

```bash
# Instalar tudo:
npm install

# Rodar localmente (precisa do Expo Go no celular):
npx expo start

# Build APK via EAS (nuvem):
EAS_NO_VCS=1 EXPO_TOKEN=seu_token npx eas-cli build --platform android --profile preview

# Build via Capacitor (local):
npx expo export --platform web
npx cap sync android
npx cap open android   # abre Android Studio → Build APK

# Ver builds EAS:
npx eas-cli build:list --platform android --limit 5

# Verificar login EAS:
npx eas-cli whoami
```

---

**DevMobile v2.8.0** | IDE mobile completo para Android

# Como gerar o APK do DevMobile (instalar no celular sem Expo Go)

## O que você precisa
- Computador ou notebook com internet
- Conta gratuita no Expo (expo.dev)
- Node.js instalado (nodejs.org)

---

## Passo a passo

### 1. Crie sua conta gratuita no Expo
Acesse https://expo.dev e clique em **Sign Up** (é grátis).

### 2. Instale o EAS CLI no computador
Abra o terminal (Prompt de Comando ou PowerShell no Windows) e rode:
```
npm install -g eas-cli
```

### 3. Entre na sua conta Expo
```
eas login
```
Digite seu e-mail e senha do expo.dev.

### 4. Vá até a pasta do DevMobile
```
cd DevMobile-CORRIGIDO
```
(ou onde você descompactou o ZIP)

### 5. Gere o APK na nuvem (GRÁTIS)
```
eas build --platform android --profile preview
```

Responda as perguntas:
- "Would you like to automatically create an EAS project?" → **Y**
- "Generate a new Android Keystore?" → **Y**

O processo leva uns **15 a 20 minutos** na nuvem da Expo.

### 6. Baixe e instale o APK
Quando terminar, o terminal vai mostrar um link para baixar o `.apk`.
Transfira o arquivo para o celular e instale.

> No Android: Configurações → Segurança → Permitir fontes desconhecidas

---

## Plano gratuito da Expo
- 30 builds por mês gratuitamente
- APK gerado na nuvem sem precisar instalar Android Studio
- Não precisa do Replit para nada

---

## Dúvidas?
O APK gerado é um app real, independente, sem precisar de Expo Go nem Replit.
Funciona igual qualquer app instalado da Play Store.


# DevMobile — Plano de Arquitetura Local
**Versão 2.6.0 | Documento principal de referência**

---

## OBJETIVO PRINCIPAL

O DevMobile é um IDE completo que roda **diretamente no celular**.
Todos os dados são salvos **no próprio celular** (AsyncStorage).
O app **não depende do servidor Replit** para funcionar — o Replit é apenas ambiente de desenvolvimento.

---

## ONDE OS DADOS SÃO SALVOS

**Tudo fica salvo no celular, dentro do app, em AsyncStorage:**

| O que | Chave no AsyncStorage |
|---|---|
| Projetos + arquivos | `@devmobile/projects` |
| Provedores de IA | `@devmobile/ai_providers` |
| Config Git/GitHub | `@devmobile/git_configs` |
| Configurações | `@devmobile/settings` |
| Memória da Jasmim | `@devmobile/ai_memory` |
| Projeto/arquivo ativos | `@devmobile/active_project_id` |

Salvamento automático: a cada 1,5 segundos durante digitação + imediatamente ao trocar de arquivo + imediatamente ao fechar/minimizar o app (`AppState`).

---

## MODOS DE OPERAÇÃO

### Modo LOCAL (padrão — sem nenhum servidor)
O que funciona SEM o servidor Replit:
- Editor de código completo (com syntax highlight)
- Todos os projetos e arquivos
- Gerenciador de projetos
- GitHub / GitLab (clone, push, pull) — API direto do GitHub, sem backend
- Assistente de IA Jasmim — com qualquer provedor configurado
- IA Gratuita (Gemini Cortesia) — sem precisar de chave
- Tarefas (Taski)
- Checkpoints / histórico
- Exportar ZIP
- Importar ZIP / TAR / arquivos
- Preview HTML local
- Playground HTML
- Manual completo

### Modo REMOTO (opcional — com servidor)
Funciona APENAS se houver servidor configurado (Replit ativo, ou Termux local):
- Terminal Linux real
- Preview de servidor (Node.js / Python rodando)
- VS Code (code-server) via WebView
- Upload/download de arquivos para o servidor
- Banco de dados remoto (Neon/PostgreSQL)

---

## CONFIGURAÇÃO DE PORTAS

```
Porta local padrão (API/terminal): 8080
Porta code-server (VS Code):       3001
Porta preview:                     8080

URL local (Termux ou API no celular):
  http://127.0.0.1:8080

URL auto-detectada pelo app (prioridade):
  1. EXPO_PUBLIC_API_BASE_URL  (env var fixa — se definida)
  2. customServerUrl           (configurado nas settings do app)
  3. http://localhost:8080     (Termux local — ping automático)
  4. https://<EXPO_PUBLIC_DOMAIN> (servidor Replit — fallback)
  5. vazio                     (modo offline puro)
```

**IMPORTANTE:** A porta correta para o servidor local é **8080**, não 18115.
O arquivo `runtimeMode.ts` foi corrigido para usar 8080 como padrão.

---

## EDITORES E VISUALIZADORES (funcionam sem o servidor Replit)

### Editor local embutido
- Componente `CodeEditor.tsx`
- Syntax highlighting para JS, TS, Python, HTML, CSS, JSON, etc.
- Auto-save robusto (1,5s + troca de arquivo + background)
- **Roda 100% local, sem nenhum servidor**

### VS Code Web (via WebView — sem instalar nada)
- URL: `https://github.dev/{usuario}/{repo}`
- Roda no navegador/WebView do celular
- Requer internet (acessa github.dev), mas NÃO requer o servidor Replit
- Disponível na aba "Push para GitHub" após enviar o projeto

### StackBlitz (via WebView — sem instalar nada)
- URL: `https://stackblitz.com/github/{usuario}/{repo}`
- VS Code + Node.js + npm rodando no navegador
- Requer internet, NÃO requer o servidor Replit

### Gitpod (via WebView — sem instalar nada)
- URL: `https://gitpod.io/#https://github.com/{usuario}/{repo}`
- Terminal Linux completo (50h grátis/mês)
- Requer internet, NÃO requer o servidor Replit

### code-server real (VS Code completo — requer servidor local)
- Precisa do processo `code-server` rodando localmente
- No Replit: roda na porta 3001, proxied pelo api-server
- No celular: possível via Termux (futuro)
- Sem processo servindo = sem code-server. Não tem como contornar.

---

## TERMINAL

### Sem servidor (modo atual no APK)
- Mostra banner "Sem servidor"
- Permite digitar e copiar comandos (para colar no Termux separado)
- Não trava nem mostra tela vermelha

### Com servidor Termux (futuro)
- Instalar Termux pelo F-Droid (NÃO pela Play Store — versão desatualizada)
- Configurar servidor local na porta 8080
- O app detecta automaticamente via ping em `localhost:8080`

### Com servidor Replit (desenvolvimento)
- URL: `https://<seu-domínio>.replit.dev`
- Configurar em Settings > URL do servidor customizado

---

## GITHUB / REPOSITÓRIO (funciona sem o servidor Replit)

O GitHub é chamado **diretamente** pelo app, sem passar pelo backend:
- Clone público/privado → `api.github.com` direto
- Push → `api.github.com` direto
- GitHub Pages → `api.github.com` direto
- Arquivos binários → armazenados como base64

Token necessário apenas para repos privados e para push/Pages.

---

## ARQUIVOS CRÍTICOS

```
artifacts/mobile/
├── context/AppContext.tsx        — persistência, projetos, arquivos, save
├── components/CodeEditor.tsx     — editor local, auto-save robusto
├── hooks/useApiBase.ts           — URL da API (local/remoto/offline)
├── services/apiBase.ts           — lógica de URL por estratégia
├── services/runtimeMode.ts       — portas e modo de operação (PORTA: 8080)
├── services/githubService.ts     — GitHub direto (sem backend)
├── components/Terminal.tsx       — terminal (graceful sem servidor)
├── components/PreviewPanel.tsx   — preview (graceful sem servidor)
├── components/VSCodeView.tsx     — code-server WebView
├── app/(tabs)/plugins.tsx        — plugins (modo simulação sem servidor)
├── app/(tabs)/settings.tsx       — configurações locais
└── app.json                      — v2.6.0, versionCode 34, owner maikon1
```

---

## RESULTADO ESPERADO DO APK

- App abre sem depender do servidor Replit
- Editor funciona 100% offline
- Projetos e arquivos salvos no celular (não somem ao fechar)
- GitHub funciona direto (clone, push, Pages)
- Terminal mostra aviso elegante quando sem servidor
- VS Code / StackBlitz / Gitpod abrem no navegador após push para GitHub
- IA funciona com provedor configurado (Gemini Cortesia é gratuito sem chave)

---

## BUILD EAS

```bash
cd artifacts/mobile
EAS_NO_VCS=1 EAS_SKIP_AUTO_FINGERPRINT=1 \
  eas build --platform android --profile preview --non-interactive --no-wait
```

Conta: maikon1 (meulegale1@gmail.com)
Projeto EAS: 494d3229-54ec-4f5e-842e-93cc706a6b21
Acompanhar: https://expo.dev/accounts/maikon1/projects/app-ide/builds

# DevMobile — Manual Completo de Build
**App:** DevMobile IDE  
**Versão:** 2.8.0  
**Package:** `com.devmobile.ide`  
**Owner Expo:** `maikon12`  
**Project ID:** `57007145-e348-4887-84e6-3c20644f5ec4`

---

## SUMÁRIO

1. [Pré-requisitos](#1-pré-requisitos)
2. [Configurar variáveis de ambiente (.env)](#2-configurar-variáveis-de-ambiente)
3. [Método 1 — EAS Build (Expo) — APK na nuvem](#3-método-1--eas-build-expo)
4. [Método 2 — Capacitor — APK local no PC](#4-método-2--capacitor-apk-local)
5. [Solução de problemas comuns](#5-solução-de-problemas-comuns)
6. [Estrutura do projeto](#6-estrutura-do-projeto)
7. [Chaves de API necessárias](#7-chaves-de-api)

---

## 1. Pré-requisitos

### Para os dois métodos:
- **Node.js 20+** → https://nodejs.org
- **pnpm** → `npm install -g pnpm`
- **Git** → https://git-scm.com

### Só para Método 1 (EAS):
- Conta no **Expo** → https://expo.dev (gratuita)
- **EXPO_TOKEN** → https://expo.dev/accounts/maikon12/settings/access-tokens

### Só para Método 2 (Capacitor):
- **Android Studio** → https://developer.android.com/studio
- **JDK 17+** (vem com Android Studio)
- **Android SDK** configurado (SDK 33 ou superior)

---

## 2. Configurar variáveis de ambiente

### 2.1 Copie o arquivo de exemplo:
```bash
cp .env.example .env
```

### 2.2 Edite o `.env` com suas chaves:

```env
# Modo do app (deixe como cloud para usar o servidor)
EXPO_PUBLIC_APP_MODE=cloud
EXPO_PUBLIC_API_STRATEGY=cloud

# Sua chave de IA favorita (pelo menos uma):
EXPO_PUBLIC_GEMINI_KEY=AIzaSy...       # Grátis: https://aistudio.google.com/apikey
EXPO_PUBLIC_GROQ_KEY=gsk_...           # Grátis: https://console.groq.com
EXPO_PUBLIC_OPENAI_KEY=sk-...          # Pago: https://platform.openai.com
EXPO_PUBLIC_ANTHROPIC_KEY=sk-ant-...   # Pago: https://console.anthropic.com

# GitHub (opcional, para push/import de projetos):
EXPO_PUBLIC_GITHUB_TOKEN=ghp_...
EXPO_PUBLIC_GITHUB_USER=seu_usuario

# EAS (só para Método 1):
EXPO_TOKEN=seu_expo_token_aqui
```

> **Dica grátis:** Use Gemini (Google) ou Groq — ambos têm plano gratuito generoso.

---

## 3. Método 1 — EAS Build (Expo)

Gera o APK na nuvem da Expo. Não precisa de Android Studio instalado.

### 3.1 Instalar dependências:
```bash
# Dentro da pasta do projeto (artifacts/mobile ou raiz se extraiu o zip):
npm install
```

### 3.2 Fazer login no Expo:
```bash
npx eas-cli login
# ou com token:
export EXPO_TOKEN=seu_token_aqui
```

### 3.3 Verificar login:
```bash
npx eas-cli whoami
# Deve mostrar: maikon12
```

### 3.4 Disparar o build (APK):
```bash
EAS_NO_VCS=1 EXPO_TOKEN=$EXPO_TOKEN npx eas-cli build \
  --platform android \
  --profile preview \
  --non-interactive \
  --no-wait
```

> `--no-wait` retorna imediatamente. Acompanhe em:
> https://expo.dev/accounts/maikon12/projects/app-ide/builds

### 3.5 Ver status do build:
```bash
npx eas-cli build:list --platform android --limit 5
```

### 3.6 Quando terminar:
- Acesse o link do build no painel Expo
- Clique em **Download** para baixar o `.apk`
- Transfira para o Android e instale (habilite "fontes desconhecidas" nas configurações)

### Perfis disponíveis no eas.json:
| Perfil | Tipo | Uso |
|--------|------|-----|
| `preview` | APK | Teste rápido, instala direto |
| `development` | APK + Dev Client | Desenvolvimento com hot-reload |
| `production` | AAB | Publicar na Play Store |

---

## 4. Método 2 — Capacitor (APK local)

Gera o APK diretamente no seu PC com Android Studio. **Não usa créditos EAS.**

### 4.1 Pré-requisito: Android Studio
1. Baixe e instale: https://developer.android.com/studio
2. Abra o Android Studio → SDK Manager → instale **Android SDK 33**
3. Configure as variáveis de ambiente:

```bash
# Linux/Mac — adicione no ~/.bashrc ou ~/.zshrc:
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/emulator

# Windows — adicione nas variáveis de sistema:
# ANDROID_HOME = C:\Users\SeuNome\AppData\Local\Android\Sdk
# PATH += %ANDROID_HOME%\platform-tools
```

### 4.2 Instalar dependências:
```bash
npm install
```

### 4.3 Instalar CLI do Capacitor:
```bash
npm install -g @capacitor/cli
```

### 4.4 Gerar o build web (Expo → HTML/JS):
```bash
npx expo export --platform web
```
> Isso cria a pasta `dist/` com o app compilado.

### 4.5 Sincronizar com Capacitor:
```bash
npx cap sync android
```
> Se a pasta `android/` não existir ainda:
> ```bash
> npx cap add android
> npx cap sync android
> ```

### 4.6 Gerar o APK pelo Android Studio:
```bash
npx cap open android
```
Isso abre o Android Studio. Dentro dele:
1. Aguarde o projeto carregar (Gradle sync)
2. Menu: **Build → Build Bundle(s)/APK(s) → Build APK(s)**
3. Quando terminar: clique em **locate** para encontrar o APK

**Localização do APK gerado:**
```
android/app/build/outputs/apk/debug/app-debug.apk
```

### 4.7 Gerar APK de release (assinado):
```bash
# Dentro do Android Studio:
# Build → Generate Signed Bundle/APK → APK → preencha keystore → Release
```

### 4.8 Instalar via linha de comando (se tiver ADB):
```bash
adb install android/app/build/outputs/apk/debug/app-debug.apk
```

---

## 5. Solução de problemas comuns

### EAS Build — "Unable to resolve module react-native"
**Causa:** metro.config.js procurava na pasta errada.
**Status:** JÁ CORRIGIDO no `metro.config.js` deste projeto.

### EAS Build — "Invalid project ID"
```bash
npx eas-cli init
# Confirme: owner=maikon12, slug=app-ide
```

### EAS Build — "Not logged in"
```bash
export EXPO_TOKEN=seu_token
npx eas-cli whoami
```

### Capacitor — "SDK location not found"
1. Crie o arquivo `android/local.properties`:
```
sdk.dir=/home/SEU_USUARIO/Android/Sdk
# Windows: sdk.dir=C\:\\Users\\SEU_USUARIO\\AppData\\Local\\Android\\Sdk
```

### Capacitor — Gradle sync falhou
```bash
cd android
./gradlew clean
cd ..
npx cap sync android
```

### App abre tela branca
- Verifique se o `dist/` foi gerado antes do `cap sync`
- Reexecute: `npx expo export --platform web && npx cap sync android`

### Erro de permissão no Android (instalar APK):
- Vá em Configurações → Segurança → **Instalar apps desconhecidos**
- Habilite para o gerenciador de arquivos ou navegador

---

## 6. Estrutura do projeto

```
artifacts/mobile/           ← Raiz do projeto mobile
├── app/                    ← Telas (Expo Router)
│   └── (tabs)/
│       ├── index.tsx       ← Tela inicial / Explorer de projetos
│       ├── editor.tsx      ← Editor de código (Monaco)
│       ├── ai.tsx          ← Chat com IA
│       ├── terminal.tsx    ← Terminal
│       ├── browser.tsx     ← Navegador embutido
│       ├── tasks.tsx       ← Gerenciador de tarefas
│       ├── plugins.tsx     ← Plugins e extensões
│       ├── pwa.tsx         ← Gerenciador de PWA
│       └── settings.tsx    ← Configurações (tokens, API etc)
├── components/             ← Componentes reutilizáveis
│   ├── APKBuilderModal.tsx ← Modal de build APK (dispara EAS)
│   ├── AIChat.tsx          ← Interface de IA
│   ├── CodeEditor.tsx      ← Editor principal
│   ├── GitHubModal.tsx     ← Push/Import GitHub
│   └── Terminal.tsx        ← Terminal embutido
├── context/
│   └── AppContext.tsx      ← Estado global (projetos, configs)
├── services/
│   ├── githubService.ts    ← Integração GitHub API
│   ├── storageService.ts   ← Persistência local (SQLite)
│   └── runtimeMode.ts      ← Detecção de ambiente
├── app.json                ← Configuração Expo
├── eas.json                ← Perfis de build EAS
├── capacitor.config.ts     ← Configuração Capacitor
├── metro.config.js         ← Config Metro (monorepo-aware)
├── .env.example            ← Modelo de variáveis de ambiente
└── package.json            ← Dependências
```

---

## 7. Chaves de API

### IA (pelo menos uma):

| Provedor | Onde obter | Custo |
|----------|-----------|-------|
| **Google Gemini** | https://aistudio.google.com/apikey | Grátis |
| **Groq** | https://console.groq.com/keys | Grátis |
| OpenAI | https://platform.openai.com/api-keys | Pago |
| Anthropic | https://console.anthropic.com/settings/keys | Pago |
| OpenRouter | https://openrouter.ai/keys | Grátis + Pago |
| xAI / Grok | https://console.x.ai | Pago |

### GitHub (opcional):
- Acesse: https://github.com/settings/tokens
- Crie um token com permissões: `repo`, `workflow`
- Cole em: `EXPO_PUBLIC_GITHUB_TOKEN`

### Expo (só EAS Build):
- Acesse: https://expo.dev/accounts/maikon12/settings/access-tokens
- Crie um token de acesso
- Cole em: `EXPO_TOKEN`

---

## Comandos rápidos (resumo)

```bash
# Instalar tudo:
npm install

# Rodar localmente (precisa do Expo Go no celular):
npx expo start

# Build APK via EAS (nuvem):
EAS_NO_VCS=1 EXPO_TOKEN=seu_token npx eas-cli build --platform android --profile preview

# Build via Capacitor (local):
npx expo export --platform web
npx cap sync android
npx cap open android   # abre Android Studio → Build APK

# Ver builds EAS:
npx eas-cli build:list --platform android --limit 5

# Verificar login EAS:
npx eas-cli whoami
```

---

**DevMobile v2.8.0** | IDE mobile completo para Android

---

# 📄 MANUAL.1.0.md

# SK Jurídico — Manual Completo

**Versão:** 1.0  
**Data:** 2025  
**Público:** Desenvolvedores e operadores do sistema

---

## 1. Visão Geral

O **SK Jurídico** é um assistente jurídico com IA voltado para advogados brasileiros. Ele gera petições, minutas, pareceres e outros documentos jurídicos com formatação ABNT automática, usando modelos de linguagem como Gemini, OpenAI, Groq, Perplexity e qualquer provedor compatível com OpenAI.

**Funcionalidades principais:**
- Geração de documentos jurídicos com IA (streaming em tempo real)
- Editor TipTap v3 com formatação ABNT
- Importação de PDF, DOCX, HTML, XML, TXT (até 150 MB)
- Exportação para DOCX
- Busca de jurisprudência no DataJud CNJ
- Biblioteca de ementas e modelos de prompt
- Histórico de gerações
- Assistente de código web (HTML/CSS/JS com preview)
- Auditoria financeira, comunicações CNJ, tramitação processual
- Proteção por senha
- PWA instalável no celular e desktop

---

## 2. Estrutura de Pastas

```
sk-juridico/
├── artifacts/
│   ├── api-server/          # Backend Express 5 (porta 8080)
│   │   ├── src/
│   │   │   ├── app.ts       # Entry point, middlewares, sessão
│   │   │   ├── storage.ts   # Camada de dados (PostgreSQL + fallback memória)
│   │   │   ├── local-config.ts  # Config local em arquivo JSON
│   │   │   └── routes/
│   │   │       ├── ai.ts          # Streaming SSE de IA
│   │   │       ├── upload.ts      # Upload PDF/DOCX/HTML/TXT (150 MB)
│   │   │       ├── crud.ts        # CRUD genérico
│   │   │       ├── settings.ts    # Configurações, auth, DB, TTS, DOCX
│   │   │       ├── jurisprudencia.ts  # DataJud CNJ
│   │   │       └── extra.ts       # JWT, exportação, pesquisa web
│   │   ├── build.mjs        # Build esbuild (bundle CJS)
│   │   └── package.json
│   │
│   └── assistente-juridico/ # Frontend React + Vite (porta dinâmica)
│       ├── public/
│       │   ├── manifest.json    # PWA manifest
│       │   ├── sw.js            # Service Worker (cache offline)
│       │   ├── favicon.svg
│       │   └── robots.txt
│       ├── src/
│       │   ├── pages/           # Todas as páginas da aplicação
│       │   ├── components/      # Componentes reutilizáveis
│       │   │   └── tiptap-editor.tsx  # Editor principal
│       │   └── lib/
│       │       └── legal-formatter.ts # Conversor texto → HTML ABNT
│       ├── index.html           # HTML com PWA meta tags
│       └── vite.config.ts
│
├── lib/
│   └── db/
│       └── src/schema/index.ts  # Schema Drizzle (fonte da verdade)
│
├── scripts/
│   └── export-zip.sh            # Gera ZIP do projeto
│
├── .env.example                 # Template de variáveis de ambiente
├── MANUAL.md                    # Este arquivo
└── pnpm-workspace.yaml
```

---

## 3. Tecnologias Utilizadas

| Camada | Tecnologia |
|--------|-----------|
| Runtime | Node.js 24 |
| Gerenciador | pnpm workspaces |
| Linguagem | TypeScript 5.9 |
| Frontend | React 18 + Vite |
| Roteamento | Wouter |
| Estado/fetch | TanStack Query |
| UI | Tailwind CSS + shadcn/ui |
| Editor | TipTap v3 |
| Backend | Express 5 |
| ORM | Drizzle ORM |
| Banco | PostgreSQL (Neon / Supabase / Railway / local) |
| Validação | Zod v4 + drizzle-zod |
| IA | @google/genai (Gemini), openai (OpenAI/Groq/OpenRouter/etc) |
| PDF | pdfjs-dist (extração de texto) |
| Word | mammoth (extração) + docx (exportação) |
| Build | esbuild (CJS bundle) |
| PWA | Service Worker + Web App Manifest |

---

## 4. Variáveis de Ambiente

Copie `.env.example` para `.env` e preencha:

```bash
cp .env.example .env
```

### Obrigatórias para produção

| Variável | Descrição |
|----------|-----------|
| `DATABASE_URL` | String de conexão PostgreSQL |
| `SESSION_SECRET` | String aleatória longa (≥32 chars) para sessões |

### Opcionais (também configuráveis pelo painel)

| Variável | Descrição |
|----------|-----------|
| `APP_PASSWORD` | Senha para proteger o acesso |
| `GEMINI_API_KEY` | Chave Google Gemini |
| `OPENAI_API_KEY` | Chave OpenAI |
| `GROQ_API_KEY` | Chave Groq |
| `OPENROUTER_API_KEY` | Chave OpenRouter |
| `PERPLEXITY_API_KEY` | Chave Perplexity |
| `DATAJUD_API_KEY` | Chave DataJud CNJ |
| `CUSTOM_API_KEY` | Chave provider custom |
| `CUSTOM_API_URL` | URL base do provider custom |
| `CUSTOM_API_MODEL` | Modelo do provider custom |
| `UPLOAD_MAX_MB` | Tamanho máximo de upload (padrão: 150) |

---

## 5. Configuração do Banco Neon (Gratuito)

1. Acesse **[neon.tech](https://neon.tech)** e crie uma conta gratuita
2. Crie um novo projeto → escolha a região mais próxima (ex: South America)
3. No painel do projeto, clique em **"Connect"** → copie a **Connection String**
   - Formato: `postgresql://user:senha@host.neon.tech/dbname?sslmode=require`
4. Defina a variável de ambiente:
   - **No Replit:** Secrets → adicione `DATABASE_URL` com o valor copiado
   - **Local:** adicione ao seu `.env`
5. Crie as tabelas:
   ```bash
   pnpm --filter @workspace/db run push
   ```
6. Verifique em **Configurações → Banco de Dados** → botão "Listar"

### Outras opções de banco

| Provedor | URL de conexão |
|----------|---------------|
| Supabase | `postgresql://postgres:senha@db.xxx.supabase.co:5432/postgres` |
| Railway | `postgresql://postgres:senha@xxx.railway.app:5432/railway` |
| Local | `postgresql://postgres:senha@localhost:5432/sk_juridico` |
| Neon | `postgresql://user:senha@host.neon.tech/dbname?sslmode=require` |

---

## 6. Como Rodar Localmente (fora do Replit)

### Pré-requisitos
- Node.js 20+ (recomendado: 22 ou 24)
- pnpm 9+
- PostgreSQL ou conta Neon

### Passos

```bash
# 1. Instalar dependências
pnpm install

# 2. Configurar variáveis
cp .env.example .env
# Edite .env com suas credenciais

# 3. Criar tabelas no banco
pnpm --filter @workspace/db run push

# 4. Rodar em desenvolvimento (em 2 terminais)
pnpm --filter @workspace/api-server run dev   # terminal 1
pnpm --filter @workspace/assistente-juridico run dev  # terminal 2

# Ou usar concurrently:
pnpm run dev  # se houver script raiz configurado
```

Acesse: `http://localhost:PORT` (PORT definido para o frontend)

---

## 7. Como Buildar para Produção

```bash
# Build do backend (gera bundle CJS em api-server/dist/)
pnpm --filter @workspace/api-server run build

# Build do frontend (gera estáticos em assistente-juridico/dist/public/)
pnpm --filter @workspace/assistente-juridico run build

# Rodar o backend compilado
node artifacts/api-server/dist/index.cjs
```

**Variáveis necessárias em produção:**
```bash
DATABASE_URL=postgresql://...
SESSION_SECRET=string-aleatoria-longa
PORT=8080
NODE_ENV=production
```

---

## 8. Como Testar

```bash
# Verificar tipos TypeScript
pnpm run typecheck

# Testar endpoints da API
curl http://localhost:8080/api/health
curl http://localhost:8080/api/settings/db-status

# Testar upload de arquivo
curl -X POST http://localhost:8080/api/upload/extract-text \
  -F "files=@/caminho/para/arquivo.pdf"
```

---

## 9. Como Salvar e Testar Configurações

1. Acesse a página **Configurações** (ícone ou menu)
2. **Banco de Dados:** veja o status de conexão atual; cole uma URL de teste e clique no ícone de teste; clique em "Listar" para ver as tabelas
3. **Chaves de IA:** cole a chave no campo correspondente, clique no ícone de teste (tubo de ensaio) para validar antes de salvar
4. Clique em **"Salvar Configurações"** para persistir no banco
5. As chaves ficam mascaradas após salvar (mostram apenas os primeiros 8 caracteres)

---

## 10. Voz e TTS

O sistema usa **edge-tts** (Python) no servidor para gerar áudio em português:
- Voz: `pt-BR-FranciscaNeural` (Microsoft Edge TTS, gratuito)
- Velocidade: +18% (configurável em `routes/settings.ts`)
- Formato de saída: MP3

**Requisito:** Python 3 com `edge-tts` instalado:
```bash
pip install edge-tts
```

**No frontend:**
- Botão "Voz OFF/ON" no painel de resultado
- O texto do editor é enviado ao `/api/tts` e reproduzido no browser
- Compatível com mobile (iOS Safari requer interação do usuário antes de reproduzir)

---

## 11. Importação de Arquivos

| Formato | Limite | Método |
|---------|--------|--------|
| PDF | 150 MB | pdfjs-dist (extração de texto com posicionamento Y) |
| DOCX | 150 MB | mammoth |
| HTML / XML | 150 MB | parse de tags com preservação de parágrafos |
| TXT | 150 MB | leitura direta |

Upload via `POST /api/upload/extract-text` com `multipart/form-data`.  
Campo: `files` (múltiplos arquivos suportados).

---

## 12. Preparação para Versão Mobile / PWA

### PWA (recomendado — sem loja de apps)

O projeto já está configurado como PWA:
- `manifest.json` com nome, ícones, cores e shortcuts
- `sw.js` (Service Worker) com cache offline do shell
- Meta tags Apple e Android no `index.html`

**Como instalar no celular:**
- **Android (Chrome):** Menu → "Adicionar à tela inicial"
- **iPhone (Safari):** Compartilhar → "Adicionar à Tela de Início"
- **Desktop:** ícone de instalação na barra de endereço

### Capacitor (APK nativo)

Para gerar um APK Android real:

```bash
# 1. Instalar Capacitor
pnpm add -D @capacitor/core @capacitor/cli @capacitor/android

# 2. Build do frontend
pnpm --filter @workspace/assistente-juridico run build

# 3. Inicializar Capacitor
npx cap init "SK Juridico" "br.com.skjuridico"

# 4. Adicionar Android
npx cap add android

# 5. Copiar build para Capacitor
npx cap copy

# 6. Abrir no Android Studio
npx cap open android
```

**Atenção:** O backend precisa estar hospedado em um servidor externo (não no celular). Configure a URL do backend no frontend antes do build.

---

## 13. Independência do Replit (Produção sem Replit)

O projeto foi projetado para rodar em qualquer ambiente:

| Componente Replit | Substituição |
|-------------------|-------------|
| Secrets (env vars) | `.env` ou variáveis do sistema operacional |
| Database (PostgreSQL) | Neon, Supabase, Railway, ou PostgreSQL local |
| Hosting | VPS, Railway, Render, Fly.io, DigitalOcean |
| Vite plugins Replit | São ignorados em `NODE_ENV=production` |

**Dependências Replit no código:**
- `@replit/vite-plugin-runtime-error-modal` — só em dev
- `@replit/vite-plugin-cartographer` — só se `REPL_ID` estiver definido
- `@replit/vite-plugin-dev-banner` — só se `REPL_ID` estiver definido

Em produção (`NODE_ENV=production`), nenhum plugin Replit é carregado.

---

## 14. Gerar ZIP do Projeto

```bash
bash scripts/export-zip.sh
```

O arquivo `sk-juridico-YYYYMMDD-HHMMSS.zip` é gerado na raiz do projeto.  
**Exclusões automáticas:** `node_modules`, `dist`, `.git`, `.cache`, skills internas.

No Replit: painel de arquivos (Files) → clique direito no ZIP → Download.

---

## 15. O que Foi Mantido da Estrutura Original

- Todas as páginas e rotas do projeto ZIP2 original
- Editor TipTap v3 com extensões Table e FontSize
- Formatação ABNT automática (`legal-formatter.ts`)
- Sistema de autenticação por senha + sessão
- Storage com fallback em memória se banco indisponível
- Todas as rotas de IA com streaming SSE
- Upload multer com limites de 150 MB
- Extração de PDF via pdfjs-dist
- Exportação DOCX via docx
- Integração DataJud CNJ

## 16. O que Foi Adicionado / Melhorado

- `.env.example` completo com documentação
- `manifest.json` PWA com shortcuts
- `sw.js` Service Worker para cache offline
- `index.html` com meta tags PWA, Apple, tema, lang=pt-BR
- Tela de configurações com status real do banco de dados
- Endpoint `GET /api/settings/db-status` — testa conexão atual
- Endpoint `POST /api/settings/db-test` — testa URL de banco customizada
- Endpoint `POST /api/settings/db-init` — lista tabelas existentes
- Endpoint `GET /api/settings/app-info` — versão, uptime, memória
- Botão "Listar tabelas" na tela de configurações
- Instruções de configuração Neon diretamente na tela
- Script `scripts/export-zip.sh` para exportação
- `MANUAL.md` completo

## 17. O que Pode Ser Melhorado Futuramente

- OCR de imagens (Tesseract.js ou API Vision)
- Geração de ícones PNG reais (192px e 512px) para PWA completo
- Push notifications para prazos processuais
- Sincronização offline com IndexedDB
- Build Capacitor automatizado (CI/CD)
- Modo multi-usuário com autenticação JWT completa
- Rate limiting por IP na API
- Compressão gzip nas respostas do servidor
- Monitoramento de saúde com health checks externos

---

# 📄 MANUAL.1.3.2.md

# SK Jurídico IA — Manual Completo v1.3.0

**Versão:** 1.3.0 · **Data:** Maio 2026 · **Público:** Advogados e operadores do sistema

> Assistente jurídico com inteligência artificial para advogados brasileiros.
> Gera petições, minutas e documentos jurídicos com formatação ABNT automática.

---

## Índice

1. [Visão Geral](#1-visão-geral)
2. [Estrutura de Pastas](#2-estrutura-de-pastas)
3. [Instalação Local (sem Replit)](#3-instalação-local-sem-replit)
4. [Variáveis de Ambiente](#4-variáveis-de-ambiente)
5. [Como Usar o Assistente Principal](#5-como-usar-o-assistente-principal)
6. [Uso de Ementas como Referência para IA](#6-uso-de-ementas-como-referência-para-ia)
7. [Importação de Arquivos (PDF, DOCX, TXT)](#7-importação-de-arquivos-pdf-docx-txt)
8. [Editor TipTap — Preservação de Formatação](#8-editor-tiptap--preservação-de-formatação)
9. [Formatação ABNT Automática](#9-formatação-abnt-automática)
10. [Exportação para Word (DOCX)](#10-exportação-para-word-docx)
11. [Busca de Jurisprudência — DataJud CNJ](#11-busca-de-jurisprudência--datajud-cnj)
12. [Biblioteca de Ementas](#12-biblioteca-de-ementas)
13. [Histórico de Gerações de IA](#13-histórico-de-gerações-de-ia)
14. [Assistente de Código Web](#14-assistente-de-código-web)
15. [Painel Administrativo](#15-painel-administrativo)
16. [Configurações — Chaves de API](#16-configurações--chaves-de-api)
17. [Google Drive — Envio de Documentos](#17-google-drive--envio-de-documentos)
18. [PWA — Instalação no Celular/Desktop](#18-pwa--instalação-no-celulardesktop)
19. [Proteção por Senha](#19-proteção-por-senha)
20. [Capacitor — Build Android/iOS](#20-capacitor--build-androidios)
21. [Referência Completa da API](#21-referência-completa-da-api)
22. [Novidades v1.1.0 e v1.2.0](#22-novidades-v110-e-v120)
23. [Roadmap Futuro](#23-roadmap-futuro)

---

## 1. Visão Geral

O **SK Jurídico** é um assistente jurídico com IA voltado para advogados brasileiros. Ele gera petições, minutas, pareceres e outros documentos jurídicos com formatação ABNT automática, usando modelos de linguagem como Gemini, OpenAI, Groq, Perplexity e qualquer provedor compatível com OpenAI.

**Funcionalidades principais:**
- Geração de documentos jurídicos com IA (streaming em tempo real)
- Editor TipTap v3 com formatação ABNT — preserva estilos ao editar
- Importação de PDF, DOCX, HTML, XML, TXT (até 150 MB)
- Exportação para DOCX
- Busca de jurisprudência no DataJud CNJ
- Biblioteca de ementas salvas (usadas como referência direta pela IA)
- Histórico de gerações
- Assistente de código web (HTML/CSS/JS com preview)
- Envio de documento para Google Drive com um clique
- Painel administrativo com variáveis de ambiente, SQL console e rotas da API
- Rate limiting (300 req/min geral, 30 req/min IA)
- Compressão gzip automática
- PWA instalável no celular e desktop

---

## 2. Estrutura de Pastas

```
sk-juridico/
├── artifacts/
│   ├── api-server/                # Backend Express 5 (porta 8080)
│   │   ├── src/
│   │   │   ├── app.ts             # Entry point, middlewares, sessão, rate limit, gzip
│   │   │   ├── storage.ts         # Camada de dados (PostgreSQL + fallback memória)
│   │   │   ├── local-config.ts    # Config local em arquivo JSON (chaves de API)
│   │   │   └── routes/
│   │   │       ├── ai.ts          # Streaming SSE de IA (/api/ai/*)
│   │   │       ├── upload.ts      # Upload PDF/DOCX/HTML/TXT 150MB (/api/upload/*)
│   │   │       ├── crud.ts        # CRUD genérico (/api/ementas, /api/snippets, etc.)
│   │   │       ├── settings.ts    # Configurações, auth, DB, Drive, env (/api/settings/*)
│   │   │       ├── jurisprudencia.ts  # DataJud CNJ (/api/jurisprudencia/*)
│   │   │       └── extra.ts       # JWT, exportação, pesquisa web (/api/export/*, etc.)
│   │   ├── build.mjs              # Build esbuild (bundle CJS)
│   │   └── package.json
│   │
│   └── assistente-juridico/       # Frontend React + Vite (porta dinâmica)
│       ├── public/
│       │   ├── manifest.json      # PWA manifest
│       │   ├── sw.js              # Service Worker v2 (cache offline)
│       │   ├── icon-192.png       # Ícone PWA 192×192
│       │   ├── icon-512.png       # Ícone PWA 512×512
│       │   └── favicon.svg
│       ├── src/
│       │   ├── pages/
│       │   │   ├── legal-assistant.tsx  # Página principal (editor + IA)
│       │   │   ├── configuracoes.tsx    # Configurações de chaves e banco
│       │   │   ├── jurisprudencia.tsx   # Busca DataJud
│       │   │   ├── ementas.tsx          # Biblioteca de ementas
│       │   │   ├── historico.tsx        # Histórico de IA
│       │   │   ├── codigo.tsx           # Assistente de código web
│       │   │   └── admin.tsx            # Painel administrativo
│       │   ├── components/
│       │   │   ├── tiptap-editor.tsx    # Editor TipTap v3 (único editor)
│       │   │   └── theme-toggle.tsx     # Alternador claro/escuro
│       │   └── lib/
│       │       └── legal-formatter.ts   # Conversor ABNT: texto → HTML
│       └── index.html
│
├── lib/
│   └── db/src/schema/index.ts     # Schema do banco (source of truth)
│
├── MANUAL.md                      # Este manual
└── .env.example                   # Variáveis de ambiente exemplo
```

---

## 3. Instalação Local (sem Replit)

### Pré-requisitos
- Node.js 20+ (recomendado 24)
- pnpm 9+
- PostgreSQL 14+ (ou Neon/Supabase gratuitos)

### Passo a passo

```bash
# 1. Clonar / extrair o ZIP
unzip assistente-juridico-v1.2.0.tar.gz
cd sk-juridico

# 2. Instalar dependências
pnpm install

# 3. Configurar variáveis de ambiente
cp .env.example .env
# Edite .env com suas credenciais (veja seção 4)

# 4. Inicializar o banco de dados
pnpm --filter @workspace/db run push

# 5. Build do backend
pnpm --filter @workspace/api-server run build

# 6. Iniciar backend (terminal 1)
PORT=8080 BASE_PATH=/api node artifacts/api-server/dist/index.js

# 7. Iniciar frontend (terminal 2)
pnpm --filter @workspace/assistente-juridico run dev

# 8. Abrir no navegador
# http://localhost:5173
```

### Produção (com PM2)

```bash
# Build frontend
pnpm --filter @workspace/assistente-juridico run build
# O build fica em artifacts/assistente-juridico/dist/

# Servir com qualquer servidor estático (nginx, serve, etc.)
npx serve artifacts/assistente-juridico/dist -p 3000

# Backend com PM2
pm2 start "PORT=8080 node artifacts/api-server/dist/index.js" --name sk-juridico-api
```

### Proxy (nginx) — Exemplo

```nginx
server {
    listen 80;
    server_name seudominio.com;

    location /api/ {
        proxy_pass http://localhost:8080/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        # Para streaming SSE (IA)
        proxy_buffering off;
        proxy_read_timeout 300s;
    }

    location / {
        root /caminho/para/artifacts/assistente-juridico/dist;
        try_files $uri $uri/ /index.html;
    }
}
```

---

## 4. Variáveis de Ambiente

Copie `.env.example` para `.env` e preencha:

```env
# ─── Banco de Dados ────────────────────────────────────────────────────────────
DATABASE_URL=postgresql://usuario:senha@host/banco?sslmode=require

# Neon (gratuito): https://neon.tech → criar projeto → copiar connection string
# Supabase (gratuito): https://supabase.com → Settings → Database → URI

# ─── Sessão ────────────────────────────────────────────────────────────────────
SESSION_SECRET=mude-para-um-valor-secreto-aleatorio-longo

# ─── Portas (opcional, padrão abaixo) ──────────────────────────────────────────
PORT=8080
NODE_ENV=production
```

**Chaves de API** são configuradas pela interface (Configurações → Chaves de API) e ficam salvas no banco de dados. Nunca precisam ir para o `.env`.

---

## 5. Como Usar o Assistente Principal

1. **Cole o texto** do processo, contrato ou qualquer documento jurídico no campo de entrada à esquerda.
2. **Escolha uma ação**:
   - **Corrigir Texto** — corrige gramática e estilo
   - **Redação Jurídica** — eleva para padrão de tribunal superior
   - **Verificar Lacunas** — aponta omissões e pontos a complementar
   - **Resumir** — gera resumo estruturado
   - **Revisar** — análise crítica com sugestões
   - **Refinar** — reescreve com linguagem mais técnica
   - **Gerar Minuta** — gera petição completa (mínimo 15 páginas)
   - **Analisar** — análise de riscos, teses e jurisprudência aplicável
   - **Linguagem Simples** — traduz para cliente leigo
3. **Clique em "Gerar com IA"** — o documento aparece no editor à direita com formatação ABNT.
4. **Refine via chat** — use o painel de chat abaixo do resultado para dar instruções de ajuste.
5. **Exporte para Word** — clique no ícone de download para baixar o DOCX.

### Modos de IA disponíveis
| Modo | Modelo | Uso |
|------|--------|-----|
| Econômico | Gemini 2.5 Flash | Rápido, gratuito, bom para textos simples |
| Premium | Gemini 2.5 Pro | Melhor qualidade, gratuito com limites |
| Pesquisa Web | Perplexity Sonar | Busca informações atuais na internet |
| Custom/Demo | Qualquer OpenAI-compatible | Groq, Together, OpenRouter, xAI, etc. |

---

## 6. Uso de Ementas como Referência para IA

Esta é uma das funcionalidades mais poderosas do sistema. Ementas salvas na biblioteca podem ser enviadas diretamente para a IA como jurisprudência de referência.

### Como funciona (v1.2.0 — CORRIGIDO)

1. **Vá para a aba "Ementas"** no painel da direita
2. **Selecione as ementas** clicando nos cartões — uma marca azul aparece
3. As ementas selecionadas aparecem em um banner abaixo do cabeçalho
4. Ao clicar em "Gerar com IA", as ementas são **injetadas diretamente no prompt** do usuário com a instrução: *"CITE-AS LITERALMENTE NA SEÇÃO DA JURISPRUDÊNCIA"*
5. O documento gerado incluirá as ementas na seção "DA JURISPRUDÊNCIA"

### Correção aplicada v1.2.0

O sistema anterior adicionava as ementas apenas ao *system prompt*, onde podiam ser ignoradas pelo modelo. Agora são injetadas também no *user prompt* com marcação explícita, garantindo que o modelo as utilize e as cite literalmente.

### Dicas

- Salve ementas com categoria clara ("STJ", "STF", "TRT-SP") para filtrar rapidamente
- Use o botão "Importar da Área de Transferência" para colar ementas copiadas de sites jurídicos
- A busca no DataJud CNJ tem botão "Salvar Ementa" direto no resultado

---

## 7. Importação de Arquivos (PDF, DOCX, TXT)

### Painel de entrada (área de texto)

Clique em **"Arquivo"** no painel esquerdo para importar:
- **PDF**: extração de texto via pdfjs-dist (funciona em PWA e desktop)
- **DOCX**: extração via mammoth
- **TXT, HTML, XML**: leitura direta

Limite: **50 MB por arquivo** no upload principal; até **150 MB** via endpoint direto.

### Resultado do editor

Clique no ícone de **upload** na barra do resultado para importar um arquivo formatado diretamente para o editor TipTap. O HTML/DOCX será inserido com formatação preservada.

### Comportamento no PWA (v1.2.0 — CORRIGIDO)

- Flash azul/branco ao abrir o seletor de arquivos: **corrigido** com `background-color` explícito no HTML e CSS
- Service Worker atualizado (v2) com melhor tratamento de foco/retomada do app
- Ícone apple-touch-icon agora usa o PNG real (192×192) em vez do SVG

---

## 8. Editor TipTap — Preservação de Formatação

### v1.2.0 — Melhorias

O editor TipTap v3 foi aprimorado para:

1. **Não destruir a formatação original** ao editar
   - Atributo `style` armazena propriedades ABNT separadas do `text-align`
   - `TextAlign` cuida do alinhamento; `StyledParagraph` cuida do recuo, espaçamento, negrito, etc.

2. **Herdar formatação ao pressionar Enter** (`keepOnSplit: true`)
   - Ao pressionar Enter em um parágrafo com `text-indent: 4cm`, o novo parágrafo herda o mesmo estilo
   - Ao pressionar Enter em um título em caixa alta, o próximo título mantém a formatação

3. **Sem conflito com TextAlign**
   - A extensão `TextAlign` usa `defaultAlignment: "justify"` como padrão
   - `StyledParagraph` filtra `text-align` do atributo `style` para evitar duplicatas

### Barra de ferramentas

| Botão | Função |
|-------|--------|
| **N** | Negrito |
| *I* | Itálico |
| U | Sublinhado |
| Realce | Marca-texto |
| Tamanho | Fonte de 10px a 48px |
| ←/↔/→/≡ | Alinhamento esquerda/centro/direita/justificado |
| H1/H2/H3 | Títulos |
| Tabela | Inserir/gerenciar tabelas |
| Link | Inserir links |

---

## 9. Formatação ABNT Automática

Quando a IA gera um documento, o texto passa automaticamente por `plainTextToLegalHtml()` que converte cada parágrafo para HTML com estilos ABNT:

### Regras de formatação (v1.2.0 — CORRIGIDAS)

| Tipo de parágrafo | Estilo aplicado |
|-------------------|-----------------|
| Títulos de seção (DOS FATOS, DO DIREITO, etc.) | `text-align: justify; font-weight: bold; text-transform: uppercase; text-indent: 0` |
| EXMO./EXCELENTÍSSIMO (endereçamento) | `text-align: justify; font-weight: bold; text-transform: uppercase; text-indent: 0` |
| Parágrafos normais | `text-align: justify; text-indent: 4cm; line-height: 1.5` |
| Citações (EMENTA:, entre aspas) | `margin-left: 4cm; margin-right: 4cm; font-size: 10pt; line-height: 1.2; font-style: italic` |
| Data e local | `text-align: right; text-indent: 0` |
| Nestes termos / Pede deferimento | `text-align: justify; text-indent: 0` |

### Bug corrigido v1.2.0

O `legal-formatter.ts` tinha bug onde **ambas as ramas** do ternário de alinhamento retornavam `text-align: center`. Corrigido: títulos de seção agora usam `text-align: justify` conforme ABNT.

---

## 10. Exportação para Word (DOCX)

Clique no ícone **"Word"** (W) na barra do resultado. O arquivo DOCX é gerado no servidor com:
- Formatação ABNT (margens 3cm/2cm/3cm/2cm)
- Fonte Times New Roman 12pt
- Espaçamento 1.5
- Cabeçalho com dados do escritório (configurável em Configurações → Template Word)

---

## 11. Busca de Jurisprudência — DataJud CNJ

Acesse pela aba **"Jurisprudência"** na barra de navegação.

1. Digite termo de busca (ex: "responsabilidade civil dano moral")
2. Filtre por tribunal (STJ, STF, TRT, TJ-SP, etc.)
3. Clique no resultado para expandir a ementa completa
4. **Salvar Ementa**: salva na biblioteca para uso como referência na IA
5. **Usar no Texto**: insere no campo de entrada
6. **Resumir com IA**: gera resumo em 3-5 linhas

Requer chave de API do DataJud CNJ (gratuita em https://datajud-wiki.cnj.jus.br/api-publica/acesso).

---

## 12. Biblioteca de Ementas

Acesse pela aba **"Ementas"** no painel direito da página principal.

### Adicionar ementa manualmente
1. Clique em **"+ Nova Ementa"**
2. Preencha: Título, Categoria, Texto da ementa
3. Clique em **Salvar**

### Importar da área de transferência
Copie o texto da ementa e clique em **"Colar da Área de Transferência"**.

### Importar arquivo
Abra uma ementa salva (.txt, .pdf) pelo botão de arquivo.

### Selecionar para uso na IA
Clique no cartão da ementa para selecioná-la (borda azul). Selecione quantas quiser. Ao gerar com IA, as ementas selecionadas serão citadas no documento.

---

## 13. Histórico de Gerações de IA

Acesse em **Histórico** no menu. Guarda as últimas gerações com:
- Texto de entrada (primeiros 300 caracteres)
- Ação utilizada
- Resultado completo
- Data e hora

Clique em um item para carregar o resultado no editor.

---

## 14. Assistente de Código Web

Acesse em **Códigos** no menu. Permite gerar HTML/CSS/JavaScript com IA e pré-visualizar em tempo real.

Útil para:
- Criar calculadoras jurídicas
- Gerar formulários para clientes
- Criar landing pages para escritório

---

## 15. Painel Administrativo

Acesse em **/admin** ou pelo link "Painel Admin" em Configurações.

### Funcionalidades

| Seção | Descrição |
|-------|-----------|
| Dashboard | Banco (conectado/offline), Node.js versão, Uptime, RAM usada |
| Variáveis de Ambiente | Lista todas as variáveis (valores sensíveis mascarados) |
| Definir Variável | Salva no arquivo de config local sem reiniciar o servidor |
| Console SQL | Execute queries SELECT no banco (somente leitura) |
| Rotas da API | Lista todas as rotas documentadas com método e descrição |

### Segurança
- O painel não requer autenticação separada mas é acessível apenas localmente
- Em produção, proteja `/admin` com autenticação no nginx ou coloque atrás de VPN

---

## 16. Configurações — Chaves de API

Acesse em **Configurações** no menu.

| Campo | Descrição | Onde obter |
|-------|-----------|------------|
| Google Gemini API Key | Chave para modelos Gemini | aistudio.google.com (gratuito) |
| OpenAI API Key | Chave para GPT-4, etc. | platform.openai.com |
| Groq API Key | Chave Groq (LLaMA ultra-rápido) | console.groq.com (gratuito) |
| Perplexity API Key | Pesquisa em tempo real | perplexity.ai/settings/api |
| Custom/Demo Key | Qualquer provedor OpenAI-compatible | Varia |
| DataJud CNJ Key | Busca de jurisprudência | datajud-wiki.cnj.jus.br |
| Google Drive Token | Token OAuth2 para envio ao Drive | console.cloud.google.com |
| Google Drive Folder ID | ID da pasta de destino no Drive | URL da pasta no Drive |

As chaves ficam salvas no banco de dados, nunca em variáveis de ambiente ou código.

---

## 17. Google Drive — Envio de Documentos

1. Configure **Google Drive Access Token** e **Google Drive Folder ID** em Configurações
2. No editor de resultado, clique no botão **"Drive"** (ícone verde) no cabeçalho
3. O documento HTML é convertido e enviado para a pasta configurada
4. Um link do arquivo no Drive é retornado

### Como obter o Token OAuth2
```
1. Acesse console.cloud.google.com
2. Crie um projeto → APIs e Serviços → Credenciais
3. Crie uma credencial OAuth 2.0 (tipo: Web App)
4. Use o OAuth Playground (oauth.client.google) para obter o token
5. Escopo necessário: https://www.googleapis.com/auth/drive.file
```

---

## 18. PWA — Instalação no Celular/Desktop

### Android (Chrome)
1. Acesse o app no Chrome
2. Toque no menu (3 pontos) → "Adicionar à tela inicial"
3. Ou aguarde o banner automático de instalação

### iOS (Safari)
1. Acesse o app no Safari
2. Toque em Compartilhar (quadrado com seta) → "Adicionar à tela inicial"

### Desktop (Chrome/Edge)
1. Clique no ícone de instalação na barra de endereços
2. Ou menu → "Instalar SK Jurídico"

### Comportamento offline
O Service Worker (v2) armazena os assets estáticos em cache. Sem internet:
- A interface carrega normalmente
- As chamadas de IA falham (precisam de internet)
- Documentos já gerados ficam disponíveis via localStorage

---

## 19. Proteção por Senha

O app suporta proteção por senha configurada em Configurações → Segurança.

A sessão é mantida por 7 dias. Chave armazenada via `SESSION_SECRET`.

---

## 20. Capacitor — Build Android/iOS

```bash
# 1. Build do frontend
pnpm --filter @workspace/assistente-juridico run build

# 2. Inicializar Capacitor (apenas na primeira vez)
npx cap init "SK Juridico" "br.adv.skjuridico"

# 3. Adicionar plataforma
npx cap add android
# ou: npx cap add ios

# 4. Copiar build para Capacitor
npx cap copy

# 5. Sincronizar plugins
npx cap sync

# 6. Abrir no Android Studio / Xcode
npx cap open android
# ou: npx cap open ios
```

**Importante**: Em `capacitor.config.ts`, configure:
```ts
{
  appId: "br.adv.skjuridico",
  appName: "SK Jurídico",
  webDir: "dist",
  server: { url: "https://seu-backend.com" }
}
```

---

## 21. Referência Completa da API

### Base URL
- Desenvolvimento: `http://localhost:8080`
- Produção (Replit): `https://[seu-repl].replit.app/api`

### Autenticação
Sessão via cookie (`express-session`). A maioria das rotas requer sessão autenticada (senha configurada em Configurações).

---

### 21.1 IA — `/api/ai`

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/ai/process` | Gera documento jurídico (SSE streaming) |
| POST | `/api/ai/refine` | Refina documento existente via chat (SSE streaming) |
| POST | `/api/ai/voice-query` | Consulta jurídica por voz (resposta JSON) |
| POST | `/api/ai/code` | Gera código HTML/CSS/JS (SSE streaming) |
| POST | `/api/ai/code-refine` | Refina código existente (SSE streaming) |
| POST | `/api/ai/translate` | Tradução de texto jurídico |
| POST | `/api/ai/analyze-risk` | Análise de riscos contratuais |
| POST | `/api/ai/suggest-actions` | Sugere próximas ações processuais |

**POST `/api/ai/process`** — Corpo:
```json
{
  "text": "texto do documento",
  "action": "minuta|resumir|revisar|refinar|analisar|simplificar|modo-estrito|modo-redacao",
  "customActionId": "id-do-modelo-personalizado (opcional)",
  "ementaIds": ["uuid1", "uuid2"],
  "model": "economico|premium|perplexity|custom",
  "effortLevel": 3,
  "verbosity": "longa|curta",
  "perplexityKey": "pplx-...",
  "customKey": "...",
  "customUrl": "https://...",
  "customModel": "llama-3.3-70b-versatile"
}
```

**Resposta**: SSE (`text/event-stream`)
```
data: {"type":"chunk","content":"texto..."}
data: {"type":"done"}
data: {"type":"error","message":"..."}
```

---

### 21.2 Upload — `/api/upload`

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/upload/extract-text` | Extrai texto de PDF/DOCX/HTML/TXT |
| POST | `/api/import/url` | Extrai texto de URL da web |

**POST `/api/upload/extract-text`** — `multipart/form-data`, campo `files[]`  
Limite: 150 MB por arquivo.  
Tipos suportados: `.pdf`, `.docx`, `.txt`, `.html`, `.xml`, `.odt`, `.rtf`

**Resposta**:
```json
{ "text": "conteúdo extraído...", "filename": "doc.pdf", "pages": 12 }
```

---

### 21.3 CRUD — Dados do usuário

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/ementas` | Lista todas as ementas |
| POST | `/api/ementas` | Cria nova ementa |
| PATCH | `/api/ementas/:id` | Atualiza ementa |
| DELETE | `/api/ementas/:id` | Remove ementa |
| GET | `/api/snippets` | Lista snippets de texto |
| POST | `/api/snippets` | Cria snippet |
| PATCH | `/api/snippets/:id` | Atualiza snippet |
| DELETE | `/api/snippets/:id` | Remove snippet |
| GET | `/api/custom-actions` | Lista modelos personalizados |
| POST | `/api/custom-actions` | Cria modelo personalizado |
| PATCH | `/api/custom-actions/:id` | Atualiza modelo |
| DELETE | `/api/custom-actions/:id` | Remove modelo |
| GET | `/api/ai-history` | Histórico de gerações (últimas 50) |
| POST | `/api/ai-history` | Salva item no histórico |
| DELETE | `/api/ai-history/:id` | Remove item |
| GET | `/api/prompt-templates` | Lista templates de prompt |
| POST | `/api/prompt-templates` | Cria template |
| PATCH | `/api/prompt-templates/:id` | Atualiza template |
| DELETE | `/api/prompt-templates/:id` | Remove template |
| GET | `/api/doc-templates` | Lista templates de Word |
| POST | `/api/doc-templates` | Cria template Word |
| PATCH | `/api/doc-templates/:id` | Atualiza template Word |
| DELETE | `/api/doc-templates/:id` | Remove template Word |

**Corpo para POST `/api/ementas`**:
```json
{
  "titulo": "Responsabilidade Civil — Dano Moral",
  "categoria": "STJ",
  "texto": "EMENTA: Texto completo da ementa..."
}
```

---

### 21.4 Configurações — `/api/settings`

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/settings/app-info` | Versão, uptime, memória, Node.js |
| GET | `/api/settings/db-status` | Status da conexão com o banco |
| POST | `/api/settings/db-test` | Testa uma URL de banco personalizada |
| POST | `/api/settings/db-init` | Lista tabelas do banco atual |
| GET | `/api/settings/keys` | Lista chaves de API (mascaradas) |
| POST | `/api/settings/keys` | Salva chave de API |
| DELETE | `/api/settings/keys/:name` | Remove chave de API |
| GET | `/api/settings/tts` | Configurações de TTS |
| POST | `/api/settings/tts` | Atualiza configurações de TTS |
| POST | `/api/settings/tts/test` | Testa síntese de voz |
| GET | `/api/settings/doc-template` | Template Word atual |
| POST | `/api/settings/doc-template` | Salva template Word |
| GET | `/api/settings/password` | Verifica se senha está configurada |
| POST | `/api/settings/password` | Define/altera senha |
| POST | `/api/settings/login` | Login com senha |
| POST | `/api/settings/logout` | Logout |
| POST | `/api/settings/docx` | Gera arquivo DOCX do HTML fornecido |
| GET | `/api/settings/env-list` | Lista variáveis de ambiente (mascaradas) |
| POST | `/api/settings/env-set` | Define variável na config local |
| POST | `/api/settings/db-query` | Executa SELECT no banco |
| POST | `/api/settings/drive-upload` | Envia arquivo para Google Drive |

**GET `/api/settings/app-info`** — Resposta:
```json
{
  "version": "1.0.0",
  "nodeVersion": "v24.13.0",
  "platform": "linux",
  "uptime": 3600,
  "memoryMB": 148,
  "databaseUrl": true
}
```

**POST `/api/settings/drive-upload`** — Corpo `multipart/form-data`:
- `file`: arquivo a enviar
- `folderId` (opcional): ID da pasta
- `accessToken` (opcional): token OAuth2

---

### 21.5 Jurisprudência — `/api/jurisprudencia`

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/jurisprudencia/buscar` | Busca no DataJud CNJ |

**POST `/api/jurisprudencia/buscar`** — Corpo:
```json
{
  "query": "dano moral responsabilidade civil",
  "tribunais": ["STJ", "STF"],
  "pagina": 1,
  "tamanho": 10
}
```

---

### 21.6 Exportação e Extras — `/api/export`

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/export/docx` | Gera DOCX do HTML |
| POST | `/api/export/pdf` | Gera PDF (via html-pdf) |
| GET | `/api/export/health` | Health check |

---

## 22. Novidades por Versão

### v1.3.0 (Maio 2026) — Mega-melhoria

#### Novas funcionalidades

| # | Funcionalidade | Descrição |
|---|---------------|-----------|
| 1 | **Auto-Detect de chaves** | Cole qualquer chave → sistema detecta provedor pelo prefixo (AIza, sk-ant-, gsk_, pplx-, xai-, etc.) |
| 2 | **9 provedores de IA** | +Anthropic (Claude), Groq (grátis), OpenRouter, xAI (Grok), Together AI, Mistral |
| 3 | **OCR de imagens** | Google Vision API para JPG, PNG, TIFF, WebP — extração de texto de documentos digitalizados |
| 4 | **60+ tribunais** | DataJud em paralelo — STF, STJ, TST, TSE, STM, TRF1-6, TRT1-24, todos os 27 TJs |
| 5 | **Busca IA jurisprudência** | Análise e síntese de teses jurisprudenciais via IA com SSE streaming |
| 6 | **Template DOCX fixado** | Cabeçalho do template DB aplicado corretamente na exportação; HTML→DOCX preserva bold/italic |
| 7 | **SyncStorage (IndexedDB)** | Persistência local robusta com fallback automático localStorage |
| 8 | **Integrações judiciais** | e-SAJ, PROJUDI, SEEU, eProc, PJud — rotas e UI de configuração |
| 9 | **Capacitor APK** | `capacitor.config.ts` completo para build Android sem dependência Replit |
| 10 | **DB Panel completo** | Query SQL, listar tabelas, reconexão, teste URL, guia Neon |
| 11 | **RTF, ODT, EPUB** | Novos formatos na importação (adm-zip para ODT/EPUB, regex para RTF) |
| 12 | **Transcrição áudio/vídeo** | Whisper via OpenAI/Groq para MP3, MP4, WAV, OGG, WebM |
| 13 | **Endpoint `/upload/ocr`** | OCR dedicado — aceita base64 ou URL de imagem |
| 14 | **`trust proxy`** | Express configurado para confiar no proxy Replit (fix ERR_ERL_UNEXPECTED_X_FORWARDED_FOR) |

#### Melhorias

| # | Item | Detalhes |
|---|------|---------|
| 1 | **Dark mode verde-oliva** | Tema profissional HSL(100,14%,9%) fundo; HSL(82,52%,44%) destaque; alto contraste |
| 2 | **TipTap preserva formatação** | `p[style]` respeita inline exatamente; `p:not([style])` recebe ABNT padrão; removido `text-indent-[inherit]` bug |
| 3 | **Mobile** | Botões `min-h-11`, CSS responsivo, barra lateral colapsável |
| 4 | **Upload encoding** | Detecção UTF-8/Latin-1 automática; multiplos arquivos simultâneos |
| 5 | **Configurações 7 abas** | Auto-Detect · Chaves IA · Custom/Groq · Banco DB · Tribunais · OCR/Drive · Segurança |
| 6 | **Detecção MIME robusta** | PDF, DOCX, imagem pela extensão + magic bytes quando Content-Type incorreto |

#### Correções

| # | Problema | Correção |
|---|----------|----------|
| 1 | CSS `text-indent-[inherit]` destruía recuo ABNT | Removido do TipTap className |
| 2 | Export DOCX sem formatação | `htmlToDocxParagraphs()` processa HTML completo com detecção de títulos, datas, fechos, citações |
| 3 | `integracoes.ts` não registrada | Adicionada ao `routes/index.ts` |
| 4 | Rate-limit warning no log | `app.set("trust proxy", 1)` adicionado antes do rateLimit |
| 5 | Detecção de tipos na importação | MIME + extensão + magic bytes para PDF, DOCX, imagens |

---

### v1.2.0 (Maio 2026)

| # | Problema | Correção |
|---|----------|----------|
| 1 | Tela azul/branca ao importar arquivo no PWA | `background-color` explícito; SW v2 |
| 2 | Ementas não reconhecidas pela IA | Injeção direta no user prompt |
| 3 | Cabeçalho centralizado em vez de justificado | Bug no `legal-formatter.ts` linha 70 corrigido |
| 4 | Recuo 4cm com conflito | `StyledParagraph` separa `text-indent` do `text-align` |
| 5 | Formatação perdida ao pressionar Enter | `keepOnSplit: true` no atributo `style` |
| 6 | Apple-touch-icon SVG | Corrigido para `icon-192.png` |

### v1.1.0 (Maio 2026)

- Botão Google Drive no cabeçalho
- Painel Administrativo (`/admin`)
- Ícones PWA reais 192×192 e 512×512
- Rate limiting (300/min geral, 30/min IA)
- Compressão gzip automática
- Novos endpoints: `env-list`, `env-set`, `db-query`, `drive-upload`

---

## 23. Roadmap Futuro

- Push notifications para prazos processuais (Firebase Cloud Messaging)
- Modo multi-usuário com autenticação JWT e perfis de escritório
- Monitoramento de saúde com health checks externos (Uptime Robot)
- Build Capacitor automatizado via CI/CD (GitHub Actions)
- Sincronização de documentos entre dispositivos (Drive API completa)
- Assinatura digital de documentos (ITI, BirdID)
- Integração PJe (TJ-PE, TJ-MA, TRFs via WebService)
- Templates DOCX com variáveis dinâmicas (campos de formulário)
- Modo offline completo com sincronização em background

---

## 24. Referência Rápida de Provedores de IA

| Provedor | Prefixo | Melhor para | Custo |
|---------|---------|------------|-------|
| Google Gemini | `AIza...` | Documentos longos, PT-BR | Grátis |
| Anthropic Claude | `sk-ant-...` | Redação jurídica refinada | Pago |
| Groq | `gsk_...` | Velocidade (Llama 3.3) | **Grátis** |
| OpenAI GPT-4o | `sk-proj-...` | Uso geral, confiável | Pago |
| Perplexity | `pplx-...` | Busca na internet | Pago |
| OpenRouter | `sk-or-...` | 100+ modelos | Variado |
| xAI Grok | `xai-...` | Análise e raciocínio | Pago |
| Together AI | `together-...` | Baixo custo | Pago |
| Mistral | (sem prefixo) | Documentos EU/PT | Pago |
| Ollama/LM Studio | (qualquer) | **100% local, grátis** | Grátis |

---

## 25. Novidades v1.4.0 — Mega-upgrade

### Autenticação JWT + Multi-usuário
- `POST /api/auth/register` — cria conta com nome, email, senha
- `POST /api/auth/login` — retorna JWT válido por 7 dias
- `GET /api/auth/me` — retorna usuário autenticado
- `GET /api/auth/verificar-oab` — verifica número OAB via CFOAB/TJ
- `POST /api/auth/refresh` — renova token expirado

### Prazos Processuais com Push Notifications
- `GET /api/prazos` — lista prazos do usuário (filtros por status, urgência)
- `POST /api/prazos` — cria novo prazo com metadados do processo
- `PUT /api/prazos/:id` — edita prazo existente
- `DELETE /api/prazos/:id` — remove prazo
- `POST /api/prazos/notificar` — dispara notificação manual
- `POST /api/fcm/subscribe` — registra token FCM do dispositivo
- Notificações automáticas 3 dias, 1 dia e no dia do prazo

### Assinatura Digital (BirdID / VIDaaS / ICP-Brasil)
- `POST /api/assinatura/birdid/token` — obtém token BirdID via OAuth2
- `POST /api/assinatura/birdid/assinar` — assina documento com certificado A3 na nuvem
- `POST /api/assinatura/vidaas/assinar` — assina via VIDaaS (Serpro)
- `POST /api/assinatura/verificar` — verifica assinaturas digitais existentes

### PJe — Integração com Tribunal
- `POST /api/pje/login` — autentica no PJe do tribunal
- `POST /api/pje/upload-peticao` — envia petição para processo no PJe
- `GET /api/pje/process/:numero` — consulta dados do processo

### Google Drive — Sincronização Completa
- `GET /api/drive/sync/listar` — lista documentos no Drive
- `POST /api/drive/sync/upload` — sobe documento com metadados jurídicos
- `GET /api/drive/sync/baixar/:fileId` — baixa documento do Drive
- `GET /api/drive/oauth/url` — inicia fluxo OAuth2 para autorização

### Escritório (Multi-usuário)
- Página `/escritorio` — gerencia equipe, plano e permissões
- Perfis: Sócio, Associado, Estagiário, Administrativo
- Cada membro tem suas próprias chaves de API e histórico

### Service Worker v3 + Offline
- Cache offline completo (documentos, prazos, jurisprudência)
- Background Sync para documentos criados offline
- Push notifications via FCM (Firebase Cloud Messaging)
- Instalação PWA melhorada com ícones e splash screen

### Outras Melhorias v1.4.0
- **TipTap v3**: `preserveWhitespace: 'full'` no setContent — formatação ABNT 100% preservada
- **OCR de imagens**: Vision API melhorada + fallback com metadados + guia de alternativas
- **Upload**: Aceita agora JPG, PNG, GIF, WebP, TIFF, BMP, HEIC, ODT, EPUB
- **Mobile**: Tabs horizontais roláveis, textarea sem zoom no iOS, botões maiores
- **SyncStorage**: IndexedDB + localStorage com API unificada para offline
- **Integrações**: e-SAJ, PROJUDI, SEEU, Eproc, PJud — config e status unificados
- **local-config.ts**: FCM, BirdID, VIDaaS, JWT, Drive OAuth2 como campos typed
- **Capacitor APK**: Config completa para Android (SDK 26+) e iOS (14+)

---

## 26. Guia de Integrações Judiciais

### e-SAJ (TJSP, TJBA, TJSC, TJCE)
1. Acesse Configurações → Integrações
2. Informe CPF/Login OAB e senha do e-SAJ
3. Informe o tribunal (ex: `tjsp`)
4. O sistema verificará a conexão automaticamente

### PROJUDI (TJGO, TJPR, TJAM e outros)
1. Acesse Configurações → Integrações
2. Informe CPF/Login OAB e senha PROJUDI
3. Informe o tribunal (ex: `tjgo`)

### SEEU (Execução Penal — DEPEN)
1. Acesse Configurações → Integrações
2. Informe CPF do advogado e senha SEEU
3. Acesse em seeu.mj.gov.br para obter credenciais

### Eproc (TRF1, TRF4 e outros)
1. Acesse Configurações → Integrações
2. Informe CPF e senha Eproc
3. Os tribunais TRF1, TRF4 e TJRS suportam este sistema

### PJud (TJMG, TJMT, TJTO)
1. Acesse Configurações → Integrações
2. Informe CPF e senha PJud

---

*SK Jurídico IA v1.4.0 · Maio 2026*
*Stack: React 18 · TipTap v3 · Express 5 · Drizzle ORM · PostgreSQL · esbuild*
*Mantido por SK Sistemas Jurídicos*

---

# 📄 PLANO.md

# DevMobile — Plano de Arquitetura Local
**Versão 2.6.0 | Documento principal de referência**

---

## OBJETIVO PRINCIPAL

O DevMobile é um IDE completo que roda **diretamente no celular**.
Todos os dados são salvos **no próprio celular** (AsyncStorage).
O app **não depende do servidor Replit** para funcionar — o Replit é apenas ambiente de desenvolvimento.

---

## ONDE OS DADOS SÃO SALVOS

**Tudo fica salvo no celular, dentro do app, em AsyncStorage:**

| O que | Chave no AsyncStorage |
|---|---|
| Projetos + arquivos | `@devmobile/projects` |
| Provedores de IA | `@devmobile/ai_providers` |
| Config Git/GitHub | `@devmobile/git_configs` |
| Configurações | `@devmobile/settings` |
| Memória da Jasmim | `@devmobile/ai_memory` |
| Projeto/arquivo ativos | `@devmobile/active_project_id` |

Salvamento automático: a cada 1,5 segundos durante digitação + imediatamente ao trocar de arquivo + imediatamente ao fechar/minimizar o app (`AppState`).

---

## MODOS DE OPERAÇÃO

### Modo LOCAL (padrão — sem nenhum servidor)
O que funciona SEM o servidor Replit:
- Editor de código completo (com syntax highlight)
- Todos os projetos e arquivos
- Gerenciador de projetos
- GitHub / GitLab (clone, push, pull) — API direto do GitHub, sem backend
- Assistente de IA Jasmim — com qualquer provedor configurado
- IA Gratuita (Gemini Cortesia) — sem precisar de chave
- Tarefas (Taski)
- Checkpoints / histórico
- Exportar ZIP
- Importar ZIP / TAR / arquivos
- Preview HTML local
- Playground HTML
- Manual completo

### Modo REMOTO (opcional — com servidor)
Funciona APENAS se houver servidor configurado (Replit ativo, ou Termux local):
- Terminal Linux real
- Preview de servidor (Node.js / Python rodando)
- VS Code (code-server) via WebView
- Upload/download de arquivos para o servidor
- Banco de dados remoto (Neon/PostgreSQL)

---

## CONFIGURAÇÃO DE PORTAS

```
Porta local padrão (API/terminal): 8080
Porta code-server (VS Code):       3001
Porta preview:                     8080

URL local (Termux ou API no celular):
  http://127.0.0.1:8080

URL auto-detectada pelo app (prioridade):
  1. EXPO_PUBLIC_API_BASE_URL  (env var fixa — se definida)
  2. customServerUrl           (configurado nas settings do app)
  3. http://localhost:8080     (Termux local — ping automático)
  4. https://<EXPO_PUBLIC_DOMAIN> (servidor Replit — fallback)
  5. vazio                     (modo offline puro)
```

**IMPORTANTE:** A porta correta para o servidor local é **8080**, não 18115.
O arquivo `runtimeMode.ts` foi corrigido para usar 8080 como padrão.

---

## EDITORES E VISUALIZADORES (funcionam sem o servidor Replit)

### Editor local embutido
- Componente `CodeEditor.tsx`
- Syntax highlighting para JS, TS, Python, HTML, CSS, JSON, etc.
- Auto-save robusto (1,5s + troca de arquivo + background)
- **Roda 100% local, sem nenhum servidor**

### VS Code Web (via WebView — sem instalar nada)
- URL: `https://github.dev/{usuario}/{repo}`
- Roda no navegador/WebView do celular
- Requer internet (acessa github.dev), mas NÃO requer o servidor Replit
- Disponível na aba "Push para GitHub" após enviar o projeto

### StackBlitz (via WebView — sem instalar nada)
- URL: `https://stackblitz.com/github/{usuario}/{repo}`
- VS Code + Node.js + npm rodando no navegador
- Requer internet, NÃO requer o servidor Replit

### Gitpod (via WebView — sem instalar nada)
- URL: `https://gitpod.io/#https://github.com/{usuario}/{repo}`
- Terminal Linux completo (50h grátis/mês)
- Requer internet, NÃO requer o servidor Replit

### code-server real (VS Code completo — requer servidor local)
- Precisa do processo `code-server` rodando localmente
- No Replit: roda na porta 3001, proxied pelo api-server
- No celular: possível via Termux (futuro)
- Sem processo servindo = sem code-server. Não tem como contornar.

---

## TERMINAL

### Sem servidor (modo atual no APK)
- Mostra banner "Sem servidor"
- Permite digitar e copiar comandos (para colar no Termux separado)
- Não trava nem mostra tela vermelha

### Com servidor Termux (futuro)
- Instalar Termux pelo F-Droid (NÃO pela Play Store — versão desatualizada)
- Configurar servidor local na porta 8080
- O app detecta automaticamente via ping em `localhost:8080`

### Com servidor Replit (desenvolvimento)
- URL: `https://<seu-domínio>.replit.dev`
- Configurar em Settings > URL do servidor customizado

---

## GITHUB / REPOSITÓRIO (funciona sem o servidor Replit)

O GitHub é chamado **diretamente** pelo app, sem passar pelo backend:
- Clone público/privado → `api.github.com` direto
- Push → `api.github.com` direto
- GitHub Pages → `api.github.com` direto
- Arquivos binários → armazenados como base64

Token necessário apenas para repos privados e para push/Pages.

---

## ARQUIVOS CRÍTICOS

```
artifacts/mobile/
├── context/AppContext.tsx        — persistência, projetos, arquivos, save
├── components/CodeEditor.tsx     — editor local, auto-save robusto
├── hooks/useApiBase.ts           — URL da API (local/remoto/offline)
├── services/apiBase.ts           — lógica de URL por estratégia
├── services/runtimeMode.ts       — portas e modo de operação (PORTA: 8080)
├── services/githubService.ts     — GitHub direto (sem backend)
├── components/Terminal.tsx       — terminal (graceful sem servidor)
├── components/PreviewPanel.tsx   — preview (graceful sem servidor)
├── components/VSCodeView.tsx     — code-server WebView
├── app/(tabs)/plugins.tsx        — plugins (modo simulação sem servidor)
├── app/(tabs)/settings.tsx       — configurações locais
└── app.json                      — v2.6.0, versionCode 34, owner maikon1
```

---

## RESULTADO ESPERADO DO APK

- App abre sem depender do servidor Replit
- Editor funciona 100% offline
- Projetos e arquivos salvos no celular (não somem ao fechar)
- GitHub funciona direto (clone, push, Pages)
- Terminal mostra aviso elegante quando sem servidor
- VS Code / StackBlitz / Gitpod abrem no navegador após push para GitHub
- IA funciona com provedor configurado (Gemini Cortesia é gratuito sem chave)

---

## BUILD EAS

```bash
cd artifacts/mobile
EAS_NO_VCS=1 EAS_SKIP_AUTO_FINGERPRINT=1 \
  eas build --platform android --profile preview --non-interactive --no-wait
```

Conta: maikon1 (meulegale1@gmail.com)
Projeto EAS: 494d3229-54ec-4f5e-842e-93cc706a6b21
Acompanhar: https://expo.dev/accounts/maikon1/projects/app-ide/builds

# DevMobile — Manual Completo de Build
**App:** DevMobile IDE  
**Versão:** 2.8.0  
**Package:** `com.devmobile.ide`  
**Owner Expo:** `maikon12`  
**Project ID:** `57007145-e348-4887-84e6-3c20644f5ec4`

---

## SUMÁRIO

1. [Pré-requisitos](#1-pré-requisitos)
2. [Configurar variáveis de ambiente (.env)](#2-configurar-variáveis-de-ambiente)
3. [Método 1 — EAS Build (Expo) — APK na nuvem](#3-método-1--eas-build-expo)
4. [Método 2 — Capacitor — APK local no PC](#4-método-2--capacitor-apk-local)
5. [Solução de problemas comuns](#5-solução-de-problemas-comuns)
6. [Estrutura do projeto](#6-estrutura-do-projeto)
7. [Chaves de API necessárias](#7-chaves-de-api)

---

## 1. Pré-requisitos

### Para os dois métodos:
- **Node.js 20+** → https://nodejs.org
- **pnpm** → `npm install -g pnpm`
- **Git** → https://git-scm.com

### Só para Método 1 (EAS):
- Conta no **Expo** → https://expo.dev (gratuita)
- **EXPO_TOKEN** → https://expo.dev/accounts/maikon12/settings/access-tokens

### Só para Método 2 (Capacitor):
- **Android Studio** → https://developer.android.com/studio
- **JDK 17+** (vem com Android Studio)
- **Android SDK** configurado (SDK 33 ou superior)

---

## 2. Configurar variáveis de ambiente

### 2.1 Copie o arquivo de exemplo:
```bash
cp .env.example .env
```

### 2.2 Edite o `.env` com suas chaves:

```env
# Modo do app (deixe como cloud para usar o servidor)
EXPO_PUBLIC_APP_MODE=cloud
EXPO_PUBLIC_API_STRATEGY=cloud

# Sua chave de IA favorita (pelo menos uma):
EXPO_PUBLIC_GEMINI_KEY=AIzaSy...       # Grátis: https://aistudio.google.com/apikey
EXPO_PUBLIC_GROQ_KEY=gsk_...           # Grátis: https://console.groq.com
EXPO_PUBLIC_OPENAI_KEY=sk-...          # Pago: https://platform.openai.com
EXPO_PUBLIC_ANTHROPIC_KEY=sk-ant-...   # Pago: https://console.anthropic.com

# GitHub (opcional, para push/import de projetos):
EXPO_PUBLIC_GITHUB_TOKEN=ghp_...
EXPO_PUBLIC_GITHUB_USER=seu_usuario

# EAS (só para Método 1):
EXPO_TOKEN=seu_expo_token_aqui
```

> **Dica grátis:** Use Gemini (Google) ou Groq — ambos têm plano gratuito generoso.

---

## 3. Método 1 — EAS Build (Expo)

Gera o APK na nuvem da Expo. Não precisa de Android Studio instalado.

### 3.1 Instalar dependências:
```bash
# Dentro da pasta do projeto (artifacts/mobile ou raiz se extraiu o zip):
npm install
```

### 3.2 Fazer login no Expo:
```bash
npx eas-cli login
# ou com token:
export EXPO_TOKEN=seu_token_aqui
```

### 3.3 Verificar login:
```bash
npx eas-cli whoami
# Deve mostrar: maikon12
```

### 3.4 Disparar o build (APK):
```bash
EAS_NO_VCS=1 EXPO_TOKEN=$EXPO_TOKEN npx eas-cli build \
  --platform android \
  --profile preview \
  --non-interactive \
  --no-wait
```

> `--no-wait` retorna imediatamente. Acompanhe em:
> https://expo.dev/accounts/maikon12/projects/app-ide/builds

### 3.5 Ver status do build:
```bash
npx eas-cli build:list --platform android --limit 5
```

### 3.6 Quando terminar:
- Acesse o link do build no painel Expo
- Clique em **Download** para baixar o `.apk`
- Transfira para o Android e instale (habilite "fontes desconhecidas" nas configurações)

### Perfis disponíveis no eas.json:
| Perfil | Tipo | Uso |
|--------|------|-----|
| `preview` | APK | Teste rápido, instala direto |
| `development` | APK + Dev Client | Desenvolvimento com hot-reload |
| `production` | AAB | Publicar na Play Store |

---

## 4. Método 2 — Capacitor (APK local)

Gera o APK diretamente no seu PC com Android Studio. **Não usa créditos EAS.**

### 4.1 Pré-requisito: Android Studio
1. Baixe e instale: https://developer.android.com/studio
2. Abra o Android Studio → SDK Manager → instale **Android SDK 33**
3. Configure as variáveis de ambiente:

```bash
# Linux/Mac — adicione no ~/.bashrc ou ~/.zshrc:
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/emulator

# Windows — adicione nas variáveis de sistema:
# ANDROID_HOME = C:\Users\SeuNome\AppData\Local\Android\Sdk
# PATH += %ANDROID_HOME%\platform-tools
```

### 4.2 Instalar dependências:
```bash
npm install
```

### 4.3 Instalar CLI do Capacitor:
```bash
npm install -g @capacitor/cli
```

### 4.4 Gerar o build web (Expo → HTML/JS):
```bash
npx expo export --platform web
```
> Isso cria a pasta `dist/` com o app compilado.

### 4.5 Sincronizar com Capacitor:
```bash
npx cap sync android
```
> Se a pasta `android/` não existir ainda:
> ```bash
> npx cap add android
> npx cap sync android
> ```

### 4.6 Gerar o APK pelo Android Studio:
```bash
npx cap open android
```
Isso abre o Android Studio. Dentro dele:
1. Aguarde o projeto carregar (Gradle sync)
2. Menu: **Build → Build Bundle(s)/APK(s) → Build APK(s)**
3. Quando terminar: clique em **locate** para encontrar o APK

**Localização do APK gerado:**
```
android/app/build/outputs/apk/debug/app-debug.apk
```

### 4.7 Gerar APK de release (assinado):
```bash
# Dentro do Android Studio:
# Build → Generate Signed Bundle/APK → APK → preencha keystore → Release
```

### 4.8 Instalar via linha de comando (se tiver ADB):
```bash
adb install android/app/build/outputs/apk/debug/app-debug.apk
```

---

## 5. Solução de problemas comuns

### EAS Build — "Unable to resolve module react-native"
**Causa:** metro.config.js procurava na pasta errada.
**Status:** JÁ CORRIGIDO no `metro.config.js` deste projeto.

### EAS Build — "Invalid project ID"
```bash
npx eas-cli init
# Confirme: owner=maikon12, slug=app-ide
```

### EAS Build — "Not logged in"
```bash
export EXPO_TOKEN=seu_token
npx eas-cli whoami
```

### Capacitor — "SDK location not found"
1. Crie o arquivo `android/local.properties`:
```
sdk.dir=/home/SEU_USUARIO/Android/Sdk
# Windows: sdk.dir=C\:\\Users\\SEU_USUARIO\\AppData\\Local\\Android\\Sdk
```

### Capacitor — Gradle sync falhou
```bash
cd android
./gradlew clean
cd ..
npx cap sync android
```

### App abre tela branca
- Verifique se o `dist/` foi gerado antes do `cap sync`
- Reexecute: `npx expo export --platform web && npx cap sync android`

### Erro de permissão no Android (instalar APK):
- Vá em Configurações → Segurança → **Instalar apps desconhecidos**
- Habilite para o gerenciador de arquivos ou navegador

---

## 6. Estrutura do projeto

```
artifacts/mobile/           ← Raiz do projeto mobile
├── app/                    ← Telas (Expo Router)
│   └── (tabs)/
│       ├── index.tsx       ← Tela inicial / Explorer de projetos
│       ├── editor.tsx      ← Editor de código (Monaco)
│       ├── ai.tsx          ← Chat com IA
│       ├── terminal.tsx    ← Terminal
│       ├── browser.tsx     ← Navegador embutido
│       ├── tasks.tsx       ← Gerenciador de tarefas
│       ├── plugins.tsx     ← Plugins e extensões
│       ├── pwa.tsx         ← Gerenciador de PWA
│       └── settings.tsx    ← Configurações (tokens, API etc)
├── components/             ← Componentes reutilizáveis
│   ├── APKBuilderModal.tsx ← Modal de build APK (dispara EAS)
│   ├── AIChat.tsx          ← Interface de IA
│   ├── CodeEditor.tsx      ← Editor principal
│   ├── GitHubModal.tsx     ← Push/Import GitHub
│   └── Terminal.tsx        ← Terminal embutido
├── context/
│   └── AppContext.tsx      ← Estado global (projetos, configs)
├── services/
│   ├── githubService.ts    ← Integração GitHub API
│   ├── storageService.ts   ← Persistência local (SQLite)
│   └── runtimeMode.ts      ← Detecção de ambiente
├── app.json                ← Configuração Expo
├── eas.json                ← Perfis de build EAS
├── capacitor.config.ts     ← Configuração Capacitor
├── metro.config.js         ← Config Metro (monorepo-aware)
├── .env.example            ← Modelo de variáveis de ambiente
└── package.json            ← Dependências
```

---

## 7. Chaves de API

### IA (pelo menos uma):

| Provedor | Onde obter | Custo |
|----------|-----------|-------|
| **Google Gemini** | https://aistudio.google.com/apikey | Grátis |
| **Groq** | https://console.groq.com/keys | Grátis |
| OpenAI | https://platform.openai.com/api-keys | Pago |
| Anthropic | https://console.anthropic.com/settings/keys | Pago |
| OpenRouter | https://openrouter.ai/keys | Grátis + Pago |
| xAI / Grok | https://console.x.ai | Pago |

### GitHub (opcional):
- Acesse: https://github.com/settings/tokens
- Crie um token com permissões: `repo`, `workflow`
- Cole em: `EXPO_PUBLIC_GITHUB_TOKEN`

### Expo (só EAS Build):
- Acesse: https://expo.dev/accounts/maikon12/settings/access-tokens
- Crie um token de acesso
- Cole em: `EXPO_TOKEN`

---

## Comandos rápidos (resumo)

```bash
# Instalar tudo:
npm install

# Rodar localmente (precisa do Expo Go no celular):
npx expo start

# Build APK via EAS (nuvem):
EAS_NO_VCS=1 EXPO_TOKEN=seu_token npx eas-cli build --platform android --profile preview

# Build via Capacitor (local):
npx expo export --platform web
npx cap sync android
npx cap open android   # abre Android Studio → Build APK

# Ver builds EAS:
npx eas-cli build:list --platform android --limit 5

# Verificar login EAS:
npx eas-cli whoami
```

---

**DevMobile v2.8.0** | IDE mobile completo para Android

---

# 📄 RELATORIO_CORRECOES.md

# Relatório de Correções Aplicadas
**Data:** 05/04/2026
**Projeto:** Assistente Jurídico — Integração das correções do CodeSpace

---

## 1. Editor de Texto (TipTap)

| Correção | Status |
|---|---|
| `onReady` com `useCallback` estável (evita cursor pulando) | ✅ Aplicado — idêntico ao pacote externo |
| `onChange` com guard `lastSetInitData` (evita renders duplicados) | ✅ Aplicado — idêntico |
| Bibliotecas TipTap (14 extensões, versão 3.20.1) | ✅ Idênticas ao pacote externo |
| Nenhuma biblioteca de editor removida ou conflitante | ✅ Confirmado |

**Verificação:** `diff tiptap-editor.tsx` → **ZERO diferenças** entre pacote externo e app atual.

---

## 2. Chat de Voz — Jurídico (/)

| Correção | Status |
|---|---|
| `continuous=false` no Speech Recognition (captura mais limpa) | ✅ Aplicado |
| `recognition.stop()` explícito após captura (evita texto duplicado) | ✅ Aplicado |
| Guard `alreadySent` contra envio duplo | ✅ Aplicado |
| Timeout 500ms entre tentativas (mais estável) | ✅ Aplicado |
| TTS fallback rate 1.15x (fala mais rápida) | ✅ Aplicado |
| Preferência voz Google PT-BR no fallback | ✅ Aplicado |
| Pitch 1.05 (tom mais natural) | ✅ Aplicado |

---

## 3. Chat de Voz — Campo Livre (/codigo)

| Correção | Status |
|---|---|
| Chat de voz completo (modal com histórico) | ✅ Adicionado (não existia antes) |
| Botão "VOZ" no header do Assistente Livre | ✅ Adicionado |
| TTS com edge-tts + fallback speechSynthesis | ✅ Adicionado |
| Digitação como alternativa ao microfone | ✅ Adicionado |
| Usa mesma chave/provedor configurado no Campo Livre | ✅ Adicionado |
| Ditado de texto: `continuous=false` com stop imediato | ✅ Aplicado |
| Guard `captured` contra captura duplicada | ✅ Aplicado |

---

## 4. Backend — Rotas e IA

| Correção | Status |
|---|---|
| Gemini direto via `AI_INTEGRATIONS_GEMINI_API_KEY` em `geminiStream()` | ✅ Aplicado |
| Gemini direto via `AI_INTEGRATIONS_GEMINI_API_KEY` em `geminiStreamMessages()` | ✅ Aplicado |
| Modelo `gemini-2.5-flash` como fallback padrão | ✅ Aplicado |
| Placeholder nas chaves OpenAI/Gemini (evita crash sem env var) | ✅ Aplicado |
| Rotas CNJ Comunicações (`/api/cnj/comunicacoes`) | ✅ Adicionado |
| Download certidões CNJ (`/api/cnj/comunicacoes/certidao/:hash`) | ✅ Adicionado |
| Fatal error handler com `process.exit(1)` | ✅ Aplicado |

---

## 5. Frontend — Páginas e Navegação

| Correção | Status |
|---|---|
| Página Comunicações CNJ (`/comunicacoes`) | ✅ Adicionada |
| Link "Comunicações" no menu do Jurídico | ✅ Adicionado |
| Ordem do menu: PDPJ → Comunicações → Tramitação | ✅ Aplicado |
| Rota `/comunicacoes` em App.tsx | ✅ Adicionada |
| ErrorBoundary envolvendo todas as rotas | ✅ Já existia |

---

## 6. PWA e Produção

| Correção | Status |
|---|---|
| Cache control `no-cache` para `sw.js` (service worker) | ✅ Aplicado |
| Cache control `no-cache` para `manifest.json` | ✅ Aplicado |
| TTS edge-tts com `--rate=+18%` (velocidade aumentada) | ✅ Já estava aplicado |
| `python3` em vez de `python` para edge-tts | ✅ Já estava aplicado |

---

## 7. Banco de Dados

| Item | Status |
|---|---|
| Schema (`shared/schema.ts`) — 16 tabelas | ✅ Idêntico ao pacote externo |
| Storage (`server/storage.ts`) | ✅ Idêntico ao pacote externo |
| Nenhuma tabela nova necessária | ✅ Confirmado |

**Tabelas verificadas:** users, snippets, custom_actions, ementas, ai_history, prompt_templates, doc_templates, shared_pareceres, processos_monitorados, app_settings, tramitacao_publicacoes, djen_clientes, djen_publicacoes, djen_execucoes, conversations, messages.

---

## 8. Dependências (package.json)

| Item | Status |
|---|---|
| Todas as dependências do pacote externo presentes | ✅ Confirmado |
| Nenhuma biblioteca removida indevidamente | ✅ Confirmado |
| `axios` adicionado (necessário para rotas CNJ) | ✅ Extra nosso |

---

## 9. Variáveis de Ambiente

| Variável | Status |
|---|---|
| `DATABASE_URL` | ✅ Configurada |
| `SESSION_SECRET` | ✅ Configurada |
| `DATAJUD_API_KEY` | ✅ Configurada |
| `PDPJ_PEM_PRIVATE_KEY` | ✅ Configurada |
| `AI_INTEGRATIONS_GEMINI_API_KEY` | ✅ Configurada (Replit) |
| `AI_INTEGRATIONS_GEMINI_BASE_URL` | ✅ Configurada (Replit) |
| `AI_INTEGRATIONS_OPENAI_API_KEY` | ✅ Configurada (Replit) |
| `AI_INTEGRATIONS_OPENAI_BASE_URL` | ✅ Configurada (Replit) |

---

## Método de Verificação

Todas as correções foram verificadas por comparação direta (`diff`) entre os arquivos do pacote externo (`/tmp/extract_complete/`) e os arquivos atuais do projeto. Os seguintes arquivos foram confirmados como **100% idênticos**:

- `client/src/components/tiptap-editor.tsx`
- `shared/schema.ts`
- `server/storage.ts`
- `tailwind.config.ts`
- Todos os 40+ componentes UI em `client/src/components/ui/`
- Todas as integrações em `client/replit_integrations/` e `server/replit_integrations/`

As únicas diferenças restantes são:
1. `data-testid` extras no Campo Livre (melhoria nossa para testes)
2. Cores do ErrorBoundary (tema escuro vs claro — puramente cosmético)

**Conclusão:** Todas as correções do pacote externo (CodeSpace) foram integradas com sucesso.

---

*Relatório gerado automaticamente em 05/04/2026*

---

# 📄 replit.md

# Assistente Jurídico IA

Um assistente jurídico baseado em IA para advogados brasileiros, que gera petições, minutas e documentos jurídicos completos com formatação ABNT automática.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080, proxied at `/api`)
- `pnpm --filter @workspace/assistente-juridico run dev` — run the frontend (port 23893, proxied at `/`)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string, `SESSION_SECRET` — session secret

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React 18, Vite, TipTap v3 (editor único), Wouter, TanStack Query, Tailwind, shadcn/ui
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- AI: @google/genai (Gemini), openai (OpenAI/Groq/OpenRouter/etc)
- PDF: pdfjs-dist (legado) para extração de texto
- Word: mammoth (extração) + docx (exportação)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/db/src/schema/index.ts` — DB schema (source of truth)
- `artifacts/api-server/src/` — Express API server
  - `routes/ai.ts` — Rotas de IA (streaming SSE)
  - `routes/upload.ts` — Upload de arquivos (150MB, pdfjs-dist)
  - `routes/crud.ts` — CRUD de snippets, ementas, histórico, etc.
  - `routes/settings.ts` — Configurações e chaves de API
  - `routes/jurisprudencia.ts` — Busca no DataJud CNJ
  - `storage.ts` — Storage layer (PostgreSQL com fallback em memória)
  - `local-config.ts` — Config local em arquivo JSON
- `artifacts/assistente-juridico/src/` — Frontend React
  - `pages/legal-assistant.tsx` — Página principal (editor + IA)
  - `pages/configuracoes.tsx` — Configurações de chaves
  - `pages/jurisprudencia.tsx` — Busca de jurisprudência
  - `pages/ementas.tsx` — Biblioteca de ementas
  - `pages/historico.tsx` — Histórico de IA
  - `pages/codigo.tsx` — Assistente de código web
  - `components/tiptap-editor.tsx` — Editor TipTap v3 (único editor)
  - `lib/legal-formatter.ts` — Conversor ABNT: texto → HTML

## Architecture decisions

- **IA usa apenas chaves do usuário**: Nunca usa `AI_INTEGRATIONS_*` da Replit. Todas as chaves são armazenadas no banco de dados via `storage.setSetting()` e lidas com `getLocalConfig()` / `storage.getSetting()`.
- **Editor único TipTap v3**: O projeto original tinha múltiplos editores. Mantemos apenas TipTap v3 conforme bugfix #3.
- **Formatação ABNT automática**: O texto gerado pela IA passa por `plainTextToLegalHtml()` antes de entrar no TipTap, convertendo parágrafos em HTML com estilos ABNT (recuo 4cm, justificado, títulos em caixa alta centrados).
- **Upload 150MB**: multer configurado com `fileSize: 150 * 1024 * 1024`. PDF extraído com `pdfjs-dist` (não `pdf-parse`).
- **Storage com fallback**: Se o banco não está disponível, usa `MemoryStorage` em memória.

## Product

- Assistente principal: cole texto/dados, escolha uma ação (gerar minuta, resumir, revisar, etc.), clique em "Gerar com IA"
- O documento gerado aparece no editor TipTap com formatação ABNT automática
- Painel de refinamento via chat para ajustar o documento
- Importação de PDF, DOCX, TXT até 150MB
- Busca de jurisprudência via DataJud CNJ
- Biblioteca de ementas salvas
- Histórico de gerações de IA
- Exportação para DOCX
- Assistente de código web (HTML/CSS/JS com preview)
- Configurações: chaves Gemini, OpenAI, Groq, Perplexity, custom, DataJud CNJ

## User preferences

- Português brasileiro em toda a interface
- Formatação ABNT para documentos jurídicos
- Tema azul-marinho profissional (navy)

## Gotchas

- TipTap v3: `TextStyle` e `Color` são named exports de `@tiptap/extension-text-style` e `@tiptap/extension-color` respectivamente (não default exports). `BubbleMenu` não está disponível em `@tiptap/react` v3.
- `pg` e `pdfjs-dist` devem estar no array `external` do `build.mjs` do api-server.
- Nunca usar `AI_INTEGRATIONS_OPENAI_API_KEY` ou `AI_INTEGRATIONS_GEMINI_API_KEY` — apenas chaves do usuário via `storage.getSetting()` e `getLocalConfig()`.
- Para importar PDF: usar `pdfjs-dist/legacy/build/pdf.mjs` com `await import()` dinâmico (não `pdf-parse`).

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details

---

# 📄 replit.md

# HTML Playground + Assistente Juridico

## Overview
This project delivers a two-in-one application: an **HTML Playground** for live code preview and an **Assistente Juridico** (Legal Assistant). The Legal Assistant is an AI-powered tool designed to process legal texts using prompts inspired by the Brazilian judicial AI system, Apoia. Its core purpose is to streamline legal document handling, analysis, and generation, aiming for enhanced efficiency and accuracy in legal operations.

The business vision is to provide a comprehensive, AI-driven solution for legal professionals, significantly reducing manual effort in document drafting, review, and analysis. This platform has the potential to capture a significant share of the legal tech market in Brazil by offering tailored features that address specific needs of the Brazilian legal system. The project ambitions include continuous improvement of AI models, integration with more judicial systems, and expansion of legal functionalities to become an indispensable tool for lawyers and legal entities.

## User Preferences
- Portuguese (BR) language for UI
- Simple, easy-to-use interface (user is not technical)
- Mobile-friendly design
- User wants results to persist (not disappear on page refresh)
- User works with large legal documents (up to 50MB)

## System Architecture

### UI/UX Decisions
The application features a professional green (hsl 152) theme, suitable for legal contexts, with both light and dark modes. It is designed to be mobile-responsive, offering a seamless experience across devices. The Assistente Juridico is the main landing page, reflecting its primary importance.

### Technical Implementations
- **Frontend**: Built with React, Vite, Tailwind CSS, and shadcn/ui for a modern and responsive user interface. `wouter` is used for routing, and `TanStack Query` manages server state.
- **Backend**: An Express.js server handles API requests, with PostgreSQL and Drizzle ORM for data persistence.
- **AI Integration**: All AI models (Premium, Econômico, Refine) use custom/demo key when available (via `geminiStream`/`geminiStreamMessages` with `customKey/customUrl/customModel` params), falling back to Replit AI Integrations only when no user key is configured. Custom key with URL → OpenAI-compatible API (Groq, etc.); custom key without URL → direct Google Gemini API. Playground and Previdenciário also use custom keys when available.
- **Workflow Config**: The "Start application" workflow must NOT use `waitForPort` in `.replit` — removing it fixes the persistent DIDNT_OPEN_A_PORT Replit health-check failure. The server binds to 0.0.0.0:5000 and responds HTTP 200 correctly.
- **Document Processing**:
    - **Text Extraction**: `pdf-parse` (v2) for PDFs and `mammoth` for Word documents enable text extraction from various file types.
    - **OCR**: Automatic OCR for scanned PDFs using `pdftoppm` and `Tesseract` (por+eng).
    - **Transcription**: `Whisper API` and `ffmpeg` are used for audio/video transcription (MP3, WAV, M4A, MP4, MOV, .opus, .ptt, .ogg).
- **Formatting Panel**: Built-in formatting settings dialog accessible from result toolbar. User can configure: font family (Times New Roman, Arial, Courier New, Calibri), font size (10-14pt), line spacing (1-2.5), text alignment (justify/left/center/right), paragraph indent (0-4cm), citation indent (2-5cm). Settings persist in localStorage and apply to both screen display and Word export. Designed for mobile use.
- **Financial Audit Calculator**: `/auditoria` page provides a judicial sentence calculator comparing scenarios (Bank vs. Sentence) with TJMG monetary correction, BCB rates, and detailed monthly memorials. It supports Word export and PDF printing.
- **Code Assistant**: `/codigo` page — a separate AI assistant for code generation (HTML, Python, JS, etc.) that uses ONLY the user's own API key (no Replit credits). Supports preset configurations for OpenRouter, DeepSeek, Groq, Together AI, Mistral, Google Gemini, Perplexity, or any OpenAI-compatible API. Chat-style interface with streaming, history persistence in localStorage.
- **PWA Support**: The application is installable as a Progressive Web App (PWA) with offline capabilities.

### Feature Specifications

#### HTML Playground (`/playground`)
- Split-panel editor (HTML/CSS/JS/React/Python) with live iframe preview.
- **Real Python execution**: Uses Python 3.11 interpreter on the server (child_process), NOT AI. Zero API charges.
- **Real JavaScript execution**: Uses Node.js on the server. Zero API charges.
- Supports external CDN resources via blob URLs.
- Snippet management: save, load, delete, rename, search, and filter.
- Auto-save to `localStorage`.
- Export to `.html`, `.jsx`, `.py`, copy to clipboard.
- Editor minimization/expansion.

#### Assistente Juridico (`/`)
- **AI Actions**: Six built-in actions (Summarize, Review, Refine, Simple Language, Draft, Analyze) and support for custom AI models.
- **Document Handling**:
    - Import PDF, Word, and text files (up to 50MB, multiple files).
    - Export results as `.txt` or Word (`.docx`).
    - Document Templates with `{{CONTEUDO}}` placeholder for formatted Word exports.
    - Document selection dialog for multi-file imports.
- **AI Refinement Chat**: Multi-turn chat for refining AI results, maintaining full conversation history and context. All history is sent without truncation.
- **Jurisprudence Library**: Save, manage, and use `ementas` as AI references.
- **AI History**: Persisted history of all AI interactions, viewable and manageable. Full history (no limit) is sent as context to AI for continuity.
- **Cost Management**: Selectable models (Premium/Econômico) with cost comparison and dynamic `max_completion_tokens`. Effort slider and verbosity settings.
- **Minimum Document Length**: Minutas and petições require a minimum of 15 pages (~7,500 words). Prompts enforce extensive development of each section.
- **Custom Key Integration**: All features (text generation, voice chat, conversation chat, refinement) work with user-configured keys (Groq, Gemini, OpenAI, OpenRouter, Perplexity). The system auto-detects the provider from the key prefix and falls back to demo key → Replit integration.
- **Voice Input**: Web Speech API for dictation in Portuguese (BR).
- **JWT Token Generator**: `/token` page for generating PEM-signed JWT tokens for authentication.
- **Large Document Processing**: Chunking for documents over 40K characters, and auto-summarization for models with smaller context windows (e.g., Econômico model).

#### Consulta Processual (`/consulta`)
- Search any Brazilian court process by CNJ number using DataJud public API (CNJ).
- Auto-detects tribunal from process number (TJMG, TJSP, TRF, STJ, etc.).
- Displays process details: class, orgao julgador, ajuizamento date, assuntos.
- Lists all andamentos (movements) sorted by date, with expand/collapse for large lists.
- Copy all data to clipboard.
- Free, no paid API required - uses CNJ public API key.

#### Painel de Processos (`/painel`)
- Dashboard for monitoring multiple court processes saved in database.
- Add processes by CNJ number - auto-fetches data from DataJud.
- Nickname (apelido) for each process for easy identification.
- Shows: class, orgao julgador, assuntos, data ajuizamento, last movement.
- Expand to see all andamentos (movements) with timeline view.
- Refresh individual processes to get latest movements from DataJud.
- Archive/reactivate processes. Filter by ativo/arquivado/todos.
- Copy all process data to clipboard.
- Delete processes from monitoring.
- Persisted in PostgreSQL database.

#### JWT Token Generator (`/token`)
- Generates PEM-signed JWT tokens (RS256) for PDPJ/PJUD authentication.
- Two modes: PDPJ (Swagger) and PJUD (API) with different iss/aud values.
- Fields: CPF (sub), name, tribunal, jti (unique ID), configurable expiry.
- Auto-cleans PEM keys with Bag Attributes and reformats line breaks.
- Email template for PDPJ public key registration.
- Bearer token copy for Swagger authorization.

## External Dependencies
- **OpenAI API**: For all AI processing (GPT-4o, GPT-4o-mini models).
- **pdf-parse (v2)**: For text extraction from PDF files.
- **mammoth**: For text extraction from Word (.docx) files.
- **Tesseract OCR**: Used for Optical Character Recognition on scanned PDF images.
- **ffmpeg**: For audio/video file processing in transcription.
- **Whisper API**: For audio/video transcription services.
- **PostgreSQL**: The primary database for persistent storage.
- **debit.com.br**: Source for TJMG monetary correction factors (accessed via `/api/tjmg/fatores`).
- **SGS API (Banco Central do Brasil)**: Used to fetch BCB interest rates for financial calculations.
- **DataJud API (CNJ)**: Public API for querying process data and movements from all Brazilian courts. Uses public API key from CNJ wiki (can be overridden via DATAJUD_API_KEY env var).
- **Corporativo Proxy (PDPJ/CNJ)**: Public API at `gateway.cloud.pje.jus.br/corporativo-proxy` for querying lawyer data (by CPF or OAB) and magistrates (by tribunal). Accessed via `/api/corporativo/*` proxy endpoints. Only accessible from Brazilian IPs.
  - Swagger docs: `https://gateway.stg.cloud.pje.jus.br/corporativo-proxy/swagger-ui.html`
  - API spec: `https://gateway.stg.cloud.pje.jus.br/corporativo-proxy/v2/api-docs?group=V1`
  - Full controllers: Advogado, Lotacao, Magistrado, Organizacional, Sistema, Usuario
  - Production base: `https://gateway.cloud.pje.jus.br/corporativo-proxy/api/v1`
  - Staging base: `https://gateway.stg.cloud.pje.jus.br/corporativo-proxy/api/v1`
- **Domicílio Judicial Eletrônico (PDPJ/CNJ)**: System for receiving court communications (citações/intimações) from all courts.
  - Docs: `https://docs.pdpj.jus.br/servicos-negociais/domicilio-judicial-eletronico/`
  - Swagger (staging): `https://gateway.stg.cloud.pje.jus.br/domicilio-eletronico-hml/swagger-ui/index.html`
  - Key endpoints: comunicações de representantes, listar representados, verificar habilitação, pessoa física/jurídica, notificações, certidões
  - Auth: OAuth2 via CNJ SSO (Keycloak) - requires Corporativo credentials
  - Requires Brazilian IP for production access
- **ComunicaAPI (CNJ)**: API for querying court communications (citações/intimações).
  - SwaggerHub docs: `https://app.swaggerhub.com/apis-docs/cnj/pcp/1.0.0`
  - Production: `https://comunicaapi.pje.jus.br/api/v1`
  - Homologation: `https://hcomunicaapi.cnj.jus.br/api/v1`
  - Implemented: `/api/cnj/comunicacoes` (search) and `/api/cnj/comunicacoes/certidao/:hash` (PDF download)
  - Frontend page: `/comunicacoes` with search by OAB, advogado, parte, processo
  - Supports both production and homologation environments
- **PDPJ-Br Documentation Portal**: `https://docs.pdpj.jus.br/` - Central documentation for all PDPJ services.
  - Services available: Organizacional, SSO/Auth, Discovery/Gateway, Marketplace, Mensageria, Notificações, BNMP, eCarta, Criminal, MNI Client, Domicílio Eletrônico
  - All PDPJ services use OAuth2 via Keycloak SSO
  - Architecture: microservices with Eureka (discovery), Zuul (gateway), RabbitMQ (messaging)

#### Consulta Corporativo (`/corporativo`)
- Tabs: Advogado (lawyer lookup) and Magistrado (judge search).
- Advogado: Search by CPF (all OAB inscriptions) or by UF + OAB number.
- Magistrado: Search by tribunal (TJMG, TJSP, TRFs, TRTs, STJ, TST, etc.).
- Copy individual results or all results to clipboard.
- Filter magistrates by name.
- Uses PDPJ Corporativo Proxy public API (CNJ).

#### Consulta PDPJ (`/pdpj`)
- Authenticated PDPJ API access using auto-generated JWT tokens (PEM key).
- Tabs: Conexão (test), Comunicações (citações/intimações), Representados, Habilitação, Pessoa.
- Auto-generates JWT tokens server-side using PDPJ_PEM_PRIVATE_KEY.
- Supports PDPJ (Swagger) and PJUD (API) authentication modes.
- Supports Homologação and Produção environments.
- Proxied through backend for security (tokens never exposed to client).
- Geo-restricted: requires Brazilian IP for production access.

---

# 📄 cacabug.md

# Caça-Bug — documentação

> Versão **1.5** · documentação gerada em 18/11/2026. Feita para o dono LER e para QUALQUER IA entender o projeto sem ler o código inteiro (mais barato e com menos erro). Para mexer numa parte, a IA abre só o arquivo dela (veja o mapa no fim).

## 📌 O que é
Acha os **defeitos de verdade** num projeto (botão que não funciona, tela branca, erro), compara com quando funcionava e gera o zip limpo. Celular e PC (.exe, porta 7710). Também vem inteiro dentro do Laboratório e do SK Jurídico.

## ✨ Recursos
- **Projetos**: importar (.zip, arquivos soltos, pasta) e **🩺 Diagnóstico rápido**.
- **🧰 Ferramentas** (pasta `ferramentas/`, montadas pelo `montar.py` na ordem de `ordem.txt`): Cirurgião, Projeto Lab, Triagem, Raio-X, Analisador universal, Desembrulhar, Gerador EAS, AI Code Studio. Cada ferramenta recebe o projeto pelo `__hub.abrir(arquivo, 'A')`.
- **🗂 Organizar**, **🧼 Zip limpo** (tira node_modules, .git, restos da Replit, logs e **senhas**; o original não muda), **📋 Relatórios** guardados, **⚖️ Comparar versões**.
- **🤖 IA** (o Meu Chat aqui dentro; dentro do jurídico ele usa `../meu-chat`) e **💻 Terminal de verdade**.
- Recebe projeto do Laboratório por `window.__receber(arquivo)` (não duplica: mesmo nome e tamanho = só escolhe).

## 🗄 Onde ficam os dados
IndexedDB próprio: `projetos`, `relatorios`, `kv`.

## 🧩 Como é montado
Mesma base do Mini SK (objeto **`SK`**, banco próprio). `99-app.js` liga as abas.

## 🛡 Regras que NÃO podem quebrar (para qualquer IA que mexer aqui)
1. **Entregar o arquivo INTEIRO**, nunca "troque este pedaço" (o dono não programa).
2. **Nunca guardar nem pedir segredo** (chave de IA, token, senha) em arquivo do projeto. Chaves ficam só no aparelho (ou no cofre TRANCADO com senha). Nada de `.env` nem `local.config.json` no zip.
3. **Nunca apagar de vez**: o que apaga pede confirmação (ou CONFIRMO), e sempre que der vai para lixeira/quarentena.
4. **Voz**: só voz natural grátis (a do aparelho, como `pt-br-x-pte`, ou a "Francisco"). Nada de voz robótica.
5. **Português simples** em toda tela e mensagem. O dono não lê inglês.
6. Repositórios no GitHub: **sempre privados**.
7. **Toda versão nova muda o número de versão visível** (ex.: 18/11-A → 18/11-B).

## 🧰 Ferramentas que vêm dentro
- `ferramentas/ai-code-studio.js`
- `ferramentas/analisador-universal.js`
- `ferramentas/cirurgiao.js`
- `ferramentas/desembrulhar.js`
- `ferramentas/gerador-eas.js`
- `ferramentas/meu-chat/` — app inteiro aqui dentro
- `ferramentas/montar.py`
- `ferramentas/ordem.txt`
- `ferramentas/projeto-lab.js`
- `ferramentas/raiox.js`
- `ferramentas/triagem.js`

## 🗺 Mapa dos arquivos (tirado do cabeçalho de cada arquivo)
| Arquivo | O que faz |
|---|---|
| `js/00-core.js` | (a mesma base do Mini SK, com banco próprio) Base de tudo: atalhos, eventos, avisos, janelas de confirmação e o banco de dados do navegador (IndexedDB), onde os projetos ficam salvos. |
| `js/20-zip.js` | (o mesmo do Mini SK) Lê e cria arquivos .zip SEM biblioteca externa (funciona offline). Usa o descompactador que já vem no navegador (DecompressionStream). |
| `js/30-projeto.js` | Projetos: importar (.zip, arquivos soltos ou pasta), guardar no aparelho, escolher o projeto ativo e fazer o DIAGNÓSTICO RÁPIDO: - que tipo de projeto é (Replit, Vite/React, Expo, Capacitor, servidor, PWA); - quais apps existem dentro (ex.: pasta artifacts/ do Replit); - se ABRE PELO INDEX ou não, e por quê (a "barra" do /assets, código-fonte, módulo, servidor); - o "lacre" (COOP/COEP) do terminal real; - chaves/senh… |
| `js/40-ferramentas.js` | Abre cada ferramenta (Cirurgião, Projeto Lab, Triagem, Perito…) DENTRO do app, sem mexer no jeito delas funcionarem: - entrega o projeto ativo automaticamente (não precisa importar de novo); - faz "baixar" funcionar dentro delas (no celular e no APK); - "📌 Guardar relatório" guarda o resultado na aba 📋 Relatórios. Cada ferramenta fica em ferramentas/<nome>.js e se registra em window.CB_FERRAMENTAS (dá para acrescenta… |
| `js/45-organizar.js` | Aba 🗂️ Organizar: pega o projeto em uso (aquela pasta "embolada") e devolve tudo separado — usa js/lib/organizar-core.js. |
| `js/46-limpo.js` | 🧼 ZIP LIMPO (16/11) Projeto baixado da Replit vem com tudo: node_modules, .git, .cache, .local, .upm, restos da Replit, logs… e às vezes senhas (.env). Aqui você escolhe o que tirar e o Caça-Bug guarda uma CÓPIA limpa. O original NUNCA muda. Não precisa do terminal: roda aqui mesmo, no aparelho. |
| `js/50-relatorios.js` | 📋 Relatórios guardados: cada análise fica salva no aparelho, com data, ferramenta e projeto. Não some quando você sai da ferramenta. Abrir · copiar · baixar · mandar (Drive/WhatsApp) · apagar. "Baixar todos" junta tudo num .zip. |
| `js/60-comparar.js` | ⚖️ Comparar versões: escolha 2 ou mais projetos guardados e veja - a tabela de RECURSOS por versão (IA, voz, PDF, Word, DJEN…) ✓ / — - arquivos: só numa, só na outra, mudaram, iguais - funções, rotas e telas que existem numa versão e faltam na outra Serve para saber o que dá para APROVEITAR de cada versão. |
| `js/70-ia.js` | 🤖 IA O MEU CHAT aqui dentro: as suas chaves (Gemini, Groq, OpenRouter…), o 🦙 Ollama sozinho quando estiver ligado (no PC ou no Termux), voz, internet e fotos. Os botões 📎 colocam na caixa do chat o DIAGNÓSTICO, o PLANO, um RELATÓRIO guardado ou um ARQUIVO do projeto — aí é só perguntar "o que está errado?". |
| `js/80-terminal.js` | 💻 TERMINAL DE VERDADE (16/11) O mesmo terminal do Laboratório (o que não cai): ▶ Ligar tudo · 🚀 Rodar · ⏹ Parar · 🦙 Ollama · 🗣 Voz Francisco · 🧰 Verificar e instalar · 🩺 Terminal parado? + 🔎 Análise (git log/diff, achar lixo, arquivos grandes, pacotes sem uso) e 🧼 Zip limpo. - Celular: Termux (ttyd ws://127.0.0.1:7681/ws + ponte 7683) · Computador: Caça-Bug PC (liga sozinho). O projeto em uso vai para ~/laboratorio/N… |
| `js/99-app.js` | Liga tudo: abas de baixo, tela de Projetos e tela de Diagnóstico. |
| `js/lib/expo-core.js` | expo-core.js — ☁️ Consertar um projeto EXPO para gerar APK pelo EAS Usado pelo Caça-Bug (Diagnóstico) e pelo Mini SK (painel ☁️ EAS). Junta o que os geradores antigos faziam separado (app.json, eas.json, autorizações, receita do GitHub) + limpeza da Replit, numa passada só. ExpoConserto.ler(arquivos) → dados atuais (para preencher o formulário) ExpoConserto.consertar(arquivos, cfg) → { arquivos, apagados, relato, avi… |
| `js/lib/organizar-core.js` | organizar-core.js — 🗂️ Organizar a bagunça (sem IA, sem internet) Recebe uma pilha de arquivos (pastas repetidas, versões, .md com vários códigos colados) e devolve tudo separado e explicado: - corta .md/.txt com várias páginas/códigos colados em PEÇAS separadas; - acha CÓPIAS iguais (mesmo conteúdo, nome ou pasta diferente); - agrupa VERSÕES do mesmo arquivo e escolhe a MELHOR (completa, maior); - avisa o que está I… |
| `js/lib/plano-core.js` | plano-core.js — 📋 Gerador de PLANO do projeto (sem IA, sem internet) Usado pelo Mini SK (🏗️ Preparar) e pelo Caça-Bug (Diagnóstico). Ideia do gerador de plano do DevMobile, mas completo: - telas/páginas (React Router, wouter, Expo Router, Next, páginas .html) - rotas do BACKEND (Express, Hono, Fastify, router.*) - chamadas que o APP faz (fetch, axios, apiRequest, useQuery) - CRUZAMENTO: o que o app pede e o backend n… |

## 🤖 Como pedir para uma IA mexer aqui
1. Mande ESTE documento e diga o que quer.
2. A IA diz QUAIS arquivos precisa ver (pelo mapa). Mande só esses.
3. Ela devolve os arquivos INTEIROS, muda o número da versão e diz o que fez, o que não fez e o próximo passo.

---

# 📄 laboratorio.md

# Laboratório — documentação

> Versão **18/11-B** · documentação gerada em 18/11/2026. Feita para o dono LER e para QUALQUER IA entender o projeto sem ler o código inteiro (mais barato e com menos erro). Para mexer numa parte, a IA abre só o arquivo dela (veja o mapa no fim).

## 📌 O que é
O lugar de **ANALISAR, COMPARAR, APRENDER e JUNTAR** pedaços de códigos. HTML puro: celular (PWA/APK) e PC (.exe Electron, porta 7690). Traz DENTRO, inteiros: o **Caça-Bug** e o **Laboratório 2**, além do Meu Chat.

## ✨ Recursos
- **📂 Projetos**: importa .zip, .tar.gz, pasta, um HTML só, vários arquivos ou código colado. O projeto escolhido no topo vale para TODAS as abas.
- **🔍 Análise**: arquivos, como cada página carrega, funções, quem chama quem. **🗺️ Plano macro** em .md para levar à IA.
- **⚖️ Comparar A × B**: o que funciona × o que não funciona.
- **🔍 Raio-X de APK / .EXE / build**: como foi feito, como importa arquivo, rotas `/api`, bibliotecas, chaves esquecidas (mascaradas). Parte 2: 📖 frases da tela, 🧠 instruções da IA, 🗺 código original pelo `.map`, 🧹 desembolar (com o acorn), ⚖️ comparar duas versões.
- **✂️ Fatiador**, **♻️ Recuperar backup**, **🧸 Brincar**, **🧬 Combinar** (montar código novo com peças de vários projetos), **📦 Desembrulhar**, **🧩 Grupos** (ferramentas trabalhando juntas com a 🗄 mesa).
- **🧰 Ferramentas**: as que recebem projeto (Faxina, Numerador, Preparador, Projeto Lab, Replicador, Juntador, Caça-Bug, Laboratório 2) **já abrem com o projeto escolhido** (📥, igual ao Caça-Bug; o Caça-Bug recebe por `window.__receber` sem duplicar). Kits para baixar: faxina do PC etc.
- **💻 Terminal de verdade** (Termux no celular via ttyd; PC direto): ▶ Ligar tudo · 🚀 Rodar · 🦙 Ollama · 🗣 Voz · 🧰 Verificar e instalar · 🩺 Terminal parado?
- **📒 Memória** por projeto. **🗄 Banco de Dados (Neon)** com 🤖 Pedir à IA (copiar o pedido).

## 🗄 Onde ficam os dados
IndexedDB, loja `projetos` (`{id, nome, criado, origem, arquivos: {caminho: {t: texto}}}` — binários só com o tamanho). Não sincroniza com a nuvem.

## 🧩 Como é montado
Objeto global **`LB`**; cada aba é um módulo em `js/`; `99-app.js` liga as telas. Versão visível no `index.html`.

## 🛡 Regras que NÃO podem quebrar (para qualquer IA que mexer aqui)
1. **Entregar o arquivo INTEIRO**, nunca "troque este pedaço" (o dono não programa).
2. **Nunca guardar nem pedir segredo** (chave de IA, token, senha) em arquivo do projeto. Chaves ficam só no aparelho (ou no cofre TRANCADO com senha). Nada de `.env` nem `local.config.json` no zip.
3. **Nunca apagar de vez**: o que apaga pede confirmação (ou CONFIRMO), e sempre que der vai para lixeira/quarentena.
4. **Voz**: só voz natural grátis (a do aparelho, como `pt-br-x-pte`, ou a "Francisco"). Nada de voz robótica.
5. **Português simples** em toda tela e mensagem. O dono não lê inglês.
6. Repositórios no GitHub: **sempre privados**.
7. **Toda versão nova muda o número de versão visível** (ex.: 18/11-A → 18/11-B).

## 🧰 Ferramentas que vêm dentro
- `ferramentas/ai-code-studio.html` — AI Code Studio
- `ferramentas/arrumador.html` — Arrumador de Backups
- `ferramentas/banco-neon.html` — Banco de Dados (Neon)
- `ferramentas/cacabug/` — app inteiro aqui dentro
- `ferramentas/colador.html` — Colador de Links
- `ferramentas/faxina.html` — 🧹 Faxina de Repetidos
- `ferramentas/iara-suite.html` — Iara Suite — Code Editor · APK Builder · Site Extractor
- `ferramentas/juntador.html` — Juntador de Arquivos
- `ferramentas/laboratorio2/` — app inteiro aqui dentro
- `ferramentas/meu-chat/` — app inteiro aqui dentro
- `ferramentas/montador.html` — Montador Universal
- `ferramentas/numerador.html` — Numerador de Códigos
- `ferramentas/picotador.html` — Picotador de Memória e Backup
- `ferramentas/preparador.html` — Preparador Universal
- `ferramentas/projeto-lab.html` — Projeto Lab
- `ferramentas/replicador.html` — Replicador de Projeto

## 🗺 Mapa dos arquivos (tirado do cabeçalho de cada arquivo)
| Arquivo | O que faz |
|---|---|
| `js/00-base.js` | peças comuns (LB). |
| `js/10-banco.js` | os projetos guardados no aparelho (IndexedDB), cada um SEPARADO e com nome. Projeto = { id, nome, criado, origem, arquivos: { caminho: { t: texto } / { b: tamanho-binário } } } |
| `js/20-importar.js` | traz um projeto (.zip, .tar.gz, pasta, um HTML só, vários arquivos, código colado). |
| `js/30-analise.js` | lê o projeto INTEIRO (vários arquivos ou um HTML só) e descobre: os arquivos, como cada página carrega, as funções (o que fazem, quem chama quem), as ligações entre arquivos, dependências, rotas, e os problemas. O "motor" das funções é o do 🔪 Desmontar. |
| `js/40-plano.js` | o PLANO MACRO do projeto, em .md (para ler aqui e para levar para a IA). |
| `js/50-comparar.js` | ⚖️ A (o que funciona) × B (o que não funciona), lado a lado. Mostra arquivos novos/sumidos/mudados, as funções que mudaram e os problemas que só existem em B. |
| `js/60-ferramentas.js` | 🧰 AS SUAS FERRAMENTAS NUM LUGAR SÓ. Cada ferramenta é um HTML que funciona sozinho (pasta ferramentas/). Abre aqui dentro e continua guardando os próprios dados. "↗ Tela própria" abre numa aba só dela. |
| `js/70-ia.js` | 🤖 IA — o MEU CHAT aqui dentro (chat livre, do jeito da última versão): as suas chaves (Gemini, Groq, OpenRouter…), o 🦙 Ollama sozinho quando estiver ligado, voz natural, memória, internet e fotos. Os botões 📎 colocam na caixa do chat o PLANO do projeto, a MEMÓRIA dele, a COMPARAÇÃO A × B ou um ARQUIVO — aí é só perguntar (escrevendo ou pelo 🎤). |
| `js/75-memoria.js` | 📒 MEMÓRIA — o caderno de cada projeto (e um caderno geral). O que é o projeto, o que já funciona, o que falta, as decisões e os erros já resolvidos. Salva sozinho enquanto você escreve (fica guardado neste aparelho, neste navegador). 📎 manda para a 🤖 IA junto com a pergunta, para ela não se perder. |
| `js/80-terminal.js` | 💻 TERMINAL DE VERDADE — com a MESMA lógica do Mini SK (a que não cai): 📱 TERMUX (celular): conecta no ttyd (ws://127.0.0.1:7681/ws), religa sozinho se cair, e liga a ponte de arquivos em PEDACINHOS (antes ia numa linha gigante e o Termux derrubava a conexão); se a ponte cair, religa sozinha. Instala o Node sozinho na 1ª vez. 💻 COMPUTADOR: quando o Laboratório é aberto PELO Mini SK do PC (botão "🌐 Abrir como app"), us… |
| `js/90-lab-ponte.js` | a "tomada" que deixa as ferramentas do Laboratório ANTIGO (19/10) — 🔪 Desmontar, 🗺️ Mapa e 🧪 Prévia de vários arquivos — funcionarem aqui dentro, sem mexer nelas. Elas pediam um "Shell" (o miolo do app antigo). Aqui o Shell é de mentirinha e conversa com o LB. |
| `js/91-lab-base.js` | 91-lab-base.js (veio do Laboratório antigo) — o que ele entende como "um arquivo chama o outro": - HTML: <script src>, <link href>, <img src>, <iframe src>, <a href="x.html"> - JS/TS: import … from 'x', import('x'), require('x'), export … from 'x' - CSS: @import 'x', url(x) Caminho do projeto ("./x", "../x", "/x", "@/x") vira arquivo; o resto ("react", "lodash") é PACOTE de fora (npm). |
| `js/92-lab-mapa.js` | js/12-lab-mapa.js |
| `js/93-lab-previa.js` | js/13-lab-previa.js |
| `js/94-lab-desmontar.js` | js/18-lab-desmontar.js |
| `js/95-fatiador.js` | ✂️ FATIADOR INTELIGENTE Pega um arquivo grande (HTML, JS, TS, TSX, JSX, CSS, Python, MD) e corta em FATIAS do tamanho que você escolher (50 a 500 linhas), SEM cortar no meio de uma função: ele só corta entre um bloco e outro (a leitura dos blocos é a mesma do Fatiador do Mini SK, que sabe pular textos, comentários e regex). - Cada fatia vem com o CONTEXTO (projeto, nº, linhas, o que tem dentro, de quais outras fatias… |
| `js/96-recuperar.js` | ♻️ RECUPERADOR DE BACKUP Abre os backups .json dos seus apps antigos (Exportar Backup, LocalStorage, playground, Iara, SK Editor, AI Code Studio…) e o snippets.csv da Replit, ACHA os códigos, páginas e conversas guardados lá dentro e transforma em ARQUIVOS de verdade: vira projeto do Laboratório, .zip ou .md. - Entende JSON dentro de JSON (o LocalStorage guarda tudo como texto). - Conversas (mensagens) viram .md legí… |
| `js/97-brincar.js` | 🧸 BRINCAR (o laboratório de brinquedo, para APRENDER) 📥 Caixa: joga todos os seus códigos (arquivos, .zip, backups .json/.csv, o projeto escolhido) num lugar só. 🔁 Repetidos: acha os iguais e os QUASE iguais (versão 1, versão 2…) e marca ⭐ a mais completa. "Ficar só com a ⭐" manda as outras para a pasta lixeira/ da caixa — nada é apagado. 🧩 Montar: escolhe 2 a 4 brinquedos e eles abrem lado a lado na MESA, cada um na… |
| `js/98-combinar.js` | 🧬 COMBINAR — pegar pedaços de códigos diferentes e montar um código novo. 1) Ele lê TODOS os seus projetos do Laboratório (inclusive o que o 🔪 Desmontar e o ✂️ Fatiador separaram) e lista cada pedaço: funções, variáveis, classes — com o que cada um faz, o que ele USA e de quais elementos da tela (ids) ele precisa. 2) Você marca os pedaços (de projetos diferentes, se quiser). 3) Ele traz SOZINHO o que esses pedaços pr… |
| `js/98w-desembrulhar.js` | 📦 DESEMBRULHAR — tira de volta os códigos HTML que um "montador" guardou DENTRO de um HTML só (cada um virava uma aba). Serve para recuperar ferramentas que você só tem nesse formato juntado (o original separado se perdeu). Procura em todo lugar onde um montador costuma esconder: - <iframe srcdoc="…"> · <template> · <script type="text/html/text/plain/text/template"> - textos dentro do JavaScript ('…', "…", `…`, lista… |
| `js/98x-raiox.js` | 🔍 RAIO-X DE APK e de .EXE (e de zip de projeto) Abre um .apk (ou .zip/.aab) SEM instalar, olha por dentro e faz um RELATÓRIO em português: - que tipo de app é (Capacitor, Cordova, React Native, Flutter, site embrulhado…); - se ele só abre um SITE da internet (server.url) — aí "funciona sem servidor" porque usa o servidor de lá; - endereços de internet e rotas /api que o app chama; bibliotecas que usa; - COMO ELE IMPO… |
| `js/98x2-raiox-mais.js` | 🔍 RAIO-X, parte 2 (17/11) — tirar informação de BUILD e de APK O build (a pasta dist, ou a tela dentro do APK) vem "embolado": tudo espremido numa linha só, às vezes num arquivo, às vezes em 50. Mesmo assim dá para tirar muita coisa: 📖 Frases em português — os textos da tela, as mensagens de erro e de aviso (ficam legíveis no build) 🧠 Instruções para a IA — os textos grandes que o app manda para a IA (o "motor"), se … |
| `js/98y-grupos.js` | 🧩 GRUPOS — seus códigos HTML trabalhando JUNTOS (a ideia do Caça-Bug, sem montar.py). - Crie um grupo (ex.: 🧹 Limpeza, 💾 Backup, ⚖️ Comparação) e ponha nele os seus códigos .html. - Cada grupo tem uma 🧺 MESA: os arquivos que circulam entre os códigos. - 📤 ENTREGAR: pega um arquivo da mesa e coloca DENTRO do código, como se você tivesse tocado em "abrir arquivo" nele (ou cola na caixa de texto dele). - 📥 GUARDAR SOZIN… |
| `js/98z-navegar.js` | barrinha NO TOPO (ao lado da versão) com ⬅ voltar · ➡ avançar (entre as abas que você abriu) e 🔍− 🔍+ (diminuir/aumentar a tela inteira). O tamanho escolhido fica guardado neste aparelho. |
| `js/99-app.js` | liga as telas. O projeto escolhido lá em cima vale para TODAS as abas. |

## 🤖 Como pedir para uma IA mexer aqui
1. Mande ESTE documento e diga o que quer.
2. A IA diz QUAIS arquivos precisa ver (pelo mapa). Mande só esses.
3. Ela devolve os arquivos INTEIROS, muda o número da versão e diz o que fez, o que não fez e o próximo passo.

---

# 📄 meuchat.md

# Meu Chat — documentação

> Versão **18/11-B** · documentação gerada em 18/11/2026. Feita para o dono LER e para QUALQUER IA entender o projeto sem ler o código inteiro (mais barato e com menos erro). Para mexer numa parte, a IA abre só o arquivo dela (veja o mapa no fim).

## 📌 O que é
O **chat principal** do Maikon: conversa com qualquer IA (grátis ou paga), lembra dele, fala com voz natural, faz e testa código, mostra quanto gasta. É **HTML puro** (sem servidor): roda como PWA no celular e no PC, como APK, e também vem DENTRO do SK Jurídico, do Laboratório, do Laboratório 2 e do Caça-Bug (pasta `ferramentas/meu-chat`).

## ✨ Recursos (o que ele faz)
- **IAs**: Gemini, Groq, OpenRouter, OpenAI, DeepSeek, Claude, Perplexity e **Ollama** (aparece sozinho quando está ligado no PC ou no Termux). Várias chaves; quando uma acaba, passa para a próxima.
- **⚖️ Comparar**: a mesma pergunta para várias IAs ao mesmo tempo.
- **🧠 Memória**: vai junto em toda conversa. A IA guarda sozinha o que for importante (`[[lembrar: …]]`).
- **📌 Contextos**: cartões de assunto que liga e desliga.
- **🎭 Jeito**: um jeito de conversar igual para todas as IAs.
- **🧭 Guia**: o que é cada app do Maikon e como usar. **Liga/desliga** (desligado = só vai quando a pergunta é sobre os apps, para economizar).
- **🌐 Internet**: pesquisa e lê links (leitor grátis r.jina.ai).
- **📷 Fotos**: vão reduzidas (💰 → Fotos: 768/1024/1600 px). As fotos ANTIGAS não são mandadas de novo.
- **📎 Arquivos**: lê com os **acentos certos** (UTF-8 ou Windows-1252). **📦 .zip abre numa janela**: árvore, ver cada arquivo, marcar só o que vai (mostra os tokens). `.env` e `node_modules` nunca vão marcados.
- **🐙 Repositório público do GitHub pelo link**: mostra a árvore e baixa só os arquivos marcados.
- **🔗 Links e navegador interno**: guarda links, abre o site aqui dentro, 📥 traz o texto da página para a caixa (não gasta IA).
- **🔳 Ler QR Code** (câmera ou print), inclusive os QR em sequência do Colecionador (`CQR1|id|i|n|…`).
- **👁 Playground**: HTML e TSX/JSX funcionando na hora; os erros têm 💬 "mandar para a IA".
- **🧪 Testar** (sandbox): JavaScript num Worker (10 s no máximo) e Python (Pyodide). Resultado → 💬 para a IA.
- **💾 → 🧪 Meus códigos**: guarda os códigos com nome; vão para a nuvem.
- **💰 Gasto**: tokens de entrada/saída e custo em R$ de cada resposta; hoje/7/30 dias; preços editáveis; quantas mensagens vão junto; **✂️ Continuar numa conversa nova (enxuta)**.
- **🔔 Avisar quando ficar pronta** (apito + vibração + notificação) e **🔆 Tela acesa** enquanto escreve. Feito para o Ollama, que demora.
- **🎤 / 🔊 / 🙌 Mãos livres**: falar, ouvir e conversar por voz sem tocar.
- **☁️ Nuvem**: Supabase (login com e-mail e senha; "esqueci a senha") ou Neon (endereço `postgresql://`).
- **🔐 Cofre**: as chaves viajam TRANCADAS com senha (arquivo ou nuvem). Com o login, vão junto trancadas com a senha do login.
- **💾 Backup** de tudo e restaurar sem apagar.

## 🗄 Onde ficam os dados
- **No aparelho (IndexedDB `meuchat`)**: loja `conversas` (uma por conversa: `{id, titulo, msgs[], resumo, resumoAte, heranca, …}`) e loja `kv` (memória, contextos, chaves, `codigos`, `links`, `gasto`…). Preferências em `localStorage` com o prefixo `meuchat:`.
- **Na nuvem (tabela única `mc_itens`)**: colunas `tipo, id, dados (jsonb), apagado, atualizado (bigint)`; no Supabase também `user_id` com a regra "cada um vê o seu" (RLS). Tipos do Meu Chat: `conversa`, `memoria`, `prefs`, `codigo`, `cofre`. O jurídico usa `jur:*` na MESMA tabela.
- Sincroniza sozinho: ao abrir, a cada minuto, ao voltar para o app e logo depois de cada mudança. Cada mudança ganha uma hora única; a descida usa cursor (atualizado, tipo, id) em pedaços de 25 linhas (o Neon recusa resposta acima de 64 MB).
- **Nunca vão para a nuvem**: fotos, as chaves abertas, o endereço do Neon aberto.
- Supabase embutido: `js/nuvem-embutida.js` (URL + chave anon PÚBLICA). Vazio = sem tela de login.

## 🧩 Como é montado
Cada arquivo em `js/` é uma peça; todas penduram funções no objeto global **`MC`** (`MC.ia`, `MC.chat`, `MC.nuvem`, `MC.memoria`, `MC.gasto`, `MC.codigos`…). A ordem de carregar está no `index.html`. O `sw.js` guarda os arquivos para abrir sem internet (lista `ARQS`: arquivo novo tem que entrar nela).

## 🛡 Regras que NÃO podem quebrar (para qualquer IA que mexer aqui)
1. **Entregar o arquivo INTEIRO**, nunca "troque este pedaço" (o dono não programa).
2. **Nunca guardar nem pedir segredo** (chave de IA, token, senha) em arquivo do projeto. Chaves ficam só no aparelho (ou no cofre TRANCADO com senha). Nada de `.env` nem `local.config.json` no zip.
3. **Nunca apagar de vez**: o que apaga pede confirmação (ou CONFIRMO), e sempre que der vai para lixeira/quarentena.
4. **Voz**: só voz natural grátis (a do aparelho, como `pt-br-x-pte`, ou a "Francisco"). Nada de voz robótica.
5. **Português simples** em toda tela e mensagem. O dono não lê inglês.
6. Repositórios no GitHub: **sempre privados**.
7. **Toda versão nova muda o número de versão visível** (ex.: 18/11-A → 18/11-B).

## 🧰 Ferramentas que vêm dentro
(nenhuma)

## 🗺 Mapa dos arquivos (tirado do cabeçalho de cada arquivo)
| Arquivo | O que faz |
|---|---|
| `js/00-base.js` | peças comuns (MC). |
| `js/10-banco.js` | onde tudo fica guardado (IndexedDB do aparelho — não some ao fechar). |
| `js/12-nuvem.js` | ☁️ NUVEM (Supabase) — 17/11 - O chat continua funcionando SEM internet: tudo fica no aparelho (IndexedDB). - Com a nuvem ligada, ele COPIA para o Supabase e traz de volta em qualquer aparelho (celular, PC, outro celular) entrando com o mesmo e-mail e senha. - Vai para a nuvem: conversas (as fotos ficam só no aparelho, para não encher), memória, configurações e contextos. As CHAVES DE IA não vão — só se você mandar, T… |
| `js/14-entrada.js` | 🔑 TELA DE LOGIN NA ENTRADA (17/11) Igual à Replit: abriu o Meu Chat em qualquer lugar (celular, PC, PWA, APK) → e-mail + senha → as conversas, a memória, os códigos guardados E as chaves de IA aparecem. Ninguém cola endereço. Só aparece quando o Supabase vem EMBUTIDO (js/nuvem-embutida.js) e você ainda não entrou aqui. Dentro do SK Jurídico/Laboratório ela não aparece (lá quem cuida do login é o app de fora). |
| `js/20-provedores.js` | conversar com as IAs (Gemini, Groq, OpenRouter, OpenAI, DeepSeek, Claude). - Várias chaves; quando uma acaba (limite/cota), passa sozinho para a próxima ("revezar"). - Busca a lista de modelos de verdade na hora de testar a chave (nada de nome velho chumbado). - As chaves ficam SÓ neste aparelho. |
| `js/30-memoria.js` | 🧠 a memória que vai junto em TODA conversa. A IA guarda sozinha o que for importante escrevendo [[lembrar: …]] no fim da resposta (o app tira isso do texto, guarda e mostra "🧠 guardei"). [[esquecer: …]] apaga. |
| `js/33-contextos.js` | 📌 CONTEXTOS — "cartões" de assunto que você LIGA e DESLIGA. Diferente da 🧠 memória (que vale para sempre e vai em tudo): um contexto é o resumo de um assunto ou de uma conversa (por exemplo, o que você vinha fazendo com o Claude), para a IA não começar do zero. Ligado = vai junto em toda conversa. Desligado = fica guardado, sem gastar. Ficam só neste aparelho (e vão no ⤓ Backup). Chaves e senhas escritas aqui vão esc… |
| `js/34-guia.js` | 🧭 Painel do Guia (16/11): o que é cada app do Maikon, a versão atual e COMO USAR, passo a passo. 🔊 lê em voz alta (voz Francisco ou a do aparelho) · 🤖 Perguntar: o chat explica aquele app. |
| `js/35-jeito.js` | 🎭 O JEITO DE CADA IA. Para não ter "mudança drástica" quando troca de IA: um jeito de conversar que vale para TODAS (parceiro, calmo, honesto) e, se quiser, um jeito só de uma (ex.: o Perplexity como pesquisador jurídico que sempre traz as fontes). Tudo editável em ⚙️ → 🎭 Jeito de cada IA. |
| `js/36-gasto.js` | 💰 QUANTO GASTOU (17/11) Igual ao da Monica: embaixo de cada resposta aparece quantos "tokens" foram e quanto custou, e o painel 💰 mostra o gasto de hoje, da semana e do mês, por IA. - "Entrada" = tudo que vai junto na pergunta: regras, memória, guia, contextos e o HISTÓRICO da conversa. Por isso conversa comprida fica mais cara a cada pergunta. - "Saída" = a resposta da IA. - Os preços são APROXIMADOS (dólar por 1 mi… |
| `js/37-arquivos.js` | 📎 ARQUIVOS, 📦 ZIP e 🔤 ACENTOS (17/11) - 🔤 Lê qualquer texto com os acentos certos: tenta UTF-8 e, se não for, Windows-1252/Latin-1 (era o "negócio de UTF-8" que fazia outros sites não lerem o arquivo). - 📦 Projeto .zip: abre AQUI DENTRO, mostra a árvore, deixa ver cada arquivo e você marca só o que vai para a IA (mostra quanto vai custar em tokens). Antes ia tudo e saía caro. |
| `js/38-codigos.js` | 🧪 MEUS CÓDIGOS (17/11) Igual ao playground do jurídico original: cada código que a IA fizer tem o botão 💾 Guardar. Ficam aqui, com nome, e vão para a nuvem (com o login, aparecem em qualquer aparelho). Abrir = abre no ▶ playground (ver funcionando e mexer). Nada some sem você confirmar. |
| `js/39-qr.js` | 🔳 LER QR CODE (17/11) Aponta a câmera (ou escolhe um print) e o texto do QR vai para a caixa de mensagem. Entende os QR em sequência do Colecionador ("1 de 5, 2 de 5…"): junta sozinho, em qualquer ordem. |
| `js/40-voz.js` | 🎤 falar (ditado) e 🔊 ouvir a resposta. 🔊 DOIS "motores" de voz (⚙️ → Voz): - 📱 "Voz do aparelho" (o padrão): funciona com QUALQUER IA (Gemini, Groq, Claude, Ollama…), grátis e sem limite. Você escolhe a voz (as ⭐ são as naturais), a velocidade e o tom (o seu jurídico usava 1.15 e 0.95). Ela COMEÇA A FALAR ENQUANTO O TEXTO AINDA ESTÁ CHEGANDO, frase por frase — não espera terminar de escrever. · No APK: usa as vozes d… |
| `js/41-pronto.js` | 🔔 AVISO DE "RESPOSTA PRONTA" (18/11) Para o Ollama (ou qualquer IA lenta): você manda a pergunta, vai mexer em outra coisa, e quando a resposta termina o celular/PC APITA, VIBRA e mostra uma NOTIFICAÇÃO. 🔆 "Tela acesa": enquanto ela escreve, o aparelho não apaga a tela (assim o Android não pausa o app no meio). Funciona no PWA, no APK e no PC (Chrome/Edge). Limite honesto: se você FECHAR o app (arrastar para fora), e… |
| `js/42-testar.js` | 🧪 TESTAR O CÓDIGO AQUI DENTRO (a "sandbox") (18/11) Sandbox = uma caixa FECHADA onde o código roda sem mexer em nada seu. - JavaScript: roda num "trabalhador" separado, com tempo máximo de 10 segundos (se travar num laço infinito, ele é desligado). Mostra o console.log e os erros. - Python: roda com o Pyodide (Python dentro do navegador). Na 1ª vez baixa ~10 MB (precisa de internet). - HTML/TSX: continua no ▶ Ver fun… |
| `js/43-links.js` | 🔗 LINKS E NAVEGADOR INTERNO (18/11) Um "colador de links" aqui dentro, que NÃO gasta nada da IA: - guarde os seus links (versões dos apps, repositórios, sites de tribunal…); - 🌐 Abrir aqui: abre o site numa janela dentro do Meu Chat (alguns sites não deixam: aí use ↗ Abrir fora); - 📥 Trazer o texto: pega o texto da página (leitor grátis) e coloca na caixa — VOCÊ decide se manda para a IA; - 📋 Copiar o link. Só gasta … |
| `js/44-docs.js` | 📄 DOCUMENTAÇÃO DOS PROJETOS (18/11) Cada projeto tem um README.md completo (o que é, recursos, onde ficam os dados, regras e o MAPA dos arquivos). Aqui você escolhe um e ele entra na conversa SÓ AGORA — não vai em toda mensagem. Serve para a IA (qualquer uma, inclusive o Claude) entender o projeto sem ler o código inteiro. |
| `js/50-internet.js` | 🌐 pesquisar e 🔗 ler links. - Gemini e Claude pesquisam sozinhos (a busca vem embutida neles). - As outras IAs: usa a SUA chave de busca (Serper, Tavily ou Brave), se tiver, e manda os resultados junto. - Link na mensagem: o app lê a página (pelo leitor r.jina.ai, grátis) e manda o texto para a IA. |
| `js/60-previa.js` | 👁 ver o código funcionando, na hora. - HTML: abre a página como ela é. - TSX / JSX (React): monta com React + Babel + Tailwind (pela internet) e mostra o componente. Os erros aparecem embaixo, em vermelho. |
| `js/70-texto.js` | mostra a resposta da IA bonitinha (negrito, listas, links, blocos de código com 📋 copiar, ⤓ baixar e 👁 ver funcionando). |
| `js/80-chat.js` | a conversa (mensagens, fotos, mandar, parar, lista de conversas). Cada conversa fica guardada no aparelho. Vai para a IA: a memória + as últimas mensagens. |
| `js/85-config.js` | ⚙️ chaves das IAs, modelo, busca, voz, instruções, tema. |
| `js/87-cofre.js` | 🔐 Cofre de chaves. Mostra cada chave guardada (👁 ver, 📋 copiar) e leva SÓ as chaves para outro app/aparelho num arquivo trancado com senha — o mesmo arquivo do Mini SK (js/lib/cofre-arquivo.js). |
| `js/90-backup.js` | 💾 backup de tudo (conversas + memória + ajustes) e restaurar SEM APAGAR NADA. |
| `js/95-ponte-lab.js` | 🔬 Ponte com o Laboratório: quando o Meu Chat está DENTRO do Laboratório (aba 🤖 IA), o Laboratório pode mandar texto para a caixa de escrever (o plano do projeto, a memória, a comparação A × B). Só aceita mensagens da própria página (mesmo endereço). |
| `js/99-app.js` | liga tudo quando abre. |
| `js/nuvem-embutida.js` | ☁️ SUPABASE EMBUTIDO (17/11) Estas duas informações são PÚBLICAS de propósito (todo site que usa Supabase tem elas dentro). Quem protege os seus dados é o LOGIN (e-mail e senha) e a regra "cada um vê o seu" da tabela. Com elas aqui dentro, em qualquer aparelho o app abre a tela de login: e-mail + senha e pronto. ⚠ NUNCA coloque aqui a chave "service_role" nem a senha do banco — essas são secretas. Deixe vazio ('') pa… |
| `js/lib/cofre-arquivo.js` | 🔐 Arquivo de chaves do Maikon — o MESMO formato no Mini SK, no Meu Chat e no que vier depois. Guarda SÓ as chaves (IA, GitHub, Expo, pesquisa e "Minhas chaves"), trancadas com uma senha sua (AES-GCM 256 + PBKDF2 com 250 mil voltas — sem a senha, o arquivo não abre). Assim dá para levar as chaves de um app/aparelho para outro sem passar pelo WhatsApp. |
| `js/lib/guia-maikon.js` | 🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mini SK, Meu Chat…). A IA de cada app lê isto sozinha: assim ela já sabe o que ele tem, para que serve cada coisa, e quando é melhor mandar para outra ferramenta ou "levar para o Claude". Para atualizar: troque este arquivo nos apps (o Claude manda a versão nova junto). |
| `js/lib/guia-versoes.js` | 🧭 Guia das VERSÕES — o que é cada app do Maikon, qual a versão atual, e COMO USAR (passo a passo). Uma fonte só: o painel 🧭 do Meu Chat mostra isto para ele ler, e a IA recebe o mesmo texto (junto do guia-maikon.js) para saber explicar. Atualizado pelo Claude a cada versão nova. |
| `js/lib/jszip.min.js` | ! JSZip v3.10.1 - A JavaScript class for generating and reading zip files <http://stuartk.com/jszip> (c) 2009-2016 Stuart Knightley <stuart [at] stuartk.com> Dual licenced under the MIT license or GPLv3. See https://raw.github.com/Stuk/jszip/main/LICENSE.markdown. JSZip uses the library pako released under the MIT license : https://github.com/nodeca/pako/blob/main/LICENSE |
| `js/lib/nuvem-neon.js` | 🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HTML. Você cola o endereço do banco (a "connection string" postgresql://…) e pronto: o app cria a tabela SOZINHO (não precisa rodar nada em inglês no site do Neon). ⚠ Esse endereço tem a SENHA do banco: fica só no seu aparelho (como uma chave de IA), nunca vai para a nuvem nem para backup aberto. É para uso SEU; para clientes, o Supabase com login. Us… |

## 🤖 Como pedir para uma IA mexer aqui
1. Mande ESTE documento e diga o que quer.
2. A IA diz QUAIS arquivos precisa ver (pelo mapa). Mande só esses.
3. Ela devolve os arquivos INTEIROS, muda o número da versão e diz o que fez, o que não fez e o próximo passo.

---

# 📄 minisk.md

# Mini SK — documentação

> Versão **18/11-A** · documentação gerada em 18/11/2026. Feita para o dono LER e para QUALQUER IA entender o projeto sem ler o código inteiro (mais barato e com menos erro). Para mexer numa parte, a IA abre só o arquivo dela (veja o mapa no fim).

## 📌 O que é
O **editor principal** do Maikon: abrir, mexer, consertar, rodar e **PUBLICAR** projetos grandes (APK, site, .exe). Tem terminal de verdade. Celular (PWA/APK) e PC (.exe Electron, porta 7680).

## ✨ Recursos
- **🗂 Projetos** (IndexedDB) e **🐙 Projetos no GitHub** (com token, só no aparelho). Árvore, editor com abas e cores, busca e troca, checkpoints (📸 pontos de volta).
- **Prévia ao vivo** (HTML) e **⚛️ TSX/JSX**; **▶ Playground** isolado.
- **🤖 IA**: qualquer chave (o provedor é reconhecido pelo começo da chave), Ollama, 🌐 internet, 💰 gasto, 🧭 **Guia econômico** (o guia dos apps só vai quando a pergunta é sobre eles; "🧭 Guia sempre" liga), **🔔 Avisar** quando a resposta terminar.
- **Terminais**: ⌨️ leve (na árvore), ⚡ Node de verdade (WebContainer), 📱 Termux, 💻 PC (pasta viva).
- **🗄 Banco (Neon)** com **🤖 Pedir à IA**: você fala, a IA vê as tabelas, monta o comando, explica, roda e corrige; o que apaga pede CONFIRMO.
- **🚀 Publicar**: site/PWA (GitHub Pages), 📦 APK, ☁️ EAS (Expo), 💻 .exe (Electron ou Python leve).
- **🔬 Caça-Bug** interno, **🧬 Raio-X** (monorepo da Replit), **🧩 Modularizar**, **🧩 Montar**, **🧹 Faxina**, **🧪 Testador de API**, **🧭 Mapa de Rotas** (para o "Failed to fetch"), **📚 Inventário**, **✂️ Fatiador**, **🧩 Desembaralhar conversa**.

## 🗄 Onde ficam os dados
IndexedDB: lojas `projects` (chave = nome), `checkpoints`, `kv`. Sem login e sem nuvem (`04-conta.js` existe só para compatibilidade). Chaves em ⚙️ Cofre, só no aparelho.

## 🧩 Como é montado
Objeto global **`SK`** (`SK.ai`, `SK.fs`, `SK.pref`, `SK.toast`…). `99-app.js` junta tudo. Versão visível: `SK.versaoTexto` em `00-core.js` e o chip no `index.html`.

## 🛡 Regras que NÃO podem quebrar (para qualquer IA que mexer aqui)
1. **Entregar o arquivo INTEIRO**, nunca "troque este pedaço" (o dono não programa).
2. **Nunca guardar nem pedir segredo** (chave de IA, token, senha) em arquivo do projeto. Chaves ficam só no aparelho (ou no cofre TRANCADO com senha). Nada de `.env` nem `local.config.json` no zip.
3. **Nunca apagar de vez**: o que apaga pede confirmação (ou CONFIRMO), e sempre que der vai para lixeira/quarentena.
4. **Voz**: só voz natural grátis (a do aparelho, como `pt-br-x-pte`, ou a "Francisco"). Nada de voz robótica.
5. **Português simples** em toda tela e mensagem. O dono não lê inglês.
6. Repositórios no GitHub: **sempre privados**.
7. **Toda versão nova muda o número de versão visível** (ex.: 18/11-A → 18/11-B).

## 🧰 Ferramentas que vêm dentro
- `ferramentas/banco-neon.html` — Banco de Dados (Neon)

## 🗺 Mapa dos arquivos (tirado do cabeçalho de cada arquivo)
| Arquivo | O que faz |
|---|---|
| `js/00-core.js` | Base de tudo: atalhos, eventos, avisos, janelas de confirmação e o banco de dados do navegador (IndexedDB), onde os projetos ficam salvos. |
| `js/04-conta.js` | SEM login, SEM nuvem, SEM banco de dados. Tudo fica só neste aparelho. Este arquivo só existe para os outros módulos continuarem funcionando: ele diz "não há nuvem" e limpa qualquer ligação antiga com o Supabase. |
| `js/10-fs.js` | Projetos e arquivos. Cada projeto fica salvo no navegador (IndexedDB). - Reconhece o tipo do arquivo pela extensão (HTML, CSS, JS, JSON, Python…) - Reconhece a codificação (UTF-8, UTF-8 com BOM, UTF-16, Windows-1252/Latin-1) para acentos não virarem "Ã§Ã£o". - Pastas dentro de pastas, renomear, duplicar, mover, apagar. |
| `js/20-zip.js` | Lê e cria arquivos .zip SEM biblioteca externa (funciona offline). Usa o descompactador que já vem no navegador (DecompressionStream). |
| `js/30-highlight.js` | Cores do código (realce de sintaxe) para HTML, CSS, JavaScript/TypeScript, JSON, Python, Markdown, SQL, YAML/.env e Shell. Sem biblioteca externa. |
| `js/40-editor.js` | O editor de código: abas, cores, números de linha, Tab/Enter inteligentes, ir para linha, selecionar um trecho (usado pela busca e pela IA). Imagens abrem como imagem; outros binários mostram tamanho e "Baixar". |
| `js/50-tree.js` | Árvore de arquivos: pastas dentro de pastas, criar, renomear, duplicar, mover (arrastando ou digitando o caminho), apagar, baixar, analisar com IA. Importa arquivos soltos, pasta inteira ou .zip. |
| `js/60-preview.js` | Preview ao vivo, sempre na parte de baixo (pode aumentar, diminuir ou esconder arrastando a barrinha). Monta a página com TODOS os arquivos do projeto: CSS, JS, imagens, módulos (import/export) e até fetch('dados.json'). Mostra o console (erros e console.log) logo abaixo. |
| `js/61-tsx.js` | ⚛️ Prévia de UM componente .tsx / .jsx (do jeito dos sites de "playground"): - traduz o TSX para JavaScript (Babel, baixado uma vez da internet); - segue os imports do próprio projeto (./x, ../x, @/x) e traduz também; - peças de fora (lucide-react, framer-motion…) vêm do esm.sh; - react-native vira react-native-web (dá para ver telas do Expo, em parte); - Tailwind já vem ligado, para as classes aparecerem com cor; - … |
| `js/70-search.js` | Buscar (e trocar) em todos os arquivos do projeto. Cada resultado mostra arquivo e linha com o trecho DESTACADO; tocar abre o arquivo já com o trecho selecionado. "Trocar tudo" cria um checkpoint antes. |
| `js/80-ai.js` | IA para ajudar a escrever código. - Chaves: cole qualquer chave, o provedor é reconhecido sozinho (Groq gsk_, Gemini AIza, OpenAI sk-, Claude sk-ant-, OpenRouter sk-or-, xAI xai-). - "Buscar modelos": pega a lista ATUAL do provedor (nomes mudam com o tempo). - Memória por projeto: a conversa fica em .sk/memoria.json e as decisões em .sk/diario.md (a IA lê os dois a cada pergunta e não "esquece"). - Controle de tokens… |
| `js/80b-web.js` | 🌐 Internet para a IA do Mini SK: pesquisar (DuckDuckGo, grátis, sem chave) e ler links. O navegador não deixa uma página ler outros sites direto (a trava "CORS"). Então tenta, nesta ordem: 1. 📦 dentro do APK: o próprio Android busca (AndroidBridge.buscar) 2. 💻 no Mini SK para PC: o programa busca (miniskPC.buscar) 3. direto (sites que deixam) 4. leitores públicos grátis (r.jina.ai, allorigins) que devolvem a página p… |
| `js/81-gasto.js` | 💰 Quanto a IA está gastando. - Depois de cada resposta: tokens de entrada (↑ o que foi enviado), tokens de saída (↓ o que a IA escreveu) e o custo em reais. - Totais de hoje e do mês, por modelo. - Limite do mês e aviso antes de um pedido caro. Os preços são por 1 milhão de tokens, em dólar (como os sites mostram). Dá para mudar qualquer preço e a cotação do dólar no painel. |
| `js/81b-pronto.js` | 🔔 AVISO DE "PRONTO" (18/11) A IA demorou (Ollama, código grande, agente)? Ligue 🔔 Avisar na barra da IA: quando ela terminar, o aparelho APITA, VIBRA e mostra uma NOTIFICAÇÃO — pode ir mexer em outra coisa. 🔆 Tela acesa: enquanto ela escreve, a tela não apaga (o Android não pausa o app no meio). Só avisa se demorou mais de 8 segundos. Não feche o app (deixe aberto atrás). |
| `js/83-voz.js` | 🗣️ Voz e modo conversa (igual ao jurídico): - Voz: Francisca (neural) quando existe no aparelho, velocidade 1,15, tom 0,95. No PC, pelo navegador Edge, aparece "Microsoft Francisca Online (Natural)". No celular (Chrome) usa a melhor voz em português do Google. - Modo conversa: ouve você; quando você para de falar por 3 segundos, manda para a IA; lê a resposta em voz alta; volta a ouvir sozinho. Se você voltar a falar… |
| `js/84-ponte.js` | 🔗 Ponte com os outros apps (cada um continua separado, sem bagunça): - 🩺 Mandar o projeto aberto para o Cirurgião (detectar problemas, corrigir). - ↩️ Receber de volta só os arquivos que o Cirurgião corrigiu (um checkpoint 📸 é criado antes, para poder voltar atrás). Funciona com os apps em endereços diferentes: a conversa é por mensagem entre as duas abas (postMessage), nada passa pela internet. |
| `js/85-checkpoints.js` | Pontos de volta. Uma "foto" de todos os arquivos do projeto. - Manual: você cria quando quiser (botão 📸 ou Ctrl+S duas vezes). - Automático: antes de apagar, importar, trocar tudo, aplicar código da IA, importar do GitHub e antes de voltar a um checkpoint. Guardados no navegador (IndexedDB). Os automáticos mais antigos são apagados quando passam de 40; os manuais nunca são apagados sozinhos. |
| `js/86-terminal.js` | ⌨️ Terminal leve, ligado à ÁRVORE do projeto. Funciona no celular, sem internet e sem instalar nada. Criou uma pasta aqui, ela aparece em ☰. Comandos: ls, cd, pwd, tree, cat, head, tail, wc, mkdir, touch, rm, mv, cp, echo (> e >>), grep, find, du, open, run/node (roda JS do projeto), npm search / info / install / uninstall / ls / init, cdn, zip, clear. Antes de apagar ou mover, tira um 📸 checkpoint. |
| `js/86b-node.js` | ⚡ Node DE VERDADE (WebContainer — a mesma peça do SK V3 e do StackBlitz). - npm install, node, npm run dev… rodam de verdade, dentro do navegador. - Os arquivos do projeto (a árvore ☰) entram no Node; o que você edita no Mini SK vai sozinho para o Node; "⬇ Trazer do Node" traz de volta o que o Node criou (pacotes e pastas node_modules ficam de fora). - "🐙 Enviar ao GitHub" manda o projeto para o repositório (seu back… |
| `js/86c-termux.js` | 📱 Termux — liga o Mini SK ao Termux do seu celular (terminal Linux de verdade). Funciona no PWA e no APK do Mini SK. Não precisa de lacre. Por que o da Replit "parecia conectar mas não funcionava": 1. o ttyd (o programa do Termux que abre a porta) só entende o "idioma" dele: pede o protocolo "tty", uma mensagem de entrada e um sinal na frente de cada tecla ("0" = digitou, "1" = mudou o tamanho). O de lá mandava texto… |
| `js/86e-atalhos.js` | ⚡ Comandos prontos para os terminais (⚡ Node e 📱 Termux): um toque e o comando vai. Lê o package.json do projeto e cria um botão para cada "npm run …" que existe nele. Usado por 86b-node.js e 86c-termux.js. |
| `js/86f-pasta-viva.js` | (SÓ no Mini SK para PC) 📁 PASTA VIVA: igual ao VS Code. Cada projeto é uma pasta de verdade no computador (Documentos\Mini-SK\NOME-DO-PROJETO) e fica SEMPRE igual à árvore: - você mexe na árvore/editor → vai sozinho para a pasta; - o terminal cria/muda/apaga → aparece sozinho na árvore (a cada 2 s). Sem "ponte", sem botão de mandar/trazer. O terminal já abre dentro da pasta. |
| `js/86g-largura.js` | ↔ Arraste a borda esquerda do painel (🤖 IA, 💻 Terminal…) para deixar mais largo ou mais estreito. Fica guardado. No PC, o 💻 Terminal já abre largo (antes ficava espremido em 400px e não dava para ler). |
| `js/86g-saude-pc.js` | 🩺 Saúde do computador (só no Mini SK para PC). Um toque: mostra discos, memória, quem está usando cada porta, as peças instaladas (Node, npm, Git, Ollama), o tamanho das pastas dos projetos e o que dá para limpar. Faz backup dos projetos para outra pasta / HD externo. Também tem os botões 📱 Cara de celular / 💻 Tela grande para a janela. |
| `js/86h-navegador.js` | 🌐 Navegador de verdade — abre QUALQUER site sem sair do Mini SK (YouTube, GitHub, npm, Neon, Expo…). - 📦 no APK: é o navegador do próprio Android (AndroidBridge.navegar), com ◀ ▶, endereço e o voltar do celular. - 💻 no Mini SK para PC: uma janela de navegador própria (miniskPC.navegador). - 🌍 no PWA (navegador comum): os sites grandes proíbem aparecer dentro de outra página, então ele abre numa aba nova (isso é uma t… |
| `js/86h-node-extra.js` | Botões a mais no ⚡ Node (peça separada: se der problema, o Node continua igual): 🔗 Árvore ligada — o que o Node cria/muda (dist, arquivos novos) aparece sozinho na árvore 🤖 Chamar a IA · 🦙 Usar o Ollama · 👁 Ver na tela o que o npm run dev ligou |
| `js/87-banco.js` | 🗄 Banco de Dados (Neon) dentro do Mini SK (17/11) Abre a mesma ferramenta do jurídico e do Laboratório numa tela por cima. Para os seus projetos que têm banco: ver tabelas, criar, acrescentar campo, baixar tudo. O endereço do Neon (tem a senha) fica só neste aparelho. |
| `js/87-links.js` | 🔗 Meus Links: guarda os endereços dos seus PWAs e sites num lugar só (eles não somem como os "instalados" que o celular apaga). - Colar um ou vários links de uma vez; nome e ícone automáticos. - Pastas (categorias), busca, abrir, copiar, editar, apagar. - ☁️ Vai junto para a sua conta (se a nuvem estiver ligada). - 📲 Gera uma PÁGINA própria com todos os links, para instalar como app. - 💬 Colar conversa (ex.: exportad… |
| `js/88-inventario.js` | 📚 Inventário dos seus códigos: joga vários .html/.js (ou .zip com eles) e ele diz, de cada um, O QUE FAZ e O QUE USA — para saber o que dá para aproveitar, o que está repetido e qual versão é a mais completa. - Lê sem IA (direto do código): título, tamanho, linhas, botões e títulos da tela, bibliotecas, e recursos (IA, voz, PDF, Word, ZIP, OCR, GitHub, Banco Central, DJEN/CNJ, banco online, salvar no aparelho…). - Ju… |
| `js/89-config.js` | ⚙️ Configuração: 🔑 Cofre de chaves (IA, GitHub e "Minhas chaves"). Tudo guardado SÓ neste aparelho. Sem login, sem nuvem. |
| `js/89b-cacador.js` | 🐞 CAÇADOR DE ERROS (para qualquer app que você rodar aqui) Junta num lugar só os erros da PRÉVIA (tela), das chamadas ao SERVIDOR e dos TERMINAIS (⚡ Node, 📱 Termux, 💻 PC). Diz em português se é normal, configuração ou defeito do projeto. Copiar · baixar .md · mandar para a IA. O botão 🐞 vermelho aparece sozinho quando acontece um erro. |
| `js/90-github.js` | Repositório no GitHub, direto do navegador (sem servidor, sem Replit): - Cole seu token (github.com/settings/tokens — "Fine-grained", com acesso "Contents: Read and write" nos repositórios; para criar repositório novo, "Administration: Read and write"). - Importar um repositório (seu ou público) para um projeto. - Enviar (commit + push) o projeto para um repositório. Só os arquivos que mudaram são enviados. - Criar r… |
| `js/91-acoes.js` | ⚙️ Execuções no GitHub (Actions) — dentro do painel 🐙 GitHub. Antes o Mini SK só ENVIAVA. Agora ele também mostra o que o GitHub faz com o que foi enviado: - Depois de "Enviar", acompanha sozinho as execuções daquele envio (teste, APK, site…), passo a passo: ⏳ ✅ ❌. - Lista as "receitas" (workflows) do repositório: ▶ Rodar agora e 🗑 Tirar (apaga a receita no GitHub e no projeto). - Se falhar: mostra o passo que falhou… |
| `js/91b-publicar.js` | 🚀 PUBLICAR — um botão para cada coisa (igual ao APK Builder): 🌐 Site / PWA (GitHub Pages) · 📦 APK · 💻 .exe E a lista 📜 MINHAS PUBLICAÇÕES: o link fica guardado e NÃO some quando você sai para testar e volta (fica salvo mesmo fechando o Mini SK). |
| `js/91c-projetos-gh.js` | 🐙 PROJETOS NO GITHUB — igual ao SK da Replit: - Com o token do GitHub, a lista dos seus repositórios aparece em 🗂 Projetos (os 100 mais recentes primeiro + "Mais antigos" + 🔎 pesquisa em todos). Eles NÃO ocupam espaço: são só o endereço. Toque em ⬇ Abrir e ele baixa. - Cada projeto do aparelho mostra se está ✅ igual no GitHub, ✏️ mudou depois do envio, ou ⚠ só neste aparelho. - ⬆ Mandar para o GitHub (repositório PRI… |
| `js/92-playground.js` | ▶️ Playground isolado, que abre ao lado (não é a primeira tela). Vem do CodeLens, sem servidor: - HTML (+ CSS + JS), React (JSX) e Python (no próprio navegador). - Rodar ao vivo, console embaixo e tela cheia. - Salvos: guardados no banco do navegador; abrir, renomear e apagar. - Pegar do arquivo aberto, mandar para o projeto, copiar e baixar .html. React e Python precisam de internet na primeira vez (baixam o motor);… |
| `js/92c-importar.js` | 📥 IMPORTAR TUDO / ✂️ PICOTAR — o Picotador dentro do Mini SK. Abre memória, backup de tudo, projeto .zip e conversas do ChatGPT/Claude, deixa escolher só o pedaço, e TRAZ DIRETO para o Mini SK (sem baixar nada): - projetos do backup → viram projetos aqui (do jeito original); - a conversa escolhida → vira a memória da 🤖 IA do projeto aberto. As peças ficam em js/lib/picotador/ (as mesmas do Picotador solto). |
| `js/93-conversa.js` | 🧩 Desembaralhar conversa: lê uma conversa copiada do app de IA (Monica, ChatGPT, Claude…) onde o código veio SEM marcação (sem ```), separa o que é texto e o que é código, e recupera cada arquivo: - páginas HTML inteiras (<!DOCTYPE … </html>); - pedaços (CSS, JS, JSON, .bat, comandos) — o nome vem do título que a IA escreveu antes ("PARTE 2: ESTILOS (styles.js)") ou do comentário do topo ("// MÓDULO: PROJETOS"); - ve… |
| `js/94-fatiador.js` | ✂️ Fatiador: pega um arquivo grande (JS, TS, TSX, HTML, CSS, Python, MD) e divide em BLOCOS de lógica (imports, funções, componentes, classes, tipos, estilos, scripts…), com um ÍNDICE. - Cada bloco: nome, tipo, linhas, e de quais outros blocos ele depende ("usa") — para dividir sem quebrar. - Exporta: MD (índice + blocos), MD com marcadores ===== ARQUIVO ===== (cada arquivo num bloco de código) (o ⤵ Montar do Raio-X … |
| `js/95-pwa.js` | Painel 📱 PWA, em três partes: 1) 🎨 Ícone — o Gerador de Ícones PRO (texto ou imagem, gradiente, forma, borda, sombra) + o que faltava: versão MASKABLE (com margem de segurança), SVG, favicon.ico e apple-touch-icon. Grava em icons/ ou baixa em .zip (PNG, JPG ou WEBP). 2) 📲 Instalável — transforma qualquer página em app instalável: cria manifest.json, service-worker.js (SEM lista manual: ele mesmo lista todos os arquiv… |
| `js/96-apk.js` | 📦 APK de verdade a partir de um projeto HTML (o app vai DENTRO do APK, funciona sem internet — não é a "casca" TWA que só abre um site). Como funciona: 1. Você preenche nome, versão, cor, orientação → "Preparar arquivos": o Mini SK cria no projeto: apk.config.json (suas escolhas) android/… (projeto Android pequeno, em Java) .github/workflows/apk.yml (a receita para o GitHub montar) 2. "Enviar e gerar": envia ao GitHu… |
| `js/96b-eas.js` | ☁️ EAS: gera o APK de um app EXPO pela nuvem do Expo, do jeito oficial. (Para HTML puro, use o 📦 APK — é mais simples e não gasta build do Expo.) Como funciona (os "dois tokens"): - token do GitHub (o mesmo do painel 🐙) → envia o projeto, guarda o token do Expo trancado no repositório (Secrets) e manda o GitHub rodar a receita; - token do Expo → fica guardado só neste aparelho e, trancado, no repositório. A receita (… |
| `js/96c-preparar.js` | 🏗️ Preparar — o "construtor automático": - Quando você IMPORTA um projeto, ele analisa sozinho e abre este painel. - Mostra tudo que está errado em português, cada item com 📂 Abrir (abre o arquivo no editor) e 🤖 (pergunta à IA sobre aquilo). - ✅ Fazer tudo: tira a Replit, conserta os caminhos "/assets", cria manifest + service worker + ícones (instalável), e — se o projeto usa npm/vite — cria os arquivos do Capacitor… |
| `js/96d-exe-minisk.js` | Quando o projeto aberto é o PRÓPRIO Mini SK, o .exe sai como o Mini SK para PC de verdade (com o terminal do computador, a ponte e a pasta viva), e não a "casca só de tela" (que abria o terminal pedindo Termux). |
| `js/96e-exe-python.js` | 🪶 Programa .exe LEVE (Python, um arquivo só) — igual ao do jurídico que funciona. Sem Electron: pequeno (uns 10 MB) e sem tela preta. Abre o app numa janela do Edge/Chrome. Para o próprio Mini SK, já vem com o "lacre" ligado (o ⚡ Node funciona no computador). |
| `js/97-analise.js` | 🧬 Raio-X do projeto (feito para projetos da Replit — monorepo): - Acha TODOS os package.json (não só o primeiro), entende workspaces do pnpm, versões "catalog:" e pacotes internos "workspace:*". - Explica cada dependência em português (pra que serve, se é obrigatória ou só para montar, se é coisa da Replit). - Gera o PLANO completo em Markdown (sem cortar nada): baixar ou copiar. - package.json unificado (sugestão), … |
| `js/97b-cacabug.js` | 🔬 Caça-Bug — DENTRO do Mini SK (não é um app separado): - 🔍 lê o projeto aberto inteiro (o motor do Laboratório) e acha os defeitos: nome declarado 2 vezes, erro de escrita, arquivo que não existe, botão que chama função que não existe, #id que a página não tem, pacote faltando… - 🐞 junta os erros AO VIVO da prévia e dos terminais (o Caçador de erros); - ⚖️ compara com um 📸 ponto de volta ou outro projeto ("funcionav… |
| `js/97c-modularizar.js` | 🧩 Modularizar — tudo ligado, num painel só (celular e computador): 1. ✂️ DIVIDIR SEM QUEBRAR: o HTML grande vira um projeto NOVO ao lado ("NOME (modular)"): cada <style> vai para css/, cada <script> para js/, na MESMA ordem. Script grande é partido por funções SÓ onde é seguro (o que roda ao abrir a página nunca fica antes do que ele usa). O original não muda. 2. ✅ CONFERIR SOZINHO: roda as duas versões escondidas e … |
| `js/97d-faxina.js` | 🧹 Faxina do projeto (antes de importar) Para projetos grandes (ex.: o jurídico do Replit). Olha o pacote/pasta SEM encher o Mini SK e mostra, em português: 1. 🗑 LIXO: node_modules, .git, caches do Replit… (quanto pesa cada um) 2. 🔑 SEGREDOS: .env, chaves de IA, senha de banco (mostra mascarado) 3. 🕰 HISTÓRICO: as mudanças guardadas no .git (data + o que mudou) E faz: "importar só o que presta" (novo projeto, sem lixo… |
| `js/97f-faxina-pc.js` | 🖥️ FAXINA DO APARELHO (computador e celular) NO COMPUTADOR (Mini SK para PC): fala com o motor faxina.cjs que o próprio programa liga. 🔎 Olhar · 🧹 Limpar (Quarentena → esvaziar de vez) · 💽 Copiar para o HD externo (com conferência) 💾 Backup .zip · 📦 Programas de carona · 📋 Relatório → 📎 mandar para a 🤖 IA (Ollama ou chave) e 🗣 ler com a voz 🛡️ Reabrir como administrador (o Windows pergunta "Sim?"). A IA também pode p… |
| `js/98-api.js` | 🧪 Testador da API do próprio projeto (o servidor rodando no seu PC, ex.: http://localhost:8080 ou o EXE leve em 127.0.0.1:18633). - Acha sozinho as ROTAS do servidor no código (Express, Fastify, Hono, Flask/FastAPI, Next.js, OpenAPI) e as CHAMADAS que a tela faz (fetch, axios). Marca as chamadas cuja rota não existe no servidor — é assim que se descobre "onde quebrou". - Envia um pedido (GET/POST/PUT/PATCH/DELETE) e … |
| `js/98b-rotas.js` | 🧭 Mapa de Rotas (tela × servidor × manual) Para o "Failed to fetch" / "não encontrado" / tela azul: 1. Acha as CHAMADAS que a tela faz (/api/...), as ROTAS que o servidor tem e as rotas que o MANUAL/plano diz (arquivos .md ou texto colado). 2. Compara e mostra: ✅ existe · ⚠️ nome parecido (ex.: /api/template x /api/templates) · ❌ não existe em lugar nenhum · 📘 só no manual. 3. Conserta, como TESTE (sempre cria um 📸 p… |
| `js/98c-montar.js` | 🧩 MONTAR já DENTRO do Mini SK (sem Python, sem "pôr do lado"). É o montar.py do Caça-Bug, só que em JavaScript, trabalhando direto na árvore do projeto: - Pega ferramentas que são UM HTML cada (em fontes/ ou onde estiverem no projeto), sem mexer nelas; - cria ferramentas/<id>.js (o HTML inteiro guardado dentro) + ferramentas/ordem.txt; - cria ferramentas/hub.html: uma página pronta que mostra os cartões e abre cada f… |
| `js/99-app.js` | Junta tudo: barra de cima, gavetas (Arquivos à esquerda; IA, Busca, Checkpoints, GitHub e Projetos à direita), atalhos de teclado, celular x computador e o primeiro projeto de exemplo. |
| `js/lib/acorn.min.js` | (biblioteca) |
| `js/lib/cofre-arquivo.js` | 🔐 Arquivo de chaves do Maikon — o MESMO formato no Mini SK, no Meu Chat e no que vier depois. Guarda SÓ as chaves (IA, GitHub, Expo, pesquisa e "Minhas chaves"), trancadas com uma senha sua (AES-GCM 256 + PBKDF2 com 250 mil voltas — sem a senha, o arquivo não abre). Assim dá para levar as chaves de um app/aparelho para outro sem passar pelo WhatsApp. |
| `js/lib/expo-core.js` | expo-core.js — ☁️ Consertar um projeto EXPO para gerar APK pelo EAS Usado pelo Caça-Bug (Diagnóstico) e pelo Mini SK (painel ☁️ EAS). Junta o que os geradores antigos faziam separado (app.json, eas.json, autorizações, receita do GitHub) + limpeza da Replit, numa passada só. ExpoConserto.ler(arquivos) → dados atuais (para preencher o formulário) ExpoConserto.consertar(arquivos, cfg) → { arquivos, apagados, relato, avi… |
| `js/lib/guia-maikon.js` | 🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mini SK, Meu Chat…). A IA de cada app lê isto sozinha: assim ela já sabe o que ele tem, para que serve cada coisa, e quando é melhor mandar para outra ferramenta ou "levar para o Claude". Para atualizar: troque este arquivo nos apps (o Claude manda a versão nova junto). |
| `js/lib/jszip.min.js` | ! JSZip v3.10.1 - A JavaScript class for generating and reading zip files <http://stuartk.com/jszip> (c) 2009-2016 Stuart Knightley <stuart [at] stuartk.com> Dual licenced under the MIT license or GPLv3. See https://raw.github.com/Stuk/jszip/main/LICENSE.markdown. JSZip uses the library pako released under the MIT license : https://github.com/nodeca/pako/blob/main/LICENSE |
| `js/lib/nacl-fast.min.js` | (biblioteca) |
| `js/lib/plano-core.js` | plano-core.js — 📋 Gerador de PLANO do projeto (sem IA, sem internet) Usado pelo Mini SK (🏗️ Preparar) e pelo Caça-Bug (Diagnóstico). Ideia do gerador de plano do DevMobile, mas completo: - telas/páginas (React Router, wouter, Expo Router, Next, páginas .html) - rotas do BACKEND (Express, Hono, Fastify, router.*) - chamadas que o APP faz (fetch, axios, apiRequest, useQuery) - CRUZAMENTO: o que o app pede e o backend n… |
| `js/lib/receita-core.js` | receita-core.js — 🧬 Receita para recriar um projeto (sem IA). Lê os arquivos, descobre o que cada um faz e monta: - RECEITA.md: visão geral, estrutura modular proposta, ordem de montagem e UM PEDIDO PRONTO POR ARQUIVO (para colar em qualquer IA, até as pequenas); - o esqueleto modular (index + 00-core + um módulo por parte + 99-app), cada arquivo já com a explicação e o pedido dentro. Uso: ReceitaProjeto.gerar(arquiv… |
| `js/lib/selar.js` | Mini SK — js/lib/selar.js "Tranca" um segredo do jeito que o GitHub exige para guardar em Settings → Secrets (libsodium "sealed box"): chave temporária (X25519) + nonce = BLAKE2b(chaveTemp // chaveDoRepo, 24 bytes) + caixa NaCl (XSalsa20-Poly1305). Usa a tweetnacl (js/lib/nacl-fast.min.js, domínio público). SK.selar(textoSegredo, chavePublicaBase64) → base64 pronto para a API. |

## 🤖 Como pedir para uma IA mexer aqui
1. Mande ESTE documento e diga o que quer.
2. A IA diz QUAIS arquivos precisa ver (pelo mapa). Mande só esses.
3. Ela devolve os arquivos INTEIROS, muda o número da versão e diz o que fez, o que não fez e o próximo passo.

---

# 📄 sk-juridico-html.md

# SK Jurídico HTML — documentação

> Versão **18/11-B** · documentação gerada em 18/11/2026. Feita para o dono LER e para QUALQUER IA entender o projeto sem ler o código inteiro (mais barato e com menos erro). Para mexer numa parte, a IA abre só o arquivo dela (veja o mapa no fim).

## 📌 O que é
O **jurídico do Maikon refeito em HTML**, sem servidor, com o **MESMO motor** do SK Jurídico 1.7.x (servidor Node da Replit). Roda como PWA no celular e no PC, como APK e como .exe (Electron). Advocacia em Minas Gerais, muito previdenciário (INSS).

## ⚙️ O motor (o valor do produto)
`js/21-motor.js` tem, **palavra por palavra**, o `SYSTEM_PROMPT_BASE`, os `ACTION_PROMPTS` e o `ESFORCO` que vieram de `server/routes/ai.ts` do 1.7.x. **Não reescrever o motor**: mudar só se o dono pedir.
Ações: ⚖️ Fazer a peça · 📝 Resumir · 🔎 Analisar · ❓ O que falta? · ✅ Revisar · 💪 Refinar · ✍️ Mais persuasivo · ✏️ Só corrigir · 🗣️ Linguagem simples · 📲 Mensagem ao cliente.
`J.motor.montar({acao, texto, pedidoExtra, ementas, historico, esforco, tamanho})` monta o pedido igual ao servidor fazia (`/ai/process`). Processar em 2 passos (resumo × peça), com Ollama quando houver.
**Regra de ouro: NUNCA inventar jurisprudência.** Só usa as ementas que o advogado guardou e marcou (📚). Sem ementa → diz que não tem, não inventa.

## ✨ Recursos
- **⚡ Processar**: cole/abra o texto do processo → escolha a ação → resultado formatado → Editor, Word, ouvir, salvar.
- **📎 Importar**: PDF, Word (.docx), TXT, MD, RTF, HTML (lido no próprio aparelho).
- **✏️ Editor A4 (ABNT)** e **⬇ Word de verdade** (.docx feito no aparelho).
- **💬 Conversa** sobre o caso (texto ou voz), com o motor.
- **📐 Modelos** com [CAMPOS] e **📚 Ementas** (as SUAS).
- **📜 Regras do escritório**: o "cérebro" que cresce sem mexer no código.
- **📁 Documentos** e **🕐 Histórico**. **☁️ Google Drive** direto (opcional).
- **🧪 Meus códigos** (playground que guarda).
- **🧰 Ferramentas** (pasta `ferramentas/`): Meu Chat, Colador, Colecionador, Caça-Bug (com terminal), 🗄 Banco de Dados (Neon, com 🤖 Pedir à IA), Calculadora da Sentença, Verificador de Citações, Comparador, Extrator, Limpador, Organizador, Perito, Juntador, Comunicações, Laboratório.
- **IAs**: Gemini (principal, grátis), Groq (reserva), Claude, OpenAI, OpenRouter, Ollama. Claude por padrão `claude-sonnet-5-5`.
- **☁️ Nuvem**: Supabase com **tela de login na entrada** (quando `js/nuvem-embutida.js` tem a URL e a chave anon) ou Neon.

## 🗄 Onde ficam os dados
- **No aparelho (IndexedDB)**: lojas `documentos`, `modelos`, `ementas`, `historico`, `conversas`, `regras`, `codigos`. Preferências em `J.pref` (localStorage).
- **Na nuvem**: a MESMA tabela `mc_itens` do Meu Chat, com tipos `jur:<loja>` (ex.: `jur:documentos`) e `jur:prefs`. O login e a nuvem são compartilhados com o Meu Chat (chaves `meuchat:nuvem:*` no localStorage).
- Prefs que viajam: perfil, esforco, tamanho, doisPassos, lembrarHist, internet, internetConversa, lerRespostas. **Nunca viajam**: `ia` (chaves), `busca`, `drive`.

## 🧩 Como é montado
"Trem" de módulos: `00-core.js` (a locomotiva) cria o objeto **`J`** (`J.$`, `J.esc`, `J.aviso`, `J.pref`, `J.db`); cada módulo pendura o seu (`J.ia`, `J.motor`, `J.nuvem`…); `99-app.js` (o último vagão) monta as abas. Versão visível em `js/00-core.js` ("SK HTML dd/mm-X").

## ⚠ Problemas conhecidos
- O SK Jurídico 1.7.x (com servidor) caía sem `DATABASE_URL` (erro "Failed to fetch" em settings/templates); desde 28/10 ele salva em arquivo quando não há banco. A importação do 1.7.21 manda o arquivo para o servidor (`/api/upload/extract-text`); a versão HTML lê no aparelho.

## 🛡 Regras que NÃO podem quebrar (para qualquer IA que mexer aqui)
1. **Entregar o arquivo INTEIRO**, nunca "troque este pedaço" (o dono não programa).
2. **Nunca guardar nem pedir segredo** (chave de IA, token, senha) em arquivo do projeto. Chaves ficam só no aparelho (ou no cofre TRANCADO com senha). Nada de `.env` nem `local.config.json` no zip.
3. **Nunca apagar de vez**: o que apaga pede confirmação (ou CONFIRMO), e sempre que der vai para lixeira/quarentena.
4. **Voz**: só voz natural grátis (a do aparelho, como `pt-br-x-pte`, ou a "Francisco"). Nada de voz robótica.
5. **Português simples** em toda tela e mensagem. O dono não lê inglês.
6. Repositórios no GitHub: **sempre privados**.
7. **Toda versão nova muda o número de versão visível** (ex.: 18/11-A → 18/11-B).

## 🧰 Ferramentas que vêm dentro
- `ferramentas/banco-neon.html` — Banco de Dados (Neon)
- `ferramentas/cacabug/` — app inteiro aqui dentro
- `ferramentas/calculadora-sentenca.html` — Calculadora da Sentença
- `ferramentas/colador.html` — Colador de Links
- `ferramentas/colecionador.html` — Colecionador de Comandos
- `ferramentas/comparador.html` — Comparador de Versões
- `ferramentas/comunicacoes.html` — Comunicações Processuais
- `ferramentas/extrator.html` — Extrator de Sites
- `ferramentas/juntador.html` — Juntador de Arquivos
- `ferramentas/laboratorio.html` — Laboratório HTML
- `ferramentas/limpador.html` — Limpador de Processos
- `ferramentas/meu-chat/` — app inteiro aqui dentro
- `ferramentas/organizador.html` — Organizador de Documentos
- `ferramentas/perito.html` — Perito de Metadados
- `ferramentas/verificador-citacoes.html` — Verificador de Citações

## 🗺 Mapa dos arquivos (tirado do cabeçalho de cada arquivo)
| Arquivo | O que faz |
|---|---|
| `js/00-core.js` | (A LOCOMOTIVA: vem primeiro) Cria o "caixa comum" J que todos os módulos usam: J.$ / J.esc / J.aviso / J.pref (preferências) / J.db (banco do aparelho) J.baixar / J.compartilhar (Drive, WhatsApp…) / J.abrirAba / J.on / J.emit |
| `js/10-ia.js` | Fala com a IA. Principal: Google Gemini (chave grátis, AIza… ou AQ.…). Reserva: Groq (grátis, chave gsk_…) — se o Gemini der "limite", troca sozinho. O modelo antigo (gemini-1.5-flash) foi desligado pelo Google: era um dos motivos do app antigo não responder. Aqui ele tenta os modelos atuais. |
| `js/12-voz.js` | 🎤 Ditado (falar e virar texto) e 🔊 leitura em voz NATURAL. A voz é a do Gemini (gente de verdade, não robô) — usa a mesma chave grátis. Voz "de robô" do aparelho NUNCA é usada. No navegador Edge, as vozes "Natural" da Microsoft (ex.: Francisca, Antonio) podem ser escolhidas. |
| `js/13-nuvem.js` | ☁️ NUVEM (Supabase) — 17/11 - O MESMO LOGIN e o MESMO Supabase do 💬 Meu Chat (entrou num, entrou no outro). - Tudo continua no aparelho (funciona sem internet); a nuvem COPIA e leva para o celular, o PC, outro aparelho. - Vai: documentos, modelos, ementas, histórico, conversas, regras, códigos e os seus dados (perfil). - NÃO vai: as chaves de IA, de pesquisa e do Drive (ficam só no aparelho). - Mesma tabela do Meu Ch… |
| `js/14-entrada.js` | 🔑 TELA DE LOGIN NA ENTRADA (17/11) Igual à Replit: abriu o app em qualquer aparelho (celular, PC, PWA, APK) → e-mail + senha → os seus processos aparecem. Ninguém cola endereço nenhum. Só aparece quando o Supabase vem EMBUTIDO (js/nuvem-embutida.js) e você ainda não entrou neste aparelho. O 🐘 Neon continua do mesmo jeito, por dentro. |
| `js/15-importar.js` | Lê arquivos: PDF, Word (.docx), TXT, MD, RTF, HTML. PDF e Word usam bibliotecas que vêm da internet só na 1ª vez. Foto/escaneado (precisa de OCR): use a ferramenta 🧹 Limpador. |
| `js/16-internet.js` | 🌐 Pesquisa na internet para QUALQUER IA (Ollama, Groq, Claude, OpenAI…). O Gemini pesquisa sozinho. As outras usam a SUA chave de busca (Serper, Tavily ou Brave, todas com uso grátis) e recebem os resultados junto. Link colado no pedido: o app lê a página (leitor r.jina.ai, grátis). |
| `js/18-texto.js` | Transforma o texto que a IA devolve (com ##, **negrito**, listas) em texto formatado de verdade — para mostrar na tela e para o Editor/Word. |
| `js/20-processar.js` | ⚡ Processar: cole/abra o texto do processo → escolha o que fazer → resultado formatado → Editor, Word, ouvir, salvar ou conversar sobre ele. As ações vieram do "Assistente Jurídico Pro" antigo (mesmos pedidos). |
| `js/21-motor.js` | ⚙️ O MOTOR DO SEU JURÍDICO (17/11) Os textos abaixo vieram PALAVRA POR PALAVRA do servidor do SK Jurídico 1.7.x (server/routes/ai.ts: SYSTEM_PROMPT_BASE, ACTION_PROMPTS e os níveis de esforço). Agora rodam aqui no aparelho, sem servidor: o texto vai direto para a IA que você escolheu. |
| `js/22-drive.js` | ☁️ GOOGLE DRIVE DIRETO: manda e busca arquivos na SUA conta do Drive, numa pasta "Assistente Jurídico", sem precisar do app do Drive. Precisa de um "ID do cliente" (Client ID) do Google — é de graça, faz uma vez só (o passo a passo está em ⚙️ Config → ☁️ Google Drive). O app só enxerga os arquivos que ELE MESMO criou (permissão drive.file): não mexe no resto do seu Drive. Sem o ID configurado, continua como antes (o … |
| `js/25-regras.js` | 📜 O "cérebro" do seu escritório, que cresce com o tempo, SEM mexer no código: - Regras: como a IA deve escrever e processar (cole quantas quiser; liga/desliga). - Memória: o que a IA deve saber (dados do escritório, preferências, casos). - Minhas ações: pedidos que viram BOTÕES no ⚡ Processar. Tudo exporta/importa num arquivo (para guardar no Drive ou levar a outro aparelho). |
| `js/30-editor.js` | ✏️ Editor com formatação de verdade (folha A4, padrão ABNT): negrito, itálico, sublinhado, títulos, citação recuada, alinhamento, recuo da 1ª linha, listas, fonte e tamanho. Baixa em Word (.docx) de verdade. 🪄 IA na seleção: selecione um trecho e peça para melhorar, corrigir… |
| `js/35-docx.js` | ⬇ Word de VERDADE (.docx), feito aqui no aparelho, sem internet. Folha A4, margens ABNT (3/3/2/2 cm), Times 12, espaçamento 1,5, recuo de 2,5 cm na 1ª linha, citação recuada 4 cm em 10 pt, negrito/itálico/sublinhado, títulos, listas, tabelas e alinhamento. (O app antigo dependia de uma biblioteca da internet — por isso falhava.) |
| `js/40-conversa.js` | 💬 Conversa com a IA sobre o caso — por texto ou por VOZ. 📎 Contexto: o documento do Editor, o texto do Processar ou um arquivo. 🔁 Modo voz: você fala → a IA responde em voz natural → escuta de novo. As conversas ficam salvas no aparelho. |
| `js/50-documentos.js` | 📁 Documentos salvos no aparelho + 🕐 histórico do que a IA fez. Abrir no Editor, baixar em Word, mandar ao Drive, duplicar, apagar. 💾 Backup de tudo num arquivo só (e restaurar em outro aparelho). |
| `js/55-biblioteca.js` | 📐 Modelos (peças prontas com [CAMPOS]) e 📚 Ementas (jurisprudência que VOCÊ guarda — a IA só usa as que você marcar; nada inventado). 🪄 Preencher modelo com o caso: a IA completa os [CAMPOS] com o texto do ⚡ Processar. |
| `js/60-codigos.js` | 🧪 MEUS CÓDIGOS: playground que GUARDA. Para os seus códigos jurídicos (calculadoras, modelos em HTML, ferramentas antigas…). Cole ou importe (vários de uma vez, inclusive .zip), rode ao vivo (celular ou largo), veja/mexa no código, copie tudo, baixe, abra em tela própria. Fica no aparelho e entra no 💾 Backup de tudo (📁 Documentos). |
| `js/70-ferramentas.js` | 🧰 As ferramentas que já funcionam, cada uma no seu arquivo (ferramentas/), abertas aqui dentro. Ficam "vivas": trocar de aba não apaga o que estava sendo feito nelas. |
| `js/80-config.js` | ⚙️ Chave da IA (Gemini grátis + Groq de reserva), voz, seus dados e regras do escritório (a IA segue sempre). Tudo fica só neste aparelho. |
| `js/99-app.js` | (O ÚLTIMO VAGÃO: vem por último) Monta cada módulo na sua aba, liga as abas e o indicador da chave. |
| `js/nuvem-embutida.js` | ☁️ SUPABASE EMBUTIDO (17/11) Estas duas informações são PÚBLICAS de propósito (todo site que usa Supabase tem elas dentro). Quem protege os seus dados é o LOGIN (e-mail e senha) e a regra "cada um vê o seu" da tabela. Com elas aqui dentro, em qualquer aparelho o app abre a tela de login: e-mail + senha e pronto. ⚠ NUNCA coloque aqui a chave "service_role" nem a senha do banco — essas são secretas. Deixe vazio ('') pa… |
| `js/lib/nuvem-neon.js` | 🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HTML. Você cola o endereço do banco (a "connection string" postgresql://…) e pronto: o app cria a tabela SOZINHO (não precisa rodar nada em inglês no site do Neon). ⚠ Esse endereço tem a SENHA do banco: fica só no seu aparelho (como uma chave de IA), nunca vai para a nuvem nem para backup aberto. É para uso SEU; para clientes, o Supabase com login. Us… |

## 🤖 Como pedir para uma IA mexer aqui
1. Mande ESTE documento e diga o que quer.
2. A IA diz QUAIS arquivos precisa ver (pelo mapa). Mande só esses.
3. Ela devolve os arquivos INTEIROS, muda o número da versão e diz o que fez, o que não fez e o próximo passo.

---

# 📄 PEDIDO-PARA-A-IA.txt

Leia o arquivo RECEITA-MONTAR.md deste projeto e siga a receita.
Quero juntar estas ferramentas HTML dentro do app [NOME DO APP]: [lista dos arquivos .html].
1) Me diga qual jeito usar (A = pasta de HTMLs, B = montar com Python) e por quê, em português simples.
2) Faça você mesmo: crie o receita.json, descubra a função de importar de cada ferramenta, e me dê o comando para rodar no Terminal (python montar.py).
3) Depois me diga como testar, um passo de cada vez.
Não mexa nos HTML originais. Não coloque chaves nem senhas nos arquivos.

---

# 📄 RECEITA-MONTAR.md

# 🍰 Receita: juntar ferramentas HTML dentro de um app (Mini SK, Caça-Bug, Laboratório, Jurídico)

Guia para a IA do Mini SK (versão de computador) seguir **passo a passo**.
Quem pede: Maikon. Ele não programa: explique em português simples e faça você mesmo.

## 1. Os dois jeitos que o Claude usou

### Jeito A — "pasta de HTMLs" (Laboratório, Jurídico 🧰 Ferramentas)
- Cada ferramenta continua sendo **um arquivo .html**, do jeito que veio, dentro da pasta `ferramentas/`.
- O app tem uma lista (nome, ícone, arquivo) e abre a ferramenta numa janelinha: `<iframe src="ferramentas/montador.html">`.
- **Bom:** não mexe em nada da ferramenta; trocar uma ferramenta = trocar o arquivo.
- **Cuidado:** o app precisa estar **publicado** (GitHub Pages / Netlify) ou aberto pelo Mini SK. Abrindo só o index.html solto, o navegador pode não carregar as outras pastas.
- **Conversar com a ferramenta:** por mensagem (`postMessage`). Ex.: o Laboratório manda o plano do projeto para o Meu Chat, que tem um "ouvido" (`js/95-ponte-lab.js`) e coloca o texto na caixa do chat.

### Jeito B — "montar" (Caça-Bug)
- Um programinha em **Python (`montar.py`)** lê cada HTML original e cria um arquivo **.js** que **guarda o HTML inteiro dentro dele** (como texto). Ex.: `ferramentas/limpador.js`:
  ```js
  (window.CB_FERRAMENTAS = window.CB_FERRAMENTAS || []).push({ id, nome, icone, desc, alimenta, html: "<!doctype html>…" });
  ```
- O `index.html` do app carrega esses .js com `<script src="ferramentas/limpador.js">`.
- O app (`js/40-ferramentas.js`) mostra os cartões e abre cada uma numa janelinha com `iframe.srcdoc = html`.
- **Bom:** funciona abrindo o **index.html direto**, no **APK** e **sem internet**. Tudo vira "parte do app".
- **A "tomada" (`window.__hub`):** no fim de cada HTML o montar.py acrescenta:
  ```html
  <script>window.__hub = { abrir: function (arquivo) { … }, relatorio: function () { … } };</script>
  ```
  - `abrir(arquivo)`: o app **entrega o projeto** (um .zip) para a ferramenta, chamando a função de importar QUE A FERRAMENTA JÁ TEM (ex.: `carregarFiles([f])`, `importZip(f)`).
  - `relatorio()`: o app **pega o resultado** em texto (botão 📌 Guardar relatório).
- **O "kit de baixar":** o app coloca no começo de cada ferramenta um pedacinho que faz o "⬇ baixar" dela passar pelo app (senão, dentro da janelinha, no celular/APK, o download não acontece).
- **Atualizar:** nunca edite os .js gerados. Troque o HTML original em `fontes/` e rode `python montar.py` de novo.

## 2. Qual usar?
| Situação | Jeito |
|---|---|
| Só quero um botão que abre a ferramenta | **A** (pasta de HTMLs) |
| Quero que o app **entregue o projeto** para a ferramenta e **guarde o relatório** | **B** (montar + `__hub`) |
| Vai virar APK / abrir sem internet / abrir pelo index.html solto | **B** |
| Ferramenta grande com várias pastas (ex.: Meu Chat, Mini Jurídico) | **A** (copia a pasta inteira) |

## 3. Receita do Jeito B (passo a passo para a IA)
1. Na pasta do app crie: `fontes/` (os HTML originais), `ferramentas/`, `lib/` (cópias locais de bibliotecas, ex.: jszip.min.js).
2. Copie o `montar.py` e o `receita.json` para a pasta do app.
3. Para **cada ferramenta**, ache dentro do HTML dela **qual função importa um arquivo** (procure `input type="file"` e veja qual função o `onchange` chama; ex.: `carregarFiles(files)`, `importZip(file)`, `loadInto('A', files)`).
   - Se achar: em `receita.json`, `"abrir": "nomeDaFuncao([f])"` (ou como ela espera o arquivo).
   - Se ela gera texto de resultado: `"relatorio": "nomeDaFuncaoQueDevolveTexto()"`. Se não tiver, deixe sem.
   - Se não precisa receber projeto (ex.: Limpador de Processos), não ponha `abrir`.
4. Rode no Terminal do Mini SK (computador): `python montar.py`.
5. Cole no `index.html` as linhas `<script src="ferramentas/....js"></script>` que ele mostrou, **antes** do `js/40-ferramentas.js`.
6. Se o app ainda não tem a parte que mostra os cartões e abre as ferramentas, copie o `js/40-ferramentas.js` do Caça-Bug (ele já tem o "kit de baixar", o `abrir`, o "entregar o projeto" e o "guardar relatório"). Ele precisa de: `SK.$`, `SK.toast`, `SK.download`, `SK.projeto.ativo`, `SK.projeto.arquivoZip(id)`, `SK.relatorios.guardar(...)` e uma tela `#ferr-host` — os mesmos do Caça-Bug (`js/00-core.js`).
7. **Teste:** abra o index.html, abra cada ferramenta, toque em importar dentro dela e veja se carrega; com um projeto escolhido, veja se ela recebe sozinha.

## 4. Receita do Jeito A (mais simples)
1. Copie os HTML para `ferramentas/` (ou a pasta inteira, se a ferramenta tiver várias pastas).
2. Na lista do app, acrescente uma linha: `{ id, icone, nome, descricao, arquivo: "ferramentas/x.html" }`.
3. A tela abre com `<iframe src="..." allow="microphone; camera; clipboard-read; clipboard-write; fullscreen">`.
4. Para mandar texto de um lado para o outro: `iframe.contentWindow.postMessage({ ... }, location.origin)` e, dentro da ferramenta, `window.addEventListener('message', ...)` conferindo `e.origin === location.origin`.

## 5. Regras de ouro
- **Nunca** mude o HTML original: trabalhe numa cópia (`fontes/`), e o montar gera o resto.
- **Nunca** ponha chave de IA, senha ou token dentro dos arquivos. As chaves ficam no app (⚙️ / 🔐 Cofre).
- Um arquivo por ferramenta. Nome curto, sem espaço (`limpador.js`, `perito.js`).
- Depois de juntar, **teste uma por uma** e anote no 📒 Memória/diário do projeto o que funcionou.
- Se travar 2 vezes no mesmo erro: escreva o erro e mande para o Claude ("levar para o Claude").

## 6. Para achar os códigos perdidos
- No Mini SK: **📚 Inventário** (joga vários .html/.zip → diz o que cada um faz, quais são versões repetidas e qual é a mais completa).
- No Laboratório: **⚖️ Comparar A × B** para ver a diferença entre duas versões.
- No computador: **🧹 Faxina de Repetidos** (no 🧰 Ferramentas do Laboratório) para separar repetidos.

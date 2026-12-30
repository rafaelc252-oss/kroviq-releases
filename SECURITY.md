# Política de Segurança — KROVIQ

A segurança do sistema do usuário e a integridade do código-fonte são pilares do **KROVIQ**.

## Garantias de Segurança do Aplicativo

- **Zero Injeção em Jogos (100% Anti-Cheat Safe):** O KROVIQ e seu Mini-HUD flutuante nunca injetam DLLs em DirectX/Vulkan nem lêem memória de processos de jogos. Totalmente compatível com Vanguard, Easy Anti-Cheat (EAC), BattlEye e FACEIT.
- **Zero Caixa-Preta & 100% Reversível:** Cada otimização exibe o comando/chave de registro exato antes de aplicar, gera backup automático em JSON em `%LOCALAPPDATA%\Kroviq\backups\` e suporta criação de Ponto de Restauração nativo do Windows.
- **Isolamento de Processo (Electron Hardening):**
  - `contextIsolation: true` e `nodeIntegration: false` em todas as janelas.
  - Content Security Policy (CSP) estrita em `index.html`.
  - Comunicação exclusivamente via `ipcRenderer.invoke` tipado no `preload.ts`.
- **Proteção contra Encerramento Acidental:** O Gerenciador de Processos bloqueia o encerramento de `PID <= 4` e de processos críticos do Windows (`csrss`, `lsass`, `wininit`, `dwm`, `svchost`, `explorer`, etc.) além do próprio `Kroviq`.
- **Auto-Updater Seguro:** Aceita apenas feeds `HTTPS` (ou `localhost` apenas em ambiente de desenvolvimento) e valida integridade SHA-512 de cada pacote via `latest.yml`.
- **Elevação Sob Demanda (UAC):** O instalador e o app rodam em nível de usuário padrão (`asInvoker`), solicitando UAC apenas quando o usuário aplica explicitamente otimizações administrativas.

## Proteção de Propriedade Intelectual (Anti-Roubo)

- O repositório de código-fonte do KROVIQ é **estritamente privado** sob licença proprietária (`LICENSE` — Todos os Direitos Reservados).
- Nenhum segredo, chave privada, certificado `.pfx/.p12` ou variável `.env` deve ser commitado no repositório (bloqueado via `.gitignore`).
- Os builds de produção são gerados sem source maps (`sourcemap: false`) e empacotados em arquivo `.asar`.
- As atualizações públicas devem ser distribuídas em um **repositório separado exclusivo para Releases** (sem código-fonte).

## Reportando Vulnerabilidades

Se você encontrar qualquer falha de segurança no KROVIQ, não abra uma Issue pública. Entre em contato diretamente com o mantenedor com:
1. Descrição clara do problema e versão afetada (`v1.1.0+`).
2. Passos para reproduzir o comportamento.
3. Impacto estimado no sistema.

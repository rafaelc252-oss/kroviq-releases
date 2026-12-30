<div align="center">

# KROVIQ

**Console de telemetria, calibração e otimização reversível para Windows 10/11.**  
Feito para quem quer menos latência, 1% lows mais estáveis e controle real do sistema — sem anúncios, sem conta obrigatória e sem scripts irreversíveis.

[![Versão](https://img.shields.io/badge/Versão-v1.5.0-0ea5e9?style=for-the-badge)](https://github.com/rafaelc252-oss/kroviq-releases/releases/latest)
[![Plataforma](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-1e293b?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/rafaelc252-oss/kroviq-releases/releases/latest)
[![Instalador](https://img.shields.io/badge/Instalador-~85%20MB-10b981?style=for-the-badge)](https://github.com/rafaelc252-oss/kroviq-releases/releases/latest/download/Kroviq-Setup-1.5.0.exe)
[![Idiomas](https://img.shields.io/badge/Idiomas-8%20Suportados-6366f1?style=for-the-badge)](#-idiomas-suportados)

<br />

[![Baixar Kroviq v1.5.0 para Windows](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20BAIXAR%20KROVIQ%20v1.5.0%20(.EXE)-0284c7?style=for-the-badge&logoColor=white)](https://github.com/rafaelc252-oss/kroviq-releases/releases/latest/download/Kroviq-Setup-1.5.0.exe)

</div>

---

## Capturas de Tela

### Dashboard — Cockpit de Telemetria, Hardware Check-up & Perfis
![Kroviq v1.5.0 — Dashboard](screenshots/dashboard-v1.5.0.png)

### Otimizador — Catálogo Técnico com Inspeção de Comandos e Perfis por Risco
![Kroviq v1.5.0 — Otimizador](screenshots/otimizador-v1.5.0.png)

---

## Por que "Kroviq"? & A História do Projeto

O Kroviq nasceu de um incômodo bem prático: quem joga no PC normalmente fica preso entre dois extremos ruins. De um lado, "game boosters" comerciais pesados, cheios de banners, login obrigatório e processos em segundo plano consumindo justamente o recurso que deveriam economizar. Do outro, scripts `.bat` e `.reg` espalhados em fóruns que alteram dezenas de chaves do Registro sem explicar o que mudaram — e sem oferecer um caminho limpo de volta quando algo dá errado.

O projeto começou como uma caixa de ferramentas pessoal em PowerShell e Win32 para auditar rápido o básico que realmente importa em uma máquina gamer (ReBAR, frequência de RAM, Dual Channel, taxa de atualização do monitor, VBS, plano de energia, fila de rede e limpeza segura de caches). Com o tempo, essa coleção de diagnósticos amadureceu até virar um console desktop disciplinado: interface fosca de baixa distração, telemetria em tempo real e **reversibilidade como regra de engenharia**.

O nome **Kroviq** foi escolhido para soar curto, técnico e direto. Ele combina a fonética de **Chrono / Clock** (tempo, frametime, precisão de relógio) com **Quick / IQ** (velocidade e calibração inteligente) — resumindo a proposta do software: ajustar o sistema com critério, sem firula e sem bloat.

---

## Novidades da v1.5.0

- **Telemetria Nativa e Persistente de GPU:** Leitura contínua de uso e temperatura de GPU diretamente na barra superior via `nvidia-smi` (NVIDIA) e `typeperf` nativo do Windows (AMD/Intel), sem overhead de spawn repetitivo.
- **Auto-Game Watcher:** Detecta automaticamente quando um jogo é iniciado, alterna o Plano de Energia para alta performance em tempo real e restaura o plano original assim que o jogo é fechado.
- **Backup Real de Registro Pré-Tweak (`registry-originals.json`):** Antes de modificar qualquer chave do Registro, o Kroviq grava o estado original exato da máquina em JSON, garantindo restauração fiel ao valor anterior — não apenas a um "padrão genérico".
- **Seletor Interativo de Plano de Energia no Dashboard:** Troque entre os planos de energia instalados no Windows diretamente pelo cockpit principal, com confirmação imediata.
- **Perfis em 3 Níveis Codificados por Cor (Dashboard & Otimizador):** Separação visual clara entre perfis **Verde (Seguro)**, **Âmbar (Moderado / Equilibrado)** e **Vermelho (Competitivo / Agressivo)** para decisão consciente antes de aplicar qualquer ajuste.
- **Instalador Enxuto (~85 MB):** Build NSIS limpo e otimizado, removendo dependências pesadas desnecessárias.
- **8 Idiomas Suportados:** Português (BR), Inglês, Espanhol, Alemão, Francês, Japonês, Russo e Chinês Simplificado.
- **CSP Estrita (Content Security Policy):** Hardening de segurança no renderer Electron para bloquear execuções e origens não autorizadas.

---

## Principais Recursos

| Módulo | O que faz na prática |
| :--- | :--- |
| **Dashboard & Hardware Check-up** | Verifica ReBAR, velocidade da RAM (MHz), Dual/Single Channel, Hz real vs. Hz máximo do monitor, UEFI/VBS e telemetria ao vivo (CPU, GPU, RAM, Ping, Disco). |
| **Otimizador Técnico** | Catálogo organizado por categoria (`FPS & GPU`, `CPU & Energia`, `Rede`, `Input & Visual`, `Debloat`, `Armazenamento`) com gaveta expansível mostrando ID, valor alvo e detalhes técnicos de cada tweak. |
| **Game Boost & Auto-Watcher** | Perfis por jogo (Steam/Epic ou `.exe` manual), liberação segura de memória (`EmptyWorkingSet`), Mini-HUD flutuante sem injeção de DLL (compatível com anti-cheats) e troca automática de plano de energia. |
| **Rede & Benchmark DNS** | Teste de latência real de servidores DNS, limpeza de cache DNS e ajustes de baixa latência da placa de rede. |
| **Limpeza Inteligente** | Varredura de caches temporários, shaders e arquivos residuais com seleção granular e visualização proporcional de espaço recuperável. |
| **Segurança & Histórico** | Ponto de Restauração nativo do Windows em 1 clique e reversão individual ou completa a partir do backup JSON. |

---

## Segurança & Transparência

- **100% Reversível:** Toda alteração de Registro é precedida de snapshot em `registry-originals.json`, além da opção de criar um Ponto de Restauração nativo do Windows antes de calibrar o sistema.
- **Zero Telemetria Externa:** O Kroviq não coleta dados pessoais, não exige criação de conta, não exibe anúncios e não envia informações da sua máquina para servidores externos.
- **Sem Injeção em Jogos:** O Mini-HUD opera como janela flutuante nativa do sistema operacional, sem injetar DLLs em DirectX/Vulkan (seguro para Vanguard, EAC, BattlEye e FACEIT).
- **Aviso sobre o Windows SmartScreen:** O processo de emissão do certificado digital de assinatura de código está em andamento. Até a conclusão, o Windows Defender SmartScreen pode exibir o aviso *"O Windows protegeu o computador"* na primeira execução. Para continuar, clique em **Mais informações → Executar assim mesmo**.

---

## Idiomas Suportados

`PT-BR` · `EN-US` · `ES-ES` · `DE-DE` · `FR-FR` · `JA-JP` · `RU-RU` · `ZH-CN`

---

<div align="center">

**[Baixar Última Versão (v1.5.0)](https://github.com/rafaelc252-oss/kroviq-releases/releases/latest/download/Kroviq-Setup-1.5.0.exe)** · **[Ver Releases](https://github.com/rafaelc252-oss/kroviq-releases/releases)**

</div>

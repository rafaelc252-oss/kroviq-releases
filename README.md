<div align="center">

<img src="assets/icon.png" alt="KROVIQ Logo" width="112" height="112" />

# KROVIQ

**Precisão em microssegundos. Zero ruído.**  
*Otimizador de desempenho, baixa latência, privacidade e diagnóstico gamer para Windows 10 & 11.*

[![Baixar v1.1.0](https://img.shields.io/badge/Baixar_KROVIQ-v1.1.0-8b5cf6?style=for-the-badge&logo=windows11&logoColor=white)](https://github.com/rafaelc252-oss/kroviq-releases/releases/latest)
[![Idiomas](https://img.shields.io/badge/Idiomas-8_Nativos-06b6d4?style=for-the-badge)](#suporte-multilíngue-8-idiomas)
[![Anti-Cheat](https://img.shields.io/badge/Anti--Cheat-100%25_Safe-10b981?style=for-the-badge)](#segurança-e-transparência)
[![Backup](https://img.shields.io/badge/Reversão-100%25_Reversível-22c55e?style=for-the-badge)](#segurança-e-transparência)

[**⬇️ Baixar Instalador Oficial (Kroviq-Setup-1.1.0.exe)**](https://github.com/rafaelc252-oss/kroviq-releases/releases/latest)

</div>

---

> Este repositório hospeda exclusivamente os **instaladores oficiais e o canal de Auto-Updater** do **KROVIQ**. O código-fonte é proprietário e mantido em repositório privado sob [licença comercial](LICENSE).

---

## Por que escolher o KROVIQ?

- **Zero Caixa-Preta:** cada otimização mostra exatamente o que altera no Windows, qual o estado atual e qual o valor alvo.
- **100% Reversível:** backup automático em JSON antes de cada mudança + criação de **Ponto de Restauração nativo do Windows** com 1 clique.
- **100% Seguro contra Anti-Cheats:** zero injeção de DLL em DirectX/Vulkan e zero leitura de memória de jogos — totalmente compatível com **Valorant Vanguard, Easy Anti-Cheat (EAC), BattlEye e FACEIT**.
- **Interface Ultrarrápida (180 Hz+):** inicialização em ~600 ms, menu lateral flutuante suave, 4 temas dinâmicos e atualizações automáticas com verificação criptográfica SHA-512.

---

## Todas as Funcionalidades do KROVIQ

| Módulo | O que entrega no seu PC |
|---|---|
| **Visão Geral & Kroviq Index** | Nota de 0 a 100 em tempo real nos 6 pilares do sistema, telemetria ao vivo (CPU, RAM, Disco, Ping), check-up instantâneo de Hardware/BIOS e **3 Presets Gamer em 1 clique** (*Competitivo eSports*, *Gamer Balanceado*, *Streaming & Multitarefa*). |
| **40 Otimizações Auditáveis** | Switches instantâneos em **FPS & GPU**, **CPU & Energia**, **Rede**, **Input & Visual**, **Debloat & Privacidade** e **Armazenamento**, com filtro por nível de risco, tags de impacto e inspeção do comando técnico. |
| **Game Boost, Perfis & Turbo RAM** | Troca rápida entre *Modo Jogo*, *Máxima Performance* e *Modo Trabalho*, liberação de RAM sem fechar aplicativos abertos, detecção automática de bibliotecas **Steam & Epic Games**, perfis individuais por jogo (GPU dedicada + Prioridade CPU + FSO) e **Mini-HUD flutuante** arrastável. |
| **Rede, DNS & Estabilidade** | Benchmark real de **Ping + Resolução DNS** (Cloudflare, Google, Quad9, OpenDNS, AdGuard), aplicação em 1 clique, restauração DHCP, limpeza de cache DNS e teste de **Jitter & Packet Loss (20 pacotes)** com gráfico em tempo real. |
| **Laboratório de Periféricos** | **Mouse Lab:** medidor real de Polling Rate até **8000 Hz** + detector de Double-Click defeituoso (< 80 ms). **Monitor Lab:** verificação da taxa nativa (Hz) + teste visual de **Ghosting/Overdrive** em 4 velocidades + teste de **Dead Pixel** em tela cheia (5 cores). |
| **Debloat, Serviços & Processos** | Remoção de apps pré-instalados desnecessários, controle de serviços em segundo plano, gerenciador de inicialização e Top 45 processos por RAM com proteção contra encerramento de processos críticos do Windows. |
| **Limpeza Completa Multi-GPU** | Scanner ultrarrápido de arquivos temporários, Windows Update, logs de erro, navegadores, Discord e **caches de shader NVIDIA, AMD e Intel** (detecta automaticamente apenas a placa presente no PC). |
| **Auditoria BIOS & Kit Pós-Formatação** | **7 verificações de Hardware/BIOS:** Resizable BAR, frequência RAM (XMP/DOCP/EXPO), Dual Channel, Hz real vs máximo do monitor, UEFI/GPT, VBS/HVCI e Secure Boot. Inclui atualizador de apps via winget, inventário de drivers e **Kit Pós-Formatação** com 12 apps essenciais em 1 clique. |
| **Auto-Updater Nativo** | Verifica novas versões automaticamente, mostra progresso em MB/s e atualiza o KROVIQ com 1 clique (usando patches diferenciais .blockmap + verificação SHA-512). |
| **Segurança, Backups & Temas** | Histórico transparente com botão *Desfazer* individual ou reversão total ao padrão do Windows, exportação de relatório de diagnóstico, **4 Temas Dinâmicos** e **8 idiomas**. |

---

<details>
<summary><strong>Ver os 6 Pilares e o que cada categoria otimiza (40 ajustes reais)</strong></summary>

- **FPS Boost & GPU:** Game DVR, Xbox Game Bar, Independent Flip em modo janela, Modo de Jogo do Windows, Prioridade MMCSS Games (GPU/CPU), SystemResponsiveness, HAGS (HwSchMode=2) e controle opcional de MPO.
- **CPU, Kernel & Energia:** Timer global de alta resolução (Windows 11), USB Selective Suspend, CPU Power Throttling, prioridade de janela em primeiro plano (Win32PrioritySeparation = 0x26) e Core Parking.
- **Rede & Latência:** Network Throttling multimídia, Energy-Efficient Ethernet (EEE), economia de energia do adaptador de rede e Algoritmo de Nagle (TCPNoDelay).
- **Input Lag & Visual:** Aceleração do mouse (1:1 Raw Aim), resposta rápida do teclado, Teclas de Aderência (Shift 5×), MenuShowDelay = 0 ms e efeitos visuais/transparência.
- **Debloat & Privacidade:** Telemetria Office, Firefox, Chrome, NVIDIA, Intel e Visual Studio/.NET, tarefas agendadas de diagnóstico, Device Census, Inventário, PSR, busca Bing no Menu Iniciar, Core Telemetry, Histórico de Atividades, anúncios e Widgets/Notícias.
- **Armazenamento & Memória:** NTFS Last Access Timestamp (protege SSD/NVMe), cache de metadados NTFS e DisablePagingExecutive.

</details>

---

## Suporte Multilíngue (8 Idiomas)

Detecção automática do idioma do Windows + troca instantânea sem reiniciar em toda a interface, catálogo e instalador:

Português (BR) · English (US) · Español · Français · Deutsch · Русский · 日本語 · 简体中文

---

## 4 Temas Dinâmicos

- **Ultraviolet Stealth** — Roxo elétrico & Magenta sobre preto profundo
- **Motorsport Telemetry** — Laranja Papaya & Âmbar sobre grafite fosco
- **Crimson Esports** — Vermelho carmesim & Rubi estilo cockpit competitivo
- **Onyx Gold Pro** — Dourado champagne & Prata minimalista

---

## Requisitos & Instalação

- **Sistema Operacional:** Windows 10 ou Windows 11 (64 bits / x64)
- **Instalação:** baixe **[Kroviq-Setup-1.1.0.exe](https://github.com/rafaelc252-oss/kroviq-releases/releases/latest)** e execute o assistente. Não exige privilégio de Administrador para instalar (o UAC só é solicitado quando você aplica otimizações do sistema).

> **Sobre o aviso do Windows SmartScreen:** enquanto a versão inicial ainda não possui certificado digital EV pago, o Windows pode exibir *"O Windows protegeu o computador"*. Clique em **Mais informações → Executar assim mesmo**.

---

## Segurança e Transparência

- Todos os detalhes técnicos de segurança estão documentados em [SECURITY.md](SECURITY.md).
- Licença proprietária (*Todos os Direitos Reservados*): [LICENSE](LICENSE).
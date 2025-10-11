# ⚡ TRON-M BOT

> Automação inteligente, interface moderna e performance tática para detecção e controle de janelas.

O **TRON-M BOT** é uma aplicação de automação visual e execução assistida, projetada para ambientes que exigem **detecção em tempo real**, **resposta automática** e **controle de licenciamento remoto**.  
Construído em **Python**, combina arquitetura modular com **UI moderna (CustomTkinter)**, **processamento de imagem**, e **integração via API REST**.

---

## 🧠 Visão Geral

| Área | Descrição |
|------|------------|
| **Frontend** | Interface moderna com CustomTkinter (Dark Neon Blue Theme) |
| **Backend** | FastAPI (gerenciamento de licenças e endpoints REST) |
| **Build** | PyInstaller one-file com auto-update |
| **Licenciamento** | Online, vinculado ao HWID do dispositivo |
| **Ambiente** | Windows 10+ (requer Python 3.10+) |

---

## ⚙️ Funcionalidades Principais

### 🔐 **1. Licenciamento Inteligente**
- Validação de chave via API remota.
- Associação única da licença ao HWID.
- Revalidação automática ao iniciar.
- Bloqueio e redirecionamento quando expira.
- Logs de status e feedback visual direto na UI.

---

### 🔄 **2. Sistema de Atualização Automática**
- Conexão direta com o repositório GitHub Releases.
- Download e substituição automática da versão nova.
- Backup da versão antiga (`.bak`).
- Swap seguro entre executáveis.
- Log persistente de atualização (`update.log`).

---

### 🖥️ **3. Interface Moderna**
- Design em **neon azul com tons brancos** para conforto visual prolongado.
- UI responsiva com bordas arredondadas e elementos interativos.
- Modo claro/escuro com alternância dinâmica.
- Seções separadas e minimalistas:
  - **Licenciamento**
  - **Configurações do Bot**
  - **Tamanho da Janela**
  - **Logs de Execução**

---

### 🪟 **4. Controle e Redimensionamento de Janelas**
- Presets automáticos:
  - 800×600, 1024×768, 1280×720, 1600×900, 1920×1080.
- Opção de centralizar após redimensionar.
- Ajuste por *client area* (área interna).
- Log instantâneo do tamanho aplicado.

---

### 🎯 **5. Detecção Visual (OCR / ROI)**
- Captura de tela direta via HWND (sem precisar do desktop inteiro).
- Análise de regiões com OCR (Tesseract).
- Seleção manual de ROI (área de detecção).
- Configuração persistente no `config.json`.
- Ações automáticas:
  - 🔊 Beep sonoro ao detectar.
  - ⛔ Parada imediata do bot.
  - 🕹️ Execução de tecla configurável (**B**, por padrão).

---

### ⌨️ **6. Hotkeys Globais**
- Atalhos padrão:
  - **Iniciar**: `F6`
  - **Parar**: `F7`
- Registro automático e seguro de hotkeys globais.
- Feedback visual de status (ativado/desativado).

---

### 📜 **7. Logs e Monitoramento**
- Painel de logs integrado.
- Scroll automático e gravação em tempo real.
- Exibição com timestamps.
- Categoria de eventos:
  - Ações do usuário
  - Detecções visuais
  - Eventos de atualização
  - Mudanças de licença
- Integração futura com logs externos (CSV/JSON).

---

## 🧩 Arquitetura Técnica


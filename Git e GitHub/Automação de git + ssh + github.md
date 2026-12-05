---
tags:
  - git
  - github
  - automação
  - script
data criação: 2026-03-27T21:58:00
situação: validado
---
Para um ambiente técnico e focado em automação de infraestrutura (IaC), a melhor abordagem é utilizar scripts idempotentes (que podem ser executados várias vezes sem causar erros) e a CLI oficial do GitHub para manipulação de chaves via API.

---

# Documentação Técnica: Autenticação Estruturada GitHub (SSH + CLI)

Esta documentação descreve o procedimento de provisionamento de credenciais Git em ambientes Linux baseados em múltiplas distribuições, utilizando o protocolo **Ed25519** para criptografia de chave pública e a **GitHub CLI (`gh`)** para gerenciamento de identidade.
## Script multi-distro (Debian, Ubuntu, Fedora, Bazzite)

```bash
#!/bin/bash

# --- CONFIGURAÇÕES FIXAS ---
EMAIL="guilhermect@tutanota.com"
NOME="Guilherme Conti Teixeira"
KEY_PATH="$HOME/.ssh/id_ed25519"

REPOS=(
    "git@github.com:contivenv/Vault_tecnologias_guilherme.git"
    "git@github.com:contivenv/pos-ciber-usp.git"
    "git@github.com:contivenv/CompTIA-Security-.git"
)

echo "[INFO] Iniciando provisionamento do ambiente (Debian/Fedora/Bazzite)..."

# 1. Detecção de SO e Instalação de Dependências
if command -v rpm-ostree &> /dev/null; then
    echo "[INFO] Sistema atômico detectado (Bazzite/Silverblue/Kinoite)."

    if ! command -v git &> /dev/null; then
        echo "[INFO] git não encontrado. Instalando via rpm-ostree..."
        sudo rpm-ostree install git
        NEEDS_REBOOT=1
    fi

    if ! command -v gh &> /dev/null; then
        if command -v brew &> /dev/null; then
            echo "[INFO] Instalando gh via Homebrew (não precisa reiniciar)..."
            brew install gh
        else
            echo "[INFO] Homebrew ausente. Instalando gh via rpm-ostree..."
            sudo rpm-ostree install gh
            NEEDS_REBOOT=1
        fi
    fi

    if [ "$NEEDS_REBOOT" = "1" ]; then
        echo "[WARN] Pacotes adicionados ao sistema base. Reinicie o PC e execute o script novamente."
        exit 0
    fi

elif command -v apt &> /dev/null; then
    echo "[INFO] Gerenciador de pacotes APT detectado (Base Debian/Mint/Ubuntu)."
    sudo apt update
    sudo apt install -y git gh

elif command -v dnf &> /dev/null; then
    echo "[INFO] Gerenciador de pacotes DNF detectado (Base Fedora/RHEL)."
    sudo dnf install -y git gh

else
    echo "[ERROR] Sistema não suportado (rpm-ostree/apt/dnf não encontrados)."
    echo "[ERROR] Instale o git e o gh manualmente e execute o script novamente."
    exit 1
fi

# 2. Configuração de Identidade Global
echo "[INFO] Configurando credenciais locais do Git..."
git config --global user.name "$NOME"
git config --global user.email "$EMAIL"

# 3. Geração de Par de Chaves SSH Ed25519
mkdir -p "$HOME/.ssh" && chmod 700 "$HOME/.ssh"
if [ ! -f "$KEY_PATH" ]; then
    echo "[INFO] Gerando chave SSH Ed25519..."
    ssh-keygen -t ed25519 -C "$EMAIL" -f "$KEY_PATH" -N ""
else
    echo "[WARN] Chave SSH já detectada no sistema."
fi

# 4. Agente SSH e Persistência
echo "[INFO] Inicializando agente SSH..."
eval "$(ssh-agent -s)"
ssh-add "$KEY_PATH"

# 5. Autenticação GitHub CLI
echo "[INFO] Iniciando autenticação."
echo "[INSTRUÇÃO] Siga os passos no terminal e utilize o Device Code gerado."
echo "------------------------------------------------------"
if command -v gh &> /dev/null; then
    gh auth login -p ssh
else
    echo "[ERROR] Falha ao detectar a GitHub CLI pós-instalação."
    exit 1
fi

# 6. Validação da conexão SSH com o GitHub
echo "------------------------------------------------------"
echo "[INFO] Validando conexão SSH com o GitHub..."
SSH_TEST=$(ssh -o StrictHostKeyChecking=accept-new -T git@github.com 2>&1)
if echo "$SSH_TEST" | grep -q "successfully authenticated"; then
    echo "[SUCCESS] Conexão SSH validada."
else
    echo "[ERROR] Falha na validação SSH:"
    echo "$SSH_TEST"
    exit 1
fi

# 7. Descoberta da pasta Documentos/Documents
DOCS_DIR="$(xdg-user-dir DOCUMENTS 2>/dev/null)"

if [ -z "$DOCS_DIR" ] || [ "$DOCS_DIR" = "$HOME" ] || [ ! -d "$DOCS_DIR" ]; then
    if [ -d "$HOME/Documentos" ]; then
        DOCS_DIR="$HOME/Documentos"
    elif [ -d "$HOME/Documents" ]; then
        DOCS_DIR="$HOME/Documents"
    else
        DOCS_DIR="$HOME/Documents"
        mkdir -p "$DOCS_DIR"
    fi
fi
echo "[INFO] Pasta de destino: $DOCS_DIR"

# 8. Clonagem dos repositórios
cd "$DOCS_DIR" || exit 1

for REPO in "${REPOS[@]}"; do
    NOME_REPO="$(basename "$REPO" .git)"

    if [ -d "$DOCS_DIR/$NOME_REPO/.git" ]; then
        echo "[WARN] $NOME_REPO já existe. Pulando."
    else
        echo "[INFO] Clonando $NOME_REPO..."
        if git clone "$REPO"; then
            echo "[SUCCESS] $NOME_REPO clonado."
        else
            echo "[ERROR] Falha ao clonar $NOME_REPO."
        fi
    fi
done

echo "[SUCCESS] Ambiente provisionado com sucesso."
```

Obs: para acessar a primeira versão 1.0, clique [[aqui]]

---
### Detalhes da Estrutura de Detecção

A lógica utilizada no Bloco 1 (`command -v apt` e `command -v dnf`) é a abordagem mais segura em scripts Bash. Em vez de ler arquivos de texto do sistema (como o `/etc/os-release`, que pode ter variações de sintaxe dependendo da distro derivada), o script verifica diretamente se o binário do gerenciador de pacotes existe na variável de ambiente `$PATH`.

Isso garante que, independentemente da variação específica da distribuição que você estiver testando, desde que ela utilize os repositórios padrões APT ou DNF, as ferramentas essenciais de versionamento serão instaladas sem interromper a execução da automação.
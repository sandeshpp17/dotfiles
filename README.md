## 📦 Dotfiles Managed with GNU Stow

This repository contains my personal configuration files (dotfiles) managed using [**GNU Stow**](https://www.gnu.org/software/stow/).
Stow is a symlink manager that makes it easy to manage and deploy configuration files across multiple systems.

---

### ✅ Features

* Easy deployment of configuration files using symlinks.
* Keeps all dotfiles organized in a single directory.
* Supports multiple applications (tmux, zsh, vim, etc.).
* Version-controlled using Git for syncing across machines.

---

### 📂 Repository Structure

```
dotfiles/
├── tmux/
│   └── .tmux.conf
├── zsh/
│   └── .zshrc
└── ...
```

Each directory represents a **package** for Stow and contains the configuration files as they would appear in your `$HOME` directory.

---

### 🛠 Prerequisites

* **GNU Stow**
  Install on:

```bash
# Ubuntu/Debian
sudo apt-get install stow

# macOS (Homebrew)
brew install stow
```

* **Git**
  For cloning the repository:

```bash
sudo apt-get install git
```

---

### 🚀 Setup Instructions

#### 1. Clone the Repository

```bash
git clone https://github.com/sandeshpp17/dotfiles ~/dotfiles
cd ~/dotfiles
```

#### 2. Deploy Configurations

Use Stow to symlink configuration files into `$HOME`:

```bash
stow tmux
stow zsh
```

This will create:

```
~/.tmux.conf -> ~/dotfiles/tmux/.tmux.conf
~/.zshrc     -> ~/dotfiles/zsh/.zshrc
```

To deploy **all** configs:

```bash
stow */
```

#### 3. Remove Configurations

To remove a specific config (e.g., tmux):

```bash
stow -D tmux
```

---

### 🔄 Updating Dotfiles

Make changes to your files in `~/dotfiles/` and push them to your Git repository:

```bash
git add .
git commit -m "Update tmux config"
git push
```

---

### ✅ Example: Tmux Configuration

This repository includes a custom **tmux** configuration with:

* Mouse support
* System clipboard integration
* Plugins managed by [**TPM**](https://github.com/tmux-plugins/tpm)
* Catppuccin theme for status bar

To install tmux plugins:

```bash
# Clone TPM
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm

# Launch tmux and press prefix + I (capital i) to install plugins
```

---

### 🔗 Resources

* [GNU Stow Documentation](https://www.gnu.org/software/stow/manual/stow.html)
* [Managing Dotfiles with Stow](https://alexpearce.me/2016/02/managing-dotfiles-with-stow/)


# ⚙️ Dotfiles — El entorno perfecto de Alejandro

<div align="center">

```bash
$ whoami
alejandro — developer, minimalista, obsesionado con la terminal
```

![shell](https://img.shields.io/badge/Shell-zsh-green?style=for-the-badge&logo=gnu-bash)
![editor](https://img.shields.io/badge/Editor-VS%20Code-blue?style=for-the-badge&logo=visual-studio-code)
![os](https://img.shields.io/badge/OS-Any-black?style=for-the-badge)

</div>

---

## 🎯 Filosofía

Un buen entorno de trabajo es como un buen taller: **cada herramienta en su sitio, todo a mano, nada de ruido**.

Estos dotfiles son el resultado de horas de ajuste fino. Úsalos, modifícalos, mejóralos.

---

## 📁 Contenido

```
dotfiles/
│
├── .zshrc           # Configuración de zsh + aliases épicos
├── .gitconfig       # Git con personalidad
├── .vimrc           # Para cuando no hay más remedio
├── vscode/
│   └── settings.json   # VS Code como debe ser
└── scripts/
    └── setup.sh     # Instala todo de una vez
```

---

## ⚡ Aliases favoritos

```bash
alias g="git"
alias gs="git status"
alias gp="git push"
alias gl="git log --oneline --graph --decorate"
alias ll="ls -la"
alias ..="cd .."
alias ...="cd ../.."
alias dev="cd ~/Developer"
```

---

## 🚀 Instalación rápida

```bash
git clone https://github.com/Alejandro53777/dotfiles.git ~/.dotfiles
cd ~/.dotfiles
./scripts/setup.sh
```

---

<div align="center">

*"Tu terminal es tu segunda casa. Decórala."*

</div>

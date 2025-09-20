# Neovim as a Modern Code Editor (with Lua Config)

## Introduction
Neovim is a powerful text editor, extended from Vim, with many modern features.  
By configuring it with **Lua**, you can turn Neovim into a lightweight, fast, and highly customizable IDE.

## Requirements
- Neovim >= `0.8` (full Lua config support)  
- Plugin manager (recommended: [lazy.nvim](https://github.com/folke/lazy.nvim) or [packer.nvim](https://github.com/wbthomason/packer.nvim))  
- Git, curl, Node.js (needed for some LSP servers and formatters)  

## Directory Structure
Lua-based Neovim configs are usually placed under `~/.config/nvim/` with this structure:


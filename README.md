# My VS Code setup

These are obviously just my preferences, so tweak them to your own tastes.

1. First of all, nuke the AI Chat window, obviously
2. Right-click the top section that contains the search bar, and untick everything
3. Download the Catppuccin VS Code extension, the JSON selects a theme from this pack
	1. Obviously you can use another extension and/or theme, but I like this one
4. After all this, apply these changes to User Preferences:
   
```json
{
    "files.autoSave": "afterDelay",
    "github.copilot.nextEditSuggestions.enabled": false,
    "github.copilot.nextEditSuggestions.extendedRange": false,
    "github.copilot.nextEditSuggestions.fixes": false,
    "terminal.integrated.enableMultiLinePasteWarning": "never",
    "explorer.confirmDragAndDrop": false,
    "workbench.activityBar.location": "top",
    "workbench.layoutControl.enabled": false,
    "chat.titleBar.openInAgentsWindow.enabled": false,
    "chat.commandCenter.enabled": false,
    "workbench.browser.showInTitleBar": false,
    "window.commandCenter": false,
    "window.menuBarVisibility": "hidden",
    "workbench.colorTheme": "Catppuccin Mocha",
    "workbench.panel.opensMaximized": "always",
    "editor.minimap.enabled": false,
    "catppuccin.italicComments": false,
    "catppuccin.italicKeywords": false
}
```

### Terminal Add-On

Separate from VS Code, but these terminal customizations are clean in my opinion:

Mac: add the following to ~/.zshrc file
```zsh
# Terminal Customization

## Git Branch + Current Line Aesthetic
autoload -Uz vcs_info add-zsh-hook
add-zsh-hook precmd vcs_info
zstyle ':vcs_info:git:*' formats ' (%b)'
zstyle ':vcs_info:git:*' actionformats ' (%b|%a)'
setopt PROMPT_SUBST
PROMPT='%F{blue}%1~%f%F{yellow}${vcs_info_msg_0_}%f %(?.%F{green}.%F{red})%#%f '

## Colored folders in ls
export CLICOLOR=1

## Case-insensitive tab completion
autoload -Uz compinit && compinit
zstyle ':completion:*' matcher-list 'm:{a-z}={A-Za-z}'

# Alias

## Practical
alias ll="ls -la"
alias gs="git status"
```

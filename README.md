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

Separate from VS Code, these terminal customizations use Starship and are clean in my opinion:

#### Starship

This is the `~/.config/starship.toml` config I use. Make sure to `brew install starship`:

```toml
add_newline = false
format = "$directory$git_branch $character"

[directory]
format = "[$path]($style)"
style = "blue"
truncation_length = 1
truncate_to_repo = false

[git_branch]
format = '[ \($branch\)]($style)'
style = "yellow"

[character]
success_symbol = "[%](green)"
error_symbol = "[%](red)"
```

#### Run Command Files

Mac: configs to add to `~/.zshrc`
```zsh
# Terminal Customization

## Prompt (starship)
eval "$(starship init zsh)"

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

Windows: Use WSL, then configs to add to `~/.bashrc`

```bash
# Terminal Customization

## Prompt (starship)
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
eval "$(starship init bash)"

## Colored folders in ls
alias ls='ls --color=auto'

## Case-insensitive tab completion
bind 'set completion-ignore-case on'

# Alias

## Practical
alias ll="ls -la"
alias gs="git status"
```

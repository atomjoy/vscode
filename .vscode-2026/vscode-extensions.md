# Vscode 2026-09-03

## Git config

```sh
# User
git config --global user.name "Mona Lisa"
git config --global user.email "your@email.com"

# Create key
ssh-keygen -t ed25519 -C "your_email@example.com"

# Ssh key passphrase:
Github123!!!

# Permissions
chmod -R 700 ~/.ssh

# Show key
cat ~/.ssh/id_ed25519.pub

# Add public key to Github page
Settings > SSH and GPG Keys

# Test github ssh connection
ssh -T git@github.com

# Clone repo
git clone git@github.com:atomjoy/proton.git

# Push to github repo
git add .
git commit -m "Update"
git push

# Refresh from github repo
git pull
```

## Get list

```sh
# Power Shell
code --list-extensions | % { "code --install-extension $_" }
```

## Install all

```sh
## Terminal, cmd
code --install-extension ahinkle.laravel-model-snippets
code --install-extension akamud.vscode-theme-onedark
code --install-extension amiralizadeh9480.laravel-extra-intellisense
code --install-extension andreilucaci.everforest-pro
code --install-extension azemoh.one-monokai
code --install-extension beardedbear.beardedicons
code --install-extension beardedbear.beardedtheme
code --install-extension bmewburn.vscode-intelephense-client
code --install-extension bowlerr.sqlite-intelliview-vscode
code --install-extension bradlc.vscode-tailwindcss
code --install-extension catppuccin.catppuccin-vsc-icons
code --install-extension cnmorocho.min-gruvbox-theme
code --install-extension codingyu.laravel-goto-view
code --install-extension davidanson.vscode-markdownlint
code --install-extension dotjoshjohnson.xml
code --install-extension dracula-theme.theme-dracula
code --install-extension editorconfig.editorconfig
code --install-extension esbenp.prettier-vscode
code --install-extension formulahendry.auto-close-tag
code --install-extension formulahendry.auto-rename-tag
code --install-extension formulahendry.code-runner
code --install-extension gruntfuggly.todo-tree
code --install-extension hakcorp.php-awesome-snippets
code --install-extension jdinhlife.gruvbox
code --install-extension jonathanharty.gruvbox-material-icon-theme
code --install-extension kainnhantumbo.maron-themes
code --install-extension koujir.gruvchad
code --install-extension liamhammett.inline-parameters
code --install-extension mikestead.dotenv
code --install-extension navernoedenis.gruvbox-material-icons
code --install-extension neilbrayfield.php-docblocker
code --install-extension onecentlin.laravel-blade
code --install-extension pkief.material-icon-theme
code --install-extension qufiwefefwoyn.kanagawa
code --install-extension rapidapi.vscode-rapidapi-client
code --install-extension rapidapi.vscode-services
code --install-extension shufo.vscode-blade-formatter
code --install-extension streetsidesoftware.code-spell-checker
code --install-extension vue.volar
code --install-extension wayou.vscode-todo-highlight
code --install-extension xabikos.javascriptsnippets
code --install-extension yile-ou.paddy-color-theme
code --install-extension zacccharvolin.gruvvy-watermelon
code --install-extension zhuangtongfa.material-theme
```

## Vscode settings.json

Location %APPDATA%\Code\User\settings.json or in .vscode/settings.json in project

```json
{
  // Alt + Z - Zawijanie linji (toggle)
  // CTRL + SHIFT + V - Podgląd markdown

  // GTK Remove Bar (set manualy from settings)
  // "window.titleBarStyle": "custom",

  // GTK Disable open folder file popup
  // "files.simpleDialog.enable": true,

  // Terminal
  // "terminal.integrated.defaultProfile.windows": "Git Bash",

  // Disable chat experimental
  "workbench.browser.enableChatTools": false,
  // Open in external browser
  "workbench.browser.openLocalhostLinks": false,

  // Disable AI
  "chat.disableAIFeatures": true,
  "chat.agent.enabled": false,

  // Disable git
  "git.enabled": false,

  // Php Inteli
  // "LaravelExtraIntellisense.phpCommand": "C:/php/php.exe -r \"{code}\"",
  "php.validate.executablePath": "C:/php/php.exe",
  "intelephense.files.associations": ["*.php"],

  // Facades error
  "intelephense.diagnostics.undefinedTypes": false,
  "intelephense.diagnostics.undefinedMethods": false,
  "intelephense.environment.phpVersion": "8.4.0",

  // Php braces in new line
  "intelephense.format.enable": true,
  "intelephense.format.braces": "per",

  // Php indexing
  "intelephense.environment.includePaths": ["vendor/**", "modules/**"],
  "intelephense.files.exclude": [
    "**/.git/**",
    "**/.svn/**",
    "**/.hg/**",
    "**/CVS/**",
    "**/.DS_Store/**",
    "**/node_modules/**",
    "**/bower_components/**"
  ],

  // Laravel php
  // "laravel.phpCommand": "C:/php/php.exe",

  // OpenFolder dialog window
  // "files.simpleDialog.enable": true,

  // Window zoom/scale
  "window.zoomLevel": 0,
  "explorer.confirmDragAndDrop": false,
  "files.trimTrailingWhitespace": true,

  // Workbench style
  "workbench.colorTheme": "Everforest Pro Dark Vibrant",
  "workbench.iconTheme": "material-icon-theme",
  "workbench.sideBar.location": "right",
  "workbench.startupEditor": "none",
  "workbench.tree.indent": 20,
  "workbench.tree.renderIndentGuides": "always",
  "workbench.colorCustomizations": {
    "tree.inactiveIndentGuidesStroke": "#4e5950",
    "tree.indentGuidesStroke": "#685f5f"
  },

  // Style font
  "editor.fontSize": 16,
  "editor.fontWeight": "500",
  "editor.fontFamily": "'Google Sans Code','Fira Code','Source Code Pro','JetBrains Mono',Consolas,monospace",
  "editor.fontLigatures": true, // Enables font ligatures  => !=
  "editor.lineHeight": 1.5, // Use 0 to compute the lineHeight from the fontSize.
  "editor.letterSpacing": 0.5,
  "editor.wordWrap": "off",
  "editor.formatOnType": true,
  // Style tabs
  "editor.tabSize": 4,
  "editor.insertSpaces": true, // Use spaces no tabs
  "editor.detectIndentation": true,
  // Formatter
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  // Line style
  "editor.minimap.scale": 1,
  "editor.guides.bracketPairs": true,
  "editor.mouseWheelZoom": true,
  "editor.minimap.showSlider": "always",
  "editor.cursorBlinking": "phase",
  "editor.cursorStyle": "line",
  "editor.quickSuggestions": {
    "other": "on",
    "comments": "on",
    "strings": "on"
  },

  // Terminal
  "terminal.integrated.fontFamily": "'VT323','JetBrains Mono','Fira Code',Consolas,monospace",
  "terminal.integrated.fontSize": 20,
  "terminal.integrated.lineHeight": 1.1,
  "terminal.integrated.letterSpacing": 1,

  // Inline params
  "inline-parameters.showPhpDollar": false,
  "inline-parameters.fontSize": "0.75em",
  "inline-parameters.fontWeight": "300",
  "inline-parameters.fontStyle": "normal",
  "inline-parameters.borderRadius": "0em",
  "inline-parameters.hideSingleParameters": false,

  // Prettier settings @ext:esbenp.prettier-vscode
  "prettier.useEditorConfig": true, // Use .editorconfig
  "prettier.singleQuote": true,
  "prettier.jsxSingleQuote": true,
  "prettier.semi": false, // Remove semicolon
  "prettier.useTabs": false, // Change spaces to tabs
  "prettier.bracketSameLine": false, // Dont break > tag end

  // Line length
  "prettier.printWidth": 80, // Dont break line
  "editor.wordWrapColumn": 80, // Dont break line
  "html.format.wrapLineLength": 80, // Dont break line
  "html.format.wrapAttributes": "aligned-multiple",
  "html.suggest.html5": true,

  // Laravel Blade Snippets formatter @ext:onecentlin.laravel-blade
  "blade.format.enable": true,

  // Files
  "files.associations": {
    "*.env": "properties",
    "*.env.*": "properties",
    "*.code-snippets": "json", // Dont format on save
    ".htaccess": "shellscript"
  },

  // Semicolon
  // "javascript.format.semicolons": "remove",

  // Format files
  "[markdown]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "editor.unicodeHighlight.ambiguousCharacters": false,
    "editor.unicodeHighlight.invisibleCharacters": false,
    "editor.wordWrap": "off",
    "editor.tabSize": 4,
    "editor.insertSpaces": true, // Change spaces to tabs
    "editor.formatOnSave": true,
    "editor.formatOnPaste": true
  },
  "[javascript]": {
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[vue]": {
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "prettier.semi": false
  },
  "[css]": {
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[ts]": {
    "editor.formatOnSave": false,
    "editor.wordWrapColumn": 1000,
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[php]": {
    // "editor.defaultFormatter": "DEVSENSE.phptools-vscode",
    // "editor.defaultFormatter": "bmewburn.vscode-intelephense-client",
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "editor.tabSize": 4,
    "editor.insertSpaces": false, // Change spaces to tabs
    "editor.formatOnSave": true,
    "editor.wordWrapColumn": 1000
  },
  "[blade]": {
    "editor.tabSize": 4,
    "editor.insertSpaces": false, // Change spaces to tabs
    "editor.formatOnSave": false, // Don't format email errors
    "editor.defaultFormatter": "onecentlin.laravel-blade",
    "editor.autoClosingBrackets": "always"
  },
  "[html]": {
    "editor.defaultFormatter": "vscode.html-language-features"
  },
  "[xml]": {
    "editor.defaultFormatter": "DotJoshJohnson.xml"
  },
  "[json]": {
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "vscode.json-language-features"
  },

  // Markdown
  "editor.codeActionsOnSave": {
    "source.fixAll.markdownlint": "explicit"
  },

  // Docs
  "php.docblock.classSnippet": {
    "@author": "Marcys",
    "@copyright": "(c) $CURRENT_YEAR"
  },
  "php.docblock.functionSnippet": {
    "@author": "Marcys",
    "@throws": true
  },
  "php.docblock.propertySnippet": {
    "@author": "${name:John}"
  },
  // Spellcheck
  "cSpell.userWords": ["Marcys"],
  "cSpell.words": ["uncaptured"],

  // Corrupt SynthWawe 80 Theme
  // "synthwave84.disableGlow": false,
  // "synthwave84.brightness": 0.45,

  // TODO Tree (Cool)
  "todo-tree.general.tags": [
    "BUG",
    "HACK",
    "FIXME",
    "TODO",
    "XXX",
    "[ ]",
    "[x]"
  ],
  "todo-tree.highlights.defaultHighlight": {
    "icon": "alert",
    "type": "tag-and-comment",
    "iconColour": "#ff2233",
    "background": "#ff2233",
    "foreground": "#fff",
    "borderRadius": "0",
    "fontWeigh": "700",
    "gutterIcon": true,
    "opacity": 100
  },
  "todo-tree.highlights.customHighlight": {
    "TODO": {
      "icon": "shield-check",
      "type": "tag-and-comment",
      "iconColour": "#FFBD2A",
      "background": "#FFBD2A",
      "foreground": "#FFF",
      "borderRadius": "0",
      "fontWeigh": "700",
      "gutterIcon": true,
      "opacity": 100
    },
    "FIXME": {
      "icon": "bell",
      "type": "tag-and-comment",
      "iconColour": "#55cc55",
      "background": "#55cc55",
      "foreground": "#fff",
      "borderRadius": "0",
      "fontWeigh": "700",
      "gutterIcon": true,
      "opacity": 100
    }
  },
  // TODO Highlight
  "todohighlight.defaultStyle": {
    "color": "#fff",
    "backgroundColor": "#FFBD2A",
    "cursor": "pointer"
    //other styling properties goes here ...
  },
  "todohighlight.keywords": [
    "BUG:",
    "DEBUG:",
    "REVIEW:",
    "TODO:",
    "XXX",
    "[ ]",
    "[x]",
    "FIXME:",
    {
      "text": "FIXME:",
      "color": "#fff",
      "backgroundColor": "#55cc55",
      "cursor": "pointer"
    },
    {
      "text": "HACK:",
      "color": "#fff",
      "backgroundColor": "#55cc55",
      "cursor": "pointer"
    }
  ]
}
```

## .editorconfig

```sh
root = true

[*]
charset = utf-8
end_of_line = lf
indent_size = 4
indent_style = space
insert_final_newline = true
trim_trailing_whitespace = true
max_line_length = 100

[*.md]
indent_size = 4
trim_trailing_whitespace = false

[*.{yml,yaml}]
indent_size = 2

[{compose,docker-compose}.{yml,yaml}]
indent_size = 4

# Laravel style guide
[*.php]
indent_size = 4
indent_style = tab

[*.blade.php]
indent_size = 4
indent_style = tab

[*.{xml,html,json}]
indent_size = 4
indent_style = tab

[*.{css,js,ts,vue}]
indent_size = 4
indent_style = tab
insert_final_newline = false
quote_type = single
```

## .prettier

```json
{
  "printWidth": 100,
  "semi": false,
  "singleQuote": true
}
```

## .markdownlint

```json
{
  "MD007": {
    "indent": 4
  },
  "no-hard-tabs": false
}
```

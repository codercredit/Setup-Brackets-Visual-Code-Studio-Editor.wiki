# Welcome to the Setup-Brackets-Visual-Code-Studio-Editor wiki!
## ## Visual Code Studio
**Theme install**
[Atom One Dark](https://marketplace.visualstudio.com/itemdetails?itemName=akamud.vscode-theme-onedark)

### > _**Theme install process**_

![How to install theme on visual code studio](https://i.ibb.co/n0m1pbZ/1.png)

### > _**Custom users settings**_

{
    "workbench.statusBar.visible": true,

    "explorer.openEditors.visible": 0,

    "editor.snippetSuggestions": "top",

    "workbench.sideBar.location": "left",

    "files.trimTrailingWhitespace": true,

    "editor.fontWeight": "400",

    "editor.cursorStyle": "line",

    "git.ignoreMissingGitWarning": true,

    "editor.wordWrap": "on",

    "explorer.confirmDragAndDrop": false,

   "window.zoomLevel": 0,

   "workbench.startupEditor": "newUntitledFile",

   "workbench.iconTheme": "material-icon-theme",

   "editor.multiCursorModifier": "ctrlCmd",

   "editor.formatOnPaste": true,

   "workbench.activityBar.visible": false,

   "editor.fontSize": 18,

   "editor.minimap.enabled": false,

   "liveServer.settings.donotShowInfoMsg": true,

   "liveServer.settings.donotVerifyTags": true,

   "files.autoSave": "off",

"editor.autoIndent": true,

"cSpell.language": "en,en-GB,en-US",

"cSpell.userWords": [

    "Gmail",

    "insta",

    "keyframes",

    "transparrent"

],

"workbench.colorTheme": "Atom One Dark",

}



{
  // editor
  "editor.fontSize": 20,
  "editor.fontFamily": "Fira Code, Operator Mono",
  "editor.fontLigatures": true,
  "editor.wordWrap": "on",
  "editor.minimap.enabled": false,
  "editor.tokenColorCustomizations": {
    "textMateRules": [
      {
        "scope": "comment",
        "settings": {
          "fontStyle": "italic"
        }
      }
    ]
  },
  // cursor
  "editor.cursorSmoothCaretAnimation": true,
  "editor.cursorBlinking": "expand",
  // config related to code formatting
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "[javascript]": {
    "editor.formatOnSave": true
  },
  "[javascriptreact]": {
    "editor.formatOnSave": true
  },
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true,
    "source.fixAll.tslint": true,
    "source.organizeImports": true
  },
  "eslint.alwaysShowStatus": true,
  //terminal
  "terminal.integrated.fontSize": 16,
  "terminal.integrated.fontWeight": "normal",
  "terminal.integrated.fontFamily": "Fira Code, Operator Mono",
  "workbench.colorTheme": "Learn with Sumit Theme",
  "workbench.iconTheme": "vscode-icons",
  // terminal customization
  "workbench.colorCustomizations": {
    "terminal.background": "#1D2021",
    "terminal.foreground": "#A89984",
    "terminalCursor.background": "#A89984",
    "terminalCursor.foreground": "#A89984",
    "terminal.ansiBlack": "#1D2021",
    "terminal.ansiBlue": "#0D6678",
    "terminal.ansiBrightBlack": "#665C54",
    "terminal.ansiBrightBlue": "#0D6678",
    "terminal.ansiBrightCyan": "#8BA59B",
    "terminal.ansiBrightGreen": "#95C085",
    "terminal.ansiBrightMagenta": "#8F4673",
    "terminal.ansiBrightRed": "#FB543F",
    "terminal.ansiBrightWhite": "#FDF4C1",
    "terminal.ansiBrightYellow": "#FAC03B",
    "terminal.ansiCyan": "#8BA59B",
    "terminal.ansiGreen": "#95C085",
    "terminal.ansiMagenta": "#8F4673",
    "terminal.ansiRed": "#FB543F",
    "terminal.ansiWhite": "#A89984",
    "terminal.ansiYellow": "#FAC03B"
  },
  "emmet.includeLanguages": {
    "javascript": "javascriptreact"
  },
  "emmet.extensionsPath": [
    ""
  ]
}





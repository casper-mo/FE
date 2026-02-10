# VS Code Optimization

## Essential Extensions

### Must-Have Extensions

| Extension                     | Purpose                                  |
| ----------------------------- | ---------------------------------------- |
| **ESLint**                    | Inline linting errors                    |
| **Prettier**                  | Code formatting                          |
| **Tailwind CSS IntelliSense** | Tailwind class autocomplete + hover info |
| **GitLens**                   | Git blame, history, and authorship       |
| **Error Lens**                | Inline error/warning display             |
| **TypeScript Importer**       | Auto-import suggestions                  |
| **Auto Rename Tag**           | Sync rename HTML/JSX open+close tags     |
| **Pretty TypeScript Errors**  | Readable TypeScript error messages       |

### Productivity Extensions

| Extension           | Purpose                             |
| ------------------- | ----------------------------------- |
| **GitHub Copilot**  | AI code completion                  |
| **Thunder Client**  | API testing (like Postman)          |
| **Import Cost**     | Show package size on import         |
| **Todo Tree**       | Track TODO/FIXME comments           |
| **Better Comments** | Color-coded comment annotations     |
| **Bookmarks**       | Bookmark and jump to code locations |

> [!tip] Extension Performance
> Too many extensions slow VS Code. Periodically review installed extensions and disable ones you don't use. Use `@installed` in the extensions panel to audit.

---

## Workspace Settings

### `.vscode/settings.json`

```json
{
  // ── Editor ─────────────────────────────────
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit",
    "source.organizeImports": "never"
  },
  "editor.tabSize": 2,
  "editor.wordWrap": "on",
  "editor.bracketPairColorization.enabled": true,
  "editor.guides.bracketPairs": true,
  "editor.linkedEditing": true,
  "editor.inlineSuggest.enabled": true,
  "editor.stickyScroll.enabled": true,

  // ── TypeScript ─────────────────────────────
  "typescript.preferences.importModuleSpecifier": "non-relative",
  "typescript.suggest.autoImports": true,
  "typescript.updateImportsOnFileMove.enabled": "always",
  "typescript.tsdk": "node_modules/typescript/lib",

  // ── Files ──────────────────────────────────
  "files.autoSave": "onFocusChange",
  "files.exclude": {
    "**/.git": true,
    "**/node_modules": true,
    "**/.next": true,
    "**/dist": true,
    "**/coverage": true
  },
  "files.associations": {
    "*.css": "tailwindcss"
  },

  // ── Search ─────────────────────────────────
  "search.exclude": {
    "**/node_modules": true,
    "**/.next": true,
    "**/dist": true,
    "**/coverage": true,
    "pnpm-lock.yaml": true
  },

  // ── Tailwind CSS ───────────────────────────
  "tailwindCSS.experimental.classRegex": [
    ["cva\\(([^)]*)\\)", "[\"'`]([^\"'`]*).*?[\"'`]"],
    ["cn\\(([^)]*)\\)", "[\"'`]([^\"'`]*).*?[\"'`]"],
    ["clsx\\(([^)]*)\\)", "[\"'`]([^\"'`]*).*?[\"'`]"]
  ],

  // ── ESLint ─────────────────────────────────
  "eslint.useFlatConfig": true,
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact"
  ],

  // ── Emmet ──────────────────────────────────
  "emmet.includeLanguages": {
    "javascript": "javascriptreact",
    "typescript": "typescriptreact"
  },

  // ── Terminal ───────────────────────────────
  "terminal.integrated.defaultProfile.windows": "Git Bash",
  "terminal.integrated.fontSize": 14
}
```

---

## Recommended Extensions File

Share extension recommendations with your team.

### `.vscode/extensions.json`

```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss",
    "eamodio.gitlens",
    "usernamehw.errorlens",
    "christian-kohler.path-intellisense",
    "wayou.vscode-todo-highlight",
    "streetsidesoftware.code-spell-checker",
    "yoavbls.pretty-ts-errors",
    "pflannery.vscode-versionlens"
  ],
  "unwantedRecommendations": ["hookyqr.beautify"]
}
```

> [!tip] Team Onboarding
> When a team member opens the workspace, VS Code prompts them to install recommended extensions. This ensures consistent tooling across the team.

---

## Snippets

### `.vscode/project.code-snippets`

```json
{
  "React Functional Component": {
    "prefix": "rfc",
    "scope": "typescriptreact",
    "body": [
      "interface ${1:${TM_FILENAME_BASE}}Props {",
      "  $2",
      "}",
      "",
      "export function ${1:${TM_FILENAME_BASE}}({ $3 }: ${1:${TM_FILENAME_BASE}}Props) {",
      "  return (",
      "    <div>",
      "      $0",
      "    </div>",
      "  );",
      "}"
    ],
    "description": "React FC with TypeScript props"
  },
  "useState Hook": {
    "prefix": "us",
    "scope": "typescriptreact,typescript",
    "body": [
      "const [${1:state}, set${1/(.*)/${1:/capitalize}/}] = useState<${2:string}>($3);"
    ],
    "description": "useState hook"
  },
  "useEffect Hook": {
    "prefix": "ue",
    "scope": "typescriptreact,typescript",
    "body": [
      "useEffect(() => {",
      "  $1",
      "  return () => {",
      "    $2",
      "  };",
      "}, [$3]);"
    ],
    "description": "useEffect hook"
  },
  "Console Log": {
    "prefix": "cl",
    "body": ["console.log('${1:label}:', $2);"],
    "description": "Console log with label"
  },
  "Try Catch": {
    "prefix": "tc",
    "body": [
      "try {",
      "  $1",
      "} catch (error) {",
      "  console.error(error);",
      "  $2",
      "}"
    ],
    "description": "Try-catch block"
  }
}
```

---

## Keybindings

### Useful Custom Keybindings

```json
// keybindings.json
[
  {
    "key": "ctrl+shift+d",
    "command": "editor.action.copyLinesDownAction"
  },
  {
    "key": "alt+shift+up",
    "command": "editor.action.moveLinesUpAction"
  },
  {
    "key": "ctrl+shift+/",
    "command": "editor.action.blockComment"
  }
]
```

### Essential Built-in Shortcuts

| Shortcut         | Action                 |
| ---------------- | ---------------------- |
| `Ctrl+P`         | Quick file open        |
| `Ctrl+Shift+P`   | Command palette        |
| `Ctrl+Shift+F`   | Search across files    |
| `Ctrl+D`         | Select next occurrence |
| `Ctrl+Shift+L`   | Select all occurrences |
| `Alt+Click`      | Multi-cursor           |
| `Ctrl+\`         | Split editor           |
| `Ctrl+B`         | Toggle sidebar         |
| `Ctrl+``         | Toggle terminal        |
| `F12`            | Go to definition       |
| `Ctrl+Shift+F12` | Peek references        |
| `F2`             | Rename symbol          |

---

## Multi-Root Workspaces

Work with multiple projects in one window.

```json
// my-project.code-workspace
{
  "folders": [
    { "path": "./apps/web", "name": "Web App" },
    { "path": "./apps/api", "name": "API Server" },
    { "path": "./packages/ui", "name": "UI Library" },
    { "path": "./packages/utils", "name": "Utilities" }
  ],
  "settings": {
    "editor.formatOnSave": true,
    "files.exclude": {
      "**/node_modules": true,
      "**/.next": true
    }
  }
}
```

---

## Performance Tips

```json
{
  // Disable features you don't use
  "editor.minimap.enabled": false,
  "editor.renderWhitespace": "selection",
  "breadcrumbs.enabled": false,

  // Limit file watching
  "files.watcherExclude": {
    "**/node_modules/**": true,
    "**/.next/**": true,
    "**/dist/**": true
  },

  // Reduce auto-save frequency
  "files.autoSaveDelay": 1000
}
```

> [!warning] Large Workspaces
> If VS Code is slow, check `Help → Process Explorer` to find extensions using high CPU/memory. Consider disabling them or switching to workspace-scoped activation.

---

## Key Takeaways

- Commit `.vscode/settings.json` and `.vscode/extensions.json` to the repo
- Use `formatOnSave` + `codeActionsOnSave` for automatic formatting and linting
- Create project-specific snippets to boost team productivity
- Use `files.exclude` and `search.exclude` to reduce noise
- Configure Tailwind CSS IntelliSense for `cn()`, `clsx()`, `cva()` patterns
- Multi-root workspaces help organize monorepos in VS Code

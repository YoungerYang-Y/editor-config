# Editor Config

通用 VS Code / Cursor 编辑器配置，适用于多语言开发场景。

## 包含内容

```
.vscode/
├── settings.json      # 编辑器配置
└── extensions.json    # 推荐扩展列表
```

## 配置概览

### settings.json

| 分类 | 说明 |
|------|------|
| **字体与排版** | JetBrains Mono 字体、连字、1.6 倍行高 |
| **缩进** | 默认 2 空格（Python/Java/Go 自动切换为 4） |
| **显示** | 括号对着色/引导线、粘性滚动、标尺线 80/120 |
| **保存** | 自动格式化、fixAll、organizeImports |
| **文件卫生** | 去尾部空格、确保末尾换行、统一 LF 换行符 |
| **性能** | 文件监视排除、搜索排除（node_modules/dist/build 等） |
| **终端** | 13px 字体、10000 行回滚 |
| **语言专属** | Markdown 保留尾部空格、Go 使用 Tab 缩进 |

### extensions.json

推荐的通用扩展：

- **代码质量** — ESLint、Prettier、EditorConfig、Code Spell Checker、Error Lens
- **Git** — Git Graph、GitLens
- **前端** — Volar (Vue)、Tailwind CSS IntelliSense
- **Java** — Java Extension Pack
- **国际化** — i18n Ally
- **视觉** — File Icons
- **远程** — Remote SSH

## 使用方式

将 `.vscode/` 目录复制到目标项目根目录即可。团队协作时提交到版本控制，确保配置一致性。

```bash
cp -r .vscode/ /path/to/your-project/
```

## 自定义

- **语言专属缩进**：在 `settings.json` 底部的 `[language]` 块中修改
- **增减扩展**：在 `extensions.json` 的 `recommendations` 数组中增删
- **格式化工具**：如使用 Prettier，可添加 `"editor.defaultFormatter": "esbenp.prettier-vscode"`

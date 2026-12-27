# qi-skills

[奇语（Qi）](https://github.com/qilang-project/qi)的 AI 编程助手技能。

| 技能 | 用途 |
|---|---|
| [`qi-lang`](skills/qi-lang/SKILL.md) | 语言与标准库 |
| [`qi-web`](skills/qi-web/SKILL.md) | Web 框架 |
| [`qi-cli`](skills/qi-cli/SKILL.md) | 命令行框架 |
| [`qi-harness`](skills/qi-harness/SKILL.md) | LLM Agent 框架 |
| [`qi-kv`](skills/qi-kv/SKILL.md) | 键值存储 |
| [`qi-graph`](skills/qi-graph/SKILL.md) | 图数据库 |
| [`qi-release`](skills/qi-release/SKILL.md) | 发布奇语包 |

## 安装

Claude Code：

```
/plugin marketplace add qilang-project/qi-skills
/plugin install qilang@qilang
```

Codex 与其他工具：

```bash
git clone https://github.com/qilang-project/qi-skills.git && ./qi-skills/skills/install.sh
```

更新：`git pull`

## License

[MITNC-1.0](LICENSE)

# swipe-approval · 滑动审批与按钮回复

让 Muse 的主人做决定时只点、只滑，不打字——两个提高决策效率的形态装在一个 skill 里：

- **滑动卡片（批量决定）**：2 个以上东西要定去留时，做成一叠卡片，右滑保留 / 通过、左滑删除 / 拒绝，卡片里能写备注，滑完 Muse 自动检测、自动执行。
- **按钮回复（单个决定 / 需要回复）**：只有 1 个决定，或任何需要主人确认、选择、表态的场合，Muse 建可点的按钮，主人点一下就算回复，不用打字。只有按钮装不下的内容（名字、验证码、自由陈述等）才请主人打字。

A skill that keeps the owner's decisions tap-and-swipe only: swipe cards for batch keep/delete approvals, and tappable reply buttons for single confirmations and choices — no typing required unless the answer cannot fit a button.

## 文件结构

```
swipe-approval/
├── SKILL.md                        # 正文：分流标准、按钮回复规矩、滑动审批流程与卡片样式
└── references/
    └── swipe-card-template.html    # 滑动卡片模板，生成卡片时原样使用、只换数据
```

## 怎么用

把整个 `swipe-approval` 文件夹放进你的 AI 的 skills 目录，然后正常下任务即可：东西一多它会自动出滑动卡片，需要你拍板一件小事时它会给按钮让你点。

## License

MIT

# Skills-Hub

一个AI Agent技能仓库，提供各种实用技能，帮助AI助手更好地完成特定任务。

## 现有技能

| 技能 | 简介 | 详情 |
|---|---|---|
| trending-search | 聚合多平台热搜、热榜、热门话题和数据 | [skills/trending-search/SKILL.md](skills/trending-search/SKILL.md) |

## 技能安装

- 方式一：前往 https://skills.sh/?q=trending-search
- 方式二：添加具体技能：`npx skills add https://gitee.com/sanggao618/skills-hub --skill trending-search`
- 方式三：添加技能仓库：`npx skills add https://gitee.com/sanggao618/skills-hub`
- 方式四：手动下载技能文件夹，复制文件到自己的技能目录skills中

## 技能目录结构

每个技能应遵循以下结构：
```
skills/
└── skill-name/
    ├── SKILL.md          # 技能说明和使用指南
    ├── scripts/          # 脚本文件
    └── references/       # 参考资料
```

## 添加新技能

1. 在`skills/`目录下创建新文件夹
2. 编写`SKILL.md`文档
3. 添加必要的脚本和资料
4. 在README中更新技能列表

## SKILL.md 模板

每个技能应包含：
- 技能名称和描述
- 使用指引（步骤说明）
- 命令行使用样例
- 参数说明
- 注意事项

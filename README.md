# Bead Pattern Web Builder Skill

这是一个可分享给其他 AI 使用的 Skill，用来创建或改造“图片转 MARD 221 色拼豆图纸”网页。

## 包含内容

- `SKILL.md`：AI 触发条件和核心工作流
- `references/product-spec.md`：产品规格、色卡分组、底板和质量边界
- `references/prompt-templates.md`：创建、修复、扩展和验收提示词
- `references/qa-checklist.md`：功能、视觉、导出验收清单
- `agents/openai.yaml`：Skill 列表中的显示信息

## 使用方法

将整个 `bead-pattern-web-builder` 文件夹上传到 GitHub。使用者下载后，把该文件夹放入自己 AI 工具支持的 Skills 目录，或在支持上传 Skill 的界面中上传 `SKILL.md` 和 `references` 文件。

然后可以直接输入：

> 请使用 bead-pattern-web-builder 创建一个属于我的拼豆图纸转换网页，先使用默认主导色 + 24 色扁平化，并支持多板、镜像、每格色号、底部用量清单和 4K PNG 导出。

如果对方有自己的 MARD 色卡，应把色卡文件一起提供，并要求 AI 以该色卡为唯一编号和色值来源。

## 重要说明

这个 Skill 提供的是可复用的产品和工程方法，不会把当前项目的个人图片或本地素材上传出去。95%+ 是测试目标，不是对所有照片的保证。

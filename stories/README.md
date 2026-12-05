# 她的平行人生｜故事交付库

本目录供产品开发团队接入故事资源，与 `.agents/skills/` 下的创作 Skill 和审美参考库独立。以下均为 RC（发布候选），不代表正式验收。

| 故事 | 处境分类 | 交付状态 |
|---|---|---|
| [半径](radius/Story.md) | 独立生活与经济选择 | [互动规格](radius/Interaction-Spec.md)；V2.6 交付候选，独立 QA 待补 |
| [万物生长](all-things-grow/Story.md) | 社会期待与自我认同 | V1.0 RC；[互动规格](all-things-grow/Interaction-Spec.md) · [QA](all-things-grow/QA-Review.md) |
| [隔着一个太平洋](across-the-pacific/Story.md) | 家庭责任与个人边界 | RC；[互动规格](across-the-pacific/Interaction-Spec.md) · [QA](across-the-pacific/QA-Review.md) |

## 文件用途

- Story.md：玩家正文及条件剧情；解析标识不展示给玩家。
- Interaction-Spec.md：节点、选项、条件、状态及开发逻辑。
- QA-Review.md：审查范围、问题及待验证事项（如有）。

## 接入注意

万物生长与隔着一个太平洋的导出正文为压缩整理候选稿，需与作者认可的完整文学正文核对。所有故事均需适配实际引擎，验证条件分支、状态与碎片机制、结局及真人游玩时长。此目录不包含运行时代码，也不表示测试通过。

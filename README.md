# 星露同行 / Stardewmate

使用自备 API，与随包的十二位 NPC 自然聊天、互通信件，邀请他们一起同行、钓鱼、帮忙农活，还能使用 NPC 背包和面对面转账，让山谷生活多一份陪伴。

![星露同行功能介绍](assets/stardewmate-intro.png)

## 下载与安装

**[下载正式版 v1.1.10](https://github.com/yesbabeiwill/Stardewmate/releases/download/v1.1.10/Stardewmate-1.1.10.zip)** · [查看最新发布](https://github.com/yesbabeiwill/Stardewmate/releases/latest)

1. 适用于 **Windows PC、星露谷物语 1.6 单人游戏**，先安装 **[SMAPI 4.5.2 或更新版本](https://www.nexusmods.com/stardewvalley/mods/2400)**。
2. 退出游戏，将下载包内的 `Stardewmate` 文件夹放入游戏的 `Mods` 目录。
3. 通过 SMAPI 启动游戏，进入单人存档后按 **F8**，填写自己的 OpenAI 兼容 API 地址、API Key 和模型 ID，点击“保存并使用自定义 API”。
4. 与支持的村民互动，开始聊天或从功能菜单体验同行等玩法。

更新时退出游戏后覆盖程序文件，保留自己的 `config.json`、`data` 及其他个人数据文件夹。Generic Mod Config Menu 是可选依赖，不安装也能使用 F8 设置。

## 支持的村民

阿比盖尔、亚历克斯、艾利欧特、艾米丽、海莉、哈维、莉亚、玛鲁、潘妮、山姆、塞巴斯蒂安和谢恩。

## 使用说明

界面主要为简体中文。本页介绍自备 API 的本体玩法。下载包不附带模型调用额度；所选 API 服务可能按其规则收费。

生成回复时，所需的对话和游戏场景信息会发送至你设置的 API 服务，聊天记录保存在本机。请使用自己信任的服务，勿在聊天中填写隐私或密钥。NPC 回复由模型动态生成，表现取决于所选模型。

本仓库用于发布成品、说明和宣传素材。下载请选 Releases 中的 `Stardewmate-版本号.zip`；GitHub 自动生成的 “Source code” 下载项只是本发行仓库的文档和图片，不是可安装的 Mod。

## 反馈与署名

遇到问题可在 [Issues](https://github.com/yesbabeiwill/Stardewmate/issues) 提供版本号、复现步骤和已遮去私人信息的截图。请勿公开 API Key、账号凭证或完整个人聊天记录。

作者：**电子羊 / ElectricSheep**。Stardew Valley 及原生图像、字体归 ConcernedApe 所有；宣传图使用原生素材排版，是功能示意。NAudio 由 Mark Heath 等贡献者开发，下载包内保留其 MIT 许可。代码开发与页面文字使用了 AI 工具，NPC 对话由玩家选择的模型生成。

关于作者作品和第三方组件的使用权限，见 [版权说明](COPYRIGHT.md)。

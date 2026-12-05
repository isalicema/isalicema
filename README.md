# Alice Ma · machiwhale studio

Hi 我是马多灵（Alice），machiwhale studio 主理人，长期探索 **AI 时代的人机协作与人机交互**。
一边为创新团队做议题策展、活动与社区设计、品牌与产品叙事；一边和 Agent 一起完成自己真实的产品与任务。

这里存放的，是后者里**开源的 coding 部分**。

🌐 完整的服务、案例、文章、播客与产品：**[machiwhale.com](https://machiwhale.com)**
📬 hi@machiwhale.com

*Exploring human–AI collaboration and interaction, in practice. This is where the open-source code from that practice lives. More at [machiwhale.com](https://machiwhale.com).*

---

## 我在这些问题上做实验

### 什么才是 Agent 合适的物理载体？人怎么更顺手地和 Agent 协作？
这些是新硬件的人机交互实验。软件和功能都是自己从头设计的，我关心的不是 Vibe Coding 让 AI 写代码，而是**这个产品该怎么体现 AI 的存在**。
- [**m5-faces-core-s3**](https://github.com/isalicema/m5-faces-core-s3) — 键盘版 iPod：Mac 音乐遥控器、网络收音机、StackChan 互动小伙伴
- [**m5stick-ticktick-focus**](https://github.com/isalicema/m5stick-ticktick-focus) — 通过 Wi-Fi 控制 Mac 的小型物理控制器，管理专注与语音输入
- [**m5-stopwatch-dashboard**](https://github.com/isalicema/m5-stopwatch-dashboard) — 一块表，三个程序：桌面 Dashboard（把 Codex / Claude 用量、TickTick 专注、Obsidian 摇骰子和 AI 热点放到桌边的一块小屏上）、秒表和倒计时（Dashboard 的部分底层借鉴自 Googler0825 的开源项目）

### 人机协作里，机器能帮人做、却始终替代不了人的部分是什么？
- **编译意图**：通过对答和访谈，把模糊的想法拆成机器可以做的事 → [**Elicitation-Skill**](https://github.com/isalicema/Elicitation-Skill)
- **回应未说清的话**：理解你在说什么，配合机器想象的声音与画面，回你一份像礼物一样的作品 → [**词不达意**](https://words.machiwhale.com/)（可在线体验，暂不开源）
- **感受与纪念、审美与分享**：把一次旅行的照片，转译、策展并布置成一座可以真正走进去闲逛的个人美术馆 → [**我的美术馆（My Museum）**](https://museum.machiwhale.com)（可在线体验，暂不开源）

### 自己搭的脚手架，会不会反而限制模型的智能？
工作流和 Skill 越积越多，模型一升级，才发现有些脚手架在拖后腿。要给机器的工作也减负、解耦：哪些交给模型，哪些固化成脚本、交给 runtime 跑。
- [**skill-doctor**](https://github.com/isalicema/skill-doctor) — 给 Skill 做体检，评审 Agent 工作流架构

### 多 Agent 协作时，消耗怎么被看见？
- [**api-usage-board**](https://github.com/isalicema/api-usage-board) — 多 AI 用量监控看板：配额、预警、Token 分布、订阅 ROI

### 怎么向走在最前面的人借智慧？
全球的创始人、研究者，正用自己的时间、精力、金钱和知识，在模型侧、产业侧、应用侧做一线探索。他们的一手访谈里，有最值得挖的判断和洞察。
- [**ai-founder-signals**](https://github.com/isalicema/ai-founder-signals) — AI 创始人一手访谈探测器，每天扫描多个全球信源

### 面对生活中真实具体的遗憾，能否借助 Agent 做出解决问题的工具？
- [**看展备忘录（Gallery Memo）**](https://github.com/isalicema/gallery-memo) — 把看展拍下的几百张照片还原成一件件作品：拉直画作、本地识读展签、整理成私人图录。机器给归组建议，人来确认
- [**pixel-sphere-revival**](https://github.com/isalicema/pixel-sphere-revival) — 把 Pixel 相机不再提供的 360° 全景球拍摄，做成一款打开就能拍的单用途相机（只发布补丁，不发布 APK）

---

每个项目背后的来龙去脉，在 [machiwhale.com/products](https://machiwhale.com/products)。

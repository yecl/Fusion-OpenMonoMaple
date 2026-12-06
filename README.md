<h1 align="center">OpenMono Maple</h1>
<h3 align="center">- OpenMono + Maple Mono -</h3>
</br>

## 自我介绍
**OpenMono Maple**: 一只基于 **Github Workflows (Bash)** 的 [OpenMono](https://github.com/anomalyco/openmono) + [Maple Mono](https://github.com/subframe7536/maple-font) 合成字体，合成流程照搬 [JetBrains Maple Mono](https://github.com/SpaceTimee/Fusion-JetBrainsMapleMono)

* 适用平台: Any

## 字形特征
* 完美融合，Maple Mono 补充 OpenMono 中日字形空缺，西文、符号、连字和 cv01 - cv04 全部保留 OpenMono 原样
* 高可读性，等宽无衬线，中英文 2:1 宽完美对齐
* 丰富字重，Thin - Black 9 个字重 × 正斜体共 18 个样式，智能连字，Nerd Font，Hints 原生支持
* 实时更新，构建合成优化发布全流程自动化

![Font Showcase](showcase.png)

## 下载地址
1. **Github (latest): [https://github.com/yecl/Fusion-OpenMonoMaple/releases/latest](https://github.com/yecl/Fusion-OpenMonoMaple/releases/latest)**
2. Github (preview): [https://github.com/yecl/Fusion-OpenMonoMaple/releases/tag/pre](https://github.com/yecl/Fusion-OpenMonoMaple/releases/tag/pre)

## 下载哪个
发布文件按 **OpenMonoMaple-[NF/XX]-[NR/XX]-[NL/XX]-[HT/XX].zip** 的格式命名:

1. XX: 占位符，表示该字体没有增加这一特性
2. NF: Nerd Font，为部分开发工具、命令行终端、代码编辑器等提供图标支持 (会导致字体文件体积略微增大)
3. NR: CN Narrow，缩小中日字体间距 (会导致 中英文 / 日英文 不再 2:1 宽完美对齐)
4. NL: No Ligatures，禁用连字
5. HT: Hinted，使字体在低分辨率屏幕上 (<=1080P) 的渲染更加均匀 (可能会导致字体在高分辨率屏幕上的渲染略微模糊)

> 如果依然不清楚如何选择请下载 **OpenMonoMaple-XX-XX-XX-XX.zip**

## 注意事项
1. 如果在 Visual Studio 中使用本字体，请务必在 `设置 -> 文本编辑器 -> 高级` 中将 `文本格式设置方法` 设置为 `理想`，否则可能导致字体渲染不均匀
2. 如果需要在 VS Code 中启用连字，请在 `settings.json` 中添加以下配置 `"editor.fontLigatures": true`，反之删除
3. 只合成 OpenMono 的 Normal 宽度：Condensed 系列字格不是 600，中文无法 2:1 对齐
4. Maple Mono 最粗只到 ExtraBold，所以 Black / BlackItalic 的中日字形用的是 ExtraBold
5. 行高沿用 OpenMono (1.25 倍)，比 JetBrains Maple Mono (1.32 倍) 略紧

## 脚本流程
1. 每 5 - 30 分钟自动向上游 OpenMono & Maple Mono 存储库**检查 Release 和 Commit 更新**

> 可手动选择跳过检查更新强制合成字体

2. 如有更新则**获取 OpenMono、构建 Maple Mono、合成字体，并执行一系列字体优化流程**

> OpenMono 由 Anomaly 的 Punch 编辑器构建 (未开源)，仓库中直接存放编译好的字体，因此 Release 取最新 tag、Commit 取 `dev` 分支中的 TTF，不从源码构建

> 字体优化流程: 覆写元数据，设置锚点顺序，插入 Instr 和 Hint 信息，添加极值控制点，整理轮廓和起始点，清理冗余控制点，舍入控制点坐标，移除重叠路径

3. 如构建、合成、优化成功则**将字体发布到 Github Release** (Release 发布为 latest，Commit 发布在 preview)

## 部署
1. 新建 GitHub 仓库并推送本目录
2. 在 `Settings -> Secrets and variables -> Actions` 中添加 `GH_TOKEN`：一个 Personal Access Token，classic 勾选 `repo`，fine-grained 给本仓库 `Contents: Read and write` + `Actions: Read`
3. 在 Actions 页面手动运行 `Fuse Fonts` 并勾选 `FORCE`，触发首次构建

## 实时监测
最近一次检查更新的时间:

* 北京时间: <!--BJT_TIME-->2026-12-07 00:35:54<!--BJT_TIME-->
* UTC 时间: <!--UTC_TIME-->2026-12-06 16:35:54<!--UTC_TIME-->

## 致谢名单
* **OpenMono (基于 Iosevka): 为本项目提供所有非中日字形设计**
* **Maple Mono: 为本项目提供所有中日字形设计**
* **Resource Han Rounded: 为本项目提供所有中日基础字形设计**
* **Source Han Sans: 为本项目提供所有中日基础字形设计**
* **JetBrains Maple Mono: 为本项目提供合成流程**

## 开源协议
[OFL-1.1](OFL.txt)

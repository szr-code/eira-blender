# 白龙娘 Eira · Blender V11

[下载 Blender 工程](Eira_V11_Studio.blend) · [正面对比](Eira_V11_Front.jpg) · [侧脸与仰视](Eira_V11_Angles.jpg) · [表情与视线](Eira_V11_Expressions.jpg)

## 在另一台电脑上打开

1. 登录有访问权限的 GitHub 账号，点击 **Code → Download ZIP** 下载整个项目并解压。
2. 用 Blender 打开 `Eira_V11_Studio.blend`。保存和验证时使用 Blender 5.3.1，打开后为第 65 帧微笑近景。
3. 按空格播放 120 帧动作，按 F12 用 Cycles 渲染当前帧。连续渲染的输出目录为工程旁的 `frames_V11`。

## 调整眼角

选中 `01 | Porcelain`，在物体数据属性中找到形态键 `V11 • Inner corner`。默认值为 **0.72**，增大时内眼角抬高。滑杆变化会同步到上眼睑、眼睑内缘和睫毛。下图底部比较了三个设置。

![原画、V7、V10、V11 正面对照](Eira_V11_Front.jpg)

## 表情预设

在时间轴输入对应帧号即可查看。预设位于常规播放区间之后。

| 帧号 | 表情 | 帧号 | 表情 |
| --- | --- | --- | --- |
| 130 | 自然微笑 | 170 | 鼓腮 |
| 140 | 平静 | 180 | 闭眼轻笑 |
| 150 | 惊讶 | 190 | 认真 |
| 160 | 害羞 | 200 | 委屈 |

![八种表情和四个视线方向](Eira_V11_Expressions.jpg)

## 版本与来源

本次归档保存 V11 完整工程与三张预览图。V11 在 V10 基础上重修眼睑弧度、分层虹膜的颜色和高光，并微调脸颊、嘴位与侧发。文件校验值见 [SHA256SUMS.txt](SHA256SUMS.txt)。

- 角色原设 © [ZipZipPipe（胖次狐）](https://space.bilibili.com/4168597)
- 三视图与表情补全 © 2026 [lmy414](https://github.com/lmy414/ai-chan-sheets)，对应项目 `02_GPT娘_白龙娘`
- 三维同人改编及渲染素材沿用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)，保留署名、非商业使用、相同方式共享。原始角色权利归原作者。本次改编范围为白龙娘的三维建模、材质、绑定、表情及渲染。[上游仓库](https://github.com/lmy414/ai-chan-sheets)保留原始署名及许可说明。

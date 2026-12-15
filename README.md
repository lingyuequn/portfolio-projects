# 零越群｜工业设计与交互体验

我是零越群，本科就读于华南农业大学（双一流）工业设计专业，获工学学士学位，目前在澳门大学攻读工业设计设计学硕士。把声音、动作和空间里的感知，转化为可以体验的交互和硬件原型。关注声音交互、视觉交互与投影体验。

正在寻找工业设计、交互设计与体验设计方向的实习与工作机会。

**[个人主页](https://github.com/lingyuequn) · [项目导航](#项目导航) · [打开作品集网站](https://lingyuequn-portfolio.pages.dev/)**

## 项目导航

- [“兔师傅” / 月宫药铺](#兔师傅)：声音交互与硬件原型
- [“一隅” · A Moment Between](#一隅)：投影界面效果的网页模拟 · [打开线上演示](https://dbabdaa3.resonance-pattern-waves.pages.dev/)
- [小饼干 Gingerbit](#小饼干-gingerbit)：摄像头视觉交互 · [下载 Processing 体验包](gingerbit/小饼干-Processing体验包.zip)
- [萱草花](#萱草花)：TouchDesigner 声音可视化

## 代表项目与我的贡献

| 项目 | 我的具体贡献 | 项目入口 |
| --- | --- | --- |
| **“兔师傅” / 月宫药铺** | 全部声音技术与硬件原型。 | [截图介绍](#兔师傅) |
| **“一隅” · A Moment Between** | 独立完成高保真波场投影界面效果的网页模拟。 | [打开线上演示](https://dbabdaa3.resonance-pattern-waves.pages.dev/) |
| **小饼干 Gingerbit** | 定义摄像头需要识别的目标动作，以及识别成立后角色对应的交互反馈规则。 | [运行画面](#小饼干-gingerbit) · [下载 Processing 体验包](gingerbit/小饼干-Processing体验包.zip) |
| **萱草花** · TouchDesigner 声音可视化 | 个人完成。把歌曲《萱草花》的音频导入 TouchDesigner，分析声音并转成驱动花瓣动态的可视化参数。 | [两段演示视频](#萱草花) |

## “兔师傅” / 月宫药铺

澳门大学硕士课程“AI and Industry Process”的团队项目。最初目标是一款桌面陪伴机器人，结课阶段收拢为以声音交互为主的浏览器小游戏。轻敲引磬进入月宫，捣药时画面跟着回应，再敲引磬结束旅程。引磬是一种传统手持小铜铃。我负责全部声音技术与硬件原型。

<table><tr>
<td width="33%" align="center"><img src="media/01-bell-opens.jpg" alt="轻敲引磬，进入月宫" width="100%"><br>轻敲引磬，进入月宫</td>
<td width="33%" align="center"><img src="media/02-mortar.jpg" alt="捣药声与制香画面的即时互动" width="100%"><br>捣药声与制香画面的即时互动</td>
<td width="33%" align="center"><img src="media/03-farewell-chime.jpg" alt="再敲引磬，结束旅程" width="100%"><br>再敲引磬，结束旅程</td>
</tr></table>

<p align="center"><img src="media/rabbit-shell.png" alt="最终打印版外壳" width="640"></p>

最终打印版外壳：头身一体的简单椭圆，内部带有装配结构。

## “一隅” · A Moment Between

硕士课程“基于实践的设计研究方法论”的团队户外交互装置。其中的投影界面效果由我独立用网页模拟呈现。

<p align="center"><img src="media/seat.png" alt="一隅座椅投影界面效果的网页模拟" width="720"></p>

**[打开“一隅”线上演示](https://dbabdaa3.resonance-pattern-waves.pages.dev/)**

## 小饼干 Gingerbit

通过电脑摄像头识别眨眼、张嘴和手掌位置的屏幕视觉交互角色。下面是程序运行时的画面。下载体验包后，可以在 Processing 里打开并体验。

<table>
<tr>
<td width="50%" align="center"><img src="media/gingerbit-aligned/醒.gif" alt="小饼干醒来" width="100%"><br>醒来</td>
<td width="50%" align="center"><img src="media/gingerbit-aligned/wink.gif" alt="单眼眨眼" width="100%"><br>单眼眨眼</td>
</tr>
<tr>
<td width="50%" align="center"><img src="media/gingerbit-aligned/张嘴.gif" alt="张嘴" width="100%"><br>张嘴</td>
<td width="50%" align="center"><img src="media/gingerbit-aligned/挑眉.gif" alt="挑眉" width="100%"><br>挑眉</td>
</tr>
<tr>
<td width="50%" align="center"><img src="media/gingerbit-aligned/眉毛.gif" alt="眉毛" width="100%"><br>眉毛</td>
<td width="50%" align="center"><img src="media/gingerbit-aligned/左右移动.gif" alt="左右移动" width="100%"><br>左右移动</td>
</tr>
<tr>
<td width="50%" align="center"><img src="media/gingerbit-aligned/TTT.gif" alt="井字棋" width="100%"><br>井字棋</td>
<td width="50%" align="center"><img src="media/gingerbit-aligned/cat.gif" alt="接字母" width="100%"><br>接字母</td>
</tr>
</table>

**[下载小饼干 Processing 体验包](gingerbit/小饼干-Processing体验包.zip)**

解压后保留整个项目文件夹。用 Processing 4 打开 `GINGER_FACE_LAB_v5_3_UI_AUTO_GAME.pde`。需要先安装 Python，并运行文件夹里的 `setup_mediapipe.bat`，再在 Processing 中安装 Video、Sound 和 OpenCV for Processing。运行后按 `C` 打开摄像头。

## 萱草花

本科个人课程作品，由我独立完成。作品以萱草花为意象，把歌曲《萱草花》做成声音可视化。

我把这首歌的音频导入 TouchDesigner，分析声音，再把分析结果转成驱动花瓣动态的参数，让画面随着音乐变化。这里用的是导入的音频文件，不是外部传感器，也不是现场声音的实时驱动。

**[演示视频一](https://lingyuequn.github.io/portfolio-projects/play/xuancaohua-1.html)**

<a href="https://lingyuequn.github.io/portfolio-projects/play/xuancaohua-1.html"><img src="media/xuancaohua-0.jpg" alt="萱草花演示视频一" width="720"></a>

**[演示视频二](https://lingyuequn.github.io/portfolio-projects/play/xuancaohua-2.html)**

<a href="https://lingyuequn.github.io/portfolio-projects/play/xuancaohua-2.html"><img src="media/xuancaohua-3.jpg" alt="萱草花演示视频二" width="720"></a>

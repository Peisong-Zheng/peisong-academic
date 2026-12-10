# Peisong Zheng · 郑培松

个人学术主页。英文入口为 `public/index.html`，中文入口为 `public/zh.html`。两页共用 `public/style.css` 和本地图片、字体，直接打开即可浏览。修改论文、项目说明或任职信息时，请同步更新两个语言版本。

![英文首页桌面预览](preview.webp)

## GitHub 与 Cloudflare Pages

将本项目目录作为 GitHub 仓库根目录。在 Cloudflare 控制台进入 **Workers & Pages → Create application → Pages → Import an existing Git repository**，选中该仓库，并采用下列设置。[Cloudflare 静态 HTML 部署文档](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/)

| 设置 | 值 |
| --- | --- |
| Production branch | `main` |
| Framework preset | `None` |
| Root directory | 留空，使用仓库根目录 |
| Build command | `exit 0` |
| Build output directory | `public` |

本地预览也可以在仓库根目录运行 `python3 -m http.server 8000 --bind 127.0.0.1 --directory public`，然后在浏览器打开 [本机预览](http://127.0.0.1:8000/)。

## 学术资料

- 剑桥地理系与课题组列出了博士项目、导师、教育经历和学术邮箱。课题组也提供 Google Scholar 与 GitHub 的作者链接。[剑桥地理系](https://www.geog.cam.ac.uk/people/zheng/) · [课题组](https://osmanclimate.com/team/) · [Google Scholar](https://scholar.google.com/citations?user=z0OeIJYAAAAJ) · [ORCID](https://orcid.org/0000-0003-0522-476X) · [GitHub](https://github.com/Peisong-Zheng)
- 代表论文选取三篇第一作者作品，涵盖南大洋末次冰消期增温、末次冰期南极气温与大气 CO₂，以及两极跷跷板综述。中文综述 DOI 为 `10.7515/JEE211004`。[2025 GRL](https://doi.org/10.1029/2025GL117155) · [2021 GRL](https://doi.org/10.1029/2021GL093868) · [汕头大学书目](https://sci.stu.edu.cn/info/1135/2407.htm)
- 研究区关联论文分析代码、事件发生时间建模和定年误差实验。北极水团识别归入硕士研究经历。[南大洋研究代码](https://github.com/Peisong-Zheng/Last_deglaciation/tree/public-release) · [PaleoNEST](https://github.com/Peisong-Zheng/PaleoNEST) · [定年误差实验](https://github.com/Peisong-Zheng/chronology_uncertainty_causal) · [北极水团研究](https://github.com/Peisong-Zheng/Clustering_under_the_ice)
- 2024 年 EGU 维也纳口头报告和 AGU 华盛顿海报题名相同，以同一研究题名列出两场展示。网页链接到 `public/presentations/` 下的19 页演讲幻灯片和单页海报 PDF。EGU 演讲 PDF 保留历史幻灯片的文字，当前联系方式请见主页。[EGU 会议摘要](https://meetingorganizer.copernicus.org/EGU24/EGU24-9411.html) · [AGU 会议摘要](https://agu.confex.com/agu/agu24/meetingapp.cgi/Paper/1550168)

## 图片、数据与字体

- **作者肖像**。基于本人提供的三张参考照片进行生成式编辑，移除自拍手机，调整姿势、背景和表情。主页使用本地托管的 WebP。
- **NGRIP 冰芯曲线**。使用哥本哈根大学发布的 GICC05modelext 时间标尺及 NGRIP 冰芯 δ¹⁸O 二十年均值，绘制距 1950 年 48 至 28 千年的 1,000 个观测点。横轴由早至晚，纵轴为千分比。数据取自本站作者的古气候数据浏览器，原始研究署名为 North Greenland Ice Core Project members。[数据发布页](https://nbi.ku.dk/english/research/pice/centre-for-ice-and-climate/data/) · [原始研究](https://doi.org/10.1038/nature02805)
- **互动项目预览**。四张图均截自对应工具的运行画面。古气候浏览器展示南极冰芯 CO₂ 与温度记录，轨道演示使用 NASA Blue Marble 地球纹理，四川天气演示叠加 Copernicus 地形和 Open-Meteo 气象数据。各项目页面提供操作说明与数据来源。[古气候数据](https://paleo-data-website.pages.dev/) · [轨道旋回](https://milankovitch-cycles-demo.pages.dev/) · [临界点演示](https://do-dynamics-demo.pages.dev/) · [四川地形与天气](https://weather-demo-asn.pages.dev/)
- **Instrument Sans**。字体本地托管，采用 SIL Open Font License 1.1。许可证随字体保存于 `public/assets/Instrument-Sans-LICENSE.txt`。[字体项目](https://github.com/Instrument/instrument-sans)

## 设计 skill

项目自带 Anthropic 的 `frontend-design`，在 Codex 中的注册名称为 `anthropic-interface-design`，目录为 `.agents/skills/anthropic-interface-design/`。正文与上游一致，Apache 2.0 许可证随附。页面采用白底、炭黑文字、衬线标题和低饱和蓝色链接。[GitHub 上游](https://github.com/anthropics/skills/tree/main/skills/frontend-design)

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
- 论文区默认展示南大洋冰消期增温、突发气候事件中的碳通量，以及末次冰期南极气温与大气 CO₂ 三项研究。展开后可查看另两篇 2021 年论文。中文综述 DOI 为 `10.7515/JEE211004`；页面链接指向共同作者在汕头大学列出的正式书目。[2025 GRL](https://doi.org/10.1029/2025GL117155) · [2022 Journal of Climate](https://doi.org/10.1175/JCLI-D-21-0713.1) · [2021 GRL](https://doi.org/10.1029/2021GL093868) · [Frontiers in Earth Science](https://doi.org/10.3389/feart.2021.736895) · [汕头大学](https://sci.stu.edu.cn/info/1135/2407.htm)
- 研究区关联论文分析代码、事件发生时间建模和定年误差实验。北极水团识别归入硕士研究经历。[南大洋研究代码](https://github.com/Peisong-Zheng/Last_deglaciation/tree/public-release) · [PaleoNEST](https://github.com/Peisong-Zheng/PaleoNEST) · [定年误差实验](https://github.com/Peisong-Zheng/chronology_uncertainty_causal) · [北极水团研究](https://github.com/Peisong-Zheng/Clustering_under_the_ice)
- 后续如增加学术报告，可选用 2024 年 EGU 会议摘要或哥本哈根 PICE 报告，两项均有主办方记录。[EGU](https://meetingorganizer.copernicus.org/EGU24/EGU24-9411.html) · [PICE](https://nbi.ku.dk/english/research/pice/calendar/2024-calendar/pice-talk-by-peisong-zheng/)

## 图片、数据与字体

- **格陵兰海冰**。使用 Wanmei Liang 为 NASA Earth Observatory 制作的影像。NASA Terra 卫星的 MODIS 仪器于 2024 年 6 月 4 日成像，数据来自 NASA EOSDIS LANCE 和 GIBS/Worldview。网站提供两种尺寸的 WebP。[原图与署名](https://science.nasa.gov/earth/earth-observatory/sea-ice-takes-a-spin-down-the-coast-152917/) · [NASA 图像使用说明](https://www.nasa.gov/nasa-brand-center/images-and-media/)
- **NGRIP 冰芯曲线**。使用哥本哈根大学发布的 GICC05modelext 时间标尺及 NGRIP 冰芯 δ¹⁸O 二十年均值，绘制距 1950 年 48 至 28 千年的 1,000 个观测点。横轴由早至晚，纵轴为千分比。数据取自本站作者的古气候数据浏览器，原始研究署名为 North Greenland Ice Core Project members。[数据发布页](https://nbi.ku.dk/english/research/pice/centre-for-ice-and-climate/data/) · [原始研究](https://doi.org/10.1038/nature02805)
- **互动项目预览**。四张图均截自对应工具的运行画面。古气候浏览器展示南极冰芯 CO₂ 与温度记录，轨道演示使用 NASA Blue Marble 地球纹理，四川天气演示叠加 Copernicus 地形和 Open-Meteo 气象数据。各项目页面提供操作说明与数据来源。[古气候数据](https://paleo-data-website.pages.dev/) · [轨道旋回](https://milankovitch-cycles-demo.pages.dev/) · [临界点演示](https://do-dynamics-demo.pages.dev/) · [四川地形与天气](https://weather-demo-asn.pages.dev/)
- **Instrument Sans**。字体本地托管，采用 SIL Open Font License 1.1。许可证随字体保存于 `public/assets/Instrument-Sans-LICENSE.txt`。[字体项目](https://github.com/Instrument/instrument-sans)

## 设计 skill

项目自带 Anthropic 的 `frontend-design`，在 Codex 中的注册名称为 `anthropic-interface-design`，目录为 `.agents/skills/anthropic-interface-design/`。正文与上游一致，Apache 2.0 许可证随附。字阶、留白、单一海绿色强调和可折叠书目共同控制首页的信息密度。[GitHub 上游](https://github.com/anthropics/skills/tree/main/skills/frontend-design)

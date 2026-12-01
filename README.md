# 观芯手记 · Alvin 的个人网站

网站通过 GitHub Pages 发布，展示 Alvin 的精选作品、个人随笔和其他平台账号。

[打开网站](https://alvinyfzhang.github.io/Personal-Website/) · [查看发布进度](https://github.com/AlvinyfZhang/Personal-Website/actions)

## 在浏览器编辑

| 想改什么 | 从哪里打开 |
| --- | --- |
| 站名、首页标题、简介和关于文案 | [编辑首页文案](https://github.com/AlvinyfZhang/Personal-Website/edit/main/_data/site.yml) |
| 首页精选作品 | [编辑作品列表](https://github.com/AlvinyfZhang/Personal-Website/edit/main/_data/projects.yml) |
| 小红书、知乎等平台账号 | [编辑平台入口](https://github.com/AlvinyfZhang/Personal-Website/edit/main/_data/links.yml) |
| 个人随笔 | [打开文章目录](_notes/) |
| 上传或更换图片 | [打开图片目录](assets/) |

1. 登录 GitHub，在文件页面点右上角铅笔。改首页文字时，保留冒号左边的字段名。值里有半角冒号或井号时，用引号括起。
2. 新增随笔时，在 `_notes` 点 **Add file → Create new file**，输入一个英文文件名和 `.md` 后缀。参考 [开站记](_notes/why-this-site.md) 的写法。两个 `---` 之间填写标题、摘要和排序，之后写正文。设 `笔记: true` 可在首页显示。
3. 新增作品或平台账号时，参考相应文件中的条目格式。作品条目的 `演示链接` 填成品或演示的网址。平台条目填写账户主页网址。
4. 点 **Commit changes**，保存到 `main`。发布进度可以在 [Actions](https://github.com/AlvinyfZhang/Personal-Website/actions) 查看。

精选作品按列表顺序展示。请先将实际的效果图、界面截图或硬件成品实拍上传至 `assets`，再将 `封面` 填为 `/assets/文件名`，并填写图片说明。只有图片时，卡片会打开大图。有在线成品时，`演示链接` 使用完整的 HTTPS 网址。

## 字体与托管

标题使用 Noto Serif SC，正文使用 Noto Sans SC。常用字集和原始 SIL Open Font License 1.1 授权文本在 `assets/fonts`。发布时，GitHub Actions 从固定的 Google Fonts GitHub 版本构建完整字库，并与页面一起托管。

网站使用 Jekyll 生成静态 HTML。迁移到其他地址时，可更新 `_config.yml` 的 `url` 和 `baseurl`。

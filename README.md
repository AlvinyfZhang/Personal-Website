# 山间手记

个人网站由 GitHub Pages 构建和托管。访客可以直接打开公开网址。编辑者使用自己的 GitHub 账号提交更新，网站会随主分支自动发布。

## 在浏览器编辑

| 想改什么 | 从哪里打开 |
| --- | --- |
| 网站名称、首页标题、简介和关于文案 | [编辑首页文案](https://github.com/AlvinyfZhang/Personal-Website/edit/main/_data/site.yml) |
| 文章标题、摘要、封面、排序和正文 | [打开文章目录](_notes/) |
| 更换照片 | [打开图片目录](assets/) |

1. 打开文件，点击右上角的铅笔。只修改冒号后面的文案。YAML 值遇到半角冒号、井号等字符时，用引号括起。
2. 编辑文章时，两个 `---` 之间是标题、摘要和展示设置，下方是 Markdown 正文。`精选` 控制首页作品卡片，`笔记` 控制笔记列表，`顺序` 越小越靠前。
3. 点击 **Commit changes**，保存到 `main`。在 [Actions](https://github.com/AlvinyfZhang/Personal-Website/actions) 可以查看构建结果。

加新文章时，在 `_notes` 中用 **Add file → Create new file** 新建一个英文文件名加 `.md`，参考已有文章的头部字段。图片先上传到 `assets`，再把文章的 `封面` 填为 `/assets/文件名` 并填写图片说明。

## 字体与托管

标题使用 Noto Serif SC，正文使用 Noto Sans SC。常用字集和原始 SIL Open Font License 1.1 授权文本在 `assets/fonts`。发布时，GitHub Actions 从固定的 Google Fonts GitHub 版本构建完整字库，并与页面一起托管。浏览器优先加载常用字集。

网站使用 Jekyll 生成静态 HTML。若迁移到其他地址，可更新 `_config.yml` 的 `url` 和 `baseurl`，由新平台构建发布。

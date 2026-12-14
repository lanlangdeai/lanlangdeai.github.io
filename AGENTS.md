# 蓝狼云导航协作指南

蓝狼云导航使用 Jekyll 生成静态页面，托管在 GitHub Pages 上。编辑仓库中的源文件，构建产物位于 `_site/`。

## 页面与资源

- `_config.yml` 定义站点名称和域名。`_layouts/navigation.html` 管理公共页头、统计脚本、菜单和页脚。`_includes/cards.html` 统一渲染分组及卡片。
- 各页的分组和卡片写在文件顶部两个 `---` 之间的 YAML 中。`index.html` 的正文还包含首页搜索框。
- 站内页面依次为首页 `index.html`、IT `it.html`、博文 `article.html`、生态 `develop.html` 和工具 `tools.html`。软件属于生态页的分组。
- `css/main.css` 管理各页共用的导航、卡片布局和响应式样式。`images/` 存放站点图标和搜索引擎图标。
- `js/main.js` 前半部分包含 jQuery，文件末尾的 `filterCards()` 负责匹配卡片名称和描述。首页用 `#category-cards` 模板收集导航配置中其他站内页面的可见卡片，和首页推荐一起参与搜索。

## 常见修改

- **添加导航卡片**：在目标页的 `sections` 下找到对应分组，向 `cards` 列表添加 `name`、`url`、`icon` 和 `description`。图标只写 `images/` 下的文件名，注意大小写。分组或卡片可用 `hidden: true` 暂时隐藏。
- **调整顶部菜单**：编辑 `_data/navigation.yml`，站内链接要与目标页的 `permalink` 一致。布局按地址自动高亮菜单并生成页面标题。外部菜单项使用 `external: true`。
- **修改搜索引擎**：在 `index.html` 的 `#search-engine` 中维护选项。`local` 为默认的本地搜索，外部引擎用 `data-url` 指定查询地址前缀。`localStorage` 的 `searchEngine` 键仅保存用户选中的选项值。

## 本地预览与验证

安装 Jekyll 后，在仓库根目录启动预览：

```powershell
jekyll serve
```

打开 <http://127.0.0.1:4000/>。单独验证构建可运行 `jekyll build`。按改动范围在浏览器中验证：

- 修改卡片或菜单后，从首页进入受影响的分类页，确认链接目的地、当前菜单和图标加载正确。
- 修改共享样式后，在桌面和手机宽度下查看首页和一个分类页，检查导航换行、卡片排列及文字是否溢出。
- 修改搜索后，验证本地搜索对跨页卡片、描述、隐藏项和空关键词的处理。切换外部引擎后，检查刷新后的选择、回车和搜索按钮提交的地址。

# 蓝狼云导航协作指南

蓝狼云导航使用 Jekyll 生成静态页面，托管在 GitHub Pages 上。编辑仓库中的源文件，构建产物位于 `_site/`。

## 页面与资源

- `_config.yml` 定义站点名称和域名。`_layouts/navigation.html` 管理公共页头、统计脚本、菜单和页脚。`_includes/cards.html` 统一渲染分组及卡片。
- 各页的分组和卡片写在文件顶部两个 `---` 之间的 YAML 中。`index.html` 的正文还包含首页搜索框。
- 站内页面依次为首页 `index.html`、IT `it.html`、博文 `article.html`、生态 `develop.html` 和工具 `tools.html`。软件属于生态页的分组。
- `css/main.css` 管理各页共用的导航、卡片布局和响应式样式。`images/` 存放站点图标和搜索引擎图标。
- `js/main.js` 前半部分包含 jQuery，首页搜索配置和事件处理集中在文件末尾，从 `var searchData` 开始。修改搜索行为时可从这里定位。

## 常见修改

- **添加导航卡片**：在目标页的 `sections` 下找到对应分组，向 `cards` 列表添加 `name`、`url`、`icon` 和 `description`。图标只写 `images/` 下的文件名，注意大小写。分组或卡片可用 `hidden: true` 暂时隐藏。
- **调整顶部菜单**：编辑 `_data/navigation.yml`，站内链接要与目标页的 `permalink` 一致。布局按地址自动高亮菜单并生成页面标题。外部菜单项使用 `external: true`。
- **修改搜索引擎**：引擎列表、默认搜索地址和默认图标都在 `searchData` 中。用户切换引擎后，整个对象会存入 `localStorage` 的 `searchData` 键。修改列表或默认值时，兼顾首次访问和已有设置的用户。

## 本地预览与验证

安装 Jekyll 后，在仓库根目录启动预览：

```powershell
jekyll serve
```

打开 <http://127.0.0.1:4000/>。单独验证构建可运行 `jekyll build`。按改动范围在浏览器中验证：

- 修改卡片或菜单后，从首页进入受影响的分类页，确认链接目的地、当前菜单和图标加载正确。
- 修改共享样式后，在桌面和手机宽度下查看首页和一个分类页，检查导航换行、卡片排列及文字是否溢出。
- 修改搜索后，验证首次访问时的默认引擎、切换后的图标和刷新后的选择，并分别用回车和搜索按钮提交关键词。

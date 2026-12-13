## 项目介绍

站点地址 [lanlangdeai.github.io](https://lanlangdeai.github.io/)

## 维护导航

- 修改顶部菜单及顺序，编辑 [导航配置](_data/navigation.yml)。站内菜单的地址与对应页面的 `permalink` 一致，当前项自动高亮。
- 修改页头、统计代码和页脚，编辑 [公共布局](_layouts/navigation.html)。修改分组和卡片的 HTML，编辑 [卡片模板](_includes/cards.html)。
- 添加网站，在对应页面（如 [工具页](tools.html)）顶部的 `sections` 中找到分组，向 `cards` 追加一项。图标文件放在 `images/` 下。

```yaml
- name: "示例网站"
  url: "https://example.com/"
  icon: "example.png"
  description: "网站简介"
```

给卡片或分组添加 `hidden: true` 可以暂时隐藏它。添加新页面时，参考现有分类页设置 `layout: navigation`、`permalink` 和 `sections`，再将入口加入导航配置。

## 本地预览

安装 Ruby 后，在项目根目录运行以下命令。首次使用时需要安装 Jekyll。

```sh
gem install jekyll -v 3.10.0
jekyll serve
```

浏览器打开 <http://127.0.0.1:4000/>。运行 `jekyll build` 可以单独生成静态文件，输出目录为 `_site/`。

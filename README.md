# Blue Archive Assets

Blue Archive (蔚蓝档案) 官方品牌资产集（开源字体 + 图片），提取自 bluearchive-cn.com。

> 所有字体均为开源 / 免费可商用（OFL 等），可直接用于生产环境。

> [!TIP]
>
> 非开源 / 免费可商用字体已用 GitHub开源类似字体代替

## 字体列表

### 中文标题 (得意黑)

- `SmileySans-Oblique.ttf` — 得意黑 Smiley Sans，圆润斜切粗体，OFL 开源

### 中文正文 (思源黑体 CN, OFL)

- `SourceHanSansCN-Light.otf`
- `SourceHanSansCN-Regular.otf`
- `SourceHanSansCN-Normal.otf`
- `SourceHanSansCN-Bold.otf`
- `SourceHanSansCN-Heavy.otf`

### 英文 (OFL)

- `Montserrat.ttf` — 可变字重 100-900，几何无衬线
- `Baloo2.ttf` — 可变字重 400-800，圆润可爱装饰体
- `Bungee-Regular.ttf` — 醒目粗装饰体

## 图片

BA 封面/壁纸图（`img/` 目录），横版 1920x1080 与竖版 1080x1920 各 8 张。

```url
https://cdn.jsdelivr.net/gh/xfcnl/ba-assets@main/img/<file>
```

## 使用方式

### jsDelivr CDN

```url
https://cdn.jsdelivr.net/gh/xfcnl/ba-assets@main/<file>
```

### 示例

```css
@font-face {
  font-family: "SmileySans";
  src: url("https://cdn.jsdelivr.net/gh/xfcnl/ba-assets@main/SmileySans-Oblique.ttf");
  font-display: swap;
}
```

## 许可证

字体版权归原作者所有，本仓库仅聚合开源免费字体便于 CDN 加载。

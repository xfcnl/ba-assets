# Blue Archive Assets

Blue Archive (蔚蓝档案) 官方品牌资产集（字体 + 图片），提取自 bluearchive-cn.com。

## 字体列表

### 中文标题 (方正兰亭)
- `FZLanTYJW_Cu.ttf` — 方正兰亭特黑 Cu
- `FZLanTYJW_Xi.ttf` — 方正兰亭特黑 Xi
- `FZLanTYK_Cu.otf` — 方正兰亭圆体 Cu
- `FZLanTYK_Zhong.otf` — 方正兰亭圆体 Zhong

### 中文正文 (思源黑体 CN)
- `SourceHanSansCN-Light.otf`
- `SourceHanSansCN-Regular.otf`
- `SourceHanSansCN-Normal.otf`
- `SourceHanSansCN-Bold.otf`
- `SourceHanSansCN-Heavy.otf`

### 英文装饰
- `Gilroy-Light.otf` — 现代几何细体
- `Junegull.ttf` — 圆润可爱装饰体
- `BUNGEE.ttf` — 醒目粗体
- `TVPS-Vain-Capital-2.ttf` — 尖锐装饰大写体
- `xhy.ttf` — 角色名专用字体

> ⚠️ Gilroy-ExtraBold 因悠星 CDN 过期无法获取，推荐用 `Montserrat ExtraBold` 替代。

## 图片

BA 封面/壁纸图（`img/` 目录），横版 1920x1080 与竖版 1080x1920 各 8 张。

```
https://cdn.jsdelivr.net/gh/xfcnl/ba-assets@main/img/<file>
```

## 使用方式

### jsDelivr CDN
```
https://cdn.jsdelivr.net/gh/xfcnl/ba-assets@main/<fontfile>
```

### 示例
```css
@font-face {
  font-family: 'FZLanJQ_Cu';
  src: url('https://cdn.jsdelivr.net/gh/xfcnl/ba-assets@main/FZLanJQ_Cu.ttf');
  font-display: swap;
}
```

## 许可证
字体版权归原作者所有，仅用于学习和技术探讨。
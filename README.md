# JULES.SYS — Login

一个像素 / CRT 风格的登录页面 Demo（单文件 `index.html`，使用 Tailwind CDN + 原生 CSS / SVG）。

## 预览

直接用浏览器打开 `index.html` 即可，无需构建：

```bash
open index.html              # macOS
# 或起一个本地服务：
python3 -m http.server 8000  # 然后访问 http://localhost:8000
```

## 主要元素

- 左侧：标题 glitch 文字 + 像素角色组（聚焦输入框时会做出反应）
- 右侧：登录卡片
  - 「缺口式」边框：四个角各画一段 L 型线段，四条边的中段留空，呈现终端取景框 / 角标框的观感
  - 像素按钮、像素 checkbox、霓虹链接
- 全局 CRT 叠加层：扫描线、暗角、RGB 偏移、闪烁

## 分支

- `main` — 初始版本（四边连续描边）
- `feature/notched-login-box` — 将登录卡片的四条边改为缺口式角标框

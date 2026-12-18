# P4 红绿灯 · 在线烧录

用浏览器给 ESP32-S3（微雪 S3-RGB-Matrix / P4）刷固件。

- 固件：`2026.12.16-stable-v22`（★ **原始版本**）
- 在线页：https://nevbod123-lang.github.io/p4-traffic-flash/
- 右灯 = 主控（热点 `P4-Traffic` / `12345678`）
- 左灯 = 从机

## 在线地址

GitHub Pages 开启后打开仓库首页链接即可（Chrome / Edge + USB）。

## 本地测试

```bash
cd flash_web
python -m http.server 8080
```

浏览器打开 `http://localhost:8080`。

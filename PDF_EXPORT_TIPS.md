# PDF 导出方法

HTML Deck → PDF 的最佳做法：**逐页截图 + img2pdf 合成**，而非 `page.pdf()`。

## 为什么

`page.pdf()` 保留 SVG 滤镜、CSS 渐变等矢量效果，PDF 阅读器需实时渲染，14MB 加载很慢。
截图法提前光栅化为 JPEG，合成后仅 2MB，秒开。

## 核心脚本 (`pdf-gen.cjs`)

```js
const puppeteer = require('puppeteer');
// 1. 启动浏览器，加载 HTML
// 2. 移除编辑器 UI 元素
// 3. 设置所有 slide 为 position:relative, display:block, 1920×1080
// 4. 关键：每次只显示一张 slide，截图全页
for (let i = 0; i < slides.length; i++) {
  await page.evaluate((idx) => {
    document.querySelectorAll('section.slide').forEach((s, j) => {
      s.style.display = (j === idx) ? 'block' : 'none';
    });
  }, i);
  await new Promise(r => setTimeout(r, 300));
  await page.screenshot({ path: `slide-${i+1}.jpg`, type: 'jpeg', quality: 92 });
}
// 5. img2pdf 合成 JPEG → PDF
execSync(`python3 -m img2pdf *.jpg -o output.pdf`);
```

## 踩过的坑

- **不要用 `page.pdf()`**：慢，大（14MB），PDF 阅读器实时渲染矢量滤镜
- **不要用 `element.screenshot()`**：只截视口内可见部分
- **不要用 `page.screenshot({ clip })`**：视口外的 slide 未被渲染，出灰块
- **不要设超长视口**：每个 slide 的 `100vh` 会随视口放大，导致坐标错乱
- **正确做法**：1920×1080 视口 + `display:none` 轮流显示 + `page.screenshot()` 全页截

## 依赖

- Node.js + puppeteer (`npm install puppeteer`)
- Python3 + img2pdf (`pip3 install img2pdf`)

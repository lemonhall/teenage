# 🌈 青少年流行语词云

一个充满活力的互动式词云可视化项目，展示当下最 in 的青少年流行语！

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![Canvas API](https://img.shields.io/badge/Canvas-API-orange)

## ✨ 特性

- 🎨 **动态词云效果** - 词语轻柔浮动，呼吸般的缩放动画
- 🎯 **智能布局算法** - 螺旋布局 + 碰撞检测，词语分布均匀不重叠
- 🌟 **交互式悬停** - 鼠标悬停时词语高亮发光
- 🎭 **多配色方案** - 5 种精心设计的配色主题可切换
- 💫 **粒子背景** - 动态粒子效果增强视觉层次
- 📱 **响应式设计** - 自适应不同屏幕尺寸
- 🚀 **纯原生实现** - 无需任何第三方库，轻量高效

## 🎮 在线演示

直接用浏览器打开 `index.html` 即可体验！

## 📸 预览

页面展示了 90+ 个热门青少年流行语，包括：
- YYDS、绝绝子、破防、emo
- 内卷、躺平、社死、真香
- 打call、奥利给、干饭、凡尔赛
- 还有更多...

## 🛠️ 技术实现

### 核心技术
- **HTML5 Canvas** - 强大的 2D 图形渲染
- **原生 JavaScript** - 无依赖的纯 JS 实现
- **CSS3 动画** - 流畅的渐变背景和粒子效果

### 关键算法
1. **螺旋布局算法** - 从中心向外螺旋扩散放置词语
2. **碰撞检测系统** - 确保词语之间保持安全距离
3. **边界约束** - 动态检测和修正，防止词语超出画布
4. **动画插值** - 使用三角函数实现自然的浮动和呼吸效果

### 动画系统
```javascript
- 浮动动画: 基于 sin 函数的上下漂浮
- 呼吸效果: 5% 幅度的大小缩放
- 透明度变化: 0.85-1.0 之间的柔和过渡
- 帧率: 60 FPS (requestAnimationFrame)
```

## 🎯 使用方法

### 基础使用
1. 克隆或下载项目
2. 用浏览器打开 `index.html`
3. 享受动态词云效果！

### 交互操作
- **刷新布局** - 点击"刷新布局"按钮重新排列词语
- **切换配色** - 点击"切换配色"按钮尝试不同颜色主题
- **鼠标悬停** - 将鼠标悬停在词语上查看高亮效果

## 🔧 自定义配置

### 添加/修改词语
编辑 `index.html` 中的 `wordData` 数组：
```javascript
const wordData = [
    {text: "你的词语", weight: 10},  // weight: 1-10，数值越大字体越大
    // ... 更多词语
];
```

### 调整动画参数
在 `initWordCloud()` 函数中修改：
```javascript
floatSpeed: 0.01,        // 浮动速度
floatAmplitude: 1-3,     // 浮动幅度 (像素)
scaleSpeed: 0.01,        // 缩放速度
```

### 自定义配色
在 `colorSchemes` 数组中添加你的配色方案：
```javascript
colorSchemes = [
    ['#颜色1', '#颜色2', '#颜色3', '#颜色4', '#颜色5'],
    // ... 更多配色
];
```

### 调整画布大小
在 `resizeCanvas()` 函数中修改：
```javascript
const maxWidth = Math.min(1200, window.innerWidth - 40);   // 最大宽度
const maxHeight = Math.min(600, window.innerHeight - 200); // 最大高度
```

## 📊 项目结构

```
teenage/
├── index.html          # 主文件 (包含 HTML/CSS/JS)
└── README.md          # 项目文档
```

## 🎨 设计特色

- **渐变背景** - 紫-红-黄三色渐变，充满青春活力
- **毛玻璃效果** - 半透明背景搭配模糊效果
- **发光文字** - 悬停时的柔和光晕
- **动态粒子** - 50 个随机运动的背景粒子

## 💡 适用场景

- 📚 教育展示 - 展示网络流行语的演变
- 🎓 课题研究 - 青少年语言文化研究
- 🖼️ 装饰展示 - 会议、活动的背景展示
- 💻 学习示例 - Canvas 和动画算法的学习案例

## 🚀 性能优化

- ✅ 使用 `requestAnimationFrame` 实现流畅动画
- ✅ 碰撞检测优化，避免不必要的计算
- ✅ Canvas 局部重绘策略
- ✅ 事件节流处理鼠标移动

## 📝 版本历史

### v1.0.0 (2025-11-03)
- ✨ 初始版本发布
- ✅ 实现动态词云效果
- ✅ 智能布局算法
- ✅ 多配色方案
- ✅ 交互式悬停效果

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

如果你有更多有趣的青少年流行语，欢迎补充到词库中。

## 📄 许可证

MIT License - 自由使用，保留版权信息即可

## 👏 致谢

- 感谢所有创造这些有趣流行语的年轻人
- 灵感来源于网络流行文化

## 📮 联系方式

如有问题或建议，欢迎通过 Issue 与我联系！

---

⭐ 如果这个项目对你有帮助，请给个 Star 吧！

**Made with ❤️ for the younger generation**

---

> **License notice (2026-12-20):** this repository is licensed under the **MIT + NO CLAUDE License (MITNC-1.0)** — see [LICENSE](LICENSE). It supersedes earlier license statements in this README. Third-party components keep their original licenses. Upstream license: https://github.com/the-shop/mitnc

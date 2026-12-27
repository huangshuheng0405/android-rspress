---
description: 配置 Rspress 代码块，使用 Shiki 进行语法高亮并自动处理语言。
---

# 代码块

Rspress 在编译时使用 [Shiki](https://shiki.style) 做语法高亮，因此运行时性能更好。

当使用多种语言的代码块时，对应语言会在编译时自动检测，运行时打包体积不会增加。支持的编程语言见 [Shiki 支持的语言列表](https://shiki.style/languages)。

```js
console.log('Hello World');
```

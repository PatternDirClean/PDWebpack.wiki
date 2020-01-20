在 `/PDWebpack/load/requireLib.js`  中引入 webpack 和框架的依赖库

## 引入

需要定义在 `global` 中，名称尽量不与其他文件定义的全局常量名称冲突

定义后使用 `require()` 导入依赖

```javascript
global.webpack = require('webpack');
```
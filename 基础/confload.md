`confload` 为 `ConfigLoad` 的实例

## ConfigLoad
处理模块管理对象，加载声明的处理模块、管理并使用处理模块、生成并合并 webpack 配置

### 使用
```javascript
// 初始化处理，声明要使用的处理模块
confload.runOf('ModeLoad',
    // 使用该注释声明类型是为了后面可以在 IDE 中调出对应和方法
    /** @param {global#ModeLoad} modeload */
    (modeload) => {
        // 处理模块使用代码
        
        // 下一个要使用的处理模块
        return 'PageLoad';
    })
    // 继续处理
    .then((pageLoad) => {
        // 处理模块使用代码

        // 不返回即继续使用该模块
    });
```

> [查看目前支持的模块](./处理模块总览?sort_id=1863626)
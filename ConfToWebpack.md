ConfToWebpack 用于读取 webpack 配置项对应的框架配置项

内置有 `CONF` 参数，类型为 [Conf](./框架配置?sort_id=1861099)

## 方法

### GetOutName

GetOutName( 获取的类型, 默认值 );

获取对应类型的输出名称

该方法调用后获取的配置项为 `CONF.[name]Out.outName`

传入 `('js', '/')` 即读取 `CONF.jsOut.outName`

### GlobalUrlOf

GlobalUrlOf( [默认值] );

获取全局 url 替换值

该方法调用后获取的配置项为 `CONF.Out.urlOf`

### GetUrlOf

GetUrlOf( 获取的类型, [默认值] );

获取对应类型的 url 替换值

该方法调用后获取的配置项为 `CONF.[name]Out.urlOf`

## 使用

在 [webpack 基础配置](./webpack%20基础配置?sort_id=1861742) 中使用
获取对应的配置项即可
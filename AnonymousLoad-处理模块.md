AnonymousLoad 模块与 [ModeLoad](./ModeLoad%20处理模块?sort_id=1863812) 模块功能一致

唯一的区别在于，AnonymousLoad 模块是匿名导入的，即最后的名称不是由使用者决定或者说不需要决定名称

[publicMode、addMode](./ModeLoad%20处理模块?sort_id=1863812#方法) 这两个方法移除掉了第一个名称参数

在 [run.js](./run.js?sort_id=1861189) 中使用的时候可以使用 'ModeLoad'、'AnonymousLoad' 获取，因为 AnonymousLoad 会同时注册 ModeLoad 的名称

但是在 [配置](./框架配置?sort_id=1861099) 中声明的时候只能使用 'AnonymousLoad'

## 注意

AnonymousLoad 不可以与 ModeLoad 同时使用
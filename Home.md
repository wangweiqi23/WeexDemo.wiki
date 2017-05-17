相信来到这里的同学都对weex有了一定的了解，下面简单介绍weexfeed 和 MyApplication工程：

# weexfeed 工程说明
weexfeed-                  
        |－src－－common 通用工具                         
        |     |－home  demo的weex源码文件位置        
        |     |－me   忽略       
        |－dist 编译后的js文件位置       
        |－index.html 浏览器打开地址      
        |－webpack.config、package.json 配置文件 注意里面的依赖包版本       
        |－README.md  weexfeed 说明文档        


# MyApplication 工程说明
MyApplication 包含 app、lib_ui和weex_sdk三个部分。
app:      业务逻辑实现
lib_ui:   自定义的UI
weex_sdk: 在weex sdk 0.10.0的基础上做了部分定制

下面简单介绍下app的结构
app                  
 |－adapter   Fresco图片适配器、OkHttp网络请求适配器                         
 |－component 自定义weex component        
 |－event     自定义的busEvent事件
 |－manager   工程中weex 管理控制类      
 |－module    自定义的weex module
 |－network   网络库相关      
 |－util      工具类
 |－view      工程UI界面      
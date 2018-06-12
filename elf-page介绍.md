### 架构示意图
![](https://raw.githubusercontent.com/zealot2002/elfEngine/5039f72a9342ef40a7e42f8ebc1c09a631a0d39c/core/src/main/java/com/screen/elf-page.png)

### 架构简要说明


1，ElfEngine是产品线无关的，作为底层引擎库被app依赖，它接收app提供的一系列TemplateRender和elfPageData来渲染页面。
默认提供了数据统计数据（格式：pageCode_sectionId_itemId_widgetId），
并暴露相关api满足上层各种业务场景。

2，ElfTemplate是产品线相关的，作为app里的一个module，每一款app都可以定制一套template（布局），并实现templateRender（实现ElfEngine里的接口），在app启动时候，注册到ElfEngine中去。并且可以定制化WidgetRender来特别处理widget的渲染、解析和路由，这些都可以根据产品线的特点私有定制。

3，app使用elfEngine。在app初始化时初始化ElfProxy，将app的所有定制化模板（templateRender）注入到ElfProxy的Hook对象中去；窗体A如果想要使用elf引擎来绘制，就实现一个ElfPageAdapter，递交给ElfProxy，ElfProxy接收adapter中的数据，并且根据Hook中注入的templateRender来渲染页面，最后把生成的Fragment返回给app窗体。
这里的ElfPageAdapter的实现有3种方式：


本地数据转化为elf数据（支持ElfEngine中的ElfModel协议）；


访问普通业务接口，得到业务数据后转化为elf数据；


访问Elf接口（云端支持可视化配置），得到elf数据；




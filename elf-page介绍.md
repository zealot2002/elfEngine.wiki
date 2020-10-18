### 1定位

1.1，精灵页算一种热更新框架，它提供了部分热更新的能力，是对业内主流热更新方案的补充；

1.2，对于android来说，elfpage直接可以随时替换meta-data，非elfpage仍采用Thinker等框架来热更；

1.3，对于ios端来说，它是我们目前唯一可选的热更方式。

### 2原理

在精灵页眼中，一个app的页面总是由以下成分组成：page->section->item->widget；
如果能将这个page数据在后台配置，在app运行时延迟获取，就可达到热更新的目的。

### 3架构示意图
![RUNOOB 图标](https://raw.githubusercontent.com/zealot2002/elfEngine/5039f72a9342ef40a7e42f8ebc1c09a631a0d39c/core/src/main/java/com/screen/elf-page.png) 

### 4架构简要说明


4.1，ElfEngine是产品线无关的，作为底层引擎库被app依赖，它接收app提供的一系列TemplateRender和elfPageData来渲染页面。
默认提供了数据统计数据（格式：pageCode_sectionId_itemId_widgetId），
并暴露相关api满足上层各种业务场景。

4.2，ElfTemplate是产品线相关的，作为app里的一个module，每一款app都可以定制一套template（布局），并实现templateRender（实现ElfEngine里的接口），在app启动时候，注册到ElfEngine中去。并且可以定制化WidgetRender来特别处理widget的渲染、解析和路由，这些都可以根据产品线的特点私有定制。

4.3，app使用elfEngine。在app初始化时初始化ElfProxy，将app的所有定制化模板（templateRender）注入到ElfProxy的Hook对象中去；窗体A如果想要使用elf引擎来绘制，就实现一个ElfPageAdapter，递交给ElfProxy，ElfProxy接收adapter中的数据，并且根据Hook中注入的templateRender来渲染页面，最后把生成的Fragment返回给app窗体。
这里的ElfPageAdapter的实现有3种方式：


本地数据转化为elf数据（支持ElfEngine中的ElfModel协议）；


访问普通业务接口，得到业务数据后转化为elf数据；


访问Elf接口（云端支持可视化配置），得到elf数据；

### 5.精灵协议

5.1，一个Elf页由若干Section组成；
一个Section由若干Item组成；
一个Item由若干Widget组成；
一个Section对应一个template

5.2，Elf页面类型：单页、页组（由若干单页组成）

5.3，可扩展维度：
Widget的属性：目前支持文字、图片；
template：每款app都可以根据自身情况自由定制一套模板，模板数量不受限制。
点击事件：目前支持的事件有：页面跳转、关闭当前页、页组切换子页等行为。
Image资源uri：支持远端图片资源、本地颜色资源、本地图片资源

5.4，各种可让app定制化的内容
下拉刷新头部（app根据自身VI设置头部样式）；
ImageLoader（app根据情况设置缓存、持久化大小）；
定制化的加载更多布局、加载失败布局、断网布局、空数据布局等

### 精灵页的优势

6.1，页面热更新。
使用elf-page承载的页面，可以热更新。

6.2，页面流热更新。
通过elf-page点击事件，可以跳入新增页面（页面流），达到免发版新增功能的目的。

6.3，代码更稳定。
由于elf-page采用统一的绘制流程，page render和template render在经过反复淬炼之后，变得更加优化、稳定。
使用elf-page开发页面，需要书写的代码很少，降低了引入bug的概率。

6.4，包体积更小。
elf-page基于page render和template render来绘制页面，
在不增加新render的情况时，新增页面不会增加包大小。
对于一款app来说，其elf-page的覆盖率越高，包体积就越小。
如果elf-page的覆盖率50%，那么包体积有望是原包体积的一半。

6.5，开发效率提升
如果page render和template render已经存在
新增加一个本地页面的成本，降低为新增加一个ElfPageAdapter；
新增加一个远端页面的成本为0；

### 精灵页的不足

7.1，elf-page是基于抽象设计的，它的表达能力受限于目前已支持的协议。

7.2，elf-page对开发者水平要求较高，引擎出现错误，影响都是全局的。

7.3，elf-page不支持（也不打算支持）页面内联动行为，比如，添加商品之后，本页内购物车数据发生计算。也不支持炫酷的页面特效。


## 总体说明

以下主要结合截图示意介绍说明整个框架UI界面效果和功能设计思想，更多相关技术细节可参考：

* [Web前端类组件列表](TechList#web) - 主要的Web技术组件列表介绍
* [框架Web组件代码目录](https://github.com/xautlx/s2jh/tree/master/common-service/src/main/resources/META-INF/resources/components) - 浏览JQuery Plugins和Bootstrap组件代码目录
* [扩展封装定制化UI标签](CustomizeTags) - 基于Struts2+Freemaker扩展封装的定制化标签库

> 由于整体采用了 [![link](images/link.gif)Twitter Bootstrp](http://twitter.github.com/bootstrap/)和JQuery UI/Plugins组件较新版本， 因此对于低版本浏览器尤其IE系浏览器，可能存在一定兼容性问题和显示错位问题。 由于开发调试的友好性，框架的开发和相关截图主要基于FireFox最新版本。如果大家在项目开发过程中有专门精力提升了相关兼容性支持，欢迎提交 [Pull Request](https://github.com/xautlx/s2jh/pulls)。

## 主界面Layout设计

主界面采用类似Swing的Border Layout布局，划分上下左右中，各功能点说明如下：

* Top：显示系统名称，亦可在顶部区域滚动方式显示最新公告等，右侧放置诸如登录用户信息、修改密码、注销登录等快速操作入口，切换显示操作可以快速收拢左侧菜单区域、顶部区域等最大化显示主数据区域，以方便用户查看更多业务数据；
* Left：左侧主要是系统菜单区域，提供收拢、铆钉固定等UI特效；内部菜单采用Outlook风格手风琴样式，各滑动项内部再嵌入树状展开层级菜单，实现样式美观、无限层级的菜单展现；
* Bottom：底部主要放置一些实时的操作信息，左边是一个AJAX请求进度条；之后区域是一个操作提示信息显示区域：如操作成功或错误异常提示信息显示；之后是一个通过持续集成工具自动替换生成的系统构建版本信息显示，可以直观的让用户查看到系统构建版本信息以便于问题反馈；最右侧是一个基于服务器时间初始化的系统时间信息显示区域；
* Center：主业务功能操作区域，支持多功能多标签同时切换操作，即左侧点击一个菜单项新增一个标签功能项，各标签功能页面基于iframe加载互不干扰可独立操作刷新关闭等；（当前截图是Center区域内部嵌套了一个Layout布局界面，所以稍显更复杂）
* Right：本框架暂时未启用区域，可考虑设计为右侧收拢隐藏面板，记录显示页面Javascript Debug信息

![ui-layout](images/ui-layout.gif)

## 多层次Tabs面板

按照菜单功能、操作功能、数据项、数据项属性等切分，设计为多层面标签面板风格，基本原则：

尽量以Tabs方式展现同级别的操作内容，如数据列表Tab、多个数据编辑Tab、添加数据Tab等，尽量回避以单一Dialog方式呈现数据界面，主要好处是可以方便用户同时操作多个业务功能，不用来回关闭窗口，可以方便的实现多业务数据对比参考、复制/粘贴等操作。

当然与此同时，比起单一的数据编辑操作，由于整个界面以AJAX模式并且加载大量相同业务功能界面，因此开发过程中要充分考虑多次加载相同JSP页面而导致的各页面元素的交互冲突问题，如id属性、Javascript变量/方法、元素定位等，这也是框架封装各组件的一个目的，尽量把相关id属性、Javascript元素定位等逻辑以随机处理封装到标签实现中，从而简化页面开发的复杂度。

![ui-tabs](images/ui-tabs.gif)

## List列表界面设计

列表界面主要以Bootstrap风格，结合jqGrid组件提供数据查询和列表显示支持，除了借助jgGrid标准的一些高级特性和对jqGrid进行定制化扩展增强，实现一些高级的查询和显示特性支持。

上方可以看做是Toolbar风格，左侧放置主要业务操作按钮，中间为常用快速查询区域，右侧放置一个“展开/收拢”按钮，可以Toggle一个高级操作区域。设计建议：

* 尽量在Toolbar区域放置最常用的按钮和查询，简洁的一行显示，把一些少有的、高级的操作按钮或查询条件放置到高级操作区域

多维度的查询功能支持，借助几个层次的查询支持，基本可以为用户提供快速高效、功能强大的查询支持。如图示：

* 1区域主要以简洁的形式放置常用快速查询，如学号、姓名等
* 2区域以Toggle形式扩展查询条件，主要放置一些复杂的区间段、多选项等查询
* 3区域是基于jgGrid的filterToolbar增强封装的表格列数据快速过滤
* 4区域是基于jgGrid的searchGrid增强封装的表格数据高级组合查询，可以实现多条件And/Or的组合数据查询

jqGrid组件可参考其官方[![link](images/link.gif)Wiki文档](http://www.trirand.com/jqgridwiki/doku.php?id=wiki:jqgriddocs)和[![link](images/link.gif)Demo样例](http://trirand.com/blog/jqgrid/jqgrid.html)
基于jqGrid组件，框架主要扩展增强点：

* 整合jquery.pagination组件实现更方便的翻页支持
* 将前端查询表单参数转换为后端数据查询结构，详见[分页排序代码实现](https://github.com/xautlx/s2jh/tree/master/core-service/src/main/java/lab/s2jh/core/pagination)
* 基于jqGrid数据列表提供通用的数据导出功能
* 与其他组件整合实现jqGrid根据外部区域size调整自动宽度更新

![ui-list](images/ui-list.gif)

## Edit编辑界面设计

* 结合各标签表单组件的组合使用和Bootstrap样式布局
* 基于JQuery Validation进行表单校验，详见框架[对于Form/Data Validation的增强](CustomizeTags#wiki-formdata-validation)
* 基于<s:hidden name="version" />进行数据修改的乐观锁控制
* 基于<s:token />进行表单重复提交处理控制，并对默认Struts Token机制进行扩展处理，具体可参考ExtTokenInterceptor
* “保存”按钮一般用于连续编辑，点击后会刷新当前Tab以便保存数据后继续编辑其他Tab数据内容；“保存并关闭”则保存数据后关闭当前Tab

![ui-edit](images/ui-edit.gif)

## 其他典型组合UI界面

* 下拉框级联选取操作,参考样例中的biz:regionselect标签设计实现：

![ui-cascade](images/ui-cascade.gif)

* 弹出查询选取回显组合处理,参考样例中的biz:xxbjinput，biz:xsinput，biz:xxinput等标签设计实现：

![ui-selection](images/ui-selection.gif)
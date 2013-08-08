## 概要说明

框架在进行基础功能设计时，为了便于理解和通用性，尽量以最简化模型进行设计实现，如权限部分没有引入用户组、部门、角色继承等概念；公告通知没有引入群组消息或私信等概念，因此可能在实用性上面无法满足复杂业务需求，请自行参考扩展设计实现。

## 主要功能模块

以下列举框架中几个大的功能模块设计和实现，具体请参考各链接详细内容：

* [基于角色控制的权限设计](RBAC) - 基于RBAC模型的基础权限管理设计实现
* [数据操作审计](DataAudit) - 基于Hibernate Envers的专业数据操作审计支持
* [报表功能展示](Report) - 基于JasperReport的报表功能展示
* [Grid组件功能](Grid) - 功能强大丰富的表格Grid组件封装增强

## 菜单管理

进行菜单管理配置：

![function-menu](images/function-menu.gif)

## 参数配置

系统参数管理配置，并且框架扩展了Spring属性数据加载，除了从.properties文件加载属性还自动从数据表中加载覆盖属性值，具体可参考DynamicPropertyPlaceholderConfigurer：

![function-cfg](images/function-cfg.gif)

## 数据字典

常用于下拉框等类型的key-value数据配置：

![function-data-dict](images/function-data-dict.gif)

## 公告管理

用于面向整个系统用户层面的公告信息发布：

![function-pub-post](images/function-pub-post.gif)

![function-pub-post-list](images/function-pub-post-list.gif)

## 辅助管理-缓存控制

为了系统运行效率，系统会基于Hibernate和Spring的Cache支持尽可能缓存数据。
此功能主要用于直接修改数据库数据后，通知缓存框架移除选取范围的缓存数据从而加载最新数据库数据。

![function-util-cache](images/function-util-cache.gif)

## 辅助管理-日志控制

此功能主要用于在应用运行过程中动态修改Logger日志级别从而实现在线Debug调试系统日志信息以便实时进行一些线上问题分析排查。
在调低日志级别问题排查完毕后，最好把日志级别调整会预设较高级别以避免大量日志信息影响系统运行效率。

![function-util-logger](images/function-util-logger.gif)

## 错误日志

基于Logback的DBAppender把系统Exception记录到数据库，提供前端UI方便直观的查看错误日志信息并进行处理记录：

![function-error-log](images/function-error-log.gif)

## 登录日志

记录和查看用户登录、登出等信息：

![function-login-log](images/function-login-log.gif)

## 调试功能

在开发测试阶段，提供一些诸如“Struts配置”等辅助功能，一般在生产系统会屏蔽这些功能。


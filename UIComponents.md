## 概要说明

UI组件部分的设计主要基于JQuery/Bootstrap及相关插件，在尽量使用标准的Struts2标准标签的基础上，以bootstrap流行的DATA  API风格，添加框架定制的组件定义和扩展。如果能通过前端JS解决的问题尽量放到以JS扩展方式实现，当然也少量添加几个Struts2扩展 Tag以便于OGNL语法的利用。

## 设计思路要点

<a name="formdata-validation"/>
### 关于Form/Data Validation的处理

基于Javascript的前端表单校验和基于Java逻辑的服务端校验应该说都是非常重要的，前端校验可以有效的提升用户UI交互友好度，并且减少不必要数据校验目的的服务器交互；服务端校验则是评价一个系统安全性、健壮性的重要环节，因为对于Web应用来说其访问的便捷性也决定了其及其容易受到恶意用户的攻击，只需要熟悉基本的HTTP请求原理和工具，即可轻易绕过前端的数据校验直接对服务器发起非法数据请求。

对于前端来说有比较多成熟的Javascript/JQuery表单校验插件，如本框架选择的JQuery Validation。对于服务端校验，Struts层面有Struts Validator，但是总感觉非常繁琐；而现在开始流行的[![link](images/link.gif)JSR303 Bean Validation](http://jcp.org/en/jsr/detail?id=303)把数据校验移到更细粒度的业务层乃至实体层，如本框架选择的Hibernate Validator。

前标签也考虑到一些特殊情况而提供扩展的validator属性用于覆盖标签的自动化处理面说到前后端校验都非常重要，但是经常感觉二者存在烦人的阻抗，前端校验逻辑在相关JS组件中定义，服务端校验逻辑在相关XML文件或Java代码注解形式定义，这就很容易带来一个问题，有时前端校验逻辑改了忘了改后端逻辑，反之亦然。

由于框架引入Grid Inline编辑模式和Form表单编辑同时存在，也就额外提出一个需求：如何能较好的简化和保持Grid Inline Edit界面/Form  Edit界面和Java Validator保持一致性。因此框架采用发起一个额外的AJAX JSON请求（基于当前Entity定义通过Java反射机制，尝试根据属性的类型、JSR303 Validator注解、Hibernate Entity注解等自动组合生成JSON结构校验规则响应，具体实现可参考：PersistableController的buildValidateRules方法），获取服务端校验规则带入到Grid Inline Validation和Form Validation动态添加校验。 从实际效果来看这样的处理基本能从容应付九成以上的常见表单校验需求，当然尽量预留入口以便于自定义校验规则。

默认框架会自动根据规则对Grid Inline Edit和Form Edit提供校验处理，可通过对Grid添加editrulesurl:false或为form元素添加data-editrulesurl="false"属性来关闭自动化校验处理。

框架自动处理的校验包括如下方面：

* 基于Entity上面定义的属性类型、JSR303 Validator注解、Hibernate Entity注解，自动添加表单元素的数字/不为空/长度限制/格式/字段数据唯一性等一系列校验;

* 基于Entity定义的nullable=false定义，自动为表单元素label添加一个红色的星号标记;

* 基于Entity使用框架自定义的Meta注解，自动为对应表单元素label区域生成一个提示标记的tooltip提示信息;
 
 示例：   
    
```Java
    @MetaData(value = "电子邮件", tooltips = "可用于用户自助找回密码，接收系统通知等")
    private String email;
    
    @Email
    @Column(length = 128)
    public String getEmail() {
        return email;
    }
    
    @Size(min = 3, max = 30)
    @Column(length = 128, unique = true, nullable = false, updatable = false, name = "user_id")
    public String getSigninid() {
        return signinid;
    }
```
    
![ui-validation](images/ui-validation.png)


### Form表单数据的提交Confirm确认处理

对于一些简单的单一字段值校验，如唯一性/可用性等，可以采用JQuery Validation标准的remote方法实现。但是对于一些复杂业务逻辑表单，有些数据需要进行复杂的组合校验，并且有些校验属于预警类需要用户一个反馈是否确认提交表单，比如典型的销售单提交时一般需要检查一下当前的可售库存，如果发现可售库存紧张或没有了，这时一般需要反馈用户这些预警信息，由用户来confirm确认是否允许库存不足情况下超卖下单，如果用户取消则不会创建任何数据库数据而是停留在表单界面以便用户修改数据再次提交;如果用户确认继续，则自动继续提交表单创建数据。

用法示例：

```Java
    @MetaData("采购订单保存")
    public HttpHeaders doSave() {
        //先进行常规的must数据校验
    
        //检测本次提交表单没有用户已confirm确认标识，则进行相关预警校验检查
        if (postNotConfirmedByUser()) {
            List<String> messages = Lists.newArrayList();
            if (true) {//改成实际的可售库存校验逻辑，反馈到前端提示用户确认是否超卖
                messages.add("商品[123]库存紧张，可用库存量[2]");
                messages.add("商品[234]库存紧张，可用库存量[3]");
            }
            if (messages.size() > 0) {
                setModel(OperationResult.buildConfirmResult("销售单数据处理警告", messages));
                //直接返回使用户进行Confirm确认
                return buildDefaultHttpHeaders();
            }

            //所有must和confirm校验都通过，则进行业务数据提交
            super.doSave();
        }
```

## 主要UI组件介绍说明

以下组件说明主要对框架扩展的一些属性进行说明，插件本身的相关标准属性和用法请直接参考对应组件的官方文档或网上用法资料。文档目的是初步指导开发之用，除非必要不再对每个组件截图，建议直接运行应用实际体验各UI组件效果。文档只是扩展属性简要说明，具体用法可以通过属性搜索JS和JSP文件了解细节。

### 全局属性

<table>
  <tr>
    <td>WEB_ROOT</td>
    <td>当前Web应用ContextPath的JS变量</td>
    <td></td>
    <td>一般用于JS代码中组装URL</td>
  </tr>
</table>  

### Grid组件

框架基于jqGrid插件做了比较深层次的扩展，可点击 [Enhanced Grid](Grid) 查看有关组件的概要说明。

扩展属性列表：

<table>
   <tr>
      <td>editurl</td>
      <td>Inline保存数据提交请求URL</td>
      <td>editurl : WEB_ROOT + "/auth/user!doSave"</td>
      <td></td>
   </tr>
   <tr>
      <td>delurl</td>
     <td>Inline删除数据提交请求URL</td>
     <td>delurl : WEB_ROOT + "/auth/user!doDelete",</td>
     <td></td>
   </tr>
   <tr>
     <td>fullediturl</td>
     <td>新开Tab显示表单编辑界面的请求URL</td>
     <td>fullediturl: WEB_ROOT + "/auth/user!inputTabs"</td>
     <td>如果定义此属性，则双击表格行项触发此操作;如果对象编辑比较简单能够在Grid完成所有编辑，则无须定义此属性则双击触发表格行项编辑</td>
  </tr>
</table>  

### Tab标签组件

* Javascript参数定义：

```Javascript
            /**
             * 扩展bootstrap的tab组件支持ajax类型处理
             * @param href 三种参数模式：#abc 基本的bootstrap tab定位模式; #auto 自动基于内容区域div顺序匹配定位; url链接形式则表示点击AJAX异步加载
             * @param data-tab-disabled  主要用在添加数据时控制只有第一个标签项可用其余禁用，在第一个标签项保存后自动刷新整个Tab其余标签项可用。
             */
```

* 用法示例：

```HTML
<div class="tabbable tabbable-custom tabbable-secondary">
    <ul class="nav nav-tabs">
        <li class="tools pull-right"><a href="javascript:;" class="btn default reload"><i class="fa fa-refresh"></i></a></li>
        <li class="active"><a data-toggle="tab"
            href="${base}/auth/user!edit?id=<s:property value='#parameters.id'/>&clone=<s:property value='#parameters.clone'/>">基本信息</a></li>
        <li><a data-toggle="tab" datia-tab-disabled="<s:property value='%{!persistentedModel}'/>"
            href="${base}/auth/user!roles?id=<s:property value='#parameters.id'/>">角色关联</a></li>
        <li><a data-toggle="tab" data-tab-disabled="<s:property value='%{!persistentedModel}'/>"
            href="${base}/auth/user!privileges?id=<s:property value='#parameters.id'/>">权限汇总</a></li>
    </ul>
</div>
```

### 日历选取组件

* Java参数定义：

```Java
    /** 
     * 日期格式，支持几个预定义格式属性值：date=yyyy-MM-dd, timestamp=yyyy-MM-dd HH:mm:ss 
     * 其余则按照 @see DateFormat 提供格式字符串即可
     */
    protected String format = "yyyy-MM-dd";

    /**
     * 在通过OGNL未获取到对应的日期值的情况下，是否默认初始化为当前系统时间
     */
    protected Boolean current = Boolean.FALSE;

    /**
     * 基于当前日期的一个偏差值，格式示例：+30d:当前30天之后，-1m：当前一个月之前，+1y: 当前1年之后
     */
    protected String offset;
```

* Javascript参数定义：

```Javascript
            /**
             * 日期选取组件：'.date-picker'
             * @param data-timepicker 布尔值标识是否支持时分选取
             */
```

* 用法示例：

```HTML
            <div class="form-group ">
                <div class="input-group input-medium">
                    <span class="input-group-addon">开始日期</span>
                    <s3:datetextfield name="dateFrom" offset="-30d" />
                </div>
            </div>
            <div class="form-group">
                <div class="input-group input-medium">
                    <span class="input-group-addon">截止日期</span>
                    <s3:datetextfield name="dateTo" current="true" />
                </div>
            </div>
```

### 日期区间段选取组件

* Javascript参数定义：

```Javascript
            /**
             * 日期区间段选取组件：'input.input-daterangepicker'
             */
```

### 树形结构数据下拉选取组件

* Javascript参数定义：

```Javascript
            /**
             * 基于zTree封装下拉树形结构数据选取组件
             * @param data-url AJAX请求URL地址，返回zTree结构的JSON数据
             * @param data-position 基于jQuery UI position的位置参数
             */
```

*  Grid Inline编辑模式用法示例：

```Javascript
            editoptions : {
                dataInit : function(elem, opt) {
                    $(elem).treeselect({
                        url : WEB_ROOT + "/myt/md/category!categoryList"
                    });
                }
            },
```

* Form表单编辑模式用法：

```HTML
                <div class="form-group">
                    <label class="control-label">商品类别</label>
                    <div class="controls">
                        <s:textfield name="category.display" data-toggle="treeselect"
                            data-url="%{#attr.base+'/myt/md/category!categoryList'}" />
                        <s:hidden name="category.id" />
                    </div>
                </div>
```

### tooltips组件

```Javascript
            /**
             * tooltips组件: .control-label[data-tooltips]
             * 目前主要用在表单元素提示信息显示
             * @param data-tooltipster-position 控制显示位置，默认top
             */
```
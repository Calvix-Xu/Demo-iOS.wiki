**友金所iOS开发编码及命名规范1.0**

修订人：赵汉军([*zhaohjg@yonyou.com*](mailto:zhaohjg@yonyou.com))

最后修订日期： 2017/01/20

目录  
* [1. 目的](#perpose)	
* [2. 适用范围](#2)  
* [3. 编码规范](#3)  	
  * [3.1 布局	](#3.1)  
     * [3.1.1 头文件布局](#3.1.1)  	
     * [3.1.2 类布局](#3.1.2)  	
  * [3.2 文件	](#3.1)  
  * [3.3 注释（建议使用VVDocumenter）](#3.3)  	
     * [3.3.1 保留字	](#3.3.1)  
     * [3.3.2  #pragma mark标记](#3.3.2)  	
     * [3.3.3  #warning 警告	](#3.3.3)  
     * [3.3.4  类注释	](#3.3.4)  
     * [3.3.5 方法注释	](#3.3.5)  
     * [3.3.6  属性注释](#3.3.6)  	
     * [3.3.7  其他注释](#3.3.7)  	
  * [3.4 编码排版格式	](#3.4)  
  * [3.5 命名规范](#3.5)  	
     * [3.5.1 方法](#3.5.1)  	
     * [3.5.2 变量](#3.5.2)  	
     * [3.5.3 常量](#3.5.3)  	
     * [3.5.4 类	](#3.5.4)  
  * [3.6 代码服用和容错性	](#3.6)  
* [4. 优秀的代码规范参考	](#4)

<span id="perpose"></span>

# perpose
# 1、目的 


统一规范XCode编辑环境下Objective-C及Swift的编码风格和标准


 
<span id="2"></span>
2、适用范围
===========

** **适用于所有用Objective-C及Swift语言开发的项目。

** **
<span id="3"></span>
3、编码规范
===========
<span id="3.1"></span>
3.1、布局 
----------

程序布局的目的是显示出程序良好的逻辑结构， 高程序的可读性和可维护性。
更重要的时，统一的程序布局和编程风格，有助于 高整个项目的开发质量，开

ᨀ
<span id="3.1.1"></span>
### 3.1.1 头文件布局 

**顺序为:**

> 文件引用(Framework 等)

> 类引用

> 宏定义

> 常量

> 枚举

> 类定义

例子:

``` 
 //**文件引用**
 #improt <Foundation/Foundation.h>;
 
 //类引用
 #import “DVHomeViewController.h”
 
 //宏定义
 #define kCircleOfFriends @"circleOfFriends.archiver"
 
 //枚举，类型定义
 typedef enum
 {
    YMLikeType = 1,//喜欢
    YMCommentType = 2,//评论  
	YMMentionType = 3,//爱特
    YMSysMsgType = 4//系统消息
 }YMInformationType;

 //类定义
 @interface YMMessageCell : UITableViewCell
 @property
 @implementation YMMessageCell
 @synthesize
```
 `注:在引用类时。尽量避免在.h 文件中引用，应使用@class 进行类声明，在.m
 文件 中再#import 头文件`
<span id="3.1.2"></span>
### 3.1.2 类布局

**顺序为:**

> 内存警告方法
>
> 生命周期方法(以生命周期方法的执行顺序反向排序)
>
> 初始化方法
>
> UI 操作方法
>
> 事件处理方法
>
> 数据操作方法
>
> 回调,代理方法

例子:
```
 //初始化  
 - (id)init;  
 - (void)didReceiveMemoryWarning  
 - (void)dealoc  
 - (void)viewDidDisappear  
 - (void)viewWillDisappear  
 - (void)viewDidAppear  
 - (void)viewWillAppear  
 - (void)viewDidLoad  
 
 //UI 操作方法  
 - (void)refreshProfileDetailsUI; //事件处理方法  
 - (void)showProfileVC:(id)sender; //数据操作方法  
 - (void) disposeDataSource;  
 
 //回调，代理方法
 - (NSInteger)numberOfSectionsInTableView:(UITableView *)tableView
 
 -(void)tableView:(UIT ableView*)tableViewdidSelectRowAtIndex
 Path:(NSIndexPath *)indexPath
```
<span id="3.2"></span>
3.2、文件
----------

 1) 项目文件必须使用一个有意义的名字且前缀以“项目简称”。

 例如：XCcode中下拉刷新的项目文件被命名为’LASPullDownRefresh.h’。

 2) 公共文件统一命名为’项目简称+Public.h’。任何文件的命名尽量不要以中文命名。

 3) 对于文件的目录要按如下结构创建：(统一用实体文件夹创建，再拖进项目中)

> ├── Frameworks（系统框架）
>
> ├── CustomView（自定义View及控件）
>
> ├── Category （分类及扩展）
>
> ├── Global （全局类，例如：pch文件以及全局.h头文件）
>
> ├── Tool （工具类文件夹，存放封装的一些全局可实用的类）
>
> ├── Parent （父类文件夹，例如导航栏，控制器，model，View的父类）
>
> ├── NetWork （数据请求模块文件夹）
>
> ├── Resource （资源文件夹）
>
> ├── Plist (plist归档等文件)
>
> ├── Other (其他文件)
>
> ├── Module （项目模块文件夹）
>
> ├── Contronller （控制器）
>
> ├── View
> （View以及自定义Cell、及使用不超过两个的自定义控件及View）
>
> ├── Model (或者按照实际需求增加ViewModel层)
>
> ├── Help(帮助文件所在路径)（可选）

4) 图片尽可能放在Assets.xcassets文件夹，并且按模块功能分类管理。
<span id="3.3"></span>
3.3、注释（建议使用VVDocumenter）
---------------------------------

> ** **
>
> 1) 注释可以采用’ /\* \*/ ’和’ // ’两种注释符号，涉及到多行注释时，尽量使用’ /\* \*/ ’。
>
> 在Xcode8及以上版本中 "Command + /" 为//注释 "Option（Alt） + Command
> +／"为文本注释
>
> 注释快捷键失效请参考一下链接文章（[*http://www.cnblogs.com/someonelikeyou/p/5889196.html*](http://www.cnblogs.com/someonelikeyou/p/5889196.html)）
>
> 2) 对于一行代码的注释可放在前一行及本行上，不允许放在下一行，更不允许在一行语句的中间加入注释。

<span id="3.3.1"></span>
### 3.3.1、保留字

> Objective-c语言的保留字或关键词应全部使用小写字母，除下表中保留字外，private、protected、public、在类型说明中也作为保留字使用。还有nonatomanic,retain,readwrite, readonly等也有特殊的使用场合。

| \_Bool   | \_Complex | \_Imaginary | auto     | break    |
|----------|-----------|-------------|----------|----------|
| bycopy   | byref     | case        | char     | const    |
| continue | default   | do          | double   | else     |
| enum     | extern    | float       | for      | goto     |
| if       | in        | inline      | inout    | int      |
| long     | oneway    | out         | register | restrict |
| return   | self      | short       | signed   | sizeof   |
| static   | struct    | super       | switch   | typedef  |
| union    | unsigned  | void        | volatile | while    |
<span id="3.3.2"></span>
### 3.3.2、 \#pragma mark标记

> 在方法布局中应搭配上\#pragma mark 标记进行代码分段**（**\#pragma mark与方法之间空1行）  
> 例子：  

```
 #pragma mark – 初始
 - (void)initViewController;

 #pragma mark – UI操作
 - (void)disposeRefreshTableView;

 #pragma mark – 事件处理
 - (void)showProfileVC:(id)sender;

 #pragma mark – 数据操作
 -(void)disposeDataSource;

 #pragma mark – UITableView dataSource

 #pragma mark – UITableView delegate
```
<span id="3.3.3"></span>
### 3.3.3、 \#warning 警告

> \#warning 用于标记需要修改的地方，方便定位错误

<span id="3.3.4"></span>
### 3.3.4、 类注释

```
 /**
 *@brief 设置页面的Cell
 *@param titleLabel描述文本
 *@param contentLabel 内容文本
 *@param userAvatarImageV 用户头像
 *@param pushSettingSwc 推送开关
 */
```
<span id="3.3.5"></span>
### 3.3.5、 方法注释

> /\*\*
>
> \*@brief 方法作用描述
>
> \*@param 参数描述
>
> \*@return 返回参数的描述
>
> \*/

<span id="3.3.6"></span>
### 3.3.6、 属性注释

> 私有变量的注释:
>
> 方法里面的局部变量的注释:
>
> 属性注释使用(写在属性的后面)：/\*\*&lt; XX数组 \*/、/\*\*&lt; XX按钮
> \*/、/\*\*&lt; XX变量\*/等
>
> 如果属性不同的值所表达的不同的意思，需要写出来，如：
>
> /\*\* 请求的状态变量：枚举类型 1：正在请求 2：请求失败 3：请求成功 \*/
>
> @property (nonatomic, assign) ModelStatus modelStatus;

<span id="3.3.7"></span>
### 3.3.7、 其他注释

> 其它的注释统一使用双斜杠
>
> 例如：方法里面的局部逻辑的注释:

<span id="3.4"></span>
3.4、编码排版格式
-----------------

1)  使用制表符（TAB）。

2)  if else for while switch 等语句自占一行，无论执行语句多少都要加{}；

例子：
```
if(success){
    i++;
}
```
3)  if else 语句嵌套不可超过三个，一个方法里 if 语句不可超过3个

反例：
```
if(i == 0){
    if(y == 0){
        if(j == 0){
        
        }
    }
}else if(i == 1){
    if(y == 1){
        if(j == 1){

        }
    }
}else if(i == 2){
    if(y == 2){
        if(j == 2){

        }
    }
 }
```
`说明：过多的判断语句嵌套会导致代码可读性变差，不利于维护和执行效率。当判断过多时。应当使用switch 进行判断`

4)  空格的使用

<!-- -->

a)  除’ , ’外，其它双目操作符应与它们的操作数用空格隔开。

 例如
```
i=i+1; //错误的写法，操作符两端没有空格

i = i + 1; //正确的写法，

if(a&gt;b) //错误的写法，逻辑判断符号两端没有空格

if(a &gt; b) //正确的写法
```
b)  .h中协议&lt;&gt;前面有一个空格。

c)  .h中成员声明时，类型与变量之间有至少1个空格。\*号靠近变量，不靠近类型。

d)  @property后留1个空格，（）里面，逗号紧跟前一变量，与后一变量之间留1个空格。（）外面，先留1个空格，再声明属性。

e)  返回类型与\*之间留1个空格，方法参数中返回类型与\*之间留1个空格。

<!-- -->

5)  每行只能有一个语句

 例如
 ```

 //不正确写法
 NSUInteger objectIndex, stuffCount;
 //或
 objectIndex = objectIndex + 10, stuffCount = stuffCount + 20;
 //或
 @synthesize MyView, MyLabelView;

 //正确写法
 NSUInteger objectIndex;
 NSUInteger stuffCount;
 //或
 objectIndex = objectIndex + 10;
 stuffCount = stuffCount + 20;
 //或
 @synthesize MyView;
 @synthesize MyLabelView;
```
6)  关于空行

a\) .h中的空行

> * 文件说明与头文件包含(\#import)之间空1行
* 头文件包含(\#import)之间，如果需要分类区别，各类别之间空1行。
* 头文件包含(\#import)与@class之间空2行。
* @interface与@class之间空1行。
* 头文件{}里面，空1行开始声明对象成员，如果需要分类区别，各类别之间空1行。
* 头文件{}外，空1行书写属性，如果需要分类区别，各类别之间空1行。
* 属性下面空1行开始写方法，如果需要分类区别，各类别之间空1行。
* 方法完成后，空1行@end。
* 如果需要声明protocol，空2行接着写。通常protocol写在@end后面，但是声明在@interface之前。

@option clickbutton：（customview \*）con

b\) .m中的空行

>* 文件说明与头文件包含(\#import)之间空1行
* 头文件包含(\#import)之间，如果需要分类区别，各类别之间空1行。
* @implementation和@synthesize之间空1行,
如果需要分类区别，各类别之间空1行。
* @synthesize与方法之间空1行。
* 方法与方法之间空1行。

c\) 方法里面的空行

>* 变量声明后需要空1行，如果需要分类区别，各类别之间空1行。
* 条件、循环，选择语句，整个语句结束，需要空1行。
* 各功能快之间空1行。
* 最后一个括弧之前不空行。
* 注释与代码之间不空行。
* \#pragma mark 与方法之间空1行。

d\) 每行代码最多不得操作100个字。设置如下：Xcode =&gt; Preferences =&gt;
TextEditing

> =&gt; Page Guide at column /输入 100即可。

<span id="3.5"></span>
3.5、命名规范
-------------

<span id="3.5.1"></span>
### 3.5.1、方法

1)  方法中的参数：第一个参数名称要从函数名称上携带出来，第二个参数的首字母小写，多个单词组合时，后面单词首字母大写。参数有别名时，参数别名与参数名一致，但参数名前缀以\_。参数别名与前一参数保留1个空格。参数无别名时，以有意义的字母命名。

> 例如：
>
> - (void)myFunctionWithSizeA:(CGSize)sizeA sizeB:(CGSize)\_sizeB;

1)  代理方法中必须有传递本身的参数

> 例如以下代理方法中的tableView参数：

- (UITableViewCell \*)tableView:(UITableView \*)tableView
cellForRowAtIndexPath:(NSIndexPath \*)indexPath

1)  在申明代理方法中如代理方法可选，则必须加入Optional来标示。

<span id="3.5.2"></span>
### 3.5.2、变量

1)  变量必须起有意义的名字，使其他组员可以很容易读懂变量所代表的意义，变量命名可以采用同义的英文命名，可使用几个英文单词，第一个单词首字母小写，其他单词首字母大写。

> 例如：
>
> NSString \*username;

1)  对于一些特殊类型的变量，命名时要带上类型，如NSArray
    的变量命名为xxxArray，其他的如xxxDictionary，xxxSize等。这样就可以从名称上知道是什么类型的变量。千万不能将NSArray的变量命名为xxxDictionary。

2)  对于要和interface
    builder关联的的输出口变量，命名时要后缀以特定的控件名。

> 例如：
>
> IBOutlet UILabel \*userNameLabel;

1)  对于使用c语言形式声明的变量，一些特定类型可采用一定的简写：

> 例如：
>
> 指针类型：P
>
> 结构体类型：Rec
>
> 数组类型：Arr
>
> Core Graphic：CG
>
> 等。
>
> 循环控制变量通常使用单一的字符如：i、j、k等。使用有意义的名字，如objectIndex也是可以的。

1)  私有实例变量前加一个下划线，如\_myPrivateVarible。

2)  枚举变量也要有相应的前缀来区分不同的enum变量。比如苹果公司的一个enum。

> 例如：
>
> typedef enum CGPathDrawingMode CGPathDrawingMode;
>
> /\* Drawing modes for text. \*/
>
> enum CGTextDrawingMode
>
> {
>
> kCGTextFill,
>
> kCGTextStroke,
>
> kCGTextFillStroke,
>
> kCGTextInvisible,
>
> kCGTextFillClip,
>
> kCGTextStrokeClip,
>
> kCGTextFillStrokeClip,
>
> kCGTextClip
>
> };

<span id="3.5.3"></span>
### 3.5.3、常量

> 1\) 避免在程序中直接出现常数，使用超过一次的应以宏定义的形式来替代。
>
> 2)
> 常数的宏定义应与它实际使用时的类型相一致。如以3.0来定义浮点类型，用3表示整型。
>
> 3\) 常量的命名应当能够表达出它的用途，并且用大写字母表示。
>
> 例如：
>
> CGFloat const PI = 3.1415926;

<span id="3.5.4"></span>
### 3.5.4、类

> 1)
> 所有的类名，接口名(Protocol)均以大写字母开头，多单词组合时，后面的单词首字母大写。类，接口名必须是有意义的。
>
> 2\) 继承自UIView的类以View结尾。
>
> 例如：
>
> OperatorUsersInfomationView，LabelView等。
>
> 3\) 继承自ViewController的类以viewController结尾。
>
> 例如：
>
> HomePageViewController，LoginViewController等。其他类推。
>
> 4\) 所有保存数据的实体以Model结尾。
>
> 例如：
>
> UserModel，

<span id="3.6"></span>
3.6、 代码服用和容错性
----------------------

1常用的代码必须写成宏。

2常用的方法必须封装成工具类。

3一个方法不能实现多个功能或多个操作。

4有返回值的方法中，每一个退出点都需要有返回值。

5有参数的方法中要对输入参数的正确性和有效性进行检查。

6对象赋值之前必须判断值是否为空。

7方法的参数不能过多。

8为了适配32，64为CPU，int 类型和 float 类型优先使用 NSInteger 和 CGFloat

9测试数据必须在测试结束后及时删除。

10
Appdelegate等代码逻辑较为复杂等类可用类扩展的方式模块化分类，例如Appdelegate+Notification。

<span id="4"></span>
4、 优秀的代码规范参考
======================

纽约时报APP的代码规范

https://github.com/NYTimes/objective-c-style-guide


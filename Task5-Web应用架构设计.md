一．	项目介绍
本项目针对二手物品交易的买卖需求以及二手物品不易于交易的特点，我们提议建立一个二手物品买家与卖家实现商品信息交互、购买以及售后处理为一体的平台，设计一个二手物品交易系统，主要采用springMVC和mybatis来实现具体应用架构。
二．	应用架构及其特征
1.	层次架构
![](https://github.com/Dan-XDU/WE-1007/blob/master/screenshots/springmvc.jpg)
项目采用SpringMVC模式进行分层设计，SpringMVC是Spring框架的一个模块，两者无需通过中间层进行整合。SpringMVC是一个基于mvc的web框架。 

首先用户发起请求到前端控制器(DispatcherServlet)， 前端控制器请求HandlerMapping查找 Handler，可以根据xml配置、注解进行查找 。处理器映射器HandlerMapping向前端控制器返回Handler ，前端控制器调用处理器适配器去执行Handler， 处理器适配器去执行Handler ，Handler执行完成给适配器返回ModelAndView 。
处理器适配器向前端控制器返回ModelAndView，ModelAndView是springmvc框架的一个底层对象，包括Model和View 。前端控制器请求视图解析器去进行视图解析，根据逻辑视图名解析成真正的视图(jsp) ，视图解析器向前端控制器返回View ，前端控制器进行视图渲染，视图渲染将模型数据(在ModelAndView对象中)填充到request域 
前端控制器向用户响应结果。
 ![](https://github.com/Dan-XDU/WE-1007/blob/master/screenshots/mvc.jpg)
就本项目而言，三层架构中，UI层采用MVC框架。即MVC将UI层再度分化，分成M、V、C三部分，M是模型层，是应用程序中用于处理应用程序数据逻辑的部分；V是视图层，用户与系统交互的界面，应用程序中处理数据显示的部分；C是控制器，即应用程序中处理用户交互的部分，负责从试图读取数据，控制用户输入，根据请求将模型与视图匹配起来并向模型发送数据。
M层中定义了实体类：商品，订单，用户，评价，发布信息等类。
V层中为用户可见的界面：首页，注册，登录，个人信息修改，订单信息，商品信息等界面，用于人机交互。
C层通过servlet及filter实现。
2.	集成架构
![](https://github.com/Dan-XDU/WE-1007/blob/master/screenshots/%E4%B8%89%E5%B1%82%E6%9E%B6%E6%9E%84.jpg)
集成架构是Web应用和外部系统或内部系统的集成。包括展示层面、应用逻辑层面、内容层面三个方面。
 
数据访问层：主要是对原始数据（数据库或者文本文件等存放数据的形式）的操作层，而不是指原始数据，也就是说，是对数据的操作，而不是数据库，具体为业务逻辑层或表示层提供数据服务．
业务逻辑层：主要是针对具体的问题的操作，也可以理解成对数据层的操作，对数据业务逻辑处理，如果说数据层是积木，那逻辑层就是对这些积木的搭建。
表示层：主要表示WEB方式，也可以表示成WINFORM方式，WEB方式也可以表现成：aspx，如果逻辑层相当强大和完善，无论表现层如何定义和更改，逻辑层都能完善地提供服务。
3.	面向数据的架构
      MyBatis是支持定制化 SQL、存储过程以及高级映射的优秀的持久层框架，其主要完成封装JDBC操作和利用反射打通Java类与SQL语句之间的相互转换。主要特点就是能够解除SQL与程序代码的耦合，执行SQL语句时对输入输出的数据管理更加方便。
      MyBatis功能架构分为三层：
        API接口层：提供给外部使用的接口API，开发人员通过这些本地API来操纵数据库。接口层一接收到调用请求就会调用数据处理层来完成具体的数据处理。
数据处理层：负责具体的SQL查找、SQL解析、SQL执行和执行结果映射处理等。它主要的目的是根据调用的请求完成一次数据库操作。
基础支撑层：负责最基础的功能支撑，包括连接管理、事务管理、配置加载和缓存处理，这些都是共用的东西，将他们抽取出来作为最基础的组件。为上层的数据处理层提供最基础的支撑。
  
Sqlsession作为Mybatis的工作的顶层API接口，作为会话访问，完成增删改查的功能。
Executor为Mybatis的执行器是整个层次的核心，负责SQL动态语句的生成和查询缓存的维护。
StatementHandler负责处理JDBC的statement的交互，包括对其设置参数，以及将JDBC返回的resultSet结果转换成List。
parameterHandler负责根据传递的参数值，对Statement对象设置参数。
ResultSetHandler将resultSet集合转换为List。
TypeHandler<T>负责JDBCType与javaType之间的数据转换。
Statement生成的结果集向ResultSet返回。

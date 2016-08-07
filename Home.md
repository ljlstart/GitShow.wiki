## gitlab优化技术方案  
**2016.8.5 京介创建**  

## 技术方案结构  
|序号|标题|备注|  
|----|----|----|  
|1|项目背景||  
|2|名词解释||  
|3|现状分析|业务现状|  
|4|目的|意义|  
|5|技术方案||  
|5.1|业务流程 & 可行性分析||  
|5.2|系统架构||  
|5.3|技术关键点||  
|5.4|技术风险点||  
|6|项目排期|||



## 项目背景  
以解决gitlab多人合作开源项目的开发人员对项目整体的把控需求为核心，根据开源项目整体开发流程，版本发布时所做的必要步骤，挖掘这些步骤中能够简化的部分，使开发者们能够专注于开发新功能，解决bugs，提升开发者们的效率。需求提出方：weex团队（鬼道、渚薰），潜在使用人群：中间件团队的开发者。  

## 名词解释  
merge request：请求合并分支   
issues：对项目提出的问题  
release note：版本发布时填写的发布内容，一般为版本新特性等信息  
tag：版本标签  
changelog：每次版本迭代变化release note汇总  

## 现状分析（业务现状）  
Gitlab：没有项目总览，无法把控项目整体情况，项目版本发布没有维护release note，无法查看版本间新增特性，以及bug修复情况。  
Github：除大型开源项目如angular，weex等项目之外，很少有项目维护版本发布时的release note与changelog，导致大部分项目无人问津。  
Mvnrepo：只有各个版本的版本号，没有版本号之间的差异性信息。  
gitlab个性：没有项目总览入口，merge request，issues都散落在各个页面  
共性：人工维护release note与changelog的成本太高，按照一个人打字速度每分钟120个字符来计算，不包括查找版本间差异信息的时间，写完一个版本的release note需要约20分钟。
需要编写的release note：  
![release note raw](http://img4.tbcdn.cn/L1/461/1/6a33a3e87b047bceb2add6d26e2514a635027a8d)  
release note展示效果：  
![release note](http://img4.tbcdn.cn/L1/461/1/02a4e1fb5eea9bd5d2944b01ab515cd2c60a0cb0)    
现在开发者写一份标准的release note，需要去查询这次版本发布和上次版本发布之间的差异，再人工总结变化，会大大增加开发者编写文档的难度。  

## 目的  
1. 增加gitlab项目管理者与开发人员对项目整体情况的把握  
2.	提供一个合理的，标准的commit message语义规则，使得commit信息语义化，结构化  
3.	提供一份自动生成的release note，减少版本发布时的工作量，节省人工输入成本   



## 技术方案  
### 整体业务流程  
![整体业务流程图]()  
业务主要分为4块  

**登录模块流程**  
![登录视觉图](http://img4.tbcdn.cn/L1/461/1/86d44fe08db180080c4fad21dc83f919e166576e)  
1. 输入用户邮箱与密码  
2. 后台通过邮箱与密码从gitlab获取该用户token  
3. 计算该token的md5之后，将token与md5值存入数据库  
4. 将md5值放入用户cookie  
5. 用户再次登录，通过md5值来从数据库获取token  //todo 删了1-5条  
登录流程：  
![登录模块流程](http://img2.tbcdn.cn/L1/461/1/85c7e2d1d0ba6e19faa7a5a25ba338fd7a96c390)  

**显示用户参与项目**  
![用户主页图](http://img2.tbcdn.cn/L1/461/1/bcf6249ee768a2db62dec8cc1e7ec0aa94da75fa)  
1. 使用用户token请求gitlab  
2. 返回用户参与项目并返回  
![用户参与项目参数规约]()  

**显示项目总览 & punch card**  
![项目总览图1](http://img4.tbcdn.cn/L1/461/1/41949172da2a9d4442fbca11041399e1fd9b7d1a)  
![项目总览图2](http://img3.tbcdn.cn/L1/461/1/e6720d05980db2edcfd88664336d2251da16424e)  
![项目总览图3](http://img1.tbcdn.cn/L1/461/1/544158611d5aeec6018fa255e954e2ab77d2221e)

![punch card图](http://img3.tbcdn.cn/L1/461/1/28a0ff6b7242e1cbde152d4854029c4f5b59b59c)  
1. 使用项目id请求数据库    
2. 返回数据  
3. 用户觉得数据不够实时，选择触发一次同步  
4. 后台与gitlab同步  
5. 刷新页面，显示新数据  
项目总览流程：  
![项目总览 & punch card流程](http://img1.tbcdn.cn/L1/461/1/c954429bc64c637479e25ba2a4027ab2a14c2bf3)  
![项目总览参数规约]()  

**生成release note**  
commit message模型约定  
为了使项目reviewer查看提交包含什么改变，并参考多个github项目如angular，weex的commit message，现约定commit message结构化规则如下  
![commit message结构化规则](http://img1.tbcdn.cn/L1/461/1/238638d12d900497857854d0b4abc6868f80fe4f)  
几个符合标准的commit message例子  
  * bug fix(android)fix toolbar #123  
  * new feature(ios)add new botton  
  * 自定义commit类型(自定义commit影响范围)具体内容  

![release note图]()
1. 使用项目id & 用户token请求gitlab  
2. 获取项目最新tag  
3. 根据最新tag里的commit时间，从数据库中筛选出master分支中commit时间小于该时间的commit  
4. 根据commit message规则，生成release note结构的json传给前台  
5. 前台解析json数据，拼装成release note的markdown文档  
6. 如果用户认为数据不够实时，则可以立即触发一次同步  
![release note流程图](http://img1.tbcdn.cn/L1/461/1/32dbb38a1ac08b3f0bad14e5a06a9f173bfcf409)  
![release note参数规约]()  

### 系统架构  
根据我们的业务流程，可以将后台分为7个功能模块，上层模块只负责调用下层模块，保证后台结构清晰    
![系统架构图](http://img4.tbcdn.cn/L1/461/1/985ee20e1757abe6258d340a57f6b64dae909788)  
1. 登录校验模块  
  * 负责解析cookie中的md5值，通过数据库交互模块来获取用户token  
  * 负责获取用户token，并存入数据库  
    - 通过数据拼装模块生成请求url  
    - 通过gitlab交互模块获取response  
    - 通过数据解析模块解析出用户的token  
    - 将用户token用md5加密后，将md5放入用户cookie，并将md5 & token存入数据库  
2. hsf provider模块  
  * 负责项目merge request 信息的生成  
    - 通过数据库交互模块，获取一定时间段的merge request  
    - 通过数据拼装模块，获取merge request的整合信息  
    - 通过数据库交互模块，在数据库任务表中增加该项目，或更新该项目的存活时间  
  * 负责项目issues 信息的生成  
    - 同上  
  * 负责项目简介信息的生成  
    - 通过数据库交互模块，统计出一定时间内merge request次数，issues次数，commits次数，涉及开发人员个数等信息  
  * 负责项目贡献排行榜数据生成  
    - 通过数据库交互模块，统计出一定时间内不同项目开发人员commit次数  
    - 通过数据拼装模块，获取格式化信息  
  * 负责项目punch card数据生成  
  * 负责项目release note信息生成  
    - 通过数据拼装模块生成获取项目最新tag的url  
    - 通过gitlab交互模块获取response  
    - 通过数据解析模块获取用户最新tag对应的commit  
    - 通过数据库交互模块获取在这次commit之后的master分支中的所有commit  
    - 通过数据拼装模块获取符合commit message格式的commit，并将符合要求的commit message，按照格式拼装成release note的json对象  
3. 数据拼装模块  
  * 负责请求url的拼接  
  * 负责response数据的组装  
4. 数据解析模块  
  * 负责解析gitlab下的不同接口中获取的信息  
5. 数据同步模块  
  * 负责定时同步gitlab中项目的commit，merge request，issues信息  
    - 通过dts平台配置定时任务，发送消息来通知同步进行  
    - 通过数据库交互模块，获取数据库任务表中存活时间大于当前时间的项目  
    - 通过数据拼装模块，获取需要同步数据的请求url  
    - 通过gitlab交互模块，获取response  
    - 通过数据解析模块，获取对应数据  
    - 通过数据库交互模块，将数据入库  
**由于阿里gitlab接口不支持按照时间段获取该时间段内的commit，merge request信息，所以需要在数据库表设计的时候将commit 生成的sha1值作为幂等参数，来保证commit入库的唯一性**  
6. 数据解析模块  
  * 负责解析从gitlab接口中获得的response信息  
7. 数据库交互模块  
  * 负责数据库各个表的增删查改操作  

### 技术关键点（关键节点）  
**前端分次请求数据**  

**数据安全**  

**数据库设计**  

**使用dts对项目同步的具体流程**  
![dts同步具体流程图](http://img4.tbcdn.cn/L1/461/1/d9da0b7f57252d26da3d6b866feabd20c38cafa1)  
0. 使用gitlab api，用http调用的方式获取信息  [gitlab api](http://gitlab.alibaba-inc.com/help/api/README.md)  
1. 以project_id，commit_id。。。等（//todo 全列出来）做幂等，保证相同数据只会在数据库保存一份  
2. 计算本次同步获取的数据，在数据库中的重复比例，动态调整下次同步获取数据的分页大小  
3. 通过数据分析，设置一个合理的项目同步时间间隔  
4. 超过一定时间没有使用我们服务，将不再对该项目进行同步，保证系统性能，减轻gitlab服务器端压力    

**数据监控 & 应急方案**  
1. 因为服务器端通过http请求访问gitlab的接口,所以在请求失败的情况下对gitlab返回的错误码打上Log,通过alimonitor定时的分析Log日志我们可得知gitlab服务器的运行状态.  
2. 频繁地向数据库请求数据也有可能造成服务器宕机,可以通过主备数据库方案进行解决.例如Mysql+Keepalive.
### 技术风险点  
1. Gitlab负载过重，过频繁请求API可能被拒绝或导致Gitlab崩溃（可控）  
解决方案：定时轮询Gitlab数据缓存到本地数据库  
2. 实现功能与性能优化工作量过大导致项目延期（可控）  
解决方案：首先实现功能点，然后将性能优化点进行分析确定优先级，按照优先级高的先处理原则进行工作，是在不能全部完成就采取降级方案（部分优化性能）  
3. 依赖第三方不稳定带来的问题（不可控但可优化，风险出现率小）  
解决方案：当第三方不稳定时，降级显示本地缓存数据，交互上友好提醒用户出了什么问题   

### 测试方案  
核心功能、服务的单元测试  

### 项目排期  
![项目排期图1](http://img2.tbcdn.cn/L1/461/1/939f39c0d59100306cc2748247059bf038601839)  

![项目排期图2](http://img1.tbcdn.cn/L1/461/1/95079551f158ff6f4e8f2290b233031e5607eba7)  

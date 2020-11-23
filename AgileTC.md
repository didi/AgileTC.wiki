## 平台介绍
调研了业界的一些用例管理平台（testlink/qc/禅道/云效等）后，整理了一个用例管理平台应该具备的基本功能：
![](https://dpubstatic.udache.com/static/dpubimg/7ad7eef0-0bbb-49c5-80fe-52aa192b02a9.png)

最终的系统架构：
![](https://dpubstatic.udache.com/static/dpubimg/9c9f72d5-0f00-443c-aa13-6fcbec687069.png)

## 使用方式
### 接入其他平台
agiletc嵌入到其他项目管理平台的难点主要是前端。当前前端也已经采用了组件化的方式，方便外部引用。前端目录结构如下：
```
web
|-- dist  // 编译好的文件
|-- src
     |-- components  // 核心组件，caselist&casemgt
     |-- pages
          |-- casepage      // 用例列表
          |-- testTask        // 用例详情
          |-- testTaskList  // 基于需求查看任务列表
     |-- …

```
如果是接入其他平台，可以直接参考pages目录下的代码。
```
import Casemgt from './components/case/casemgt'
<Casemgt
     {...this.props}
     type="oe"
     baseUrl=""
     kityApiPrefix="KITY_dev" 
     oeApiPrefix="" 
     doneApiPrefix=""
/>
```
其中的几个参数如下：
| 属性 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| type | 嵌入的平台类型 | string | oe |
| baseUrl | 页面路由的前缀 | string | 例：/biz/13/requirement |
| oeApiPrefix | 需要转发到 oe后端的请求前缀 | string | api_dev |

### 独立使用
运行本项目，可以看到入口页，点击之后进入用例列表。如下所示。可以看到创建的用例集列表。
![](https://dpubstatic.udache.com/static/dpubimg/f341492d-6c63-4269-a5af-cc9a0876e20c.png)

用户可以创建新的用例集，填写用例集名称、关联的需求即可。可以直接上传xmind。具体如下图所示。
![](https://dpubstatic.udache.com/static/dpubimg/86e558f2-b19e-4d3d-a5ac-c2fe31db8452.png)

创建完成用例集后，会直接跳转到编辑界面，如下图所示。
![](https://dpubstatic.udache.com/static/dpubimg/e0bd2d9b-9e40-4e49-a019-7016250b2cdd.png)

编辑完成，保存用例后，可以退回列表页。此时可以创建测试任务。
![](https://dpubstatic.udache.com/static/dpubimg/d691794d-5f51-4d43-86c3-b5bbf38f37c4.png)

创建测试任务，需要填写相关的信息，如负责人、测试周期等。此处支持通过优先级或者自定义标签的方式过滤测试用例。
![](https://dpubstatic.udache.com/static/dpubimg/921db07e-17d3-4e08-a704-89ef88fae873.png)

测试任务创建好之后，会展示在对接的用例集下面。
![](https://dpubstatic.udache.com/static/dpubimg/abc3f833-f60d-43f5-aee2-7a9380801fdf.png)

之后可以点击测试任务名称，通过标记图标的方式执行测试任务。
![](https://dpubstatic.udache.com/static/dpubimg/5bf34cff-cdf7-45b9-9627-d4cef40aab6c.png)

## FAQ

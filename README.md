# wisdomspottourinfo
智慧景区服务平台 旅游管理系统 计算机毕业设计
所有源码均本人开发，项目是前后端分离的，所有的项目都具备了完整的业务逻辑，不仅仅局限于基础的增删改查（CRUD）操作，系统亮点众多。

本文注重于计算机毕业设计选题指导，列出题目均有源码， 大家可以去【公众号】(毕业终点站)获取或者加我【qq】(2112698948)提意见(别忘记Star哟)。备注：git

声明：仅用于学习使用，请勿用于任何商业行为！

1.系统非商用，非开源，非无偿。

2.由本人开发，如需源码，请联系以下方式，qq:2112698948。

3.项目有很多，并未全部上传，如果未找到想要的，可直接咨询。

<font style="color:rgb(17, 124, 238);">🎈</font><font style="color:rgb(17, 124, 238);">系统亮点：AI问答、协同过滤算法、websocket即时聊天、Echarts图形化分析、腾讯地图API、支付宝沙盒支付；</font>

# <font style="color:rgb(72, 179, 120);">一.系统开发工具与环境搭建</font>
## <font style="color:rgb(38, 38, 38);">1.系统设计开发工具</font>
<font style="color:rgb(38, 38, 38);">  
</font><font style="color:rgb(38, 38, 38);">后端使用Java编程语言的Spring boot框架</font><font style="color:rgb(38, 38, 38);">  
</font><font style="color:rgb(38, 38, 38);">项目架构：B/S架构</font><font style="color:rgb(38, 38, 38);">  
</font><font style="color:rgb(38, 38, 38);">运行环境：win10/win11、jdk17</font>

<font style="color:rgb(38, 38, 38);"></font>



<font style="color:rgb(38, 38, 38);"></font><font style="color:rgb(72, 179, 120);">前端：</font><font style="color:rgb(38, 38, 38);">  
</font><font style="color:rgb(38, 38, 38);">技术：框架Vue.js；UI库：ElementUI；   
</font><font style="color:rgb(38, 38, 38);">开发工具：Visual Studio Code；</font>

---

<font style="color:rgb(38, 38, 38);">  
</font><font style="color:rgb(72, 179, 120);">后端:</font><font style="color:rgb(38, 38, 38);">  
</font><font style="color:rgb(38, 38, 38);">技术：Java语言、mybatis plus、Spring boot框架；   
</font><font style="color:rgb(38, 38, 38);">开发工具：IDEA 2024版本；</font>

---

<font style="color:rgb(38, 38, 38);">  
</font><font style="color:rgb(72, 179, 120);">数据库：</font><font style="color:rgb(38, 38, 38);">  
</font><font style="color:rgb(38, 38, 38);">数据库：mysql5.7/8.0 </font><font style="color:rgb(38, 38, 38);">  
</font><font style="color:rgb(38, 38, 38);">数据库工具：Navicat12版本；</font>

---

# <font style="color:rgb(72, 179, 120);">二.系统实现（部分截图）</font>
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598629833-01de4615-76c3-4241-bbef-f612989c36b2.png)

## 2.1用户
### 2.1.1 首页
协同过滤算法推荐景区

![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598634399-7b6c3bf1-6148-4e54-bf2a-b86e6d3ae30b.png)

### 2.1.2 AI问答
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598637585-03e7d965-42a8-4d82-91f2-6e5bb3230cf4.png)

### 2.1.3 话题论坛
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598640120-332100dd-aea9-4e5e-ba2b-bc6c6a7c2e94.png)

### 2.1.4 话题论坛详情
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598647542-703dd73e-1c1e-4789-a35d-75f5d6699ec2.png)

### 2.1.5 我的话题
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598652267-766bfa26-0135-4355-9669-40e8e79fd759.png)

### 2.1.6 收藏的话题
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598655000-15e06d72-9b56-4c46-b66b-f0d592ae7510.png)

### 2.1.7 景区列表
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598658269-82ab8047-33d5-4454-90bf-4c6580c30040.png)

### 2.1.8 景区详情
![](https://cdn.nlark.com/yuque/0/2025/jpeg/45326128/1764598668697-92b4daeb-a6ae-4da3-b45d-ddb858cb902b.jpeg)

### 2.1.9 旅游攻略
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598673056-1315bbad-6fff-483c-b91f-db4721af0343.png)

### 2.1.10 攻略详情
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598675788-d2256e53-ec81-4142-b022-18a5f3c9b889.png)

### 2.1.11 咨询客服
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598677880-f50e486a-3004-4264-afac-0a2e190e0121.png)

### 2.1.12 常见问题
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598680196-8ea4d76b-08c0-445d-a8ce-c0a2a86a67b4.png)

### 2.1.13游客信息
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598683153-f206fcce-f274-4c96-bfab-9e19df729aeb.png)

### 2.1.14 我的订单
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598687102-69a28d05-6b09-4e58-bab9-6bf104ef635f.png)

## 2.2 管理员
### 2.2.1 用户管理
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598689638-31610c90-5cb6-4239-9abb-31d271c2f222.png)

### 2.2.2 话题类型
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598692121-3f9e5e6f-d1ab-4251-ae01-f6d046d37e2b.png)

### 2.2.3话题信息
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598694603-5e68ea60-df08-443d-9fb8-4142c6c87274.png)

### 2.2.4 封面管理
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598698370-36e4384e-afa8-49b5-b01f-d3983f74b382.png)

### 2.2.5景区类型
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598701176-11c80e9d-2904-41b1-852a-5045d6403ec1.png)

### 2.2.6景区管理
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598703928-1f8f33a1-685e-408b-a5a6-c517a8b6a92d.png)

### 2.2.7 门票管理
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598706127-e66946cf-3d99-4f75-8b7e-4089c4737139.png)

### 2.2.8预约订单
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598708570-5f23f3a8-20f9-427f-8c23-cc34c3507459.png)

### 2.2.9 系统通知
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598710738-5985bc6e-a9a1-4493-bc1b-9d7f84f8c010.png)

### 2.2.10 常见问题
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598713071-bafeb936-d8cd-437b-b6bc-4b71992c2901.png)

### 2.2.11用户聊天
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598715247-e31d00ac-513a-40eb-a55e-9f73f4df6508.png)

### 2.2.12旅游攻略
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598723310-8951b992-5d1c-46d0-aa08-c9b9b65f8164.png)

# <font style="color:rgb(72, 179, 120);">三.系统代码结构截图</font>
## <font style="color:rgb(38, 38, 38);">3.1 前端</font>
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598726218-bbd0e2a3-da3d-48c1-bdb3-acd959545c3d.png)

## <font style="color:rgb(38, 38, 38);">3.2 后端</font>
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598728516-7c301cc4-fde8-4e76-bbfb-e8d3b2b8e15c.png)

## <font style="color:rgb(38, 38, 38);">3.3 数据库</font>
![](https://cdn.nlark.com/yuque/0/2025/png/45326128/1764598730999-201c9459-26ed-4a9c-ab92-137e87eedae6.png)

# <font style="color:rgb(72, 179, 120);">四.</font><font style="color:rgb(26, 173, 25);">源码获取</font>
<font style="color:rgb(0, 0, 0);">1.原创系统非商用，非开源，非无偿。</font>

<font style="color:rgb(0, 0, 0);">2.项目有很多，并未全部上传，如果未找到想要的，可直接咨询。</font>


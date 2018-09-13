# 阿里云物联网端侧人脸识别组件(安卓版)代码简介
* 本份代码是基于阿里云物联网套件进行开发的一份Demo示例，实现了设备端链接阿里云IOT平台，进行消息双向通信。同时，会自动获取'人脸识别'物模型，并解析处理人脸识别业务。
开发者可以通过学习本份示例代码，了解如何使用物联网套件将设备链接物联网平台的开发流程。 
* [物联网套件获取路径](https://github.com/aliyun/iotkit-embedded)
* [端测人脸识别赋能步骤请阅读](https://help.aliyun.com/knowledge_detail/89951.html)

### 组件的基本功能包括：
1. 端侧设备授权-
[设备授权流程图](https://github.com/aliyun/linkface/blob/master/flowchart/%E8%AE%BE%E5%A4%87Lisence%E6%8E%88%E6%9D%83%E6%B5%81%E7%A8%8B.jpg)
2. 人脸库管理(增删改查)-
[人脸库管理流程图](https://github.com/aliyun/linkface/blob/master/flowchart/%E5%90%8C%E6%AD%A5%E4%BA%BA%E8%84%B8%E5%BA%93%E5%9B%BE%E7%89%87.jpg)
3. 同步人脸库进度查询-
[同步人脸库进度查询流程图](https://github.com/aliyun/linkface/blob/master/flowchart/%E6%9F%A5%E8%AF%A2%E4%BA%BA%E8%84%B8%E5%9B%BE%E5%B8%83%E6%8E%A7%E8%BF%9B%E5%BA%A6.jpg)
4. 查询端侧人脸库信息-
[查询布控成功的人脸图](https://github.com/aliyun/linkface/blob/master/flowchart/%E6%9F%A5%E8%AF%A2%E5%B8%83%E6%8E%A7%E6%88%90%E5%8A%9F%E7%9A%84%E4%BA%BA%E8%84%B8%E5%9B%BE.jpg)
5. 人脸比对事件上报-
[人脸比对事件上报](https://github.com/aliyun/linkface/blob/master/flowchart/%E4%BA%BA%E8%84%B8%E6%AF%94%E5%AF%B9%E4%BA%8B%E4%BB%B6%E4%B8%8A%E6%8A%A5.jpg)

### 源码结构说明：
1. 源码都在facedoor目录下；
2. libs下存放了不同arm架构和AndroidAPI的库文件，使用者根据自己芯片及androidAPI版本自行选择。
3. facedoor.c的handle_service_input函数处理具体消息，使用者可以在这个接口中添加除人脸识别外的自己的业务逻辑。
4. FaceDoor.java提供了对外的API。

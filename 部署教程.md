# 这里是自动打卡项目的部署教程

1. 首先打开自动打卡项目的主界面->[自动打卡](https://github.com/xsk666/autopost)  
   ![项目的主界面](https://github.com/xsk666/autopost/blob/master/course/img/项目界面.png)
   在右上角可以找到Star和Fork（如图）  
   (如果你***很喜欢***此项目，给一个***Star***吧(谢谢啦))

---

2. 点击***Use this template***，然后等待网页跳转完成  
如图所示,完成操作![](https://github.com/xsk666/autopost/blob/master/course/img/创建仓库.png)  
---

3. 修改main文件夹里的[`users.json`](https://github.com/xsk666/autopost/blob/master/main/users.json)
   ![修改json](https://github.com/xsk666/autopost/blob/master/course/img/用户数据.png)  
   按照下面的格式修改此文件

    ```
   [
      {
         "name": "姓名",
         "stucode": "学号",
         "password": "密码",
         "schoolcode": "学校代码"
      },
      {
         "name": "姓名2",
         "stucode": "学号",
         "password": "密码",
         "schoolcode": "学校代码"
      }
   ]
   ```
	关于schoolode  
	也就是domain编码，在此处查看->(https://api.weishao.com.cn/login/api/school)  
	* 示例 可以在上述网页的内容中找到你的学校，格式如下  
		```
		{"name":"滁州学院","domain":"chzu","pinyin":"chuzhouxueyuan"}
		```
		domain之后的`chzu`即为滁州学院的domain编码

   注意事项  
        * 只有一个用户的话，删除姓名2那一整段。即只留下
	```
	[
            {
		"name": "姓名",
		"stucode": "学号",
		"password": "密码",
   		"schoolcode": "学校代码"
	    }
	]
	```
	* 外校同学看看第8条，关于domain的示例
	* 每个人信息分开填写，用`{}`包住，一个`{}`完成后在其后加入`,`
	* 最后一个人的信息之后的`}`不需要带`,`

---

4. 注册qmsg酱  
   网站传送->https://qmsg.zendee.cn/me.html#/login  
   登陆后选择一个qmsg机器人，并添加其为QQ好友  
   在KEY选项卡得到并复制key
   ![key](https://github.com/xsk666/autopost/blob/master/course/img/qmsg.png)

---

5. 修改index.py  
   打开[`index.py`](https://github.com/xsk666/autopost/blob/master/main/index.py)   
   可以在函数名为qq(第12行)内看到qmsg变量  
   将其修改为你的key即可

---

6. 开启Actions  
   点击绿色的按钮
   ![Actions](https://github.com/xsk666/autopost/blob/master/course/img/Actions.png)  
   按下图顺序开启workflow即可
   ![Actions](https://github.com/xsk666/autopost/blob/master/course/img/开启workflow.png)  
   按下图顺序进行一次手动触发打卡  
   然后刷新一下，稍等actions运行  
   ![测试](https://github.com/xsk666/autopost/blob/master/course/img/RunWorkflow.png)
	* 下图为正在进行的样子
	  ![正在进行](https://github.com/xsk666/autopost/blob/master/course/img/running.png)
	* 下图为成功的样子  
	  ![成功](https://github.com/xsk666/autopost/blob/master/course/img/runok.png)
	* 下图为错误的样子  
	  ![错误](https://github.com/xsk666/autopost/blob/master/course/img/runfailed.png)
	* 点进actions即可查看具体日志
	  ![日志](https://github.com/xsk666/autopost/blob/master/course/img/日志.png)

---


### 写在最后

此部署教程已经非常非常详细了   
跟着此教程来的话，不会有任何问题  
如果还有问题的话，麻烦百度搜索[`github基本操作`](https://www.baidu.com/s?ie=UTF-8&wd=github%E6%96%87%E4%BB%B6%E5%9F%BA%E6%9C%AC%E6%93%8D%E4%BD%9C)  
最后再求求star，谢谢啦

## 安装Cocos Dashboard 软件
本Demo版本以Cocos Dashboard 2.4.7为示例，您可以进入[Cocos 下载页面](https://www.cocos.com/creator)，选择2.4.7版本下载并安装，在安装过程中可以跳过Visual C++的安装
## 安装Cocos Creator
打开Cocos Dashboard，点击编辑器，点击下载按钮，选择2.4.4版本进行安装
![image](https://user-images.githubusercontent.com/20596310/164459404-7f5dd7fa-ec58-4eab-811f-1092f6ab208e.png)
## 下载联机对战Demo
将[联机对战Demo](https://github.com/AppGalleryConnect/agc-GameOBE-demos/tree/main/cocos)下载到本地并解压缩
## 导入项目
点击项目并导入刚才解压缩的目录
![image](https://user-images.githubusercontent.com/20596310/164459897-cf1b3e44-c354-4f7e-a11d-6ea40b461c8a.png)
![image](https://user-images.githubusercontent.com/20596310/164460288-72f15a6f-3a66-4384-827b-fe2d13188c3d.png)
## 下载并导入联机对战SDK
在[华为开发者联盟](https://developer.huawei.com/consumer/cn/doc/development/AppGallery-connect-Library/gameobe-sdkdownload-web-quickgame-0000001226603167)中下载SDK至本地。
在demo中的cocos/assets目录下创建GOBE文件夹，并将文件GOBE.d.ts以及GOBE.js拷贝至demo的GOBE文件夹
![image](https://user-images.githubusercontent.com/20596310/164461343-5cee663c-ceaa-4bc3-b688-b75ac652c263.png)
## 配置联机对战配置文件
在demo的cocos/assets文件夹中有一个config.ts文件，里面的`gameId`、`clientId`、`clientSecret`、`matchCode`参数需要从[AppGalley Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)上进行申请，以下依次进行说明
* 选择我的项目，并在应用列表中选择您的应用，如果您并没有项目和应用的话，可以创建一个空的项目和应用
![image](https://user-images.githubusercontent.com/20596310/164462984-ad167f08-14b5-4530-86df-f30912168f8e.png)
* 在项目设置->常规中包含有appId、ClientId、ClientSecret，其对应关系如图
![image](https://user-images.githubusercontent.com/20596310/164463935-6a47cd38-9978-4937-9723-3bfa1553393a.png)
* 在构建中点击联机对战服务，进入联机对战配置页面  
![image](https://user-images.githubusercontent.com/20596310/164464044-82a0a760-a672-4159-82ec-adf269a7e5b6.png)
* 点击新建匹配规则，进入匹配规则配置页面  
![image](https://user-images.githubusercontent.com/20596310/164464243-65a4a633-cb16-4cb9-82e4-09409bf811bd.png)
* 在匹配规则配置页面中切换脚本模式，并将以下匹配规则复制进脚本模式中，并保存。详细的匹配规则含义以及教程可以参考[联机对战开发指南-规则配置说明一节](https://developer.huawei.com/consumer/cn/doc/development/AppGallery-connect-Guides/gameobe-rulesdetails-0000001266021217#section272894717224)
![image](https://user-images.githubusercontent.com/20596310/164464474-ac2508b3-82ad-47e6-aaa2-dc358d92c00d.png)

```json
{
  "teams": [
    {
      "name": "DemoTestMoreRules",
      "minPlayers": 2,
      "maxPlayers": 2,
      "number": 2
    }
  ],
  "playerParams": [
    {
      "name": "level",
      "type": "number"
    }
  ],
  "matchTeamRules": [
    {
      "type": "scope",
      "expression": "teams.players.level",
      "values": [
        [
          1,
          10
        ],
        [
          11,
          20
        ]
      ],
      "waitRules": [
        {
          "waitSeconds": 30,
          "values": [
            [
              1,
              20
            ]
          ]
        }
      ]
    }
  ],
  "matchRoomRules": [
    {
      "type": "variance",
      "expression": "avg(teams.players.level)",
      "value": 10,
      "waitRules": [
        {
          "waitSeconds": 40,
          "value": 40
        }
      ]
    }
  ],
  "matchTimeOut": 90
}
```
* 返回到列表页面，规则code即为matchCode
![image](https://user-images.githubusercontent.com/20596310/164465374-61471049-483b-4ae1-8fa2-0fc9a8a598a7.png)
## 启动demo
以上参数均配置完成后即可启动demo
![image](https://user-images.githubusercontent.com/20596310/164465753-794e8b22-a803-4197-970d-272ca2fbbb0d.png)
## Demo项目目录说明
Demo相关的所有代码，素材，场景都放在assets目录下：
* cocos/assets/resources: 存放图片、视频、音频和其他资源文件。
* cocos/assets/Scene: 存放游戏的场景
* cocos/assets/Script: 存放游戏运行的脚本
* cocos/assets/GOBE: 存放SDK的脚本（该目录需要自行创建）



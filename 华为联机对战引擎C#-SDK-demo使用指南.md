# 安装集成开发环境
联机对战引擎C# SDK，使用C#语言开发，您可以自行选择C#的集成开发环境，包括并不限于Visual Studio、JetBrains Rider、Unity等。本demo以Unity为示例，使用的Unity版本为2021.2.15f1c1，需要进入[下载地址](https://unity.cn/release)下载安装，也可以选择使用UnityHub进行下载
![image](https://user-images.githubusercontent.com/20596310/171653453-ac927950-742b-4f60-bc6c-e114aa8032be.png)
# 下载联机对战demo
将[联机对战demo](https://github.com/AppGalleryConnect/agc-GameOBE-demos/tree/main/unity)下载到本地并解压缩
# 导入工程
点击项目，并导入刚才解压缩的目录
![image](https://user-images.githubusercontent.com/20596310/171654821-d93c8d98-b107-48bd-91af-eebff7127ea3.png)
# 打开工程
启动时会弹出该窗口，选择Ignore忽略提示
![image](https://user-images.githubusercontent.com/20596310/171654937-5ec32c41-71a8-4d0e-a8a6-8d5977a35e8d.png)  
打开后会看到如图的编辑器界面，打开左下角Asserts->Scene->home文件，则会显示开始界面
![image](https://user-images.githubusercontent.com/20596310/171655265-f10b2ac9-c464-4cd1-9a1a-87ce7ea30f37.png)
# 下载并导入联机对战SDK
在[华为开发者联盟](https://developer.huawei.com/consumer/cn/doc/development/AppGallery-connect-Library/gameobe-sdkdownload-csharpsdk-0000001297266241)中下载SDK至本地，将解压的plugins文件拷贝至Asserts目录下，并按需要剔除其他平台的依赖（Android、Windows_x86、usdk-webGL-release.dll）
![image](https://user-images.githubusercontent.com/20596310/171656571-fe1d4a14-e08a-472d-9b19-7ade11d1db98.png)
# 配置联机对战配置文件
在demo的Asserts文件夹中有一个Config.cs文件，里面的`gameId`、`clientId`、`clientSecret`、`matchCode`、`gameSecret`参数需要从[AppGalley Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)上进行申请，以下依次进行说明
* 选择我的项目，并在应用列表中选择您的应用，如果您并没有项目和应用的话，可以创建一个空的项目和应用
![image](https://user-images.githubusercontent.com/20596310/171657188-b1186fdb-86e5-4e05-8980-d0d89bca8574.png)
* 在项目设置->常规中包含有appId、ClientId、ClientSecret，其对应关系如图
![image](https://user-images.githubusercontent.com/20596310/171663810-8ce31f83-0e35-46ec-8a03-a97f2706e81a.png)
* 在构建中点击游戏服务，里面包含gameSecret，其对应关系如图  
![image](https://user-images.githubusercontent.com/20596310/171658323-6b13b9c8-abc1-4e40-baeb-4f6c98f6d563.png)
![image](https://user-images.githubusercontent.com/20596310/171658226-12b62035-d45f-4348-95c7-9e4659897d58.png)
* 在构建中点击联机对战服务，进入联机对战配置页面
![image](https://user-images.githubusercontent.com/20596310/171658490-5b2765f8-2c3b-40e1-9ed8-7e4a86587a42.png)
* 点击新建匹配规则，进入匹配规则配置页面
![image](https://user-images.githubusercontent.com/20596310/171662135-228f7067-b8fc-4d11-a5d5-a2fdbff39f71.png)
* 在匹配规则配置页面中切换脚本模式，并将以下匹配规则复制进脚本模式中，并保存。详细的匹配规则含义以及教程可以参考[联机对战开发指南-规则配置说明一节](https://developer.huawei.com/consumer/cn/doc/development/AppGallery-connect-Guides/gameobe-rulesdetails-0000001266021217#section272894717224)
![image](https://user-images.githubusercontent.com/20596310/171662215-7e458788-65a4-4313-8afe-9e888f4c9ae1.png)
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
![image](https://user-images.githubusercontent.com/20596310/171662633-ee3e2d46-213a-4a93-b2a1-7f8e9eb9b870.png)
# 配置中文字体
将C:\Windows\Fonts\STKAITI.TTF目录的字体拷贝至Assets/Font中，并注意更改资源导入带来的guid变更
# 启动demo
以上参数均配置完成后即可启动demo
![image](https://user-images.githubusercontent.com/20596310/171662789-c7226df4-07db-4f3b-b4d7-332045146a50.png)
# Demo项目目录说明
Demo相关的所有代码，素材，场景都放在Assets目录下
* Assets/resources：存放图片、视频、音频和其他资源文件。
* Assets/Scenes：存放游戏的场景
* Assets/Script：存放游戏运行的脚本





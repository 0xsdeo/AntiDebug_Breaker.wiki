AntiDebug_Breaker作为一款集成了多个hook脚本的浏览器插件，目前尚未计划更新用户可自定义脚本的功能，所以可能有技术大牛想把自己的脚本用在AntiDebug_Breaker上或pr到本项目供所有人使用，为此我写出本wiki供各位大牛查阅如何提交您自己的hook脚本。

## 涉及文件

scripts.json、您的hook脚本

## Total Step

1. 将您的脚本放到scripts目录下。

2. 修改scripts.json

<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/ecae346e-819c-4d57-84ba-5e1ea794ea21" />

键值说明：

* id：您的hook脚本文件名(不包括后缀)
* name：在插件当中显示的脚本名
* description：脚本描述
* category：目前固定为antidebug

例如：
<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/b5aa27bb-d1a7-4dda-b908-a55f159190ed" />

此时就已经创建好了，查看插件：

<img width="763" height="901" alt="image" src="https://github.com/user-attachments/assets/bcb8e7e3-e5fa-410d-9e48-9d4547121325" />

## PR

如果想将脚本合并到本项目，可自行提交pr，但需注意，脚本需要具备以下三点：

1. 脚本无后门。
2. 确认脚本不会造成任何异常。
3. 非hook固定参数一类的脚本。例如hook请求头，但是用户可自定义hook某个请求头的一类脚本，后期我会自行更新此类功能。

在合并前我也会审核脚本是否无问题，最后感谢参与到本项目的每个人。
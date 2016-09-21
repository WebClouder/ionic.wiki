#1> npm install -g cordova ionic
#2> ionic start myApp tabs
#3> cd myApp

    ||    android                     ||              ios              ||

4>   |ionic platform add android       |         ionic platform add ios  |
|5>   |ionic build android              |          ionic build ios        |
|6>   |ionic emulate android            |          ionic emulate ios      |

#7> 安装android会有点麻烦，后面的文档会详细介绍如何安装android 开发环境和模拟器
#8> 调试的时候直接打开www目录下面的index.html ， 使用webstorm 打开www目录，直接用浏览器预览就可以了。
#9> 没有webstorm可以使用npm server 
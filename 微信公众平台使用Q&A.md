这是一个专门为开发者设立的常见问答（包括微信及Senparc.Weixin.MP SDK）。旨在解决使用过程中的“卡壳”常见问题。

提交问题：https://github.com/JeffreySu/WeiXinMPSDK/issues?labels=&milestone=&page=1&state=open

===========
1. 使用SDK，部署的时候已经上传了App_Data文件夹，但是收不到微信的回复，App_Data中也没有日志记录。

答：首先检查一下App_Data的权限，以及公众平台的后台是否切换到了开发者模式。如果后台高级模式下的URL可以通过，并且App_Data有权限，那么SDK DEMO中默认的做法，将会在收到消息的第一时间记录Request信息。如果只有Request日志，没有Response日志，那么说明错误发生在程序内过程中。
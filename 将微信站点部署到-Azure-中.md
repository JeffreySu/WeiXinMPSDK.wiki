> 注意：本文档已经不适用于最新的 Azure 部署方式，可直接使用 Visual Studio 的“发布”功能部署至 Azure。

将项目部署到 Azure App Service 中的步骤如下（中国版和国际版流程是完全一致的，只是域名不同）。

## 1. 开通 Azure App Sercice Plan

> #### 关于 App Server Plan 和 App Service 的说明<br>
> [App Service]( https://docs.microsoft.com/zh-cn/azure/app-service/azure-web-sites-web-hosting-plans-in-depth-overview ) 是 Microsoft Azure 推出的 Web 服务。每一个 App Service（相当 Web 站点）都需要对应一个 App Service Plan（相当于一台虚机，只是管理方式和权限不同）。多个App Service可以共享一个 App Service Plan。<br>
> App Service的价格，包括使用的机器的Size，使用多少台机器，使用了多少时间，都是以App Service Plan为计费的。<br>
> <br>
> **举个例子**<br>
> 假设我们建了 App Service1，放在 App Service Plan1 里面，机器是 S1，1 个实例，那么只需要付 S1 的钱。<br>
> 如果我们又建了 App Service2，也放在 App Service Plan1 里面，那么 2 个 App Service，依然是付 1 份 S1 的钱。<br>
> 如果我们把 App Service2 升级，变成了 2 个实例，费用会变成 S1 x 2。同时，App Service1 也会有 2 个实例。<br>


|Azure 中国 | Azure 国际版
|----|----
|<a href="https://portal.azure.cn/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fxiangyan99%2FWeiXinMPSDK%2Fmaster%2FDeploy2AzureAppService%2Fazuredeploycn.json" target="_blank"><img src="http://azuredeploy.net/deploybutton.png"/></a> | <a href="https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fxiangyan99%2FWeiXinMPSDK%2Fmaster%2FDeploy2AzureAppService%2Fazuredeploy.json" target="_blank"><img src="http://azuredeploy.net/deploybutton.png"/></a>

> 1) 点击以上图片链接即可使用我们预设的模板开通 App Service Plan。<br>
> 2) 直接购买 Azure 服务的全部费用由 Azure 收取，Senparc 不会从中收取任何费用或佣金！

## 2. 设置 App Service

根据已经申请的中国（azure.cn）或国际版（azure.com）账号，点击上一步骤中的 <img src="http://azuredeploy.net/deploybutton.png"/> 按钮，进行如下操作（截图为国际版，中国版对应的是中文）。

### 1) 设置参数

![](https://github.com/JeffreySu/WeixinAzureDeploy/blob/master/pics/02-AzurePortal.png)

### 2) 提交，开通资源

![](https://github.com/JeffreySu/WeixinAzureDeploy/blob/master/pics/03-Resources.png)

### 3) 使用 Visual Studio 打开需要部署的解决方案，在【解决方案资源管理器】中对 Web 项目点击鼠标右键，选择 Publish（发布）

![](https://github.com/JeffreySu/WeixinAzureDeploy/blob/master/pics/Publish-Button.jpg)

### 4) 选择 App Service > Select Existing，并点击 Publish（发布）按钮

![](https://github.com/JeffreySu/WeixinAzureDeploy/blob/master/pics/05-VSPublish1.png)

### 5) 登录 Azure 账号，选择刚才创建好的 App Service 资源

![](https://github.com/JeffreySu/WeixinAzureDeploy/blob/master/pics/06-VSPublish2.png)

### 6) 完成部署

![](https://github.com/JeffreySu/WeixinAzureDeploy/blob/master/pics/04-AppService.png)



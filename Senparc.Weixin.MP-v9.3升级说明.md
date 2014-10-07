Senparc.Weixin.MP v9.3 已经重写了部分MessageHandler相关代码，原先自定义一个CustomMessageContext的过程如下：

``` C#
using Senparc.Weixin.Context;
using Senparc.Weixin.MP.Entities;
namespace Senparc.Weixin.MP.Sample.CommonService.CustomMessageHandler
{
    public class CustomMessageContext : MessageContext
    {
        //...
    }
}
```

现在因为IMessageHandler接口已经分离到Senparc.Weixin.dll中，所以需要确定MessageContext对应的IRequestMessageBase和IResponseMessageBase类型（MP和QY是不同的），因此需要加上泛型指定：

``` C#
using Senparc.Weixin.Context;
using Senparc.Weixin.MP.Entities;
namespace Senparc.Weixin.MP.Sample.CommonService.CustomMessageHandler
{
    public class CustomMessageContext : MessageContext<IRequestMessageBase,IResponseMessageBase>
    {
        //...
    }
}
```

具体Demo可以看[CustomMessageContext.cs](https://github.com/JeffreySu/WeiXinMPSDK/blob/master/Senparc.Weixin.MP.Sample/Senparc.Weixin.MP.Sample.CommonService/MessageHandlers/CustomMessageHandler/CustomMessageContext.cs)

企业号（Senparc.Weixin.QY）对应的处理方法一致。
欢迎来到 `Maskbook` 在 [开源之夏暑期2020](https://isrc.iscas.ac.cn/summer2020/?#/organisations/maskbook) 活动的主页，我们的项目有：

* `Maskbook` 插件系统

  1. 项目描述：`Maskbook` 是一个开源的浏览器隐私插件，帮助用户在 Facebook，Twitter 等社交平台自动加密帖子和聊天记录，防止被社交平台审查和滥用用户数据，仅用户本人和指定好友能够解密。

     除了我们基础的功能之外，我们还开发了一套插件系统，可以支持简单的脚本运行，我们已经尝试过的插件有： 基于 Ethereum（[以太坊](https://ethereum.org/)）的加密货币红包 [#634](https://github.com/DimensionDev/Maskbook/issues/634) [#672](https://github.com/DimensionDev/Maskbook/pull/672) ，[Gitcoin](http://gitcoin.co/) Grant 捐赠 [#996](https://github.com/DimensionDev/Maskbook/issues/996) [#1079](https://github.com/DimensionDev/Maskbook/pull/1079) 和 [Arweave](https://www.arweave.org/) 文件分享 [#1057](https://github.com/DimensionDev/Maskbook/issues/1057)。
     
     在这个 Task 中，我们希望大家能够跟我们一起开动脑洞，思考一下基于我们 `Maskbook` 和社交网络的关系，有没有什么更加有创意更加有实用性的插件可以加入进来，提供给所有的用户更多的功能和自由。
    
     具体的项目介绍可以在 [Open Source Promotion Plan - Summer 2020 Task 1](https://github.com/DimensionDev/Maskbook/issues/1091) 中看到，并期待同学们能在这里跟我们进行交流。
  2. 项目难度：中
  3. 项目社区导师：@yisiliu
  4. 导师联系方式：yisiliu@gmail.com
  5. 项目产出要求：一个基于 `Maskbook` 的完整插件功能
  6. 项目技术要求：`Typescript`, `React`
  7. 相关的开源软件仓库列表：
     [Maskbook](https://github.com/DimensionDev/Maskbook),
     [Holoflows-Kit](https://github.com/DimensionDev/Holoflows-Kit)

* `Maskbook` 图片隐写功能优化

  1. 项目描述：`Maskbook` 是一个开源的浏览器隐私插件，帮助用户在 Facebook，Twitter 等社交平台自动加密帖子和聊天记录，防止被社交平台审查和滥用用户数据，仅用户本人和指定好友能够解密。

     `Maskbook` 现在有两种 `payload` 的模式，第一种是**纯文字**的 `payload`，格式是 `base64` encoded 的加密文本，例如 `https://www.google.co.in/%204/4.UN3m8PThWagRN/YaV4HBFVZhmzU-wuIzD1Yugjm7JAPg1BgX9UilZl5jlHp0YsRs2cRu+lNTisyp1J45zvXoSD1fzbsK8+2Do5itncakns29P3BzH8YJACmG64G6tNikZP5oEme+W/to9wv1C43aSTs9rY1F8mFCwimOsZvki1+FN6LuItO3cX/1.NdahzvHRaBdRMI5gQvT5tg_=.27WQHRwyEwW8QwhIR0oOcPU9fbR35j8vKumBMyupnQ==.y5402vqUQoQub+RKHofpxgmQtetSiRwumF4KXaL/l5rmOHHRJBTL9YcZOjz39WtJAgbdg+iYsJdq5gm3MwWAXQ==.Ao+TblKN40/JUXl4B1HsISVoJc5gSVBYCXiolhxa8D5Q.0%40`(注：在 `Facebook` 中，没有字数限制，所以会直接将 `payload` 放入 post 中，但是在 `Twitter` 上由于有严格的字数限制，所以我们采用了基于 `url` 的 hack [#198](https://github.com/DimensionDev/Maskbook/issues/198))；另一种是**图片模式**，是基于**快速傅立叶变换（fft）**的一种方法，将密文隐写到图片中，做到更加美观的效果，目前的实现可以在 [DimensionDev/Stego-JS](https://github.com/DimensionDev/Stego-JS)中看到。
      
     目前的实现由于算法的限制，导致效果不甚理想，会有一些带有信息的`点`在图片中显示，并且不够稳定，没有办法在 `Facebook` 和 `Twitter` 中都可以抗平台压缩，导致信息缺失，具体细节可以在 [Open Source Promotion Plan - Summer 2020 Task 2](https://github.com/DimensionDev/Maskbook/issues/1107) 中看到。

     在这个 Task 中，我们希望大家能够跟我们一起调研各种抗压缩图片（或音频）隐写算法，使我们的图片模式更加的高效。

  2. 项目难度：高
  3. 项目社区导师：@yisiliu
  4. 导师联系方式：yisiliu@gmail.com
  5. 项目产出要求：`Maskbook` 图片模式改进
  6. 项目技术要求：`Typescript`, `论文算法实现`
  7. 相关的开源软件仓库列表：
     [Maskbook](https://github.com/DimensionDev/Maskbook),
     [Stego-JS](https://github.com/DimensionDev/Stego-JS)


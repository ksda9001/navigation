# navigation — 极客猿导航

**中文** · [English](README.en.md)

## 项目简介

这是一套面向独立开发者的导航网站工程，保留 [geekape/geek-navigation](https://github.com/geekape/geek-navigation) 上游项目的历史和设计资料。当前 `dev` 分支采用 V3.0 的三个独立子项目结构。

| 子项目 | 技术栈与职责 | 本地命令（对应目录） |
| --- | --- | --- |
| [geekape-nav-main](geekape-nav-main/) | Nuxt 2 + Vue 2，面向访客的 SSR 导航站 | `npm install`、`npm run dev` |
| [geekape-nav-admin](geekape-nav-admin/) | React 17 + Ant Design Pro/Umi 3，管理分类、标签和导航审核 | `npm install`、`npm run dev` |
| [geekape-nav-server](geekape-nav-server/) | Egg.js 2 + TypeScript + MongoDB，登录、导航列表、分类和标签 API | `npm install`、`npm run dev` |

## 本地运行要点

三个子项目各有自己的依赖和说明文件。先配置独立的测试 MongoDB，检查服务端配置以及两个前端的 API 地址；主站的默认开发脚本指向本地 3002 端口，接口服务开发脚本也使用 3002。启动顺序通常为接口服务、主站和后台。

这是较早期的依赖组合（包括旧版 Nuxt 与 node-sass），需选择兼容 Node.js 版本；不保证当前最新版 Node 与旧锁文件直接兼容。不要把真实数据库或服务凭据提交到仓库。

下面保留原项目的截图、历史版本、部署链接和社区资料；这些演示、支持渠道不表示本仓库当前已上线。根目录部署脚本会涉及实际发布，配置和目标环境须单独核实。

<p align="center">
    <img src="http://ww1.sinaimg.cn/large/005tC3DKgy1gtjtpv1yzjj30bo0460t9.jpg" alt="极客猿, 极客猿导航, 独立开发者导航, 导航资源站">
</p>

<p align="center">
  独立开发者的导航站　<br>
  <a href="http://nav.geekape.net/">Demo</a>  |  <a href="https://github.com/geekape/geek-navigation/commits/nuxt">更新日志</a> | <a href="https://support.qq.com/product/330737">提BUG</a>
</p>

## 三个独立终端的本地启动顺序

准备兼容旧版 Nuxt/Node 依赖的开发环境与一套独立测试 MongoDB。先审阅 [服务端数据库配置](geekape-nav-server/config/mongodb.ts) 和本地配置文件，将其指向新测试实例，勿复用真实账号及数据。

**终端 A：API**

```bash
cd geekape-nav-server
npm install
npm run dev
```

当前 package.json 的开发脚本指定 3002，而历史子 README 提及 7001；实际以终端监听地址为准。前台和后台开发代理指向 3002。服务端启动失败时先处理 MongoDB 连接、Node 版本和端口。

**终端 B：主站**

```bash
cd geekape-nav-main
npm install
npm run dev
```

**终端 C：管理端**

```bash
cd geekape-nav-admin
npm install
npm run dev
```

打开两个前端各自日志给出的地址。应分别显示公开导航与管理界面；使用独立测试账户/数据检查分类及链接读取。如果前端请求失败，核对 [主站 Nuxt 代理](geekape-nav-main/nuxt.config.js) 与 [管理端代理](geekape-nav-admin/config/proxy.ts) 是否匹配实际本地 API 端口。没有已配置的测试账号、数据或已验证启动日志时，不宣称后台可登录。

## 极客猿导航截图

**前台**

![Untitled](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsid80sjj31hc0qbwrb.jpg)

![Untitled](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsid7fdcj31hc0qbdrt.jpg)

![Untitled](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsidcwbrj31hc0qbafc.jpg)

**后台**

![Untitled](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsideeg9j31hc0qbjuh.jpg)

![Untitled](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsidfionj31hc0qbald.jpg)

![Untitled](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsidhob3j31hc0qbh0e.jpg)

![Untitled](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsidpwzpj31hc0qb45u.jpg)

![Untitled](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsidmhthj31hc0qbwjh.jpg)

## 发展历程

### [纯静态导航](https://github.com/geekape/geek-navigation/tree/master)

起源于腾讯导航站，那时候刚接触前端，到底找网站模仿，这个导航站因此诞生了。

![Untitled](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsidug7yj31060lsgue.jpg)

### [JSON 版本导航](https://github.com/geekape/geek-navigation/tree/json-navigation)

上一个版本添加导航要修改 HTML，JSON 版本解决了管理导航修改代码问题，通过管理 JSON 文件的形式来管理所有的导航。

![Untitled](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsid57sdj30z10l510c.jpg)

### [Vue2 动态导航](https://github.com/geekape/geek-navigation/tree/vue2)

上面版本的管理导航还是太麻烦，从这个版本开始，改为用数据库来管理，前台采用的 Vue 全家桶，服务端使用的框架是 Express，数据库是 Mongodb。

![Untitled](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsid58opj310j0l4wld.jpg)

### [Nuxtjs导航](https://github.com/geekape/geek-navigation/tree/nuxt)

Vue 动态导航是采用的单页面方式，非常不利于 SEO 优化，所以改用了 Nuxt SSR 的方式，这也是这个版本最大的改动。

![Untitled](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsnurietj30yy0kiq67.jpg)

### [V3.0版本导航](https://github.com/geekape/geek-navigation/tree/dev)

这个版本开始将不再进行大的改动，将持续迭代下去。

V3.0版本，最大的改动就是把项目**拆分为三个子项目**

- Nuxt后台 -> Ant Design Pro后台
- Express -> Eggjs

优化了整体代码，提高了代码可读和可维护性。

## 产品设计相关图
![功能图](http://ww1.sinaimg.cn/large/005tC3DKgy1gtju0h4evrj30ud0nh7a3.jpg)
![功能结构图](http://ww1.sinaimg.cn/large/005tC3DKgy1gtju0h5wytj319s0ht42q.jpg)
![信息结构图](http://ww1.sinaimg.cn/large/005tC3DKgy1gtju0h2wd4j30m80ewab8.jpg)

## 赞助
![](http://cdn.geekape.net/wp-content/uploads/2021/06/weixin.jpg)

开源不易, 有了您的赞助, 我们会做的更好~

## 技术反馈和交流
![](http://cdn.geekape.net/wp-content/uploads/2021/08/1629186749-7e302e188081838.jpg)

## 项目部署

查看根目录下的 .gitlab-ci自动部署脚本，其它的部署方式后续再弄，大同小异。

## 贡献和支持

如果你想参与项目，那就尽管提PR吧，让我们共建一个 NO.1 的导航站吧。

> 如果觉得项目还不错, 就点个star吧~

## 许可证

[MIT](LICENSE)，原作者 ZhongChubing；请同时保留上游署名。


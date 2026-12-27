# navigation — Geekape web directory

[中文](./README.md) · **English**

## Overview

A web-directory project for independent developers, preserving the upstream [geekape/geek-navigation](https://github.com/geekape/geek-navigation) project and its design history. The current `dev` branch uses the V3.0 three-component structure.

| Component | Stack and role | Local scripts (run in its directory) |
| --- | --- | --- |
| [geekape-nav-main](geekape-nav-main/) | Nuxt 2 / Vue 2, public SSR directory | `npm install`, `npm run dev` |
| [geekape-nav-admin](geekape-nav-admin/) | React 17, Ant Design Pro/Umi 3, management of categories, tags and submitted links | `npm install`, `npm run dev` |
| [geekape-nav-server](geekape-nav-server/) | Egg.js 2, TypeScript, MongoDB, login, directory lists, categories and tags API | `npm install`, `npm run dev` |

### Local setup

Each component has its own dependency manifest and README. Set up an isolated test MongoDB and check the server configuration and both frontend API addresses. The main site's development script points to localhost port 3002, which is also the API development port. Start the API before the two frontends. Older packages, including Nuxt 2 and node-sass, need a compatible Node.js environment; present-day compatibility has not been verified. Do not commit real credentials.

### Upstream demo and support

[Demo](http://nav.geekape.net/) · [Changelog](https://github.com/geekape/geek-navigation/commits/nuxt) · [Bug reports](https://support.qq.com/product/330737). These links are retained from upstream and do not establish a running deployment of this repository.

## Start the three components in separate terminals

Prepare a Node environment compatible with the older Nuxt packages and an isolated test MongoDB. Review the [server database configuration](geekape-nav-server/config/mongodb.ts) and local settings, pointing them to a new test instance rather than existing accounts or records.

**Terminal A: API**

```bash
cd geekape-nav-server
npm install
npm run dev
```

The checked-in package script specifies port 3002, while the historical server README mentions 7001. Trust the actual listening address in the terminal. Both frontend development proxies target 3002. If startup fails, check MongoDB connectivity, Node compatibility and port availability.

**Terminal B: public site**

```bash
cd geekape-nav-main
npm install
npm run dev
```

**Terminal C: admin**

```bash
cd geekape-nav-admin
npm install
npm run dev
```

Open each frontend address shown in its log. Expect a public directory and a management interface; inspect categories and links using isolated test accounts and data only. If requests fail, compare [the Nuxt proxy](geekape-nav-main/nuxt.config.js) and [the admin proxy](geekape-nav-admin/config/proxy.ts) with the actual local API address. Do not claim successful admin login without a configured test account and verified startup.

## Screenshots

**Public site**

![Public site 1](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsid80sjj31hc0qbwrb.jpg)

![Public site 2](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsid7fdcj31hc0qbdrt.jpg)

![Public site 3](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsidcwbrj31hc0qbafc.jpg)

**Admin**

![Admin 1](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsideeg9j31hc0qbjuh.jpg)

![Admin 2](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsidfionj31hc0qbald.jpg)

![Admin 3](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsidpwzpj31hc0qb45u.jpg)

![Admin 4](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsidmhthj31hc0qbwjh.jpg)

## Project history

- [Static directory](https://github.com/geekape/geek-navigation/tree/master): the original HTML-based navigation site. ![Static version](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsidug7yj31060lsgue.jpg)
- [JSON directory](https://github.com/geekape/geek-navigation/tree/json-navigation): links moved from markup to JSON files. ![JSON version](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsid57sdj30z10l510c.jpg)
- [Vue 2 directory](https://github.com/geekape/geek-navigation/tree/vue2): database-managed links, Vue frontend, Express backend and MongoDB. ![Vue version](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsid58opj310j0l4wld.jpg)
- [Nuxt directory](https://github.com/geekape/geek-navigation/tree/nuxt): SSR adopted in place of a single-page frontend to improve SEO and initial render. ![Nuxt version](http://ww1.sinaimg.cn/large/005tC3DKgy1gtjsnurietj30yy0kiq67.jpg)
- [V3.0](https://github.com/geekape/geek-navigation/tree/dev): separated public frontend, Ant Design Pro admin (replacing the Nuxt admin), and Egg.js API (replacing Express).

## Design documentation

![Feature diagram](http://ww1.sinaimg.cn/large/005tC3DKgy1gtju0h4evrj30ud0nh7a3.jpg)

![Feature structure](http://ww1.sinaimg.cn/large/005tC3DKgy1gtju0h5wytj319s0ht42q.jpg)

![Information structure](http://ww1.sinaimg.cn/large/005tC3DKgy1gtju0h2wd4j30m80ewab8.jpg)

## Deployment and contribution

The original documentation refers to the root `.gitlab-ci.yml` deployment script; this repository also includes a Cloudflare-related GitLab CI configuration. Review credentials, hosts and targets privately before initiating any deployment. Do not use production data to test the application.

Upstream welcomes pull requests, issues and community support. The original sponsorship and technical-community information remains available in the [Chinese README](README.md#赞助).

## License

[MIT](LICENSE), original author ZhongChubing; retain upstream notices.


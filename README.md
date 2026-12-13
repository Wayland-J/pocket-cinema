# 口袋影院 · iOS 影视聚合 PWA

单文件网页应用，Safari 打开 → 添加到主屏幕 → 全屏运行，跟原生 App 一样没有地址栏。
片源协议：**苹果CMS V10 采集接口**（`/api.php/provide/vod/`）。

## 文件

```
index.html      应用本体（HTML+CSS+JS 全内联，零外链依赖）
icon-180.png    主屏幕图标
icon-192.png    图标（安卓/桌面 PWA）
icon-512.png    图标（高清）
```

## 一、部署（任选一种，三分钟）

**A. GitHub Pages（免费，最省事）**
1. 新建仓库，把 4 个文件传到根目录
2. Settings → Pages → Source 选 `main` / `root` → 保存
3. 一分钟后访问 `https://用户名.github.io/仓库名/`

**B. Vercel / Netlify**
把文件夹拖进网页上传框，拿到域名即可。

**C. Cloudflare Pages**
`Create project → Direct upload`，上传文件夹。

**D. 本地局域网**
```
cd 目录 && python3 -m http.server 8080
```
手机同一 Wi-Fi 访问 `http://电脑IP:8080`

## 二、装到 iPhone 主屏幕

1. Safari 打开你的域名
2. 底部 **分享** → **添加到主屏幕**
3. 从主屏幕图标启动 → 全屏、无地址栏、状态栏融合

> 必须是 Safari。微信/QQ 内置浏览器里加不到主屏幕。

## 三、加片源

点底部「片源」→ 填名称 + 接口地址 → 添加。加完自动测一次连通性。

接口长这样：

```
https://站点域名/api.php/provide/vod/
```

一个源里通常几千部。加 5~10 个源，覆盖率就很高了。

**批量导入**：点「批量粘贴 JSON 导入」，粘贴：

```json
[
  {"name": "源一", "api": "https://a.com/api.php/provide/vod/"},
  {"name": "源二", "api": "https://b.com/api.php/provide/vod/"}
]
```

## 四、源没响应怎么办

三种原因，按顺序排查：

1. **站点挂了 / 换域名了** —— 这类站寿命短，多备几个
2. **接口不允许跨域（CORS）** —— 最常见
3. **接口地址写错** —— 结尾要带 `/`

跨域就用 Cloudflare Worker 套一层代理：

```js
export default {
  async fetch(request) {
    const u = new URL(request.url);
    const target = u.searchParams.get('u');
    if (!target) return new Response('missing u', { status: 400 });
    const r = await fetch(target, { headers: { 'User-Agent': 'Mozilla/5.0' } });
    const h = new Headers(r.headers);
    h.set('Access-Control-Allow-Origin', '*');
    h.delete('content-security-policy');
    return new Response(r.body, { status: r.status, headers: h });
  }
};
```

部署后把接口地址改成：

```
https://你的worker.workers.dev/?u=https://原接口/api.php/provide/vod/&ac=videolist&wd=关键词
```

（应用会自动把 `ac/pg/wd/ids` 追加在后面，Worker 只要透传 `u` 参数即可。）

## 五、功能

- 首页：多源「最新更新」横滑
- 搜索：并发检索所有源，按源分组
- 详情：简介展开、多线路切换、剧集网格
- 播放：iOS 原生 HLS（m3u8 直接播），记忆播放进度
- 收藏：本地存储
- 片源：增删、单源开关、连通性测试、JSON 导入导出

## 六、预览界面

访问 `你的域名/?demo=1` 可以看内置示例数据，不联网也能看 UI。

## 七、已知边界

- 播放地址若是网页而非直链 m3u8/mp4，用播放器右下「浏览器打开」跳转
- iOS 只通过 `<video>` 播 m3u8，加密流（DRM）放不了
- 首次播放要允许自动播放，Safari 设置里关掉「阻止跨站追踪」可减少播放失败
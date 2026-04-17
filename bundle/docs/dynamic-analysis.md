# 动态拆解

## 1. 产物位置

完整动态抓取产物位于：

- `artifacts/dynamic-analysis-20260417/`

其中每个场景目录都包含：

- `network.json`：逐请求记录，含 URL、方法、状态码、资源类型、发起者、响应头、TLS 信息、保存下来的响应体路径
- `dom.html`：页面最终 DOM 快照
- `scripts.json`：脚本清单，含外链脚本和内联脚本内容
- `forms.json`：表单和输入项结构
- `frames.json`：`frame / iframe` 结构
- `links.json`：页面内可见链接
- `resources/`：保存下来的 HTML / JS / JSON 响应体

统一索引由以下文件提供：

- `artifacts/dynamic-analysis-20260417/index.json`
- `artifacts/dynamic-analysis-20260417/report.json`
- `artifacts/dynamic-analysis-20260417/report.md`

## 2. 动态方法

本次动态拆解使用隔离 Chrome profile 和 DevTools Protocol 直接抓取页面行为：

- 代理出口固定为 Surge 本地代理
- 通过 CDP 记录 `requestWillBeSent / responseReceived / loadingFinished / loadingFailed`
- 每个场景分别保存 DOM、脚本、表单和响应体
- 所有 URL 在落盘前均已去活化

抓取入口脚本：

- `scripts/cdp_capture.mjs`

汇总脚本：

- `scripts/build_dynamic_report.mjs`

## 3. 场景覆盖

本轮覆盖了 19 个场景：

1. `01-jul-home`
2. `02-rk-home`
3. `03-rk-home-click`
4. `04-step-in`
5. `05-step-in-submit`
6. `06-step-code`
7. `07-step-code-submit`
8. `08-step-phone`
9. `09-step-phone-submit`
10. `10-step-msg`
11. `11-step-msg-submit`
12. `12-step-load`
13. `13-step-ok`
14. `14-step-ok-jump`
15. `15-step-err`
16. `16-step-in-fail`
17. `17-step-code-fail`
18. `18-app-data-config`
19. `19-app-cess-js`

其中：

- `01` 到 `13`、`15` 到 `19` 为完整动态快照
- `14-step-ok-jump` 为部分推断场景
  说明：
  触发 `step_ok` 内的 `jump()` 后，页面跨站跳往 `docs.qq.com`，CDP 页面快照被打断；但最终落地文档 HTML 已保存，可用于证明最终收口站点

## 4. 全局结论

动态结果和静态分析完全一致：

- `jul[.]lanrenboy[.]com` 只承担跳板作用
- 主载荷站点为 `rk[.]dongybt[.]com`
- 核心控制脚本是 `app/data.js`
- 核心后台接口是 `app/data.php`
- 跟踪脚本为 `app/cess/index.php?id=5`
- 关键页面均通过同一套脚本组件和轮询逻辑驱动
- 最终通过 `conf.readyJump` 把受害者导向 `https://docs.qq.com/`

## 5. 怎么看这批产物

如果你要完整审请求链，优先看：

- `artifacts/dynamic-analysis-20260417/report.md`
- 各场景下的 `network.json`

如果你要完整审页面结构，优先看：

- 各场景下的 `dom.html`
- 各场景下的 `forms.json`
- 各场景下的 `scripts.json`

如果你要审落地响应体，优先看：

- 各场景下的 `resources/`

## 6. 研究边界

仓库仍然坚持同一原则：

- 公开的是去活化后的研究证据
- 不原样镜像整站可部署模板
- 不提供能直接复用的完整诈骗前端发布包

---
theme: default
title: 2026 年终工作汇报
info: 郑凌鹏 · CamThink 研发中心 · 中级前端开发工程师
author: 郑凌鹏
colorSchema: light
aspectRatio: 16/9
canvasWidth: 1120
fonts:
  sans: Microsoft YaHei
  serif: Microsoft YaHei
  mono: Consolas
  provider: none
drawings:
  persist: false
layout: cover
hideFooter: true
---

<div class="cover-page">
  <header class="cover-top">
    <span>CamThink 研发中心</span>
    <span>中级前端开发工程师</span>
  </header>
  <div class="cover-main">
    <p class="cover-year">2026</p>
    <h1 class="cover-title">年终工作汇报</h1>
  </div>
  <footer class="cover-bottom">
    <strong>郑凌鹏</strong>
    <span>2026 年 1 月 — 12 月</span>
  </footer>
</div>

---

<p class="kicker">年度节奏</p>
<h1>2026 年时间线</h1>

<div class="timeline">
  <div class="timeline-item">
    <div class="timeline-time">上半年</div>
    <div class="timeline-body">
      <strong>交付与基建</strong>
      <ul class="timeline-list">
        <li>官网、电商迭代和 NE503 Web 端开发</li>
        <li>海外服务器迁移、跨机自动备份</li>
        <li>博客等 AI 提效工具落地</li>
      </ul>
    </div>
  </div>
  <div class="timeline-item is-peak">
    <div class="timeline-time">年中</div>
    <div class="timeline-body">
      <strong>两条主线启动</strong>
      <ul class="timeline-list">
        <li>5 月起推进独立站拆分，7 月 29 日 Next.js 全量上线</li>
        <li>同月完成自动化营销系统首版并接入官网</li>
        <li>对接星纵开放平台，上线隧道中转平台</li>
      </ul>
    </div>
  </div>
  <div class="timeline-item is-peak">
    <div class="timeline-time">下半年</div>
    <div class="timeline-body">
      <strong>业务落地与交付完成</strong>
      <ul class="timeline-list">
        <li>自动化营销系统接到业务、运营、物流日常工作，全站表单改为自研</li>
        <li>NE503 交付完成，Player SDK 封装成通用能力并回接</li>
        <li>完成物流报价工具</li>
      </ul>
    </div>
  </div>
</div>

---

<p class="kicker">年度结果</p>
<h1>今年主要项目</h1>

<div class="cols-3 fill">
  <div class="panel is-brand">
    <p class="panel-kicker">独立站</p>
    <p class="overview-copy">今年完成架构重构。官网前台迁到 Next.js，7 月 29 日全量上线，购买仍用 WooCommerce。上半年增强完善了平台监控。</p>
    <ul class="panel-list">
      <li>展示页和内容页迁到 Next.js，后续改版不用再绑旧主题。</li>
      <li>上半年增强完善平台监控，用 Beszel、Uptime Kuma、Sentry 看服务器、站点和页面报错。</li>
      <li>数据容灾：代码、文件和数据库自动备份到另一台服务器。</li>
    </ul>
  </div>
  <div class="panel">
    <p class="panel-kicker">自动化营销系统</p>
    <p class="overview-copy">这是一个多来源信息集合平台。客户信息、独立站订单和用户行为先汇到一处，再做汇总、整理和挖掘。</p>
    <ul class="panel-list">
      <li>汇集客户档案、订单状态和站内浏览、加购、留资。</li>
      <li>按客户把订单和行为整理到一起，找出可跟进的信息。</li>
      <li>平台内完成营销邮件群发和独立站表单收集。</li>
    </ul>
  </div>
  <div class="panel">
    <p class="panel-kicker">NE503</p>
    <p class="overview-copy">Web 端今年交付完成。下半年把 NE301、NE503 上已有的视频流播放器，借助 AI 封装成通用 Player SDK。</p>
    <ul class="panel-list">
      <li>完成设备管理、视频预览、模型与应用、系统配置。</li>
      <li>完成 UI 设计，并补齐多语言、暗亮色主题和移动端适配。</li>
      <li>SDK 方便项目接入，内部按浏览器能力在 MSE、WebCodecs、WebAssembly 之间自适配。</li>
    </ul>
  </div>
</div>

---

<p class="kicker">独立站</p>
<h1>项目概览</h1>
<p class="section-lead">今年完成独立站架构重构。官网前台原来在 WordPress 上，页面偏重，改版也绑在旧主题里；展示页和内容页迁到 Next.js，购买继续用 WooCommerce，7 月 29 日全量上线。上半年增强完善了平台监控，站点能不能打开、服务器是否正常、页面有没有报错，都能即使通知。数据容灾方面，代码、文件和数据库自动化备份到本地和异地服务器。</p>

<div class="cols-3 fill">
  <div class="panel is-brand">
    <p class="panel-kicker">架构重构</p>
    <p class="overview-copy">展示和内容从 WordPress 前台拆出，下单和支付仍走 WooCommerce。7 月 29 日全量上线后，改页面和活动页不用再改旧主题。</p>
  </div>
  <div class="panel is-brand">
    <p class="panel-kicker">监控</p>
    <p class="overview-copy">上半年增强完善平台监控。Beszel 看主机和容器，Uptime Kuma 看站点能不能打开，Sentry 看页面报错，每周一做全站死链巡检。</p>
  </div>
  <div class="panel">
    <p class="panel-kicker">数据容灾</p>
    <p class="overview-copy">代码和文件按变化做差量备份，数据库做全量备份，自动送到另一台服务器，并按周期留下可以恢复的版本。</p>
  </div>
</div>

---

<p class="kicker">独立站重构</p>
<h1>重构收益</h1>
<p class="section-lead">打开更快，核心逻辑测试覆盖高，页面组件可以复用。</p>

<div class="metric-pair">
  <div>
    <p class="panel-kicker">CrUX</p>
    <table class="metric-table">
      <thead>
        <tr><th>项目</th><th>结果</th></tr>
      </thead>
      <tbody>
        <tr><td>首页 LCP</td><td>降低 60%</td></tr>
        <tr><td>三个核心产品页 LCP</td><td>降低 30%～44%</td></tr>
        <tr><td>移动端和桌面端</td><td>LCP、INP、CLS 均为良好</td></tr>
      </tbody>
    </table>
  </div>
  <div>
    <p class="panel-kicker">测试覆盖</p>
    <table class="metric-table">
      <thead>
        <tr><th>范围</th><th>结果</th></tr>
      </thead>
      <tbody>
        <tr><td>核心逻辑与接口</td><td>95.0%</td></tr>
        <tr><td>服务端 API</td><td>97.8%</td></tr>
        <tr><td>全仓语句覆盖</td><td>34.8%</td></tr>
        <tr><td>单元测试</td><td>94 个文件 / 529 个用例</td></tr>
      </tbody>
    </table>
    <p class="metric-note">静态展示页由 Playwright E2E 和链接检查覆盖。</p>
  </div>
</div>

<div class="benefit-rest">
  <div class="panel">
    <p class="panel-kicker">可复用组件</p>
    <p>按钮、输入、弹窗、分页、上传、下拉选择、表单和菜单收成公共组件，活动和内容页直接复用。</p>
  </div>
  <div class="panel">
    <p class="panel-kicker">工程与发布</p>
    <p>TypeScript、组件化和目录规范落地。CI 跑 lint、类型检查和单元测试。新官网发布走蓝绿，并做 Lighthouse 和内外链冒烟。</p>
  </div>
  <div class="panel">
    <p class="panel-kicker">展示与电商</p>
    <p>改版不再绑在 WordPress 主题上。WooCommerce 密钥走服务端代理，官网与电商的导航、页脚和活动栏保持一致。</p>
  </div>
</div>

---

<p class="kicker">自动化营销系统</p>
<h1>项目概览</h1>
<p class="section-lead">今年做成自动化营销系统。客户信息、独立站订单和用户行为原来分散在不同地方，系统先把这些数据汇到一起，再做汇总、整理和挖掘，并集成营销邮件群发、独立站表单收集。</p>

<div class="cols-3 fill">
  <div class="panel is-brand">
    <p class="panel-kicker">数据来源</p>
    <p class="overview-copy">收到三类数据：客户档案和往来记录，独立站的订单，以及站上的浏览、下载、加购和留资。</p>
  </div>
  <div class="panel">
    <p class="panel-kicker">数据处理</p>
    <p class="overview-copy">先汇总到同一处，再按客户把订单和行为整理到一起，从里面找出值得跟进的信息。</p>
  </div>
  <div class="panel">
    <p class="panel-kicker">营销工具</p>
    <p class="overview-copy">营销邮件可以在平台里群发，独立站表单也改为平台收集。业务、运营、物流的查看和跟进都在这个系统里完成。</p>
  </div>
</div>

---

<p class="kicker">自动化营销系统</p>
<h1>使用角色</h1>

<div class="cols-3 fill">
  <div class="panel is-brand">
    <p class="panel-kicker">业务</p>
    <h2>跟进高意向客户</h2>
    <p>查看客户档案、评分和往来邮件。</p>
    <p class="panel-result">客户汇总与跟进提醒，按角色定时送达。</p>
  </div>
  <div class="panel">
    <p class="panel-kicker">运营</p>
    <h2>看站点与用户行为</h2>
    <p>查看独立站与 Wiki 的站点、用户行为数据。</p>
    <p class="panel-result">站点数据总结，生成报告。</p>
  </div>
  <div class="panel">
    <p class="panel-kicker">物流</p>
    <h2>跟进订单与运单</h2>
    <p>自动化同步独立站、飞书和系统三端的订单与运单状态。</p>
    <p class="panel-result">订单和物流提醒，备货与运输进度可追踪。</p>
  </div>
</div>

---

<p class="kicker">自动化营销系统</p>
<h1>主要能力</h1>

<div class="cols-3 fill">
  <div class="panel is-brand">
    <p class="panel-kicker">01</p>
    <h2>评分与客户推荐</h2>
    <p>按浏览、下载、加购、留资等行为打分，并按行为做针对性推送。</p>
    <p class="panel-result">帮助识别更值得跟进的客户，支持意向客户自动分配。</p>
  </div>
  <div class="panel">
    <p class="panel-kicker">02</p>
    <h2>SES 邮件群发</h2>
    <p>集成亚马逊 SES，做预检、非法地址拉黑和发送限流，往来邮件按会话归纳。</p>
    <p class="panel-result">平台内可群发，业务不必在多个邮箱和后台之间切换。</p>
  </div>
  <div class="panel">
    <p class="panel-kicker">03</p>
    <h2>AI 应用</h2>
    <p>企业信息挖掘生成公司画像；输出运营总结、业务客户汇总、业务与物流提醒。</p>
    <p class="panel-result">结果通过飞书和邮件按角色定时推送。</p>
  </div>
</div>

---

<p class="kicker">NE503</p>
<h1>项目概览</h1>
<p class="section-lead">今年完成 NE503 Web 端交付，覆盖设备管理、视频预览、模型与应用和系统配置，完成 UI 设计，并补齐多语言、主题和移动端。下半年把 NE301、NE503 已有的视频流播放器封装成通用 Player SDK，按浏览器能力在 MSE、WebCodecs、WebAssembly 之间自适配。</p>

<div class="cols-2 fill">
  <div class="panel is-brand">
    <p class="panel-kicker">Web 端交付</p>
    <ul class="plain-list">
      <li>完成设备管理、视频预览、模型与应用、系统配置等核心页面。</li>
      <li>完成 UI 设计，并补齐多语言、暗亮色主题和移动端适配。</li>
      <li>跟进测试并完成问题修复，主线交付完成。</li>
      <li>播放能力从单台设备页面里抽出来，做成可复用的 SDK。</li>
    </ul>
  </div>
  <div class="panel">
    <p class="panel-kicker">CamThink Player SDK</p>
    <ul class="plain-list">
      <li>基于 NE301、NE503 已有的视频流播放器，下半年借助 AI 封装成通用 SDK。</li>
      <li>项目接入后，按浏览器能力自动选择解码方式，减少各项目重复处理兼容问题。</li>
    </ul>
    <div class="mode-row">
      <div><strong>MSE</strong><span>主流环境优先硬解</span></div>
      <div><strong>WebCodecs</strong><span>低延迟播放</span></div>
      <div><strong>WebAssembly</strong><span>软解 H.265，覆盖更多浏览器</span></div>
    </div>
  </div>
</div>

---

<p class="kicker">总结</p>
<h1>工作变化</h1>
<p class="section-lead">今年最大的变化，是从按需求交付前端页面，转向深入业务，把一个产品从需求分析跟到落地用起来。</p>

<div class="cols-3 fill">
  <div class="panel is-brand">
    <p class="panel-kicker">角色变化</p>
    <p class="overview-copy">上半年以按需求交付页面和交互为主；下半年在独立站重构和自动化营销系统上，开始主动推进方案，并跟到各角色日常落地。</p>
  </div>
  <div class="panel">
    <p class="panel-kicker">能力沉淀</p>
    <p class="overview-copy">写代码之外，开始真正了解业务、运营、物流的实际运转，从具体场景里找到技术的价值点；同时把播放器、公共组件和 AI 工具沉淀成可复用能力。</p>
  </div>
  <div class="panel">
    <p class="panel-kicker">仍需加强</p>
    <p class="overview-copy">一是项目前期的沟通对齐，启动前把真实诉求、边界和验收口径聊透，减少返工；二是上线后的效果追踪，补齐使用反馈与量化指标，验证系统是否真正发挥价值。</p>
  </div>
</div>

---

<p class="kicker">2027 计划</p>
<h1>明年主要规划</h1>

<div class="cols-3 fill">
  <div class="panel is-brand">
    <p class="panel-kicker">01 · AI 自动化拓客</p>
    <p class="overview-copy">从现有客户出发，先验证这条流程能不能跑通。</p>
    <ul class="panel-list">
      <li>寻找相似的海外目标公司。</li>
      <li>定位决策人，并确认可用的联系方式。</li>
      <li>小范围、低速联系，避免粗放群发。</li>
    </ul>
  </div>
  <div class="panel">
    <p class="panel-kicker">02 · 自动化营销系统</p>
    <p class="overview-copy">平台已经汇集客户、订单和行为。明年保证这些数据发挥更多价值。</p>
  </div>
  <div class="panel">
    <p class="panel-kicker">03 · 保证独立站稳定</p>
    <p class="overview-copy">保证官网和电商内容正常发布，系统稳定运行。</p>
  </div>
</div>

---
layout: cover
hideFooter: true
---

<div class="cover-page">
  <header class="cover-top">
    <span>CamThink 研发中心</span>
    <span>中级前端开发工程师</span>
  </header>
  <div class="cover-main">
    <h1 class="cover-title">谢谢</h1>
  </div>
  <footer class="cover-bottom">
    <strong>郑凌鹏</strong>
    <span>CamThink 研发中心</span>
  </footer>
</div>
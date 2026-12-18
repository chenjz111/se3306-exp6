# SE3306 实验六 · 工程化与模块联邦

三个子工程：debug-fixed（Vue/Pinia/Query/鉴权/虚拟列表）、federation-demo（Webpack 5 Host/Remote）、performance（Vue Slow/Fast Lighthouse 对照）。各目录 npm install、npm run build；performance npm run preview；debug-fixed node server/production.mjs；federation-demo 分别 npm run dev:host、npm run dev:remote。

[模块联邦](https://se3306-cjz-exp6.onrender.com) / [Remote](https://se3306-cjz-exp6-remote.onrender.com/remoteEntry.js) / [调试](https://se3306-cjz-exp6-debug.onrender.com) / [性能](https://se3306-cjz-exp6-performance.onrender.com)。公网站点源自原验证分支；调试部署另行复验。

[联调证据](https://github.com/chenjz111/se3306-exp1/actions/runs/49756906824)：5000 行→16 行、401/200、路由守卫、远程加载与卸载。[Lighthouse](https://github.com/chenjz111/se3306-exp1/actions/runs/49834357174)：Slow 三次中位分数64、Fast 100；LCP 9755.54→1355.14ms、TBT 75→0ms、列表2000→30、图片1720944→14609字节。自建允许的性能范例，生成图像非教师原图，Ubuntu CI Mobile 模拟。以上为先前自建案例的指标；公开 token 仅作教学用途。

## 最终验收与材料

任务一至五已补齐教师原始案例实测：401、条件断点、null 报错、修复、DOM 5000→16；教师原版 Lighthouse Slow 三次中位数44、Fast 100。原始 trace、截图和报告见本地补证包。uni-app 为选做，不作为本次必做提交范围。

[实验报告](实验报告-验收记录.md) · [AI 使用声明](AI%20使用声明.md)

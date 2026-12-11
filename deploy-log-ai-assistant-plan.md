# 部署日志 AI 智能顾问执行计划

## 功能范围与交互

| 场景 | 交互与验收 |
| --- | --- |
| 普通应用预发布 | 最近一次部署失败时，在「查看部署日志」旁显示「AI 诊断」。点击后按部署 ID 打开对应历史日志，等日志、阶段和顾问就绪后发起一次诊断。原有查看入口只打开日志。 |
| 普通应用部署历史 | 失败横幅提供「AI 诊断」，报错行提供「问小鲸」。在右侧查看根因和修复建议，通过「定位到报错日志行」滚动并高亮对应行。 |
| 云原生部署日志和历史抽屉 | 失败状态条的入口位于「重新部署」左侧。在线日志和历史抽屉使用相同的报错行入口、右侧面板及定位行为。 |
| 空日志及请求冲突 | 无可分析的日志时，显示原型反馈并保留手动输入。生成中再次发起整次诊断时给出等待提示。生成中点击「问小鲸」时，保留该行引用供用户稍后发送。 |

部署页面的按钮位置、高亮、状态与文案按在线原型验收。顾问区域复用 AI 小鲸标准 UI。本期范围排除全局入口、「TODO 栏」和「引导选项」的定制开发。知识库接入由后端或 AI 小鲸侧负责。[前端子需求](https://tapd.woa.com/tapd_fe/69995494/story/detail/1069995494140880106) · [父需求](https://tapd.woa.com/tapd_fe/69995494/story/detail/1069995494140440596) · [在线原型](https://bkrepo.woa.com/generic/bkms-jiayuan/jiayuan/paas/feat/deploy-log-ai-assistant/index.html?preview=true#/developer-center/apps/demo-app/deployments/stag)

## 模块与复用

- 普通应用复用 `deploy-action` 的最近失败记录及 `deploy-history` 已有的日志详情路由。通过一次性路由参数区分 AI 诊断和普通查看。目标不在当前历史页时，查最新预发布记录并按原部署 ID 匹配。
- 云原生复用 `deploy-status-detail`、部署状态栏和历史日志抽屉。仅在云原生部署历史的调用处启用共享抽屉中的顾问。部署失败状态沿用现有部署结果，日志侧继续复用历史结果和实时日志流。
- 以 `@blueking/ai-blueking@3.1.3` 的 `ChatBotV2` 实现右侧面板。仅在首次打开时加载组件和样式，组件就绪后通过 SDK 发送诊断、管理引用并接收生成事件。诊断结果的定位操作按消息 ID 关联原日志行。日志逐行保留原 ANSI 数据和 HTML 净化，按部署和阶段定位。[npm 包](https://www.npmjs.com/package/@blueking/ai-blueking) · [3.1.3 Vue 2 入口](https://github.com/TencentBlueKing/bk-aidev-agent/blob/e02db7949990855532a7ddb34a87ff3fd0c73501/src/frontend/ai-blueking/packages/ai-blueking/src/vue2.ts)

## API 与联调事项

- 前端使用 `BK_AI_AGENT_API_URL` 配置诊断 Agent 的 API 基础地址。配置留空时隐藏诊断入口。Agent 需要支持 SDK 的初始化、会话和 AG-UI 流式协议。仓库现有 `POST /api/ai/assistant/` 的通用聊天请求体与该协议不同。
- 当前接入通过 `requestOptions.context` 传入 `app_code`、`module_name`、`environment`、`deployment_id` 及适用时的 `log_line_id`。行文本通过 SDK 引用发送。联调确认字段口径、鉴权、日志来源、脱敏与截取规则，以及停止生成、会话归属和知识库就绪情况。
- 与产品确认标准面板的呈现差异、是否覆盖部署进行中的入口、非主报错行的显隐和结果里的其他业务操作。当前按失败状态启用，报错行识别使用部署日志的错误颜色和失败标记。验证预发布目标记录位于历史首屏外的场景，以及归档空日志与请求失败的区别。

## 执行与验收

1. 在现有 Node、npm 和 Webpack 环境安装并打包小鲸组件，验证 Vue 2 挂载、程序化发送、日志引用和消息操作。
2. 在普通应用验收预发布自动诊断、失败历史诊断、普通查看、空日志，以及重复点击不重复发送。
3. 在云原生应用验收实时失败和历史失败的诊断入口、行定位、等待反馈。回归重新部署、返回、下载日志、登录调试和实时阶段更新。
4. 配置真实 Agent 后完成端到端联调，验证普通应用生产部署页、镜像构建历史和下架日志的入口范围，按 TAPD AC-001 至 AC-004 验收。提交前对改动的前端文件执行定向 ESLint 和构建检查。

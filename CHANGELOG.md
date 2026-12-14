# Changelog

## 1.3.4

- 界面加强：版本块底部单独一行「发起人 · 申请时间」，名字加粗、时间右对齐，一眼能看到是谁部署的
- 有任务号时发起人可点，直接跳到该 OTA 任务详情页（模板 `VITE_DEPLOY_TASK_URL_TEMPLATE`，占位符 `{task}`）
- 没有部署记录时显示「暂无记录」，不留空白

## 1.3.3

- 口径修正：卡片这一行改成「由 xxx 于 MM-DD HH:MM 发起」，时间取**申请时间**（OTA 任务 `applyTime`），不再是部署成功时间
- 版本记录里带了 `otaTaskId`，采集时按任务 ID 取发起人（`addUser`）与申请时间，悬停可看到任务号
- 新增 `deploy_task` 列记录任务 ID（`0001_init.sql` 带 `add column if not exists`）
- 任务详情接口失败时只显示发起人、不显示时间，避免把成功时间当成申请时间

## 1.3.2

- 卡片版本区新增一行「由 xxx 于 MM-DD HH:MM 部署」：当前版本是谁在什么时候部署的一眼可见
- 数据模型加 `deployed_by` / `deployed_at` 两列（`0001_init.sql` 里带 `add column if not exists`，老库直接重跑即可升级）
- mock 数据源同步生成假的部署人/部署时间，演示模式同样能看到这一行
- 没有部署记录时显示「部署记录暂无」，不占额外空白

## 1.3.1

- 修右栏「最近变化」里长版本名把侧栏顶出去的排版问题（`min-w-0` + 长单词强制换行）

## 1.3.0

- 全部换成通用命名：`autocar_version` → `firmware_version`，界面上写「固件版本」，代码里不再出现任何厂商专有名词
- 演示数据扩到 10 辆车，并附带 4 条变更记录，右栏「最近变化」不再是空的
- README 增加「下载下来就能跑」，明确虚拟数据库就是 `web/public/demo/` 下那两个 JSON

## 1.2.0

- 新增**演示模式**：不配数据库时自动读 `web/public/demo/*.json`，`npm install && npm run dev` 就能看到完整界面
- 新增 `python -m vehicle_ops --export <dir>`，用假数据源一键生成前端演示数据
- 卡片底部新增「监控 / 任务 / 平台」三个外链按钮，地址由 `VITE_MONITOR_URL_TEMPLATE`、`VITE_TASK_URL_TEMPLATE`、`VITE_VEHICLE_SOURCE_URL` 配置，不配则不显示
- README 重写，按「只看界面 / 带本地库 / 接自己平台」三种跑法组织

## 1.1.0

- 四层筛选：车型 / 状态 / **站点** / 单车号，每层带计数，支持组合与一键清空
- 在线判定改为 20 分钟窗口（大于采集周期，修掉「采集间隙集体闪离线」的问题）
- 采集数据过期时显示「数据未更新」，不再误报离线
- 卡片「在线状态」支持跳转源平台核对，悬停显示精确上报时间（需配置 `VITE_VEHICLE_SOURCE_URL`）
- 看板信息层级重做：KPI 带在线率进度条、右栏 sticky、卡片信息分层

## 1.0.0

- 采集器：`provider` 抽象 + 统一 `Vehicle` 模型，状态码翻译与班次判定收敛在 `status.py`
- 存储：`vehicle_status` 快照 + `vehicle_events` 变更流水，幂等 upsert，只记「新旧都非空且不同」的变化
- 看板：KPI、筛选搜索、车辆卡片、版本分布、最近变化、采集超时告警
- 18 个单测覆盖状态映射、班次判定、变更 diff、模型转换
- CI：采集器单测 + mock 冒烟 + 前端构建

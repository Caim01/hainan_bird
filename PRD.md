# PRD-海南动物疫病AI智能辅助诊断系统-V1.0

**版本**：V1.0  
**日期**：2026-04-06  
**计划初测截止**：2026-06-10（系统初步测试完成）  
**产品形态**：H5（先行） + 小程序（必须，V1.0 采用 WebView 承载 H5） + 管理后台（Web）  
**技术栈定版**：后端 PHP + MySQL；前端 Vue；AI 推理服务 Python（建议独立部署）  
**主要动物种类**：鹦鹉（V1.0）  
**疫病范围**：鸟类疫病（V1.0 疾病库空表起步，后台维护）  
**诊断输出**：Top-3（固定）  
**图片上传限制**：最多 3 张；单张 ≤ 10MB；jpg/jpeg/png

---

## 版本记录

| 版本 | 日期 | 作者 | 说明 |
|---|---|---|---|
| V1.0 | 2026-04-06 | - | 首版 PRD 定版：PHP+MySQL+Vue；小程序 WebView；邮箱登录；Top-3；图片限制 |

---

## 1. 项目背景与目标

### 1.1 项目背景

海南地区基层兽医站、养殖场在疫病现场筛查场景普遍存在：
- 识别依赖经验，人员水平参差
- 现场初筛效率不高，标准化不足
- 数据留存、追溯弱，难形成区域性疫病知识资产
- 专家咨询与送检流程不顺畅

### 1.2 项目名称与周期

- 项目名称：**基于海南自贸港的动物疫病 AI 智能辅助诊断系统**
- 建设周期：**2026-06-10 前完成系统初步测试**

### 1.3 核心目标

- 构建海南本地化动物疫病图像数据集（含标注体系）
- 训练并上线 AI 智能辅助诊断模型
- 开发轻量化、易操作、基层可用的 AI 诊断系统
- 服务基层兽医、养殖场快速筛查（AI 辅助诊断 + 数据留存 + 专家建议 + 送检指引 + 溯源可查）

---

## 2. 系统总体定位

### 2.1 适用对象

- 基层兽医站
- 养殖场
- 检测实验室
- 专家（咨询建议）
- 管理员（权限、配置、审计、统计）

### 2.2 系统定位

- 轻量型：移动端/网页端可用
- 现场快速初筛：拍照 → 识别 → 看结果
- 可追溯：诊断记录、报告、送检信息、专家建议留存

### 2.3 技术路线（产品视角）

- 输入：图片 +（可选）提示词/症状描述
- AI：深度学习模型推理（Top-3）
- 输出：疑似疫病类型 + 置信度 + 典型症状 + 鉴别要点 + 处置/送检/专家建议
- 部署：云端 + 本地轻量化部署（V1.0 优先云端；本地部署预留）

---

## 3. 产品范围（V1.0 必须实现）

### 3.1 模块总览

1. 数据采集与标注模块
2. AI 智能诊断核心模块
3. 系统管理后台
4. 诊断报告与建议模块
5. 面向基层的极简交互界面（H5 + 小程序 WebView 入口）

---

## 4. 业务流程（核心闭环）

### 4.1 现场诊断流程（H5/基层端）

1. 邮箱登录
2. 进入"开始诊断"
3. 上传/拍摄图片（1~3 张）
4. （选填）选择部位、症状（多选）、自由描述
5. 提交诊断 → AI 推理
6. 输出 Top-3 疑似疫病 + 置信度 + 典型症状/鉴别要点 + 建议
7. 一键生成报告（预览/导出 PDF/打印）
8. （可选）发起专家咨询/生成送检单
9. 数据沉淀：记录可查询、可追溯、可统计

### 4.2 数据闭环（后台）

1. 疫病库/分类/部位/症状枚举维护（空表起步）
2. 数据集上传与标注、审核
3. 训练评估 → 发布模型版本
4. 线上效果与诊断记录回收 → 持续迭代

---

## 5. 功能需求（V1.0）

### 5.1 数据采集与标注模块（必须）

**目标**：构建海南本地化鸟类疫病图像数据集，并持续扩充。

**功能点**：
- 图片上传/拍摄（单张/批量）
- 自动预处理：归一化、裁剪、增强（可配置开关）
- 标注：
  - 单张标注：疫病标签、部位、症状（选填）、备注
  - 批量标注：对同批次快速打标签
  - 审核流程：草稿/已审核/驳回（auditor 可操作）
- 标签管理：疫病标签 CRUD、分类分级、启用/禁用

**验收要点**：
- 支持批量导入/导出
- 标注记录可追溯（标注人、审核人、时间、状态）

---

### 5.2 AI 智能诊断核心模块（必须）

**输入**：
- 图片：必填（1~3 张）
- 结构化信息：部位（选填）、症状（多选选填）
- 自由文本提示词：选填

**输出**：
- Top-3 疑似疫病类型（固定）
- 置信度（0~1 或百分比展示）
- 典型症状、鉴别要点
- 处置建议、防控措施、送检指引（内容从知识库/模型解释/模板拼装）

**验收要点**：
- 诊断结果可解释、可追溯（关联模型版本）
- 失败可重试

---

### 5.3 系统管理后台（必须）

**功能点**：
- 用户管理、机构管理、权限分级
- AI 功能管理：模型版本发布/启用/停用/回滚（至少回滚到上一版）
- 诊断记录查询、统计、导出
- 专家库（基础信息维护、擅长领域）
- 送检信息管理（生成、状态流转、回填检测报告）
- 数据备份策略（V1.0 可先形成运维说明）
- 日志审计（登录、导出、配置变更、模型发布等）

---

### 5.4 诊断报告与建议模块（必须）

**报告内容结构**：
- 基本信息：时间、用户/机构、动物种类
- 输入材料：图片缩略图、部位/症状、提示词文本
- AI 结果：Top-3、置信度、模型版本
- 典型症状与鉴别要点
- 处置建议、防控措施、送检指引
- 声明：AI 辅助初筛，不替代实验室检测与执业兽医诊断

**功能点**：
- 一键生成报告
- 支持打印、导出 PDF

---

### 5.5 简易交互界面（面向基层）（必须）

- 极简：拍照/上传 → 识别 → 看结果
- 适配手机浏览器
- 小程序必须：V1.0 用 WebView 打开 H5

---

## 6. 非功能需求（NFR）

1. **准确率**：常见鸟类疫病识别达到实用化水平（以验收测试集指标为准）
2. **响应速度**：单张图片识别耗时（待技术评审明确，建议统计 P95）
3. **部署方式**：云端 + 本地轻量化部署（预留）
4. **兼容性**：手机/平板/电脑通用
5. **安全性**：HTTPS、敏感字段保护、操作留痕、隐私保护
6. **扩展性**：支持新增动物种类、疫病种类、对接溯源系统（接口预留）

---

## 7. 数据需求

### 7.1 数据来源

海南本地养殖场、疫病监测点、实验室历史案例

### 7.2 数据类型

临床症状图、病理变化图、检测报告文本

### 7.3 数据标准

统一格式、统一标注、统一疫病名称（含编码/别名）

### 7.4 数据规模

构建满足模型训练的本地化图像数据集（规模按训练效果迭代）

---

## 8. 交付成果

1. 动物疫病 AI 诊断模型 1 套
2. AI 智能辅助诊断系统 1 套（H5 + 管理后台 + 小程序入口）
3. 软件著作权 1 项（名称：海南动物疫病AI智能辅助诊断系统）
4. 使用说明书、部署文档、培训视频、测试报告
5. 项目总结报告、应用示范报告

---

## 9. 对接与落地要求

在养殖场、兽医站开展试用验证，形成试用反馈与改进闭环。

---

## 10. 验收标准

1. 系统功能完整、运行稳定
2. AI 模型识别效果满足实际使用
3. 完成软件著作权登记（按项目约定）
4. 形成可落地、可推广的应用成果（试点/示范材料齐备）

---

## 11. 技术栈与架构（定版）

### 11.1 技术栈

- **前端**：Vue 3 + Vite + TS + Pinia + Axios；后台 Vue3 + Element Plus
- **后端**：PHP 8.2+（建议 Laravel 10/11）
- **DB**：MySQL 8.0（utf8mb4）
- **文件/图片**：对象存储（建议 MinIO/OSS/COS）
- **AI 推理**：Python + FastAPI（建议独立服务，通过 HTTP 调用）

### 11.2 架构建议

- **业务服务（PHP）**：鉴权、权限、诊断记录、报告、配置、统计、导出
- **推理服务（Python）**：图片+文本 → Top-3 + 解释信息
- **前端（H5/后台）**：调用业务 API，业务 API 再调用推理服务或直接代理

---

## 12. 词表体系：疫病分级 + 部位/症状枚举（必须）

### 12.1 疫病分类分级（bird/parrot）

- 一级分类建议：病毒性 / 细菌性 / 真菌性 / 寄生虫性 / 营养代谢性 / 中毒性 / 外伤与其他
- 二级分类：可按系统/部位补充（呼吸道/消化道/皮肤羽毛/神经等）

### 12.2 部位枚举（选填）

用于提交诊断与标注：眼 / 口腔 / 鼻腔 / 羽毛 / 皮肤 / 脚爪 / 泄殖腔 / 粪便 / 其他（后台可维护）

### 12.3 症状枚举（选填，多选）

用于结构化提示：精神沉郁、食欲下降、呼吸困难、腹泻、脱羽、羽毛蓬乱、跛行、抽搐、眼鼻分泌物等（后台可维护扩展）

---

## 13. 数据库模型设计（MySQL 逻辑模型草案）

> 说明：此处为可落表的逻辑设计草案，便于研发估时与实现；物理索引与性能优化可在技术方案中细化。

### 13.1 组织与用户

```
org(id, name, type, region_code, address, created_at, updated_at)
user(id, org_id, email, password_hash, name, status, last_login_at, created_at, updated_at)
role(id, code, name)
user_role(user_id, role_id)
```

### 13.2 词表：动物、分类、疫病、部位、症状

```
species(id, code, name)
disease_category(id, species_id, parent_id, code, name, sort_no)
disease(id, species_id, category_id, code, name_cn, name_en, aliases, typical_symptoms, diff_points, control_measures, enabled)
body_part(id, species_id, code, name, enabled)
symptom(id, species_id, code, name, enabled)
```

### 13.3 诊断业务

```
model_version(id, species_id, version_name, metrics, model_file_url, status, released_at, created_at, updated_at)
diagnosis(id, org_id, user_id, species_id, body_part_id, symptom_ids, prompt_text, status, model_version_id, topk, client_type, error_message, finished_at, created_at, updated_at)
diagnosis_image(id, diagnosis_id, image_url, thumbnail_url, preprocess_meta, created_at, updated_at)
diagnosis_result(id, diagnosis_id, rank_no, disease_id, confidence, explain, created_at, updated_at)
report(id, diagnosis_id, report_no, content_html, pdf_url, created_at, updated_at)
```

### 13.4 专家与送检（V1.0 可做基础能力）

```
expert(id, name, title, org, phone, specialties, enabled, created_at, updated_at)
expert_assignment(id, diagnosis_id, expert_id, status, suggestion_text, replied_at, created_at, updated_at)
sample_submission(id, diagnosis_id, sample_no, sample_type, receiver_org, status, lab_report_text, lab_report_file_url, created_at, updated_at)
```

### 13.5 数据集与标注（用于训练迭代）

```
dataset(id, name, species_id, description, created_by, created_at, updated_at)
dataset_item(id, dataset_id, image_url, source_type, source_org_id, meta, created_at, updated_at)
annotation(id, dataset_item_id, disease_id, body_part_id, symptom_ids, annotator_user_id, reviewer_user_id, status, reviewed_at, created_at, updated_at)
```

### 13.6 审计日志

```
audit_log(id, user_id, action, target_type, target_id, ip, ua, detail, created_at)
```

### 13.7 核心索引建议（最小集）

- `diagnosis(user_id, created_at)`
- `diagnosis(org_id, created_at)`
- `diagnosis_result(diagnosis_id, rank_no)`
- `annotation(status, created_at)`
- `sample_submission(status, created_at)`

---

## 14. 页面清单（IA）

### 14.1 H5（基层端）

- 登录
- 首页/开始诊断
- 新建诊断（上传图片、选填部位/症状、选填描述）
- 诊断中
- 诊断结果（Top-3）
- 报告预览/导出 PDF/打印
- 诊断记录列表/详情
- 我的/退出

### 14.2 管理后台（Web）

- 仪表盘
- 用户/机构/角色权限
- 疫病分类（分级）
- 疫病库（空表起步，维护启用/禁用、知识要点）
- 部位枚举、症状枚举
- 诊断记录查询/导出、报告管理
- 专家库、送检管理
- 模型版本管理
- 数据集与标注、审核
- 审计日志

### 14.3 小程序（WebView 承载 H5）

- 小程序首页 → WebView 打开 H5 URL

---

## 15. 权限矩阵（V1.0）

| 角色 | H5诊断 | 查看记录 | 管理疫病库 | 管理用户 | 审核标注 | 发布模型 | 查看日志 |
|---|---|---|---|---|---|---|---|
| 基层用户 | ✓ | 自己 | - | - | - | - | - |
| 机构管理员 | ✓ | 本机构 | - | 本机构 | - | - | - |
| 标注员 | - | - | - | - | 标注 | - | - |
| 审核员 | - | - | - | - | 审核 | - | - |
| 专家 | - | 被分配 | - | - | - | - | - |
| 管理员 | ✓ | 全部 | ✓ | ✓ | ✓ | ✓ | ✓ |

---

## 16. 状态机（V1.0）

- **Diagnosis.status**：`pending` / `running` / `succeeded` / `failed`
- **SampleSubmission.status**：`draft` / `submitted` / `received` / `reported`
- **ModelVersion.status**：`active` / `inactive`

---

## 17. API 清单（V1.0）

### 17.1 统一响应格式

- 成功：`{ code: 0, message: "ok", data: {...} }`
- 失败：`{ code: 非0, message: "error_code", data: {...可选} }`

### 17.2 鉴权

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | /api/auth/login | 邮箱+密码登录 |
| GET | /api/auth/me | 获取当前用户信息 |
| POST | /api/auth/logout | 登出（可选） |

### 17.3 枚举与词表

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | /api/meta/species | 物种列表 |
| GET | /api/meta/body-parts?species_id= | 部位枚举 |
| GET | /api/meta/symptoms?species_id= | 症状枚举 |
| GET | /api/meta/diseases?species_id= | 疫病列表（可选） |

### 17.4 诊断（Top-3，图片 1~3 张）

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | /api/diagnoses | 提交诊断（multipart/form-data；最多3张；单张≤10MB；jpg/jpeg/png） |
| GET | /api/diagnoses/{id} | 获取诊断详情 |
| POST | /api/diagnoses/{id}/retry | 重试失败诊断 |
| GET | /api/diagnoses?mine=1&page=&page_size= | 诊断记录列表 |

### 17.5 报告

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | /api/diagnoses/{id}/report | 生成报告 |
| GET | /api/reports/{id} | 获取报告 |

### 17.6 专家与送检

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | /api/diagnoses/{id}/expert-requests | 发起专家咨询（预留） |
| POST | /api/expert/assignments/{id}/reply | 专家回复建议 |
| POST | /api/diagnoses/{id}/sample-submissions | 创建送检单 |
| PATCH | /api/sample-submissions/{id} | 更新送检状态 |

### 17.7 管理后台（admin）

| 方法 | 路径 | 说明 |
|---|---|---|
| CRUD | /api/admin/disease-categories | 疫病分类管理 |
| CRUD | /api/admin/diseases | 疫病库管理 |
| CRUD | /api/admin/body-parts | 部位枚举管理 |
| CRUD | /api/admin/symptoms | 症状枚举管理 |
| GET | /api/admin/diagnoses | 诊断记录查询/导出 |
| CRUD | /api/admin/model-versions | 模型版本管理 |
| GET | /api/admin/audit-logs | 审计日志查询 |

---

## 18. 交互与校验（定版）

- **Top-K**：固定 3
- **图片**：最多 3 张；单张 ≤ 10MB；jpg/jpeg/png
- **部位、症状、描述**：均选填（方案A）
- **失败可重试**：`failed` → `retry`
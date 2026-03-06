# 主播大赛·虚拟购物H5 部署指南（Supabase版）

## 📋 项目说明
这是一个基于 Vue 3 + Supabase 的虚拟购物系统，用于主播大赛观众投票评分。
- 观众扫码下单购买商品，销量=选手得票数
- 工作人员通过数据看板实时查看统计，比赛结束后导出数据给评委

---

## 🚀 快速部署（3步上线）

### 第1步：配置 Supabase 数据库（已完成✓）

Supabase 配置已内置在代码中，无需额外配置。

### 第2步：部署上线（2分钟）

**最简单方式 - Netlify Drop**：
1. 将整个 `shopping-h5` 文件夹拖拽到 [netlify.com/drop](https://app.netlify.com/drop)
2. 等待30秒，获得一个免费域名（如 `xxx.netlify.app`）

**备用方式 - GitHub Pages**：
1. 上传到 GitHub
2. Settings → Pages → 启用

### 第3步：生成二维码

1. 使用任意二维码生成工具
2. 输入你的域名 + `/index.html`（例如：`https://your-site.netlify.app/index.html`）
3. 生成二维码供观众扫码

---

## 📱 使用说明

### 观众端（index.html）
- 访问：`你的域名/index.html`
- 功能：浏览商品 → 加入购物车 → 下单（每人每商品限购1件，总额≤6000元）

### 工作人员端（admin.html）
- 访问：`你的域名/admin.html`
- 功能：
  - 实时查看各选手销量、销售额
  - 查看每款商品的销量明细
  - 查看观众购买记录
  - 一键导出CSV数据

---

## 🗄️ 数据库结构

Supabase 数据库已创建以下表：

### orders 表（订单记录）
| 字段名 | 类型 | 说明 |
|--------|------|------|
| id | bigint | 订单ID（自增）|
| user_id | text | 用户ID |
| products | array | 商品ID数组 |
| total | integer | 订单总额 |
| created_at | timestamp | 创建时间 |

---

## ⚠️ 注意事项

1. **密钥安全**：
   - `index.html` 使用 anon 公钥，仅限观众访问
   - `admin.html` 使用 service_role 密钥，仅限工作人员访问，请勿公开分享

2. **数据重置**：
   - 每场比赛结束后，可在 Supabase 控制台清空 `orders` 表数据
   - 或在 SQL 编辑器执行：`TRUNCATE TABLE orders;`

3. **免费额度**：
   - Supabase 免费版提供 500MB 数据库存储
   - 30人×30分钟的比赛，数据量仅几KB，完全够用

---

## 🔄 比赛结束后数据重置

在 Supabase 控制台：
1. 进入你的项目
2. SQL Editor → New query
3. 执行以下 SQL：
   ```sql
   TRUNCATE TABLE orders RESTART IDENTITY;
   ```

---

## 🎯 产品清单（预置）

| 商品ID | 商品名称 | 单价 | 所属选手 |
|--------|---------|------|---------|
| 1 | 智能手表 | 800 | 选手A |
| 2 | 无线耳机 | 500 | 选手A |
| 3 | 蓝牙音箱 | 600 | 选手A |
| 4 | 咖啡机 | 1200 | 选手B |
| 5 | 空气炸锅 | 400 | 选手B |
| 6 | 榨汁机 | 350 | 选手B |
| 7 | 运动鞋 | 900 | 选手C |
| 8 | 运动服 | 450 | 选手C |
| 9 | 运动帽 | 150 | 选手C |

---

## 📞 技术支持

如遇问题，检查：
1. 浏览器控制台是否有报错（F12打开）
2. Supabase 项目状态是否正常
3. 网络连接是否通畅

---

## ✅ Supabase 配置已完成

- Project URL: https://pewvoezygdzxnykulnzp.supabase.co
- Anon Key: 已配置在 index.html
- Service Role Key: 已配置在 admin.html
- 数据库表: orders 表已创建

**所有配置已内置，直接部署即可使用！**

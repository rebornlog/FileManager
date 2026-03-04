# 🚀 从零搭建个人知识库：starLog 项目开发实录

> 💡 **摘要**：记录从 0 到 1 搭建个人知识库系统的全过程，包含技术选型、架构设计、踩坑实录和解决方案。基于 Next.js + FastAPI + PostgreSQL，集成 A 股实时行情，打造现代化的知识管理与金融分析平台。

---

## 📋 目录

- [项目背景](#-项目背景)
- [技术选型](#-技术选型)
- [架构设计](#-架构设计)
- [开发过程](#-开发过程)
- [踩坑实录](#-踩坑实录)
- [成果展示](#-成果展示)
- [后续计划](#-后续计划)
- [参考资源](#-参考资源)

---

## 🎯 项目背景

### 为什么做这个项目？

作为一个开发工程师 + 投资爱好者，我一直需要一个既能管理技术文档，又能查看股票行情的平台。市面上的产品要么太重（如 Confluence），要么功能单一（如纯博客系统）。

**核心需求：**
1. 📝 技术文档管理（Markdown 支持）
2. 📈 A 股实时行情查看
3. 🎨 美观的 UI（宫崎骏风格）
4. 📦 易部署（Docker 一键启动）
5. 🔍 快速检索

### 项目定位

| 维度 | 定位 |
|------|------|
| 用户群体 | 个人开发者、投资爱好者 |
| 使用场景 | 知识管理、股票观察 |
| 部署方式 | 私有化部署、开源免费 |
| 技术特点 | 全栈 TypeScript、Python 微服务 |

---

## 🛠️ 技术选型

### 前端技术栈

```
Next.js 15          # React 框架（App Router）
TypeScript          # 类型安全
Tailwind CSS        # 原子化 CSS
Contentlayer        # MDX 内容管理
```

**选型理由：**
- ✅ Next.js 15 支持 Server Components，SEO 友好
- ✅ TypeScript 减少运行时错误
- ✅ Tailwind 快速构建 UI
- ✅ Contentlayer 原生支持 Markdown

### 后端技术栈

```
Next.js API Routes  # 主后端（文档、文件）
FastAPI (Python)    # 金融服务（股票行情）
PostgreSQL          # 主数据库
Prisma              # ORM 框架
```

**选型理由：**
- ✅ Next.js API Routes 前后端统一语言
- ✅ FastAPI 性能好，自动生成交互式文档
- ✅ PostgreSQL 支持 JSONB 和全文检索
- ✅ Prisma 类型安全，开发效率高

### 数据源选择

| 数据源 | 状态 | 说明 |
|--------|------|------|
| ~~Finnhub~~ | ❌ 放弃 | 需要 API Key，免费额度有限 |
| ~~新浪财经~~ | ❌ 放弃 | 服务器环境访问被禁 (403) |
| **腾讯财经** | ✅ 使用 | 无需 API Key，数据稳定 |

---

## 🏗️ 架构设计

### 整体架构

```
┌─────────────────────────────────────────┐
│         前端 (Next.js 15)                │
│  博客 / 知识库 / 金融数据可视化           │
│  端口：3000                              │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│       后端 API (Next.js Routes)          │
│  文档 CRUD / 文件上传 / 用户认证          │
└─────────────────────────────────────────┘
                    ↓
        ┌───────────┴───────────┐
        ↓                       ↓
┌──────────────┐        ┌──────────────┐
│  PostgreSQL  │        │  Python 服务  │
│  文档/用户数据│        │  FastAPI     │
│  端口：5432   │        │  端口：8081   │
└──────────────┘        └──────────────┘
                               ↓
                        ┌──────────────┐
                        │  腾讯财经 API  │
                        │  (外部数据源) │
                        └──────────────┘
```

### 目录结构

```
starLog/
├── app/                    # Next.js 页面
│   ├── api/               # API 路由
│   ├── blog/              # 博客
│   ├── library/           # 知识库
│   └── finance/           # 金融页面
├── services/finance/      # Python 金融服务
├── prisma/                # 数据库 Schema
├── components/            # React 组件
└── docker-compose.yml     # Docker 配置
```

---

## 👨‍💻 开发过程

### Day 1 - 项目初始化

**时间：** 2026-03-04  
**完成内容：**

1. ✅ 基于 `tailwind-nextjs-starter-blog` 创建项目
2. ✅ 配置 Git 仓库 (https://github.com/rebornlog/starLog)
3. ✅ 安装依赖 (npm install)
4. ✅ 设计数据库 Schema (Prisma)
5. ✅ 开发金融服务 API (Python FastAPI)
6. ✅ 部署上线 (端口 3000/8081)

**关键代码：**

```python
# services/finance/main.py - 腾讯财经数据解析
def parse_tencent_stock(code: str, data: str):
    """解析腾讯财经数据"""
    parts = data.split('"')[1].split('~')
    # 索引：3=当前价，4=昨收，5=开盘，6=最高，7=最低
    current = float(parts[3]) if len(parts) > 3 else 0
    prev_close = float(parts[4]) if len(parts) > 4 else 0
    # ... 返回 StockQuote 对象
```

### Day 2 - 功能完善（计划）

- [ ] 宫崎骏风格 UI 设计
- [ ] 文档管理页面
- [ ] 文件上传功能
- [ ] K 线图表集成

---

## 🕳️ 踩坑实录

### 坑 1：Finnhub API 依赖问题

**问题描述：**  
最初选择 Finnhub 作为金融数据源，需要 API Key。但用户希望完全免费、无需注册。

**解决方案：**
```python
# 放弃 Finnhub，改用腾讯财经
# 无需 API Key，直接 HTTP 请求
url = "http://qt.gtimg.cn/q=sh600519"
response = requests.get(url, timeout=5)
```

**经验教训：**  
> 尽量选择无需认证的数据源，降低用户使用门槛。

---

### 坑 2：新浪财经接口被墙

**问题描述：**
```bash
# 服务器环境访问新浪财经返回 403
curl http://hq.sinajs.cn/list=sh600519
# 返回：Forbidden
```

**排查过程：**
1. 本地测试正常
2. 服务器 curl 返回 403
3. 判断是 IP 被封或地域限制

**解决方案：**  
切换到腾讯财经接口，数据格式类似但更稳定。

---

### 坑 3：Python 版本兼容性

**问题描述：**
```bash
# 服务器 Python 3.6，新包不兼容
pip install fastapi==0.109.0
# 错误：No matching distribution found
```

**解决方案：**
```txt
# 降级到兼容版本
fastapi==0.68.0
uvicorn==0.14.0
requests==2.27.0
pydantic==1.9.2
```

**经验教训：**
> 生产环境先确认 Python 版本，选择兼容的依赖。

---

### 坑 4：中文编码问题

**问题描述：**
```python
# 搜索接口接收中文参数时报错
@app.get("/stock/search")
def search_stocks(keyword: str = Query(...)):
    # keyword 包含中文时触发 500 错误
```

**解决方案：**
```python
# 1. 移除 min_length 验证
# 2. 添加 try-except 容错
# 3. 使用 str(keyword).strip() 处理
```

---

### 坑 5：腾讯数据 GBK 编码乱码

**问题描述：**
```
# 腾讯返回的数据包含 GBK 编码的中文
v_sh600519="1~ě́~600519~..."
```

**解决方案：**
```python
# 不解析股票名称（乱码），只用代码匹配
# 使用预定义的热门股票列表映射
POPULAR_STOCKS = [
    {"code": "600519", "name": "贵州茅台"},
    # ...
]
```

---

## 📊 成果展示

### 在线访问

| 服务 | 地址 | 状态 |
|------|------|------|
| 前端 | http://47.79.20.10:3000 | ✅ 运行中 |
| 金融 API | http://47.79.20.10:8081 | ✅ 运行中 |
| API 文档 | http://47.79.20.10:8081/docs | ✅ 可用 |

### API 测试结果

**✅ 健康检查**
```json
{"status": "healthy", "timestamp": "2026-03-04T20:25:37"}
```

**✅ 市场概览**
```json
{
  "上证指数": {"price": 4082.47, "change": -0.98},
  "深证成指": {"price": 13917.75, "change": -0.75},
  "创业板指": {"price": 3164.37, "change": -1.41},
  "沪深 300": {"price": 4602.62, "change": -1.14}
}
```

**✅ 热门股票列表**
```json
[
  {"code": "600519", "name": "贵州茅台"},
  {"code": "000858", "name": "五粮液"},
  {"code": "000568", "name": "泸州老窖"}
]
```

### 代码质量

| 指标 | 数值 |
|------|------|
| 代码行数 | ~2000 行 |
| 测试覆盖率 | 待完善 |
| API 接口数 | 6 个 |
| 数据库表 | 5 个 |

---

## 📅 后续计划

### Phase 2 (本周)

- [ ] 宫崎骏风格 UI 设计
- [ ] 文档管理页面开发
- [ ] 文件上传/下载功能
- [ ] PDF 导出集成

### Phase 3 (下周)

- [ ] K 线图表（TradingView 集成）
- [ ] 技术指标计算（MA/MACD/RSI）
- [ ] 用户认证系统
- [ ] 评论功能

### Phase 4 (长期)

- [ ] 量化策略回测
- [ ] 移动端适配
- [ ] Elasticsearch 检索
- [ ] Redis 缓存优化

---

## 📚 参考资源

### 技术文档

- [Next.js 官方文档](https://nextjs.org/docs)
- [FastAPI 官方文档](https://fastapi.tiangolo.com/)
- [Prisma 文档](https://www.prisma.io/docs)
- [Tailwind CSS](https://tailwindcss.com/)

### 数据源

- [腾讯财经接口](http://qt.gtimg.cn/)
- [东方财富 API](https://www.eastmoney.com/)

### 开源项目

- [tailwind-nextjs-starter-blog](https://github.com/timlrx/tailwind-nextjs-starter-blog)
- [akshare](https://github.com/akfamily/akshare)

---

## 💡 总结

### 技术收获

1. **Next.js 15 App Router** - 学习了新的路由和 Server Components
2. **FastAPI** - 体验了 Python 异步框架的性能
3. **数据源切换** - 学会了多数据源备份方案
4. **编码问题** - 深入理解了 HTTP 请求的编码处理

### 工程经验

1. **自测先行** - 向用户交付前必须全面自测
2. **文档同步** - 开发过程中同步更新文档
3. **容错设计** - 外部依赖要有降级方案
4. **版本兼容** - 生产环境先确认基础软件版本

### 开源计划

本项目将完全开源，欢迎 Star 和贡献：
- GitHub: https://github.com/rebornlog/starLog
- 许可证：MIT

---

<div align="center">

**感谢阅读！如果对你有帮助，欢迎点赞 👍 收藏 ⭐**

有问题欢迎在评论区留言讨论～

</div>

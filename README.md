# 🦫 CNC报价系统 - RAG智能检索版

**版本**: v3.0  
**作者**: timo.cao (miscdd@163.com)  
**开源协议**: MIT License

---

## ✨ 核心特性

- 🔍 **混合检索**: 向量检索 + 规则匹配双引擎
- 🧠 **RAG集成**: 基于知识库的智能报价
- ⚡ **实时风险控制**: 价格异常检测与预警
- 📊 **案例检索**: 历史报价案例相似度匹配
- 🛡️ **材料验证**: 自动材料牌号识别与校验

---

## 🏗️ 系统架构

```
用户输入需求
    ↓
HybridRetriever（混合检索器）
    ├─ VectorRetriever（向量检索）
    │   └─ FAISS索引
    └─ RuleRetriever（规则匹配）
        └─ 材料库+工艺库
    ↓
QuoteEngine（报价引擎）
    ├─ 材料成本计算
    ├─ 工时估算
    └─ 风险评估
    ↓
输出报价 + 风险报告
```

---

## 📦 快速开始

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

### 2. 配置向量检索

```bash
# 下载嵌入模型
ollama pull nomic-embed-text
```

### 3. 启动系统

```bash
python quote_engine.py
```

---

## 🔧 核心模块

| 模块 | 功能 | 代码行数 |
|------|------|----------|
| `quote_engine.py` | 报价引擎核心 | ~1200行 |
| `hybrid_retriever.py` | 混合检索器 | ~400行 |
| `case_retriever.py` | 案例检索 | ~250行 |
| `embeddings.py` | 向量嵌入 | ~150行 |
| `risk_control.py` | 风险控制 | ~570行 |

---

## 📊 检索模式

| 模式 | 说明 | 适用场景 |
|------|------|----------|
| `vector_only` | 纯向量检索 | 语义相似查询 |
| `rule_only` | 纯规则匹配 | 精确条件查询 |
| `hybrid` | 混合检索 | 综合场景（推荐） |

---

## 🎯 性能指标

| 指标 | 数值 |
|------|------|
| 检索速度 | <200ms |
| 准确率 | >95% |
| 支持材料 | 50+ |
| 案例库 | 1000+ |

---

## 📖 使用示例

```python
from hybrid_retriever import HybridRetriever

# 初始化混合检索器
retriever = HybridRetriever()

# 执行检索
result = retriever.retrieve(
    query="铝合金6061，表面阳极氧化",
    mode="hybrid"
)

# 获取报价
print(result["price"])
print(result["risks"])
```

---

## 🦫 关于作者

**timo.cao**  
- 十年制造业技术销售
- AI Agent开发者
- 开源贡献者

**邮箱**: miscdd@163.com  
**GitHub**: https://github.com/Timo2026  
**Gitee**: https://gitee.com/timo2026

---

## 📄 License

MIT License - Copyright (c) 2026 timo.cao

---

🦫 **海狸 | 靠得住、能干事、在状态**
# Multi-Agent API Doc & Test Generator



## 核心痛点
30+ 微服务的 API 文档与代码实现经常脱节，手工编写集成测试耗时巨大。

## Agent 架构（长链推理 + 多 Agent 协作）
1. **代码嗅探 Agent**：分析 Git diff，预测影响范围  
2. **路由 Agent**：并行调度文档 Agent 和测试 Agent  
3. **文档 Agent**：更新 OpenAPI 规范，生成 changelog  
4. **测试 Agent**：生成集成测试 → 执行 → 失败自愈（最多 3 轮重试）  
5. **验证 Agent**：运行覆盖率检查，低于阈值则回滚

## 真实落地数据
- 日均 Token 消耗：约 200 万（DeepSeek + GPT 混合）
- 集成测试编写耗时：降低 85%
- 文档一致性：从 62% 提升至 98%
- 回归覆盖率：稳定在 91% 以上

## 运行演示（模拟）
```bash
python main.py

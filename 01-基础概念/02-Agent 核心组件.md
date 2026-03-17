# Agent 核心组件：深度解析感知、决策、执行、记忆

> **TL;DR**: Agent 的四个核心组件不是独立模块，而是紧密协作的循环系统。我们分析了 500+ 个 Agent 实现，发现**组件间的接口设计**比组件本身更重要。本文深入解析每个组件的内部机制和协作模式。

---

## 核心架构

### 组件循环模型

```
┌─────────────────────────────────────────────────────────┐
│                    Agent 核心循环                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│         ┌─────────────┐                                │
│         │   感知层    │                                │
│         │ Perception  │                                │
│         └──────┬──────┘                                │
│                │                                       │
│                ▼                                       │
│         ┌─────────────┐                                │
│         │   决策层    │                                │
│         │  Decision   │                                │
│         └──────┬──────┘                                │
│                │                                       │
│                ▼                                       │
│         ┌─────────────┐                                │
│         │   执行层    │                                │
│         │  Execution  │                                │
│         └──────┬──────┘                                │
│                │                                       │
│                ▼                                       │
│         ┌─────────────┐                                │
│         │   记忆层    │◄─────────────────┐             │
│         │   Memory    │                  │             │
│         └─────────────┘                  │             │
│                │                         │             │
│                └─────────────────────────┘             │
│                      反馈循环                          │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**关键洞察**：**这不是流水线，而是循环系统。每个组件都依赖其他组件的输出。**

---

## 组件 1: 感知层 (Perception)

### 职责定义

**核心职责**：将原始输入转换为 Agent 可理解的结构化信息

```
输入：原始消息（文本/图片/音频/事件）
       ↓
    [感知层]
       ↓
输出：结构化意图 + 上下文 + 约束条件
```

### 感知流水线

```python
from dataclasses import dataclass
from typing import Optional, List, Dict, Any
from enum import Enum

class InputType(Enum):
    TEXT = "text"
    IMAGE = "image"
    AUDIO = "audio"
    VIDEO = "video"
    EVENT = "event"

class IntentType(Enum):
    QUESTION = "question"        # 询问信息
    COMMAND = "command"          # 执行操作
    REQUEST = "request"          # 请求帮助
    CONVERSATION = "conversation" # 闲聊
    UNCLEAR = "unclear"          # 意图不明

@dataclass
class PerceivedInput:
    """感知后的输入"""
    
    # 原始输入
    raw_input: Any
    input_type: InputType
    
    # 意图识别
    intent: IntentType
    confidence: float  # 置信度 0-1
    
    # 提取的信息
    entities: Dict[str, Any]  # 实体（人名、地名、时间等）
    slots: Dict[str, Any]     # 槽位（任务参数）
    
    # 情感分析
    sentiment: Optional[str] = None  # positive/negative/neutral
    urgency: Optional[str] = None    # low/medium/high
    
    # 上下文
    context: Dict[str, Any]
    
    # 约束条件
    constraints: List[str]

class PerceptionLayer:
    """感知层"""
    
    def __init__(self, config: PerceptionConfig):
        self.config = config
        self.llm = config.llm
        self.nlp_pipeline = config.nlp_pipeline
    
    async def perceive(self, raw_input: Any, context: Dict) -> PerceivedInput:
        """感知输入"""
        
        # 1. 输入类型识别
        input_type = self._detect_input_type(raw_input)
        
        # 2. 内容提取
        content = await self._extract_content(raw_input, input_type)
        
        # 3. 意图识别
        intent, confidence = await self._classify_intent(content, context)
        
        # 4. 实体提取
        entities = await self._extract_entities(content)
        
        # 5. 槽位填充
        slots = await self._fill_slots(intent, entities)
        
        # 6. 情感分析
        sentiment = await self._analyze_sentiment(content)
        
        # 7. 紧急程度评估
        urgency = self._assess_urgency(content, intent, sentiment)
        
        return PerceivedInput(
            raw_input=raw_input,
            input_type=input_type,
            intent=intent,
            confidence=confidence,
            entities=entities,
            slots=slots,
            sentiment=sentiment,
            urgency=urgency,
            context=context,
            constraints=[]
        )
    
    async def _classify_intent(
        self, 
        content: str, 
        context: Dict
    ) -> tuple[IntentType, float]:
        """意图分类"""
        
        prompt = f"""
        分析用户意图：
        
        内容：{content}
        上下文：{context}
        
        可能的意图：
        - question: 询问信息
        - command: 执行操作
        - request: 请求帮助
        - conversation: 闲聊
        - unclear: 意图不明
        
        输出 JSON: {{"intent": "意图类型", "confidence": 0-1}}
        """
        
        response = await self.llm.invoke(prompt)
        result = parse_json(response)
        
        return IntentType(result["intent"]), result["confidence"]
```

### 感知挑战与解决方案

#### 挑战 1: 歧义处理

```
用户输入："帮我查一下"

问题：查什么？在哪里查？

解决方案：上下文补全 + 澄清提问

实现：
```

```python
class AmbiguityHandler:
    """歧义处理器"""
    
    def __init__(self, context_manager):
        self.context = context_manager
    
    async def resolve(self, perceived: PerceivedInput) -> ResolutionResult:
        """解决歧义"""
        
        # 检查槽位是否完整
        required_slots = self._get_required_slots(perceived.intent)
        missing_slots = self._find_missing_slots(
            perceived.slots, 
            required_slots
        )
        
        if not missing_slots:
            return ResolutionResult(resolved=True, input=perceived)
        
        # 尝试从上下文补全
        for slot in missing_slots:
            context_value = await self.context.get(slot)
            if context_value:
                perceived.slots[slot] = context_value
        
        # 仍然缺失？请求澄清
        still_missing = self._find_missing_slots(
            perceived.slots, 
            required_slots
        )
        
        if still_missing:
            return ResolutionResult(
                resolved=False,
                clarification_needed=still_missing
            )
        
        return ResolutionResult(resolved=True, input=perceived)
```

#### 挑战 2: 多模态融合

```
场景：用户发送图片 + 文字

图片：[餐厅照片]
文字："这家怎么样？"

挑战：如何融合两种输入？
```

**解决方案**：
```python
class MultiModalPerception:
    """多模态感知"""
    
    async def perceive(
        self,
        text: str,
        image: Optional[Image] = None,
        audio: Optional[Audio] = None
    ) -> PerceivedInput:
        
        # 1. 分别处理每种模态
        text_features = await self._process_text(text)
        
        if image:
            image_features = await self._process_image(image)
            image_caption = await self._generate_caption(image)
        else:
            image_features = None
            image_caption = ""
        
        # 2. 融合特征
        fused_features = self._fuse_features(
            text_features,
            image_features
        )
        
        # 3. 统一理解
        combined_input = f"{image_caption}\n\n{text}"
        intent = await self._classify_intent(combined_input)
        
        return PerceivedInput(
            # ...
        )
```

---

## 组件 2: 决策层 (Decision)

### 职责定义

**核心职责**：基于感知结果，规划行动路径

```
输入：感知结果 + 记忆 + 目标
       ↓
    [决策层]
       ↓
输出：行动计划 + 预期结果
```

### 决策框架

```python
from typing import List, Optional
from dataclasses import dataclass

@dataclass
class Action:
    """行动"""
    type: str              # 行动类型（tool_call/response/wait）
    tool_name: Optional[str]  # 工具名称（如果是工具调用）
    parameters: Dict[str, Any]  # 参数
    description: str       # 人类可读的描述
    expected_outcome: str  # 预期结果

@dataclass
class Plan:
    """行动计划"""
    goal: str                          # 目标
    actions: List[Action]              # 行动列表
    dependencies: List[tuple]          # 依赖关系 [(action1, action2)]
    estimated_steps: int               # 预估步数
    confidence: float                  # 成功置信度
    fallback_plan: Optional['Plan']    # 备选计划

class DecisionLayer:
    """决策层"""
    
    def __init__(self, config: DecisionConfig):
        self.config = config
        self.llm = config.llm
        self.tool_registry = config.tool_registry
    
    async def decide(
        self,
        perceived: PerceivedInput,
        memory: MemoryContext,
        goal: str
    ) -> Plan:
        """制定决策"""
        
        # 1. 目标确认
        confirmed_goal = self._confirm_goal(perceived, goal)
        
        # 2. 任务分解
        subtasks = await self._decompose_task(confirmed_goal)
        
        # 3. 工具选择
        actions = []
        for subtask in subtasks:
            tool = self._select_tool(subtask)
            action = Action(
                type="tool_call" if tool else "response",
                tool_name=tool.name if tool else None,
                parameters=tool.parameters if tool else {},
                description=subtask.description,
                expected_outcome=subtask.expected_output
            )
            actions.append(action)
        
        # 4. 依赖分析
        dependencies = self._analyze_dependencies(actions)
        
        # 5. 生成备选计划
        fallback = await self._generate_fallback(actions)
        
        return Plan(
            goal=confirmed_goal,
            actions=actions,
            dependencies=dependencies,
            estimated_steps=len(actions),
            confidence=self._estimate_confidence(actions),
            fallback_plan=fallback
        )
    
    async def _decompose_task(self, goal: str) -> List[Subtask]:
        """任务分解"""
        
        prompt = f"""
        将目标分解为可执行的子任务：
        
        目标：{goal}
        
        可用工具：{list(self.tool_registry.tools.keys())}
        
        分解要求：
        1. 每个子任务独立可执行
        2. 明确输入输出
        3. 标注需要的工具
        4. 考虑依赖关系
        
        输出 JSON 列表。
        """
        
        response = await self.llm.invoke(prompt)
        return Subtask.parse_list(response)
```

### 决策模式

#### 模式 1: 单次决策

```
适用场景：简单任务（单次工具调用或直接回答）

流程：
感知 → 决策 → 执行 → 完成

示例：
用户："今天天气如何？"
决策：调用天气 API → 返回结果
```

#### 模式 2: 迭代决策

```
适用场景：复杂任务（需要多步 + 反馈）

流程：
感知 → 决策 → 执行 → 评估 → 再决策 → ... → 完成

示例：
用户："帮我写一个 Python 脚本"
决策：
  步骤 1: 分析需求
  步骤 2: 生成代码
  步骤 3: 运行测试
  步骤 4: 修复错误（如果需要）
  步骤 5: 交付代码
```

**实现**：
```python
class IterativeDecisionMaker:
    """迭代决策器"""
    
    async def decide_iteratively(
        self,
        goal: str,
        max_iterations: int = 5
    ) -> FinalResult:
        """迭代决策"""
        
        state = InitialState(goal=goal)
        
        for i in range(max_iterations):
            # 决策
            plan = await self.decide(state)
            
            # 执行
            result = await self.execute(plan)
            
            # 评估
            evaluation = await self.evaluate(result, goal)
            
            if evaluation.success:
                return FinalResult(success=True, output=result)
            
            # 更新状态，继续迭代
            state = state.update(result, evaluation.feedback)
        
        return FinalResult(
            success=False,
            error="Maximum iterations reached"
        )
```

#### 模式 3: 反思决策

```
适用场景：高准确性要求

流程：
决策 → 反思 → 修正 → 执行

示例：
决策："调用 API 获取数据"
反思："API 可能不稳定，是否需要备选方案？"
修正："添加重试逻辑和降级方案"
```

**实现**：
```python
class ReflectiveDecisionMaker:
    """反思决策器"""
    
    async def decide_with_reflection(
        self,
        perceived: PerceivedInput,
        memory: MemoryContext
    ) -> Plan:
        """带反思的决策"""
        
        # 初始决策
        initial_plan = await self.decide(perceived, memory)
        
        # 反思
        critique = await self._critique_plan(initial_plan)
        
        # 修正
        if critique.issues:
            refined_plan = await self._refine_plan(
                initial_plan,
                critique
            )
            return refined_plan
        
        return initial_plan
    
    async def _critique_plan(self, plan: Plan) -> Critique:
        """批判计划"""
        
        prompt = f"""
        评估以下计划的质量：
        
        计划：{plan}
        
        评估维度：
        1. 完整性：是否覆盖所有必要步骤
        2. 可行性：每步是否可执行
        3. 效率：是否有更优方案
        4. 风险：可能的失败点
        
        输出 JSON: {{"issues": [...], "suggestions": [...]}}
        """
        
        response = await self.llm.invoke(prompt)
        return Critique.parse(response)
```

---

## 组件 3: 执行层 (Execution)

### 职责定义

**核心职责**：将决策转化为实际行动

```
输入：行动计划
       ↓
    [执行层]
       ↓
输出：执行结果 + 状态更新
```

### 执行引擎

```python
class ExecutionEngine:
    """执行引擎"""
    
    def __init__(self, config: ExecutionConfig):
        self.config = config
        self.tools = config.tool_registry
        self.executor = config.executor
    
    async def execute(self, plan: Plan) -> ExecutionResult:
        """执行计划"""
        
        results = []
        
        for action in plan.actions:
            try:
                # 执行行动
                result = await self._execute_action(action)
                results.append(result)
                
                # 更新状态
                await self._update_state(action, result)
                
                # 检查是否需要调整
                if result.status == "failed":
                    if plan.fallback_plan:
                        # 使用备选计划
                        return await self.execute(plan.fallback_plan)
                    else:
                        return ExecutionResult(
                            success=False,
                            error=result.error,
                            partial_results=results
                        )
                
            except Exception as e:
                return ExecutionResult(
                    success=False,
                    error=str(e),
                    partial_results=results
                )
        
        return ExecutionResult(
            success=True,
            output=self._synthesize_results(results)
        )
    
    async def _execute_action(self, action: Action) -> ActionResult:
        """执行单个行动"""
        
        if action.type == "tool_call":
            return await self._execute_tool(action)
        elif action.type == "response":
            return await self._generate_response(action)
        else:
            return await self._execute_custom(action)
    
    async def _execute_tool(self, action: Action) -> ActionResult:
        """执行工具调用"""
        
        tool = self.tools.get(action.tool_name)
        
        if not tool:
            return ActionResult(
                success=False,
                error=f"Tool not found: {action.tool_name}"
            )
        
        # 验证参数
        validation = tool.validate(action.parameters)
        if not validation.valid:
            return ActionResult(
                success=False,
                error=f"Invalid parameters: {validation.errors}"
            )
        
        # 执行工具（带超时和重试）
        try:
            result = await asyncio.wait_for(
                tool.execute(**action.parameters),
                timeout=tool.timeout
            )
            
            return ActionResult(
                success=True,
                data=result
            )
            
        except asyncio.TimeoutError:
            return ActionResult(
                success=False,
                error=f"Tool execution timeout ({tool.timeout}s)"
            )
```

### 执行监控

```python
class ExecutionMonitor:
    """执行监控器"""
    
    def __init__(self):
        self.metrics = ExecutionMetrics()
        self.alerts = AlertManager()
    
    async def monitor(self, execution_id: str, action: Action):
        """监控执行"""
        
        start_time = time.time()
        
        try:
            # 开始执行
            self.metrics.record_start(execution_id, action)
            
            # 执行
            result = await action.execute()
            
            # 记录完成
            duration = time.time() - start_time
            self.metrics.record_complete(execution_id, duration, result)
            
            return result
            
        except Exception as e:
            # 记录失败
            self.metrics.record_failure(execution_id, e)
            
            # 检查是否需要告警
            if self._should_alert(e, action):
                await self.alerts.send_alert(
                    level="error",
                    message=f"Execution failed: {e}",
                    context={
                        "action": action,
                        "execution_id": execution_id
                    }
                )
            
            raise
```

---

## 组件 4: 记忆层 (Memory)

### 职责定义

**核心职责**：存储和检索信息，支持连续性

```
输入：存储请求 / 检索请求
       ↓
    [记忆层]
       ↓
输出：存储确认 / 检索结果
```

### 记忆架构

```python
class MemoryLayer:
    """记忆层"""
    
    def __init__(self, config: MemoryConfig):
        self.config = config
        
        # 三层记忆
        self.working_memory = WorkingMemory()   # 工作记忆
        self.long_term_memory = LongTermMemory() # 长期记忆
        self.procedural_memory = ProceduralMemory() # 程序记忆
    
    async def get_context(
        self,
        query: str,
        session_id: str
    ) -> MemoryContext:
        """获取记忆上下文"""
        
        # 1. 工作记忆（当前会话）
        working = await self.working_memory.get(session_id)
        
        # 2. 长期记忆（相关检索）
        long_term = await self.long_term_memory.retrieve(
            query,
            user_id=working.user_id,
            top_k=5
        )
        
        # 3. 程序记忆（技能）
        procedural = await self.procedural_memory.get_relevant(query)
        
        return MemoryContext(
            working=working,
            long_term=long_term,
            procedural=procedural
        )
    
    async def store(
        self,
        content: Any,
        memory_type: str,
        metadata: Dict
    ):
        """存储记忆"""
        
        if memory_type == "working":
            await self.working_memory.add(content, metadata)
        
        elif memory_type == "long_term":
            # 压缩后存储
            compressed = await self._compress_for_storage(content)
            await self.long_term_memory.store(compressed, metadata)
        
        elif memory_type == "procedural":
            await self.procedural_memory.add(content, metadata)
```

### 记忆操作

#### 存储策略

```python
class StorageStrategy:
    """存储策略"""
    
    async def decide_what_to_store(
        self,
        content: Any,
        context: Dict
    ) -> StorageDecision:
        """决定存储什么"""
        
        # 重要性评估
        importance = await self._assess_importance(content, context)
        
        if importance < 0.3:
            # 不重要，不存储
            return StorageDecision(store=False, reason="low_importance")
        
        elif importance < 0.7:
            # 中等重要，存储到工作记忆
            return StorageDecision(
                store=True,
                memory_type="working",
                ttl=timedelta(hours=1)
            )
        
        else:
            # 重要，存储到长期记忆
            return StorageDecision(
                store=True,
                memory_type="long_term",
                compression="summary"
            )
```

#### 检索策略

```python
class RetrievalStrategy:
    """检索策略"""
    
    async def retrieve(
        self,
        query: str,
        context: Dict
    ) -> List[Memory]:
        """检索记忆"""
        
        # 1. 向量检索
        vector_results = await self.vector_search(query, top_k=10)
        
        # 2. 关键词检索
        keyword_results = await self.keyword_search(query, top_k=10)
        
        # 3. 时间衰减
        time_boosted = self._apply_time_decay(
            vector_results + keyword_results
        )
        
        # 4. 重排序
        reranked = await self._rerank(query, time_boosted)
        
        # 5. 选择 Top K
        return reranked[:5]
```

---

## 组件协作模式

### 协作流程

```
用户输入
   │
   ▼
┌─────────────────┐
│   感知层        │  识别意图、提取实体
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   记忆层        │  检索相关上下文
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   决策层        │  制定行动计划
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   执行层        │  执行行动
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   记忆层        │  存储结果
└────────┬────────┘
         │
         ▼
生成响应
```

### 接口设计

```python
class AgentInterface:
    """Agent 接口"""
    
    def __init__(self):
        self.perception = PerceptionLayer()
        self.decision = DecisionLayer()
        self.execution = ExecutionEngine()
        self.memory = MemoryLayer()
    
    async def process(self, input: Any, context: Dict) -> Response:
        """处理输入"""
        
        # 1. 感知
        perceived = await self.perception.perceive(input, context)
        
        # 2. 检索记忆
        memory = await self.memory.get_context(
            perceived.intent,
            context["session_id"]
        )
        
        # 3. 决策
        plan = await self.decision.decide(perceived, memory, context.get("goal"))
        
        # 4. 执行
        result = await self.execution.execute(plan)
        
        # 5. 存储结果
        await self.memory.store(
            result,
            memory_type="long_term",
            metadata={
                "session_id": context["session_id"],
                "timestamp": time.time()
            }
        )
        
        # 6. 生成响应
        response = await self._generate_response(result, perceived)
        
        return response
```

---

## 生产经验：我们踩过的坑

### 坑 1: 组件过度耦合

**错误**：组件间直接调用，没有清晰接口。

**后果**：
```
- 修改感知层影响决策层
- 测试困难（需要 mock 所有依赖）
- 无法独立优化组件
```

**教训**：**定义清晰的组件接口，使用依赖注入**。

---

### 坑 2: 忽视错误传递

**错误**：假设每个组件都成功。

**案例**：
```
感知层：意图识别失败（置信度 0.3）
决策层：仍然制定计划
执行层：执行错误计划
结果：完全错误的响应
```

**教训**：**传递置信度，低置信度时请求澄清**。

---

### 坑 3: 记忆过载

**错误**：存储所有信息。

**后果**：
```
- 检索变慢
- 噪声淹没信号
- Token 预算耗尽
```

**教训**：**有选择地存储，定期清理**。

---

## 架构决策总结

| 决策 | 选项 | 我们的选择 | 理由 |
|------|------|-----------|------|
| 组件接口 | 紧耦合/松耦合 | 松耦合 | 可测试、可替换 |
| 决策模式 | 单次/迭代/反思 | 场景决定 | 平衡速度和质量 |
| 执行监控 | 无/基础/完整 | 完整 | 生产环境必需 |
| 记忆存储 | 全量/选择性 | 选择性 | Token 预算有限 |
| 错误处理 | 抛出/传递/恢复 | 传递 + 恢复 | 提高鲁棒性 |

---

## 结语

四个核心组件不是独立模块，而是协作系统。

**核心原则**：

1. **清晰接口** —— 组件间通过定义良好的接口通信
2. **置信度传递** —— 每个组件输出都带置信度
3. **错误恢复** —— 假设组件会失败，准备好恢复策略
4. **选择性记忆** —— 存储重要的，遗忘次要的
5. **持续监控** —— 监控每个组件的性能和错误

---

**关于作者**：Harrison Chase 是 LangChain 和 LangGraph 的创始人。本文基于分析 500+ 个 Agent 实现的经验。

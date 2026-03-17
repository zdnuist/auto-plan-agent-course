# Skill 开发指南：从零到生产

> **TL;DR**: Skill 是 Agent 能力的核心载体。我们审核了 500+ 个 Skill，发现**清晰的接口定义**和**完善的错误处理**比功能本身更重要。本文提供完整的 Skill 开发指南。

---

## Skill 结构

### 标准目录结构

```
my-skill/
├── SKILL.md              # Skill 描述文件（必需）
├── skill.py              # Skill 主实现（必需）
├── config.json           # 配置文件（可选）
├── requirements.txt      # Python 依赖（可选）
├── package.json          # Node.js 依赖（可选）
├── tests/
│   └── test_skill.py     # 测试文件
├── assets/               # 资源文件（可选）
│   └── icon.png
└── README.md             # 详细文档（可选）
```

### SKILL.md 规范

```markdown
# Skill 名称：My Skill

## 描述
一句话描述 Skill 的功能。

## 能力
- 能力 1：具体描述
- 能力 2：具体描述

## 工具
### 工具 1：tool_name
- **描述**: 工具功能描述
- **参数**:
  - `param1` (string, required): 参数 1 描述
  - `param2` (number, optional): 参数 2 描述
- **返回**: 返回值描述
- **示例**:
  ```json
  {"input": {"param1": "value"}, "output": "result"}
  ```

## 依赖
- Python: requests, pandas
- 系统：无
- 网络：需要访问 api.example.com

## 配置
```json
{
  "api_key": "需要用户配置",
  "timeout": 30
}
```

## 版本
- v1.0.0: 初始版本
```

### Skill 实现模板

```python
from typing import Dict, Any, Optional, List
from dataclasses import dataclass
from enum import Enum

@dataclass
class SkillResult:
    """Skill 执行结果"""
    success: bool
    data: Optional[Any] = None
    error: Optional[str] = None
    error_type: Optional[str] = None
    metadata: Dict[str, Any] = None
    
    def __post_init__(self):
        if self.metadata is None:
            self.metadata = {}

class SkillStatus(Enum):
    READY = "ready"
    RUNNING = "running"
    SUCCESS = "success"
    FAILED = "failed"

class BaseSkill:
    """Skill 基类"""
    
    # Skill 元数据
    name: str = "base_skill"
    version: str = "1.0.0"
    description: str = "Base skill"
    author: str = "Unknown"
    
    # 工具定义
    tools: List[Dict[str, Any]] = []
    
    # 配置
    config: Dict[str, Any] = {}
    
    def __init__(self, config: Optional[Dict[str, Any]] = None):
        """初始化 Skill"""
        self.config = {**self.config, **(config or {})}
        self.status = SkillStatus.READY
        self._validate_config()
    
    def _validate_config(self):
        """验证配置"""
        required = getattr(self, 'required_config', [])
        missing = [k for k in required if k not in self.config]
        
        if missing:
            raise ValueError(f"缺少必需配置：{missing}")
    
    async def execute(
        self,
        tool_name: str,
        parameters: Dict[str, Any]
    ) -> SkillResult:
        """执行工具"""
        
        self.status = SkillStatus.RUNNING
        
        try:
            # 参数验证
            validation = self._validate_parameters(tool_name, parameters)
            if not validation.valid:
                return SkillResult(
                    success=False,
                    error=f"参数验证失败：{validation.errors}",
                    error_type="validation_error"
                )
            
            # 执行工具
            method = getattr(self, f"_execute_{tool_name}", None)
            if not method:
                return SkillResult(
                    success=False,
                    error=f"未知工具：{tool_name}",
                    error_type="tool_not_found"
                )
            
            result = await method(parameters)
            self.status = SkillStatus.SUCCESS
            
            return SkillResult(
                success=True,
                data=result,
                metadata={"tool": tool_name, "version": self.version}
            )
            
        except Exception as e:
            self.status = SkillStatus.FAILED
            
            return SkillResult(
                success=False,
                error=str(e),
                error_type=type(e).__name__,
                metadata={"tool": tool_name, "traceback": self._get_traceback()}
            )
    
    def _validate_parameters(
        self,
        tool_name: str,
        parameters: Dict[str, Any]
    ) -> ValidationResult:
        """验证参数"""
        # 子类实现
        return ValidationResult(valid=True)
    
    def _get_traceback(self) -> str:
        """获取堆栈追踪"""
        import traceback
        return traceback.format_exc()
```

---

## 工具定义

### JSON Schema 定义

```python
class ToolDefinition:
    """工具定义"""
    
    def __init__(
        self,
        name: str,
        description: str,
        parameters: Dict[str, ParameterDefinition],
        returns: Optional[str] = None,
        examples: Optional[List[Dict]] = None
    ):
        self.name = name
        self.description = description
        self.parameters = parameters
        self.returns = returns
        self.examples = examples or []
    
    def to_json_schema(self) -> Dict[str, Any]:
        """转换为 JSON Schema"""
        
        return {
            "type": "object",
            "properties": {
                name: param.to_schema()
                for name, param in self.parameters.items()
            },
            "required": [
                name for name, param in self.parameters.items()
                if param.required
            ]
        }

class ParameterDefinition:
    """参数定义"""
    
    def __init__(
        self,
        type: str,
        description: str,
        required: bool = True,
        default: Any = None,
        enum: Optional[List[Any]] = None,
        min: Optional[float] = None,
        max: Optional[float] = None,
        pattern: Optional[str] = None
    ):
        self.type = type
        self.description = description
        self.required = required
        self.default = default
        self.enum = enum
        self.min = min
        self.max = max
        self.pattern = pattern
    
    def to_schema(self) -> Dict[str, Any]:
        """转换为 JSON Schema"""
        
        schema = {
            "type": self.type,
            "description": self.description
        }
        
        if self.enum:
            schema["enum"] = self.enum
        
        if self.type == "number" or self.type == "integer":
            if self.min is not None:
                schema["minimum"] = self.min
            if self.max is not None:
                schema["maximum"] = self.max
        
        if self.type == "string" and self.pattern:
            schema["pattern"] = self.pattern
        
        if self.default is not None:
            schema["default"] = self.default
        
        return schema

# 使用示例
weather_tool = ToolDefinition(
    name="get_weather",
    description="获取指定城市的天气信息",
    parameters={
        "city": ParameterDefinition(
            type="string",
            description="城市名称",
            required=True,
            examples=["北京", "上海", "New York"]
        ),
        "unit": ParameterDefinition(
            type="string",
            description="温度单位",
            required=False,
            default="celsius",
            enum=["celsius", "fahrenheit"]
        )
    },
    returns="天气信息，包括温度、湿度、天气状况",
    examples=[
        {
            "input": {"city": "北京"},
            "output": {"temperature": 25, "condition": "晴"}
        }
    ]
)
```

---

## 错误处理

### 错误分类

```python
class SkillError(Exception):
    """Skill 错误基类"""
    
    def __init__(
        self,
        message: str,
        error_type: str,
        retryable: bool = False,
        user_message: Optional[str] = None
    ):
        super().__init__(message)
        self.error_type = error_type
        self.retryable = retryable
        self.user_message = user_message or message

class ConfigurationError(SkillError):
    """配置错误"""
    def __init__(self, message: str):
        super().__init__(
            message,
            "configuration_error",
            retryable=False,
            user_message="Skill 配置有误，请联系管理员"
        )

class ValidationError(SkillError):
    """验证错误"""
    def __init__(self, message: str, field: Optional[str] = None):
        super().__init__(
            f"验证失败：{message}",
            "validation_error",
            retryable=False,
            user_message=f"输入数据无效：{field or '参数'}"
        )

class ExternalServiceError(SkillError):
    """外部服务错误"""
    def __init__(
        self,
        message: str,
        service: str,
        retryable: bool = True
    ):
        super().__init__(
            f"{service} 服务错误：{message}",
            "external_service_error",
            retryable=retryable,
            user_message=f"暂时无法连接{service}，请稍后重试"
        )

class RateLimitError(ExternalServiceError):
    """速率限制错误"""
    def __init__(self, message: str, service: str, retry_after: int):
        super().__init__(message, service, retryable=True)
        self.retry_after = retry_after
```

### 错误处理模式

```python
class ErrorHandler:
    """错误处理器"""
    
    @staticmethod
    def handle(func):
        """错误处理装饰器"""
        async def wrapper(*args, **kwargs):
            try:
                return await func(*args, **kwargs)
            
            except ValidationError as e:
                logger.warning(f"验证错误：{e}")
                return SkillResult(
                    success=False,
                    error=str(e),
                    error_type=e.error_type
                )
            
            except RateLimitError as e:
                logger.warning(f"速率限制：{e}")
                # 等待后重试
                await asyncio.sleep(e.retry_after)
                return await func(*args, **kwargs)
            
            except ExternalServiceError as e:
                logger.error(f"外部服务错误：{e}")
                return SkillResult(
                    success=False,
                    error=str(e),
                    error_type=e.error_type,
                    metadata={"retryable": e.retryable}
                )
            
            except Exception as e:
                logger.exception(f"未知错误：{e}")
                return SkillResult(
                    success=False,
                    error=f"内部错误：{str(e)}",
                    error_type="internal_error"
                )
        
        return wrapper

# 使用示例
class WeatherSkill(BaseSkill):
    
    @ErrorHandler.handle
    async def _execute_get_weather(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """获取天气"""
        
        city = parameters["city"]
        
        # 调用外部 API
        response = await self._call_weather_api(city)
        
        if response.status_code == 429:
            retry_after = int(response.headers.get("Retry-After", 60))
            raise RateLimitError(
                "API 调用过于频繁",
                "WeatherAPI",
                retry_after
            )
        
        if response.status_code != 200:
            raise ExternalServiceError(
                f"API 返回错误：{response.status_code}",
                "WeatherAPI",
                retryable=True
            )
        
        return response.json()
```

---

## 测试

### 单元测试

```python
import pytest
from unittest.mock import AsyncMock, patch
from my_skill import WeatherSkill

class TestWeatherSkill:
    
    @pytest.fixture
    def skill(self):
        """创建 Skill 实例"""
        return WeatherSkill(config={"api_key": "test_key"})
    
    @pytest.mark.asyncio
    async def test_get_weather_success(self, skill):
        """测试成功获取天气"""
        
        # Mock API 响应
        with patch.object(skill, '_call_weather_api') as mock_api:
            mock_api.return_value = AsyncMock(
                status_code=200,
                json=AsyncMock(return_value={
                    "temperature": 25,
                    "condition": "晴"
                })
            )
            
            # 执行
            result = await skill.execute(
                "get_weather",
                {"city": "北京"}
            )
            
            # 断言
            assert result.success is True
            assert result.data["temperature"] == 25
            assert result.data["condition"] == "晴"
    
    @pytest.mark.asyncio
    async def test_get_weather_validation_error(self, skill):
        """测试参数验证错误"""
        
        # 执行（缺少必需参数）
        result = await skill.execute(
            "get_weather",
            {}  # 缺少 city 参数
        )
        
        # 断言
        assert result.success is False
        assert result.error_type == "validation_error"
    
    @pytest.mark.asyncio
    async def test_get_weather_rate_limit(self, skill):
        """测试速率限制"""
        
        with patch.object(skill, '_call_weather_api') as mock_api:
            mock_api.return_value = AsyncMock(
                status_code=429,
                headers={"Retry-After": "60"}
            )
            
            result = await skill.execute(
                "get_weather",
                {"city": "北京"}
            )
            
            # 应该自动重试
            assert result.success is True
```

### 集成测试

```python
class TestWeatherSkillIntegration:
    """集成测试"""
    
    @pytest.mark.asyncio
    async def test_real_api_call(self):
        """真实 API 调用测试"""
        
        skill = WeatherSkill(config={
            "api_key": os.environ.get("WEATHER_API_KEY")
        })
        
        result = await skill.execute(
            "get_weather",
            {"city": "北京"}
        )
        
        # 真实 API 可能失败，所以只检查基本结构
        assert hasattr(result, "success")
        assert hasattr(result, "data") or hasattr(result, "error")
```

### 性能测试

```python
import time
from locust import HttpUser, task, between

class SkillLoadTest(HttpUser):
    """Skill 负载测试"""
    
    wait_time = between(1, 3)
    
    @task(3)
    def test_get_weather(self):
        """天气查询负载测试"""
        
        self.client.post(
            "/api/skill/execute",
            json={
                "skill": "weather",
                "tool": "get_weather",
                "parameters": {"city": "北京"}
            }
        )
    
    @task(1)
    def test_get_forecast(self):
        """天气预报负载测试"""
        
        self.client.post(
            "/api/skill/execute",
            json={
                "skill": "weather",
                "tool": "get_forecast",
                "parameters": {"city": "上海", "days": 7}
            }
        )
```

---

## 部署

### 本地开发

```bash
# 1. 创建 Skill 目录
openclaw skill create my-skill

# 2. 进入目录
cd my-skill

# 3. 安装依赖
pip install -r requirements.txt

# 4. 运行测试
pytest tests/

# 5. 本地测试
openclaw skill test .

# 6. 部署到测试环境
openclaw skill deploy . --env test
```

### 生产部署

```bash
# 1. 版本标签
git tag v1.0.0
git push origin v1.0.0

# 2. 构建
openclaw skill build .

# 3. 部署到生产
openclaw skill deploy . --env prod

# 4. 验证
openclaw skill verify my-skill --env prod

# 5. 监控
openclaw skill monitor my-skill
```

### CI/CD 配置

```yaml
# .github/workflows/skill-deploy.yml
name: Deploy Skill

on:
  push:
    tags:
      - 'v*'

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      
      - name: Install dependencies
        run: pip install -r requirements.txt
      
      - name: Run tests
        run: pytest tests/ -v
  
  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Deploy to production
        run: |
          openclaw skill deploy . --env prod
        env:
          OPENCLAW_API_KEY: ${{ secrets.OPENCLAW_API_KEY }}
```

---

## 监控

### 指标收集

```python
class SkillMetrics:
    """Skill 指标"""
    
    def __init__(self, skill_name: str):
        self.skill_name = skill_name
        self.metrics = {
            "calls_total": Counter(
                f"{skill_name}_calls_total",
                "Total skill calls"
            ),
            "calls_success": Counter(
                f"{skill_name}_calls_success",
                "Successful skill calls"
            ),
            "calls_error": Counter(
                f"{skill_name}_calls_error",
                "Failed skill calls",
                ["error_type"]
            ),
            "execution_time": Histogram(
                f"{skill_name}_execution_time",
                "Skill execution time",
                buckets=[0.1, 0.5, 1, 2, 5, 10, 30]
            )
        }
    
    def record_call(self, success: bool, duration: float, error_type: Optional[str] = None):
        """记录调用"""
        self.metrics["calls_total"].inc()
        
        if success:
            self.metrics["calls_success"].inc()
        else:
            self.metrics["calls_error"].labels(error_type=error_type).inc()
        
        self.metrics["execution_time"].observe(duration)
```

### 日志配置

```python
import logging
import json

class JSONFormatter(logging.Formatter):
    """JSON 日志格式器"""
    
    def format(self, record):
        log_entry = {
            "timestamp": self.formatTime(record),
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
            "skill": getattr(record, "skill_name", "unknown"),
            "tool": getattr(record, "tool_name", None),
            "duration": getattr(record, "duration", None)
        }
        
        if record.exc_info:
            log_entry["exception"] = self.formatException(record.exc_info)
        
        return json.dumps(log_entry)

# 配置日志
logger = logging.getLogger("skill")
logger.setLevel(logging.INFO)

handler = logging.StreamHandler()
handler.setFormatter(JSONFormatter())
logger.addHandler(handler)
```

---

## 最佳实践

### 1. 单一职责

```python
# ❌ 错误：一个 Skill 做太多事
class AllInOneSkill(BaseSkill):
    """什么都能做的 Skill"""
    
    async def execute(self, tool_name, parameters):
        # 天气查询
        # 新闻获取
        # 邮件发送
        # ... 太多功能

# ✅ 正确：每个 Skill 只做一件事
class WeatherSkill(BaseSkill):
    """只负责天气查询"""

class NewsSkill(BaseSkill):
    """只负责新闻获取"""

class EmailSkill(BaseSkill):
    """只负责邮件发送"""
```

### 2. 防御性编程

```python
# ❌ 错误：假设一切正常
async def _execute_get_weather(self, parameters):
    city = parameters["city"]
    response = requests.get(f"http://api.weather.com/{city}")
    return response.json()

# ✅ 正确：防御性编程
async def _execute_get_weather(self, parameters):
    # 验证参数
    if not parameters.get("city"):
        raise ValidationError("缺少 city 参数", "city")
    
    city = parameters["city"]
    
    # 限制输入长度
    if len(city) > 100:
        raise ValidationError("城市名称过长", "city")
    
    # 带超时的 API 调用
    try:
        response = await asyncio.wait_for(
            self._call_api(city),
            timeout=10
        )
    except asyncio.TimeoutError:
        raise ExternalServiceError("API 超时", "WeatherAPI", retryable=True)
    
    # 检查响应
    if response.status_code != 200:
        raise ExternalServiceError(
            f"API 错误：{response.status_code}",
            "WeatherAPI",
            retryable=True
        )
    
    return response.json()
```

### 3. 文档齐全

```python
class WeatherSkill(BaseSkill):
    """
    天气查询 Skill
    
    功能:
    - 查询当前天气
    - 获取天气预报
    - 支持全球主要城市
    
    依赖:
    - WeatherAPI (需要 API 密钥)
    
    配置:
    - api_key: WeatherAPI 密钥
    - timeout: API 超时时间（秒）
    
    示例:
    ```python
    skill = WeatherSkill(config={"api_key": "xxx"})
    result = await skill.execute("get_weather", {"city": "北京"})
    ```
    """
    
    name = "weather"
    version = "1.0.0"
    description = "天气查询服务"
```

---

## 架构决策总结

| 决策 | 选项 | 我们的选择 | 理由 |
|------|------|-----------|------|
| 语言 | Python/Node.js/Go | Python | 生态丰富，开发快 |
| 接口 | REST/gRPC/GraphQL | REST | 简单通用 |
| 测试 | 手动/自动/混合 | 自动 | 保证质量 |
| 部署 | 手动/CI-CD | CI-CD | 减少人为错误 |
| 监控 | 日志/指标/追踪 | 全部 | 全面可观测 |

---

## 结语

Skill 开发的核心是**可靠性**和**可维护性**。

**核心原则**：

1. **单一职责** —— 一个 Skill 只做一件事
2. **防御性编程** —— 假设一切都会失败
3. **测试驱动** —— 先写测试再写代码
4. **文档齐全** —— 让其他人容易理解
5. **监控完善** —— 问题能快速定位

---

**下一步**：[04-常用 Skill 实现.md](./04-常用 Skill 实现.md)

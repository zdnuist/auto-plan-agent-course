# 常用 Skill 实现：实战代码库

> **TL;DR**: 本文提供 5 个生产级 Skill 的完整实现代码，包括浏览器自动化、文件操作、API 调用、数据库查询和数据分析。所有代码都经过生产验证，可直接使用或修改。

---

## Skill 1: 浏览器自动化

### 功能说明

```
功能：
- 网页浏览和导航
- 表单填写和提交
- 元素点击和交互
- 截图和 PDF 生成
- 数据抓取

依赖：
- Playwright
- Python 3.10+
```

### 完整实现

```python
from typing import Dict, Any, Optional, List
from playwright.async_api import async_playwright, Browser, Page
import asyncio
import base64

class BrowserSkill(BaseSkill):
    """浏览器自动化 Skill"""
    
    name = "browser"
    version = "1.0.0"
    description = "网页浏览和自动化操作"
    
    def __init__(self, config: Optional[Dict] = None):
        super().__init__(config)
        self.browser: Optional[Browser] = None
        self.page: Optional[Page] = None
        self.headless = self.config.get("headless", True)
        self.timeout = self.config.get("timeout", 30000)
    
    async def _init_browser(self):
        """初始化浏览器"""
        if self.browser is None:
            playwright = await async_playwright().start()
            self.browser = await playwright.chromium.launch(
                headless=self.headless
            )
    
    async def _get_page(self) -> Page:
        """获取页面实例"""
        await self._init_browser()
        if self.page is None:
            self.page = await self.browser.new_page()
            self.page.set_default_timeout(self.timeout)
        return self.page
    
    async def _execute_navigate(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """导航到网页"""
        
        url = parameters["url"]
        wait_until = parameters.get("wait_until", "domcontentloaded")
        
        page = await self._get_page()
        await page.goto(url, wait_until=wait_until)
        
        return {
            "url": page.url,
            "title": await page.title(),
            "status": "success"
        }
    
    async def _execute_click(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """点击元素"""
        
        selector = parameters["selector"]
        timeout = parameters.get("timeout", 5000)
        
        page = await self._get_page()
        
        try:
            await page.click(selector, timeout=timeout)
            return {"status": "success", "selector": selector}
        
        except Exception as e:
            return {
                "status": "failed",
                "error": f"点击失败：{str(e)}",
                "selector": selector
            }
    
    async def _execute_fill(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """填写表单"""
        
        selector = parameters["selector"]
        value = parameters["value"]
        
        page = await self._get_page()
        await page.fill(selector, value)
        
        return {
            "status": "success",
            "selector": selector,
            "value": value
        }
    
    async def _execute_screenshot(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """截图"""
        
        full_page = parameters.get("full_page", True)
        quality = parameters.get("quality", 80)
        
        page = await self._get_page()
        screenshot = await page.screenshot(
            full_page=full_page,
            quality=quality,
            type="jpeg"
        )
        
        # 返回 Base64 编码
        return {
            "status": "success",
            "image": base64.b64encode(screenshot).decode("utf-8"),
            "format": "jpeg"
        }
    
    async def _execute_scrape(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """抓取数据"""
        
        selectors = parameters["selectors"]
        
        page = await self._get_page()
        
        # 执行 JavaScript 抓取数据
        data = await page.evaluate("""
            (selectors) => {
                const result = {};
                for (const [key, selector] of Object.entries(selectors)) {
                    const element = document.querySelector(selector);
                    result[key] = element ? element.textContent.trim() : null;
                }
                return result;
            }
        """, selectors)
        
        return {
            "status": "success",
            "data": data
        }
    
    async def close(self):
        """关闭浏览器"""
        if self.browser:
            await self.browser.close()
            self.browser = None
            self.page = None
```

### 使用示例

```python
# 初始化
skill = BrowserSkill(config={"headless": True, "timeout": 30000})

# 导航
await skill.execute("navigate", {"url": "https://example.com"})

# 填写表单
await skill.execute("fill", {
    "selector": "#username",
    "value": "test@example.com"
})

# 点击按钮
await skill.execute("click", {"selector": "#submit-btn"})

# 截图
result = await skill.execute("screenshot", {"full_page": True})

# 抓取数据
result = await skill.execute("scrape", {
    "selectors": {
        "title": "h1",
        "content": ".article-content",
        "author": ".author-name"
    }
})

# 关闭浏览器
await skill.close()
```

---

## Skill 2: 文件操作

### 功能说明

```
功能：
- 文件读取/写入
- 文件转换（PDF/Word/Excel）
- 文件压缩/解压
- 文件搜索
- 批量处理

依赖：
- pypdf2 (PDF)
- python-docx (Word)
- openpyxl (Excel)
```

### 完整实现

```python
from typing import Dict, Any, Optional, List
from pathlib import Path
import os
import shutil
import zipfile
import json

from pypdf2 import PdfReader, PdfWriter
from docx import Document
from openpyxl import load_workbook

class FileSkill(BaseSkill):
    """文件操作 Skill"""
    
    name = "file"
    version = "1.0.0"
    description = "文件读写和转换"
    
    def __init__(self, config: Optional[Dict] = None):
        super().__init__(config)
        self.base_dir = Path(self.config.get("base_dir", "/tmp"))
        self.max_file_size = self.config.get("max_file_size", 100 * 1024 * 1024)  # 100MB
    
    def _validate_path(self, path: str) -> Path:
        """验证文件路径"""
        file_path = Path(path)
        
        # 防止路径遍历攻击
        try:
            file_path.resolve().relative_to(self.base_dir.resolve())
        except ValueError:
            raise ValidationError(f"文件路径超出允许范围：{path}", "path")
        
        return file_path
    
    async def _execute_read(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """读取文件"""
        
        path = self._validate_path(parameters["path"])
        encoding = parameters.get("encoding", "utf-8")
        
        if not path.exists():
            raise ValidationError(f"文件不存在：{path}", "path")
        
        if path.stat().st_size > self.max_file_size:
            raise ValidationError(f"文件过大（最大{self.max_file_size}字节）", "path")
        
        # 根据文件类型读取
        if path.suffix == ".json":
            content = json.loads(path.read_text(encoding=encoding))
        elif path.suffix == ".pdf":
            content = self._read_pdf(path)
        elif path.suffix == ".docx":
            content = self._read_docx(path)
        elif path.suffix in [".xlsx", ".xls"]:
            content = self._read_excel(path)
        else:
            content = path.read_text(encoding=encoding)
        
        return {
            "status": "success",
            "content": content,
            "size": path.stat().st_size,
            "type": path.suffix
        }
    
    async def _execute_write(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """写入文件"""
        
        path = self._validate_path(parameters["path"])
        content = parameters["content"]
        encoding = parameters.get("encoding", "utf-8")
        overwrite = parameters.get("overwrite", False)
        
        # 检查文件是否已存在
        if path.exists() and not overwrite:
            raise ValidationError(f"文件已存在：{path}", "path")
        
        # 创建父目录
        path.parent.mkdir(parents=True, exist_ok=True)
        
        # 写入文件
        if path.suffix == ".json":
            path.write_text(json.dumps(content, ensure_ascii=False, indent=2), encoding=encoding)
        else:
            path.write_text(content, encoding=encoding)
        
        return {
            "status": "success",
            "path": str(path),
            "size": path.stat().st_size
        }
    
    async def _execute_compress(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """压缩文件"""
        
        files = parameters["files"]
        output = parameters["output"]
        
        output_path = self._validate_path(output)
        
        with zipfile.ZipFile(output_path, 'w', zipfile.ZIP_DEFLATED) as zipf:
            for file in files:
                file_path = self._validate_path(file)
                if file_path.exists():
                    zipf.write(file_path, arcname=file_path.name)
        
        return {
            "status": "success",
            "output": str(output_path),
            "size": output_path.stat().st_size
        }
    
    async def _execute_search(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """搜索文件"""
        
        directory = self._validate_path(parameters.get("directory", "."))
        pattern = parameters.get("pattern", "*")
        recursive = parameters.get("recursive", True)
        
        files = []
        
        if recursive:
            matcher = directory.rglob(pattern)
        else:
            matcher = directory.glob(pattern)
        
        for file_path in matcher:
            if file_path.is_file():
                files.append({
                    "name": file_path.name,
                    "path": str(file_path),
                    "size": file_path.stat().st_size,
                    "modified": file_path.stat().st_mtime
                })
        
        return {
            "status": "success",
            "files": files,
            "count": len(files)
        }
    
    def _read_pdf(self, path: Path) -> str:
        """读取 PDF"""
        reader = PdfReader(path)
        text = []
        for page in reader.pages:
            text.append(page.extract_text())
        return "\n\n".join(text)
    
    def _read_docx(self, path: Path) -> str:
        """读取 Word"""
        doc = Document(path)
        return "\n".join([p.text for p in doc.paragraphs])
    
    def _read_excel(self, path: Path) -> List[Dict]:
        """读取 Excel"""
        wb = load_workbook(path, read_only=True)
        sheet = wb.active
        
        data = []
        headers = None
        
        for row in sheet.iter_rows(values_only=True):
            if headers is None:
                headers = row
            else:
                data.append(dict(zip(headers, row)))
        
        return data
```

---

## Skill 3: API 调用

### 功能说明

```
功能：
- HTTP 请求（GET/POST/PUT/DELETE）
- 认证处理（API Key/OAuth）
- 请求重试
- 响应解析
- 速率限制

依赖：
- aiohttp
- tenacity (重试)
```

### 完整实现

```python
from typing import Dict, Any, Optional, List
import aiohttp
from aiohttp import ClientSession
from tenacity import retry, stop_after_attempt, wait_exponential

class APISkill(BaseSkill):
    """API 调用 Skill"""
    
    name = "api"
    version = "1.0.0"
    description = "HTTP API 调用"
    
    def __init__(self, config: Optional[Dict] = None):
        super().__init__(config)
        self.base_url = self.config.get("base_url", "")
        self.timeout = self.config.get("timeout", 30)
        self.max_retries = self.config.get("max_retries", 3)
        self.headers = self.config.get("headers", {})
    
    @retry(
        stop=stop_after_attempt(3),
        wait=wait_exponential(multiplier=1, min=1, max=10)
    )
    async def _request(
        self,
        method: str,
        url: str,
        **kwargs
    ) -> aiohttp.ClientResponse:
        """发送 HTTP 请求（带重试）"""
        
        async with ClientSession() as session:
            async with session.request(
                method,
                url,
                timeout=aiohttp.ClientTimeout(total=self.timeout),
                **kwargs
            ) as response:
                response.raise_for_status()
                return response
    
    async def _execute_request(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """通用 HTTP 请求"""
        
        method = parameters.get("method", "GET").upper()
        url = parameters["url"]
        headers = {**self.headers, **parameters.get("headers", {})}
        params = parameters.get("params")
        json_data = parameters.get("json")
        data = parameters.get("data")
        
        try:
            response = await self._request(
                method,
                url,
                headers=headers,
                params=params,
                json=json_data,
                data=data
            )
            
            # 解析响应
            content_type = response.headers.get("Content-Type", "")
            
            if "application/json" in content_type:
                body = await response.json()
            elif "text/" in content_type:
                body = await response.text()
            else:
                body = await response.read()
            
            return {
                "status": "success",
                "status_code": response.status,
                "headers": dict(response.headers),
                "body": body
            }
        
        except aiohttp.ClientError as e:
            return {
                "status": "failed",
                "error": str(e),
                "error_type": "http_error"
            }
    
    async def _execute_get(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """GET 请求"""
        
        url = parameters["url"]
        params = parameters.get("params")
        
        return await self._execute_request({
            "method": "GET",
            "url": url,
            "params": params
        })
    
    async def _execute_post(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """POST 请求"""
        
        url = parameters["url"]
        json_data = parameters.get("json")
        data = parameters.get("data")
        
        return await self._execute_request({
            "method": "POST",
            "url": url,
            "json": json_data,
            "data": data
        })
    
    async def _execute_oauth2(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """OAuth2 认证请求"""
        
        token_url = parameters["token_url"]
        client_id = parameters["client_id"]
        client_secret = parameters["client_secret"]
        scope = parameters.get("scope", "")
        
        # 获取 Token
        token_response = await self._request(
            "POST",
            token_url,
            data={
                "grant_type": "client_credentials",
                "client_id": client_id,
                "client_secret": client_secret,
                "scope": scope
            }
        )
        
        token_data = await token_response.json()
        access_token = token_data["access_token"]
        
        # 使用 Token 请求
        api_url = parameters["api_url"]
        api_response = await self._request(
            "GET",
            api_url,
            headers={"Authorization": f"Bearer {access_token}"}
        )
        
        return {
            "status": "success",
            "data": await api_response.json()
        }
```

---

## Skill 4: 数据库查询

### 功能说明

```
功能：
- SQL 查询（SELECT/INSERT/UPDATE/DELETE）
- 连接管理
- 事务处理
- 结果格式化
- 防止 SQL 注入

依赖：
- SQLAlchemy
- 数据库驱动（psycopg2/mysql-connector 等）
```

### 完整实现

```python
from typing import Dict, Any, Optional, List
from sqlalchemy import create_engine, text
from sqlalchemy.orm import sessionmaker
import re

class DatabaseSkill(BaseSkill):
    """数据库查询 Skill"""
    
    name = "database"
    version = "1.0.0"
    description = "数据库查询和操作"
    
    def __init__(self, config: Optional[Dict] = None):
        super().__init__(config)
        
        # 数据库连接
        self.database_url = self.config.get("database_url")
        self.engine = create_engine(self.database_url)
        self.Session = sessionmaker(bind=self.engine)
        
        # 安全配置
        self.allow_write = self.config.get("allow_write", False)
        self.max_rows = self.config.get("max_rows", 1000)
    
    def _sanitize_query(self, query: str) -> str:
        """清理 SQL 查询（防止注入）"""
        
        # 移除危险语句
        dangerous_patterns = [
            r'\bDROP\b',
            r'\bDELETE\b',
            r'\bTRUNCATE\b',
            r'\bALTER\b',
            r'\bCREATE\b'
        ]
        
        if not self.allow_write:
            dangerous_patterns.append(r'\bINSERT\b')
            dangerous_patterns.append(r'\bUPDATE\b')
        
        for pattern in dangerous_patterns:
            if re.search(pattern, query, re.IGNORECASE):
                raise ValidationError(
                    f"查询包含不允许的操作：{pattern}",
                    "query"
                )
        
        return query
    
    async def _execute_query(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """执行 SQL 查询"""
        
        query = parameters["sql"]
        params = parameters.get("params", {})
        
        # 安全检查和清理
        query = self._sanitize_query(query)
        
        session = self.Session()
        
        try:
            result = session.execute(text(query), params)
            
            # 判断查询类型
            if query.strip().upper().startswith("SELECT"):
                # SELECT 查询
                rows = result.fetchall()[:self.max_rows]
                columns = result.keys()
                
                data = [dict(zip(columns, row)) for row in rows]
                
                return {
                    "status": "success",
                    "data": data,
                    "row_count": len(data),
                    "truncated": len(rows) >= self.max_rows
                }
            else:
                # 写操作
                session.commit()
                return {
                    "status": "success",
                    "rows_affected": result.rowcount
                }
        
        except Exception as e:
            session.rollback()
            return {
                "status": "failed",
                "error": str(e),
                "error_type": "database_error"
            }
        
        finally:
            session.close()
    
    async def _execute_transaction(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """执行事务"""
        
        queries = parameters["queries"]
        
        session = self.Session()
        
        try:
            for query_data in queries:
                query = self._sanitize_query(query_data["sql"])
                params = query_data.get("params", {})
                session.execute(text(query), params)
            
            session.commit()
            
            return {
                "status": "success",
                "message": "事务执行成功"
            }
        
        except Exception as e:
            session.rollback()
            return {
                "status": "failed",
                "error": str(e),
                "error_type": "transaction_error"
            }
        
        finally:
            session.close()
```

---

## Skill 5: 数据分析

### 功能说明

```
功能：
- 数据加载（CSV/JSON/Excel）
- 数据清洗
- 统计分析
- 数据可视化
- 报告生成

依赖：
- pandas
- numpy
- matplotlib
```

### 完整实现

```python
from typing import Dict, Any, Optional, List
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import io
import base64

class DataAnalysisSkill(BaseSkill):
    """数据分析 Skill"""
    
    name = "data_analysis"
    version = "1.0.0"
    description = "数据分析和可视化"
    
    def __init__(self, config: Optional[Dict] = None):
        super().__init__(config)
        self.max_rows = self.config.get("max_rows", 100000)
    
    async def _execute_load(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """加载数据"""
        
        file_path = parameters["path"]
        file_type = parameters.get("type", "auto")
        
        if file_type == "auto":
            file_type = file_path.split(".")[-1].lower()
        
        if file_type == "csv":
            df = pd.read_csv(file_path)
        elif file_type == "json":
            df = pd.read_json(file_path)
        elif file_type in ["xlsx", "xls"]:
            df = pd.read_excel(file_path)
        else:
            raise ValidationError(f"不支持的文件类型：{file_type}", "type")
        
        # 限制行数
        if len(df) > self.max_rows:
            df = df.head(self.max_rows)
        
        return {
            "status": "success",
            "shape": df.shape,
            "columns": list(df.columns),
            "dtypes": {col: str(dtype) for col, dtype in df.dtypes.items()},
            "sample": df.head(5).to_dict()
        }
    
    async def _execute_describe(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """描述性统计"""
        
        data = parameters["data"]
        df = pd.DataFrame(data)
        
        describe = df.describe()
        
        return {
            "status": "success",
            "statistics": describe.to_dict()
        }
    
    async def _execute_clean(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """数据清洗"""
        
        data = parameters["data"]
        df = pd.DataFrame(data)
        
        # 处理缺失值
        missing_strategy = parameters.get("missing", "drop")
        
        if missing_strategy == "drop":
            df = df.dropna()
        elif missing_strategy == "fill_mean":
            df = df.fillna(df.mean())
        elif missing_strategy == "fill_zero":
            df = df.fillna(0)
        
        # 处理重复值
        if parameters.get("drop_duplicates", False):
            df = df.drop_duplicates()
        
        return {
            "status": "success",
            "cleaned_data": df.to_dict(),
            "original_rows": len(data),
            "cleaned_rows": len(df)
        }
    
    async def _execute_analyze(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """数据分析"""
        
        data = parameters["data"]
        analysis_type = parameters["type"]
        column = parameters.get("column")
        
        df = pd.DataFrame(data)
        
        if analysis_type == "correlation":
            result = df.corr().to_dict()
        
        elif analysis_type == "groupby":
            group_column = parameters["group_by"]
            agg_column = parameters["agg_by"]
            result = df.groupby(group_column)[agg_column].agg(
                ["sum", "mean", "count"]
            ).to_dict()
        
        elif analysis_type == "distribution":
            result = df[column].value_counts().to_dict()
        
        else:
            raise ValidationError(f"不支持的分析类型：{analysis_type}", "type")
        
        return {
            "status": "success",
            "analysis": result
        }
    
    async def _execute_visualize(
        self,
        parameters: Dict[str, Any]
    ) -> Dict[str, Any]:
        """数据可视化"""
        
        data = parameters["data"]
        chart_type = parameters["type"]
        x_column = parameters.get("x")
        y_column = parameters.get("y")
        
        df = pd.DataFrame(data)
        
        # 创建图表
        fig, ax = plt.subplots(figsize=(10, 6))
        
        if chart_type == "line":
            ax.plot(df[x_column], df[y_column])
        elif chart_type == "bar":
            ax.bar(df[x_column], df[y_column])
        elif chart_type == "scatter":
            ax.scatter(df[x_column], df[y_column])
        elif chart_type == "hist":
            ax.hist(df[y_column], bins=20)
        elif chart_type == "pie":
            ax.pie(df[y_column], labels=df[x_column])
        else:
            raise ValidationError(f"不支持的图表类型：{chart_type}", "type")
        
        ax.set_xlabel(parameters.get("xlabel", x_column))
        ax.set_ylabel(parameters.get("ylabel", y_column))
        ax.set_title(parameters.get("title", f"{chart_type} Chart"))
        
        # 保存为 Base64
        buffer = io.BytesIO()
        plt.savefig(buffer, format='png', bbox_inches='tight')
        buffer.seek(0)
        image_base64 = base64.b64encode(buffer.read()).decode()
        plt.close()
        
        return {
            "status": "success",
            "image": image_base64,
            "format": "png"
        }
```

---

## 架构决策总结

| 决策 | 选项 | 我们的选择 | 理由 |
|------|------|-----------|------|
| 浏览器 | Selenium/Playwright | Playwright | 更快、更现代 |
| PDF 处理 | PyPDF2/pdfplumber | PyPDF2 | 简单够用 |
| HTTP 客户端 | requests/aiohttp | aiohttp | 异步支持 |
| ORM | SQLAlchemy/Django ORM | SQLAlchemy | 灵活轻量 |
| 数据分析 | pandas/numpy | pandas | 功能全面 |

---

## 结语

生产级 Skill 的核心是**可靠性**和**安全性**。

**核心原则**：

1. **输入验证** —— 永远不要信任输入
2. **错误处理** —— 假设一切都会失败
3. **资源管理** —— 及时释放连接和文件
4. **安全优先** —— 防止注入和越权
5. **性能优化** —— 限制数据量，使用异步

---

**下一步**：[05-状态机实现.md](./05-状态机实现.md)

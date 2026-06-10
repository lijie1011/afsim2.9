# AFSIM-SKILL 闭环工程设计文档

> 版本：v2.0.0  
> 作者：lijie  
> 日期：2026年6月  
> 状态：设计阶段

---

## 目录

1. [升级概述](#1-升级概述)
2. [核心架构设计](#2-核心架构设计)
3. [自学习系统](#3-自学习系统)
4. [自我改正系统](#4-自我改正系统)
5. [文件解析模块](#5-文件解析模块)
6. [知识库管理](#6-知识库管理)
7. [API接口设计](#7-api接口设计)
8. [部署与集成](#8-部署与集成)
9. [测试与验证](#9-测试与验证)
10. [扩展计划](#10-扩展计划)

---

## 1. 升级概述

### 1.1 升级目标

将现有的 AFSIM-SKILL 升级为具有**自学习**和**自我改正**能力的闭环系统：

| 能力 | 说明 | 实现目标 |
|------|------|----------|
| **自学习** | 自动从文件中提取知识 | 支持 md/txt 文件的自动学习 |
| **自我改正** | 根据验证结果自动修正 | 语法/逻辑错误自动修复 |
| **闭环迭代** | 持续优化知识库 | 错误案例自动加入规则库 |

### 1.2 升级前后对比

| 维度 | 升级前 | 升级后 |
|------|--------|--------|
| 学习方式 | 手动导入 | 自动学习 |
| 错误处理 | 人工排查 | 自动改正 |
| 文件支持 | 有限 | md/txt/json/xml |
| 知识管理 | 静态 | 动态迭代 |

---

## 2. 核心架构设计

### 2.1 整体架构

```
┌─────────────────────────────────────────────────────────────────────┐
│                     闭环工程架构图 (v2.0)                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   ┌──────────────────────┐                                         │
│   │      用户接口层       │                                         │
│   │  CLI / API / Web UI  │                                         │
│   └──────────┬───────────┘                                         │
│              │                                                     │
│              ▼                                                     │
│   ┌──────────────────────┐     ┌──────────────────────┐           │
│   │      控制中心        │◀────│     学习调度器       │           │
│   │  (Orchestrator)      │     │   (Learning Scheduler)│          │
│   └──────────┬───────────┘     └──────────────────────┘           │
│              │                                                     │
│     ┌────────┼────────┐                                            │
│     ▼        ▼        ▼                                            │
│   ┌──────────────────────────────────────┐                         │
│   │          功能模块层                  │                         │
│   ├──────────────────────────────────────┤                         │
│   │  [文件解析]  [知识提取]  [内容生成]   │                         │
│   │  [知识存储]  [验证引擎]  [自我改正]   │                         │
│   └──────────────────────────────────────┘                         │
│              │                                                     │
│              ▼                                                     │
│   ┌──────────────────────────────────────┐                         │
│   │          数据存储层                  │                         │
│   ├──────────────────────────────────────┤                         │
│   │  知识库  │  规则库  │  错误库  │ 日志 │                         │
│   └──────────────────────────────────────┘                         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2 核心组件

| 组件 | 职责 | 状态 |
|------|------|------|
| **FileParser** | 文件读取与解析 | 新增 |
| **KnowledgeExtractor** | 知识提取与结构化 | 新增 |
| **KnowledgeBase** | 知识库管理 | 增强 |
| **ContentGenerator** | 内容生成 | 增强 |
| **ValidationEngine** | 验证引擎 | 新增 |
| **SelfCorrector** | 自我改正 | 新增 |
| **Orchestrator** | 流程编排 | 新增 |
| **LearningScheduler** | 学习调度 | 新增 |

---

## 3. 自学习系统

### 3.1 学习流程

```
学习触发 → 文件扫描 → 内容解析 → 知识提取 → 质量评估 → 入库更新 → 索引重建
```

### 3.2 文件解析模块

**支持格式**：
| 格式 | 扩展名 | 解析方式 |
|------|--------|----------|
| Markdown | `.md` | 解析标题、代码块、表格 |
| 文本 | `.txt` | 按行解析、正则匹配 |
| JSON | `.json` | 结构化解析 |
| XML | `.xml` | 标签解析 |

**解析流程**：

```python
class FileParser:
    def __init__(self):
        self.parsers = {
            '.md': MarkdownParser(),
            '.txt': TextParser(),
            '.json': JsonParser(),
            '.xml': XmlParser()
        }
    
    def parse(self, file_path):
        """解析文件并返回结构化数据"""
        ext = os.path.splitext(file_path)[1].lower()
        parser = self.parsers.get(ext, TextParser())
        
        with open(file_path, 'r', encoding=self._detect_encoding(file_path)) as f:
            content = f.read()
        
        return parser.parse(content)
    
    def _detect_encoding(self, file_path):
        """自动检测文件编码"""
        encodings = ['utf-8', 'gbk', 'gb2312', 'utf-16']
        for enc in encodings:
            try:
                with open(file_path, 'r', encoding=enc) as f:
                    f.read()
                return enc
            except:
                continue
        return 'utf-8'
```

### 3.3 知识提取模块

**提取规则**：

| 知识类型 | 提取方法 | 存储结构 |
|----------|----------|----------|
| 代码片段 | 识别代码块标记 | `{type, language, code, tags}` |
| 配置参数 | 解析表格/键值对 | `{key, value, category}` |
| 文本规则 | 正则匹配/NLP | `{pattern, action, description}` |
| 实体关系 | NER识别 | `{entity, relation, target}` |

**提取器示例**：

```python
class KnowledgeExtractor:
    def extract_code_blocks(self, md_content):
        """从Markdown提取代码块"""
        pattern = r'```(\w+)?\n(.*?)```'
        matches = re.findall(pattern, md_content, re.DOTALL)
        return [{
            'type': 'code',
            'language': lang or 'text',
            'code': code.strip(),
            'tags': self._infer_tags(code)
        } for lang, code in matches]
    
    def extract_tables(self, md_content):
        """提取Markdown表格"""
        tables = []
        lines = md_content.split('\n')
        i = 0
        while i < len(lines):
            if self._is_table_start(lines[i]):
                table = self._parse_table(lines[i:])
                tables.append({'type': 'table', 'data': table})
                i += len(table) + 2
            else:
                i += 1
        return tables
    
    def _infer_tags(self, code):
        """从代码内容推断标签"""
        tags = []
        if 'platform_type' in code:
            tags.append('platform')
        if 'weapon' in code:
            tags.append('weapon')
        if 'sensor' in code:
            tags.append('sensor')
        return tags
```

### 3.4 学习调度器

```python
class LearningScheduler:
    def __init__(self):
        self.watch_dirs = []
        self.last_check = {}
    
    def add_watch_dir(self, path):
        """添加监控目录"""
        self.watch_dirs.append(path)
        self.last_check[path] = time.time()
    
    def check_updates(self):
        """检查目录更新"""
        updates = []
        for dir_path in self.watch_dirs:
            if not os.path.exists(dir_path):
                continue
            
            for root, _, files in os.walk(dir_path):
                for f in files:
                    file_path = os.path.join(root, f)
                    mtime = os.path.getmtime(file_path)
                    if mtime > self.last_check.get(dir_path, 0):
                        updates.append(file_path)
            
            self.last_check[dir_path] = time.time()
        
        return updates
    
    def auto_learn(self):
        """自动学习更新的文件"""
        updates = self.check_updates()
        for file_path in updates:
            try:
                self._learn_file(file_path)
            except Exception as e:
                logger.error(f"Failed to learn {file_path}: {e}")
    
    def _learn_file(self, file_path):
        """学习单个文件"""
        parser = FileParser()
        extractor = KnowledgeExtractor()
        kb = KnowledgeBase()
        
        content = parser.parse(file_path)
        knowledge_items = extractor.extract(content)
        
        for item in knowledge_items:
            kb.add(item)
```

---

## 4. 自我改正系统

### 4.1 改正流程

```
生成内容 → 验证 → 错误检测 → 根因分析 → 自动修复 → 验证确认 → 学习经验
```

### 4.2 验证引擎

**验证维度**：

| 维度 | 验证方法 | 工具 | 错误类型 |
|------|----------|------|----------|
| 语法验证 | 调用 Warlock | `warlock -c` | 语法错误 |
| 逻辑验证 | 检查依赖关系 | 自定义引擎 | 引用错误 |
| 格式验证 | 正则匹配 | 规则引擎 | 格式错误 |
| 语义验证 | 对比参考 | 相似度计算 | 语义错误 |

**验证器示例**：

```python
class ValidationEngine:
    def __init__(self):
        self.validators = [
            SyntaxValidator(),
            LogicValidator(),
            FormatValidator(),
            SemanticValidator()
        ]
    
    def validate(self, content):
        """执行全维度验证"""
        results = []
        for validator in self.validators:
            result = validator.validate(content)
            results.append(result)
            if not result['pass']:
                break
        return results
    
    def get_errors(self, content):
        """获取所有错误"""
        errors = []
        for validator in self.validators:
            result = validator.validate(content)
            if not result['pass']:
                errors.extend(result['errors'])
        return errors

class SyntaxValidator:
    def validate(self, content):
        """调用Warlock进行语法验证"""
        result = subprocess.run(
            ['warlock', '-check', '-'],
            input=content,
            capture_output=True,
            text=True
        )
        
        if result.returncode == 0:
            return {'pass': True, 'errors': []}
        else:
            errors = self._parse_errors(result.stderr)
            return {'pass': False, 'errors': errors}
    
    def _parse_errors(self, stderr):
        """解析Warlock错误输出"""
        errors = []
        for line in stderr.split('\n'):
            if 'Error:' in line:
                match = re.match(r'Line (\d+): (.*)', line)
                if match:
                    errors.append({
                        'line': int(match.group(1)),
                        'message': match.group(2),
                        'type': 'syntax'
                    })
        return errors
```

### 4.3 自我改正模块

**改正策略**：

| 错误类型 | 改正方法 | 示例 |
|----------|----------|------|
| 未知类型 | 检查include语句 | `Unknown type 'J-20'` → 添加include |
| 缺少分号 | 自动添加 | 语句末尾添加 `;` |
| 格式错误 | 应用格式规则 | 缩进修复 |
| 参数错误 | 匹配参考值 | 自动修正参数范围 |

**改正器示例**：

```python
class SelfCorrector:
    def __init__(self):
        self.fixers = {
            'unknown_type': self._fix_unknown_type,
            'missing_semicolon': self._fix_semicolon,
            'format_error': self._fix_format,
            'parameter_error': self._fix_parameter
        }
    
    def correct(self, content, errors):
        """根据错误列表自动修正"""
        corrected = content
        for error in errors:
            fixer = self.fixers.get(error['type'], self._fix_unknown)
            corrected = fixer(corrected, error)
        
        # 学习改正经验
        self._learn_from_errors(errors)
        return corrected
    
    def _fix_unknown_type(self, content, error):
        """修复未知类型错误"""
        # 从知识库查找正确的类型定义
        kb = KnowledgeBase()
        type_name = self._extract_type_name(error['message'])
        type_def = kb.search(f"type:{type_name}")
        
        if type_def:
            # 添加include语句
            include_line = f"include_once {type_def['path']}\n"
            corrected = include_line + content
            return corrected
        return content
    
    def _extract_type_name(self, message):
        """从错误消息中提取类型名称"""
        match = re.search(r"'([^']+)'", message)
        return match.group(1) if match else None
    
    def _learn_from_errors(self, errors):
        """将错误案例加入规则库"""
        rule_db = RuleBase()
        for error in errors:
            rule = {
                'pattern': error['message'],
                'fix_type': error['type'],
                'timestamp': time.time()
            }
            rule_db.add(rule)
```

---

## 5. 文件解析模块

### 5.1 Markdown解析器

```python
class MarkdownParser:
    def parse(self, content):
        """解析Markdown内容"""
        result = {
            'type': 'markdown',
            'title': self._extract_title(content),
            'headings': self._extract_headings(content),
            'code_blocks': self._extract_code_blocks(content),
            'tables': self._extract_tables(content),
            'text': self._extract_text(content)
        }
        return result
    
    def _extract_title(self, content):
        """提取一级标题"""
        lines = content.split('\n')
        for line in lines:
            if line.startswith('# '):
                return line[2:].strip()
        return None
    
    def _extract_headings(self, content):
        """提取所有标题"""
        pattern = r'^(#{1,6})\s+(.+)$'
        matches = re.findall(pattern, content, re.MULTILINE)
        return [{'level': len(m[0]), 'text': m[1]} for m in matches]
```

### 5.2 文本解析器

```python
class TextParser:
    def parse(self, content):
        """解析纯文本内容"""
        lines = content.split('\n')
        result = {
            'type': 'text',
            'lines': [line.strip() for line in lines if line.strip()],
            'blocks': self._split_into_blocks(lines)
        }
        return result
    
    def _split_into_blocks(self, lines):
        """将文本分割为逻辑块"""
        blocks = []
        current_block = []
        
        for line in lines:
            if line.strip():
                current_block.append(line)
            elif current_block:
                blocks.append('\n'.join(current_block))
                current_block = []
        
        if current_block:
            blocks.append('\n'.join(current_block))
        
        return blocks
```

---

## 6. 知识库管理

### 6.1 知识库结构

```
knowledge_base/
├── metadata.json           # 元数据
├── index.json              # 索引
├── code/                   # 代码片段
│   ├── platform/           # 平台类型
│   ├── weapon/             # 武器定义
│   ├── sensor/             # 传感器
│   └── processor/          # 处理器
├── rules/                  # 规则库
│   ├── syntax_rules.json   # 语法规则
│   ├── format_rules.json   # 格式规则
│   └── error_rules.json    # 错误修复规则
└── entities/               # 实体库
    └── entities.json       # 实体关系
```

### 6.2 知识库API

```python
class KnowledgeBase:
    def __init__(self, path='knowledge_base'):
        self.path = path
        self._init_structure()
    
    def _init_structure(self):
        """初始化目录结构"""
        dirs = ['code/platform', 'code/weapon', 'code/sensor', 
                'code/processor', 'rules', 'entities']
        for d in dirs:
            os.makedirs(os.path.join(self.path, d), exist_ok=True)
    
    def add(self, item):
        """添加知识项"""
        item_id = self._generate_id(item)
        file_path = self._get_file_path(item)
        
        # 检查是否已存在
        if os.path.exists(file_path):
            self._update(item_id, item)
        else:
            self._create(item_id, item)
        
        self._update_index(item_id, item)
    
    def search(self, query):
        """搜索知识库"""
        # 支持关键词、标签、类型搜索
        results = []
        index = self._load_index()
        
        for item_id, metadata in index.items():
            if self._matches(query, metadata):
                results.append(self._load_item(item_id))
        
        return results
    
    def _generate_id(self, item):
        """生成唯一ID"""
        return hashlib.md5(str(item).encode()).hexdigest()
    
    def _get_file_path(self, item):
        """获取存储路径"""
        category = item.get('tags', ['other'])[0]
        return os.path.join(self.path, 'code', category, f"{self._generate_id(item)}.json")
```

---

## 7. API接口设计

### 7.1 接口列表

| 接口 | 方法 | 路径 | 功能 |
|------|------|------|------|
| 学习文件 | POST | `/api/learn` | 学习指定文件 |
| 学习目录 | POST | `/api/learn/dir` | 学习目录下所有文件 |
| 搜索知识 | GET | `/api/search` | 搜索知识库 |
| 生成内容 | POST | `/api/generate` | 根据需求生成内容 |
| 验证内容 | POST | `/api/validate` | 验证生成内容 |
| 获取错误 | GET | `/api/errors` | 获取错误历史 |

### 7.2 接口定义

**POST /api/learn** - 学习文件

请求体：
```json
{
  "file_path": "d:/Sim/F2417/training/platforms.txt",
  "overwrite": false
}
```

响应：
```json
{
  "status": "success",
  "learned_items": 15,
  "updated_items": 3,
  "message": "学习完成"
}
```

**POST /api/generate** - 生成内容

请求体：
```json
{
  "requirement": "创建一个J-20战斗机平台",
  "format": "afsim",
  "auto_correct": true
}
```

响应：
```json
{
  "status": "success",
  "content": "platform_type J-20 WSF_PLATFORM...",
  "validated": true,
  "corrections": 0
}
```

---

## 8. 部署与集成

### 8.1 依赖环境

| 依赖 | 版本 | 用途 |
|------|------|------|
| Python | >= 3.9 | 主语言 |
| Flask | >= 2.0 | API框架 |
| AFSIM Warlock | >= 2.6 | 语法验证 |
| python-markdown | >= 3.4 | MD解析 |
| chardet | >= 5.0 | 编码检测 |

### 8.2 目录结构

```
afsim-skill-master/
├── api/                    # API服务
│   ├── app.py              # Flask应用
│   └── routes/             # 路由定义
├── core/                   # 核心模块
│   ├── parser.py           # 文件解析器
│   ├── extractor.py        # 知识提取器
│   ├── generator.py        # 内容生成器
│   ├── validator.py        # 验证器
│   └── corrector.py        # 改正器
├── knowledge_base/         # 知识库
├── scripts/                # 脚本
├── tests/                  # 测试
├── config.py               # 配置文件
└── run.py                  # 启动脚本
```

### 8.3 启动方式

```bash
# 开发模式
python run.py dev

# 生产模式
python run.py prod

# 后台运行
nohup python run.py prod &
```

---

## 9. 测试与验证

### 9.1 测试用例

| 测试类型 | 测试内容 | 预期结果 |
|----------|----------|----------|
| 文件解析 | 解析不同格式文件 | 正确提取内容 |
| 知识提取 | 提取代码片段 | 正确分类标签 |
| 内容生成 | 根据需求生成 | 符合AFSIM语法 |
| 验证功能 | 验证错误代码 | 正确检测错误 |
| 改正功能 | 修复错误代码 | 验证通过 |

### 9.2 测试脚本

```python
import unittest
from core.parser import FileParser
from core.extractor import KnowledgeExtractor
from core.validator import ValidationEngine
from core.corrector import SelfCorrector

class TestClosedLoop(unittest.TestCase):
    def test_file_parsing(self):
        parser = FileParser()
        result = parser.parse('test.md')
        self.assertIn('code_blocks', result)
    
    def test_knowledge_extraction(self):
        extractor = KnowledgeExtractor()
        content = '```text\nplatform_type TEST WSF_PLATFORM\n```'
        items = extractor.extract_code_blocks(content)
        self.assertEqual(len(items), 1)
    
    def test_validation(self):
        validator = ValidationEngine()
        content = 'invalid code'
        result = validator.validate(content)
        self.assertFalse(result[0]['pass'])
    
    def test_correction(self):
        corrector = SelfCorrector()
        content = 'platform_type J-20'  # 缺少 end_platform_type
        errors = [{'type': 'syntax', 'message': 'Missing end_platform_type'}]
        corrected = corrector.correct(content, errors)
        self.assertIn('end_platform_type', corrected)

if __name__ == '__main__':
    unittest.main()
```

---

## 10. 扩展计划

### 10.1 阶段规划

| 阶段 | 目标 | 时间 | 交付物 |
|------|------|------|--------|
| **Phase 1** | 文件解析 + 知识提取 | 2周 | FileParser, Extractor |
| **Phase 2** | 知识库 + 内容生成 | 2周 | KnowledgeBase, Generator |
| **Phase 3** | 验证引擎 + 自我改正 | 3周 | Validator, Corrector |
| **Phase 4** | API服务 + Web UI | 2周 | API接口, 前端界面 |
| **Phase 5** | AI增强 + 语义搜索 | 3周 | 机器学习集成 |

### 10.2 技术路线

```
基础版本 → 规则引擎 → 机器学习 → 深度学习 → 自主进化
```

---

## 结语

本设计文档描述了 AFSIM-SKILL 升级为闭环智能系统的完整方案。通过自学习和自我改正机制，系统能够不断迭代优化，提升代码生成的准确性和可靠性。

---

*文档版本：v2.0.0*  
*最后更新：2026年6月*

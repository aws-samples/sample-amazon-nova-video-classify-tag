# AWS Bedrock 视频分类系统

⚠️ **安全提示**: 这是用于演示目的的示例代码。在生产环境中使用前请：
- 将所有依赖项更新到最新的安全版本
- 根据您的环境进行适当的安全审查
- 遵循您组织的安全和合规要求

基于 AWS Boto3 SDK 构建的高级视频分类工具，利用 Amazon Bedrock 的 Nova 多模态模型进行智能视频内容分析和分类。

## 🎯 项目概述

这是一个全面的视频分类系统，为存储在 Amazon S3 中的视频文件提供自动化内容分析。系统利用 AWS Bedrock 的 Nova Pro 和 Nova Lite 模型，将视频分类为层次化类别，并生成带有置信度分数的相关标签。

### 核心特性

- **多模态AI分析**：使用 Amazon Bedrock Nova 模型直接处理视频，无需预处理
- **层次化分类**：三级分类结构，支持置信度评分
- **双重分类方法**：一步分类和两步分类方法
- **结果校准**：使用 Amazon Titan Embeddings 进行语义相似度校准，提高准确性
- **批量处理**：高效处理大规模视频数据集
- **性能评估**：内置准确性评估和模型对比工具
- **灵活架构**：模块化设计，支持多种部署场景

## 🏗️ 系统架构

系统由四个主要模块组成：

### 1. 公共模块 (`src/common.py`)
核心工具和共享功能：
- **LLM集成**：Bedrock API 调用，支持视频输入
- **视频转文本**：使用 Amazon Transcribe 进行音频转录（30秒片段）
- **结果校准**：使用 Titan Embeddings 进行语义相似度匹配
- **JSON解析**：强大的 JSON 提取，支持自动错误修复

### 2. 视频分类模块 (`src/video_classifier.py`)
主要分类引擎：
- **一步分类**：单次 API 调用直接分类
- **两步分类**：内容理解后进行分类
- **结果处理**：JSON 解析、验证和校准
- **Token追踪**：成本监控和使用分析
- **CSV输出**：结构化结果存储

### 3. 视频评估模块 (`src/video_evaluator.py`)
性能评估工具：
- **准确率计算**：类别和标签的精确度指标
- **真实值对比**：与参考数据集的验证
- **性能指标**：详细的准确性报告

### 4. 对比测试模块 (`src/comparison_tester.py`)
模型和方法基准测试：
- **多模型测试**：Nova Pro vs Nova Lite 对比
- **方法对比**：一步 vs 两步分析
- **性能基准**：速度和准确性指标
- **成本分析**：Token 使用和处理时间追踪

## 📋 系统要求

### 前置条件
- Python 3.10 或更高版本
- 具有适当权限的 AWS 账户
- FFmpeg（用于视频处理）
- 已配置凭证的 AWS CLI

### 所需 AWS 服务
- Amazon Bedrock（Nova Pro/Lite 模型）
- Amazon S3（视频存储）
- Amazon Transcribe（音频处理）
- Amazon Titan Embeddings（结果校准）

### AWS 权限配置
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "bedrock:InvokeModel",
                "s3:GetObject",
                "s3:PutObject",
                "transcribe:StartTranscriptionJob",
                "transcribe:GetTranscriptionJob"
            ],
            "Resource": "*"
        }
    ]
}
```

## 🚀 安装指南

### 1. 克隆仓库
```bash
git clone <repository-url>
cd py_video_classify
```

### 2. 安装 FFmpeg
```bash
# macOS
brew install ffmpeg

# Ubuntu/Debian
sudo apt-get install ffmpeg

# CentOS/RHEL
sudo yum install ffmpeg  # CentOS 7
sudo dnf install ffmpeg  # CentOS 8/Amazon Linux 2023
```

### 3. 安装 Python 依赖
```bash
pip install -r requirements.txt
```

### 4. 配置 AWS 凭证
```bash
aws configure
# 或设置环境变量
export AWS_ACCESS_KEY_ID=your_access_key
export AWS_SECRET_ACCESS_KEY=your_secret_key
export AWS_DEFAULT_REGION=us-east-1
```

## 📖 使用指南

### 命令行界面

系统通过 `video_classify.py` 提供全面的 CLI：

```bash
python video_classify.py <命令> [选项]
```

### 可用命令

#### 1. 单个视频分类
```bash
# 一步分类
python video_classify.py classify s3://bucket-name/video.mp4 \
    --method one_step \
    --model-id amazon.nova-lite-v1:0

# 两步分类
python video_classify.py classify s3://bucket-name/video.mp4 \
    --method two_step \
    --model-id amazon.nova-pro-v1:0
```

#### 2. 批量视频处理
```bash
# 处理 classification_data.csv 中的所有视频
python video_classify.py process \
    --method one_step \
    --model-id amazon.nova-pro-v1:0 \
    --input-csv data/classification_data.csv
```

#### 3. 视频转录
```bash
python video_classify.py transcribe s3://bucket-name/video.mp4 \
    --max-duration 30 \
    --output-file transcript.txt
```

#### 4. 性能评估
```bash
python video_classify.py evaluate \
    classification_results.csv \
    ground_truth.csv \
    --output-csv evaluation_results.csv
```

#### 5. 模型对比
```bash
python video_classify.py compare \
    videos.csv \
    ground_truth.csv \
    --model-ids amazon.nova-lite-v1:0,amazon.nova-pro-v1:0 \
    --methods one_step,two_step \
    --output-dir comparison_results
```

### 实用工具脚本

#### 视频预处理
```bash
# 将视频裁剪为30秒并上传到 S3
python trim_videos.py \
    --input data/video-input.csv \
    --output data/video-output.csv
```

#### 结果重排序
```bash
# 根据输入顺序重新排序分类结果
python reorder_results.py
```

## 📊 数据格式

### 输入 CSV 格式
```csv
S3 URI,category,tags,result
"s3://bucket/video.mp4","","","",
```

### 输出 CSV 格式
```csv
S3 URI,category,tags,result,new_category,new_tags,Input_Tokens,Output_Tokens
"s3://bucket/video.mp4","","","","[{\"category1\":\"Lifestyle\",...}]","[{\"tag\":\"cat\",\"scores\":90}]","11646","221"
```

### 分类结果结构
```json
{
    "categories": [{
        "category1": "生活方式",
        "category2": "Vlog与日常生活", 
        "category3": ["日常记录", "旅行探索"],
        "weight": {
            "生活方式": 80,
            "Vlog与日常生活": 75,
            "日常记录": 70,
            "旅行探索": 68
        }
    }],
    "tags": [{
        "tag": "猫咪",
        "scores": 100
    }]
}
```

## ⚙️ 配置选项

### 命令行参数

#### 分类参数
- `--method`：分类方法（`one_step` | `two_step`）
- `--model-id`：Bedrock 模型 ID（默认：`amazon.nova-lite-v1:0`）
- `--region`：AWS 区域（默认：`us-east-1`）
- `--categories-path`：分类定义文件（默认：`category.json`）
- `--output-csv`：输出文件路径（未指定时自动生成）

#### 提示词配置
- `--prompt`：一步分类提示词文件（默认：`prompt/one_step_prompt.md`）
- `--first-prompt`：两步分类第一步提示词（默认：`prompt/two_step1_prompt.md`）
- `--second-prompt`：两步分类第二步提示词（默认：`prompt/two_stop2_prompt.md`）

#### 处理选项
- `--max-duration`：转录最大视频时长（默认：30秒）
- `--input-csv`：输入 CSV 文件路径
- `--output-dir`：对比结果输出目录

## 🔧 高级配置

### 模型选择指南

| 模型 | 准确率 | 速度 | 成本 | 使用场景 |
|------|--------|------|------|----------|
| Nova Lite | ~50% | 快 | 低 | 大批量、成本敏感 |
| Nova Pro | ~90% | 中等 | 较高 | 高准确率要求 |

### 分类方法对比

| 方法 | API调用次数 | 准确率 | 处理时间 | Token使用 |
|------|-------------|--------|----------|-----------|
| 一步分类 | 1 | 较低 | 更快 | 更少 |
| 两步分类 | 2 | 较高 | 较慢 | 更多 |

### 性能优化

#### 速率限制
```python
# 内置速率限制（调用间隔1秒）
time.sleep(1.0)  # 可在 common.py 中配置
```

#### 批处理
```python
# 批量处理视频以管理成本
BATCH_SIZE = 10  # 可配置批次大小
```

#### 错误处理
- 临时故障自动重试（503、424错误）
- 使用 Nova Lite 修复格式错误的 JSON 响应
- 全面的日志记录用于调试

## 🐳 Docker 支持

### 构建和运行
```bash
# 构建 Docker 镜像
docker build -t video-classifier .

# 运行容器
docker run -e AWS_ACCESS_KEY_ID=your_key \
           -e AWS_SECRET_ACCESS_KEY=your_secret \
           -v $(pwd)/data:/app/data \
           video-classifier process --method one_step
```

## 📈 监控和分析

### Token 使用追踪
所有操作都会追踪输入/输出 token 以进行成本分析：
```csv
S3 URI,Input Tokens,Output Tokens
"s3://bucket/video.mp4","11646","221"
```

### 性能指标
- 每个视频的处理时间
- 按类别的准确率分数
- 模型对比统计
- 错误率和重试次数

## 🔍 故障排除

### 常见问题

#### 1. AWS 凭证问题
```bash
# 验证凭证
aws sts get-caller-identity

# 检查 Bedrock 访问权限
aws bedrock list-foundation-models --region us-east-1
```

#### 2. FFmpeg 安装问题
```bash
# 验证 FFmpeg
ffmpeg -version

# 测试视频处理
ffmpeg -i input.mp4 -t 30 -c copy output.mp4
```

#### 3. 速率限制问题
- 错误："请求过多"
- 解决方案：在 `common.py` 中增加休眠时间
- 监控 CloudWatch 的 API 限流情况

#### 4. 内存问题
```bash
# 增加 Python 内存限制
export PYTHONHASHSEED=0
ulimit -v 4194304  # 4GB 虚拟内存
```

### 调试模式
```bash
# 启用详细日志
export PYTHONPATH=.
python -m logging.basicConfig level=DEBUG
python video_classify.py classify s3://bucket/video.mp4 --method one_step
```

## 🏛️ 系统架构图

### 处理流水线
```
[S3视频] → [视频裁剪] → [Bedrock分析] → [结果校准] → [CSV输出]
    ↓         ↓            ↓            ↓           ↓
[30秒片段] → [API调用] → [JSON解析] → [Titan嵌入] → [结构化数据]
```

### Lambda 集成架构
![架构图](image.png)

系统支持无服务器部署：
- S3 事件触发
- Lambda 函数处理
- Step Functions 编排
- DynamoDB 结果存储
- SQS 错误处理

## 📚 API 参考

### 核心类

#### VideoClassifier
```python
classifier = VideoClassifier(
    prompt_path="prompt/one_step_prompt.md",
    model_id="amazon.nova-lite-v1:0",
    region="us-east-1",
    output_csv="results.csv"
)
result = classifier.classify_video("s3://bucket/video.mp4")
```

#### TwoStepVideoClassifier
```python
classifier = TwoStepVideoClassifier(
    first_prompt_path="prompt/two_step1_prompt.md",
    second_prompt_path="prompt/two_step2_prompt.md",
    model_id="amazon.nova-pro-v1:0"
)
```

### 实用函数

#### call_bedrock_llm
```python
response, tokens = call_bedrock_llm(
    s3_uri="s3://bucket/video.mp4",
    prompt="对这个视频进行分类",
    system="你是一个视频专家",
    model_id="amazon.nova-lite-v1:0"
)
```

## 🤝 贡献指南

### 开发环境设置
```bash
# 安装开发依赖
pip install -r requirements-dev.txt

# 运行测试
python -m pytest tests/

# 代码格式化
black src/
flake8 src/
```

### 添加新模型
1. 在 `src/common.py` 中更新模型配置
2. 在 `prompt/` 目录中添加模型特定的提示词
3. 更新文档和示例

## 📄 许可证

本项目采用 MIT-0 许可证 - 详见 LICENSE 文件。

MIT-0 是一个等同于公共域的许可证，对重用、修改或分发没有任何限制。

## 🆘 技术支持

如有问题和疑问：
1. 查看故障排除部分
2. 查阅 AWS Bedrock 文档
3. 通过 GitHub 提交问题
4. 联系开发团队

## 🔄 版本历史

- **v1.0.0**：基础分类功能的初始版本
- **v1.1.0**：添加两步分类方法
- **v1.2.0**：集成 Titan Embeddings 结果校准
- **v1.3.0**：添加批处理和评估工具
- **v1.4.0**：Docker 支持和性能优化

## 📊 性能基准

### 处理能力
- **单个视频**：平均处理时间 15-30 秒
- **批量处理**：每小时可处理 100-200 个视频
- **准确率**：Nova Pro 可达 90%+ 准确率

### 成本估算
- **Nova Lite**：每个视频约 $0.01-0.02
- **Nova Pro**：每个视频约 $0.05-0.10
- **存储成本**：S3 存储费用另计

### 扩展性
- 支持并发处理多个视频
- 可通过 Lambda 实现无服务器扩展
- 支持大规模批处理作业

## 🎯 最佳实践

### 提示词优化
1. 使用具体、清晰的分类指令
2. 提供详细的输出格式示例
3. 针对特定领域调整提示词

### 成本优化
1. 根据准确率要求选择合适的模型
2. 使用批处理减少 API 调用开销
3. 监控 token 使用情况

### 质量保证
1. 定期评估分类准确率
2. 使用真实数据集进行验证
3. 持续优化提示词和参数

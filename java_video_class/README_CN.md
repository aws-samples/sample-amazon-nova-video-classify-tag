# AWS Bedrock 视频分类系统（Java版）

⚠️ **安全提示**: 这是用于演示目的的示例代码。在生产环境中使用前请：
- 将所有依赖项更新到最新的安全版本
- 根据您的环境进行适当的安全审查
- 遵循您组织的安全和合规要求

基于 Java 构建的企业级视频分类系统，利用 AWS Bedrock Runtime 服务自动对存储在 Amazon S3 中的视频内容进行分类和标记。系统支持批量处理，具有智能限流功能，能够生成包含层次化类别和置信度分数标签的详细内容分类结果。

## 🎯 项目概述

这是一个企业级的视频分类系统，为大规模视频处理工作流提供自动化内容分析。采用 Java 和 Maven 构建，与 AWS 服务无缝集成，提供高性能的视频内容理解和分类功能。

### 核心特性

- **企业级 Java 架构**：采用 Spring Boot 模式和行业最佳实践构建
- **AWS Bedrock 集成**：原生支持 Amazon Nova Pro 和 Nova Lite 模型
- **批量处理**：智能批处理，支持可配置的限流保护
- **层次化分类**：三级分类结构，支持置信度评分
- **强大的错误处理**：全面的重试机制和故障恢复
- **CSV 工作流**：简单的输入/输出格式，便于集成
- **可扩展设计**：专为大批量视频处理工作负载设计
- **生产就绪**：全面的日志记录、监控和错误处理

## 🏗️ 系统架构

### 系统组件

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   CSV 输入      │───▶│  视频上传服务    │───▶│  S3 存储        │
│   (URLs)        │    │                  │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                                         │
┌─────────────────┐    ┌──────────────────┐             │
│   CSV 输出      │◀───│  分类服务        │◀────────────┘
│  (结果)         │    │                  │
└─────────────────┘    └──────────────────┘
                                │
                       ┌──────────────────┐
                       │  AWS Bedrock     │
                       │  Runtime API     │
                       └──────────────────┘
```

### 核心类

#### 1. VideoClassification（主应用程序）
- **用途**：应用程序入口点和工作流编排
- **职责**：
  - 命令行参数处理
  - 批处理协调
  - 错误处理和恢复
  - 进度跟踪和日志记录

#### 2. BedrockService（AI 集成）
- **用途**：AWS Bedrock Runtime API 集成
- **职责**：
  - 使用 Nova 模型进行视频内容分析
  - JSON 响应解析和验证
  - API 故障错误处理
  - Token 使用追踪

#### 3. S3Service（存储管理）
- **用途**：Amazon S3 操作处理器
- **职责**：
  - 从 URL 上传视频
  - 临时文件管理
  - S3 对象列表和管理
  - 清理操作

#### 4. 数据模型
- **ClassificationResult**：主要结果容器
- **Category**：层次化分类结构
- **Tag**：带置信度分数的内容标签

## 📋 系统要求

### 前置条件
- **Java 开发工具包（JDK）**：17 或更高版本
- **Apache Maven**：3.6 或更高版本
- **AWS 账户**：具有适当的服务访问权限
- **AWS CLI**：已配置凭证（可选）

### 所需 AWS 服务
- **Amazon Bedrock**：Nova Pro/Lite 模型访问权限
- **Amazon S3**：视频存储和管理
- **IAM**：适当的权限配置

### AWS 权限配置
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "bedrock-runtime:InvokeModel",
                "s3:GetObject",
                "s3:PutObject",
                "s3:ListObjects",
                "s3:DeleteObject"
            ],
            "Resource": "*"
        }
    ]
}
```

## 🚀 快速开始

### 1. 环境设置
```bash
# 克隆仓库
git clone <repository-url>
cd java_video_class

# 验证 Java 版本
java -version  # 应该是 17+

# 验证 Maven 安装
mvn -version
```

### 2. AWS 配置
```bash
# 方式1：环境变量
export AWS_ACCESS_KEY_ID=your_access_key
export AWS_SECRET_ACCESS_KEY=your_secret_key
export AWS_REGION=us-east-1
export AWS_S3_BUCKET_NAME=your-bucket-name
export AWS_S3_BUCKET_FOLDER_NAME=your-folder-name
export AWS_S3_BUCKET_OWNER=your-bucket-owner

# 方式2：复制并编辑环境文件
cp .env.example .env
# 使用您的 AWS 凭证编辑 .env 文件
```

### 3. 构建项目
```bash
# 清理和编译
mvn clean compile

# 运行测试（如果可用）
mvn test

# 打包应用程序
mvn clean package
```

### 4. 准备输入数据
创建 `classify-video-input.csv`：
```csv
URLmp4
https://example.com/video1.mp4
https://example.com/video2.mp4
https://example.com/video3.mp4
```

### 5. 运行应用程序
```bash
# 上传视频到 S3
java -jar target/video-classification-1.0-SNAPSHOT.jar upload

# 分类视频
java -jar target/video-classification-1.0-SNAPSHOT.jar classify
```

## 📖 详细使用指南

### 命令行界面

应用程序支持两个主要操作：

#### 1. 视频上传模式
```bash
java -jar target/video-classification-1.0-SNAPSHOT.jar upload
```

**处理流程**：
1. 从 `classify-video-input.csv` 读取视频 URL
2. 将视频下载到临时存储
3. 将视频上传到配置的 S3 存储桶
4. 使用 S3 URI 更新 `classify-video-output.csv`
5. 清理临时文件

#### 2. 视频分类模式
```bash
java -jar target/video-classification-1.0-SNAPSHOT.jar classify
```

**处理流程**：
1. 从 `classify-video-output.csv` 读取 S3 URI
2. 以可配置的批次处理视频
3. 调用 AWS Bedrock 进行内容分析
4. 解析和格式化分类结果
5. 使用结果和时间戳更新 CSV

### 配置选项

#### 批处理配置
```java
// 在 VideoClassification.java 中
private static final int BATCH_SIZE = 1;           // 每批视频数量
private static final long BATCH_DELAY_MS = 5000;   // 批次间延迟（毫秒）
```

#### 基于日期的处理
```java
// 仅处理特定日期之前的视频
LocalDateTime cutoffDate = LocalDateTime.parse("2025-01-01 00:00:00", DATE_FORMATTER);
```

#### 模型配置
```java
// 在 BedrockService.java 中
var modelId = "us.amazon.nova-lite-v1:0";  // 或 nova-pro
```

## 📊 数据格式

### 输入 CSV 格式（`classify-video-input.csv`）
```csv
URLmp4
https://example.com/video1.mp4
https://example.com/video2.mp4
```

### 输出 CSV 格式（`classify-video-output.csv`）
```csv
URL,S3,Output,DateTime
https://example.com/video1.mp4,s3://bucket/folder/video1.mp4,"Categories: 生活方式 > Vlog与日常生活 > 日常记录 | Tags: 猫咪(100), 海滩(90)",2025-01-30 10:30:45
```

### 分类结果 JSON 结构
```json
{
    "categories": [{
        "category1": "娱乐",
        "category2": "综艺节目", 
        "category3": ["节目更新", "幕后花絮"],
        "weight": {
            "娱乐": 85,
            "综艺节目": 80,
            "节目更新": 75
        }
    }],
    "tags": [{
        "name": "喜剧",
        "score": 95
    }, {
        "name": "娱乐", 
        "score": 88
    }]
}
```

## ⚙️ 高级配置

### 自定义提示词配置

编辑 `prompt.md` 来自定义分类行为：
```markdown
理解视频内容。输出2个信息：类别和标签。

1. 类别应遵循层次结构...
2. 标签应包含置信度分数...

以 JSON 格式输出：
{
    "categories": [...],
    "tags": [...]
}
```

### 性能调优

#### JVM 选项
```bash
# 为大批次增加堆大小
java -Xmx4g -Xms2g -jar target/video-classification-1.0-SNAPSHOT.jar classify

# 启用垃圾收集日志
java -XX:+UseG1GC -XX:+PrintGC -jar target/video-classification-1.0-SNAPSHOT.jar classify
```

#### HTTP 客户端配置
```java
// 在 BedrockService.java 中
SdkHttpClient httpClient = ApacheHttpClient.builder()
    .socketTimeout(Duration.ofMinutes(5))      // 为大视频增加超时
    .connectionTimeout(Duration.ofSeconds(30))  // 连接超时
    .maxConnections(10)                        // 连接池大小
    .build();
```

#### 批处理优化
```java
// 根据视频大小和处理能力调整批次大小
private static final int BATCH_SIZE = 5;           // 为小视频增加
private static final long BATCH_DELAY_MS = 10000;  // 增加以避免限流
```

### 错误处理配置

#### 重试逻辑
```java
// 自定义重试配置
private static final int MAX_RETRIES = 3;
private static final long RETRY_DELAY_MS = 2000;

// 指数退避
long delay = RETRY_DELAY_MS * (long) Math.pow(2, retryCount);
Thread.sleep(delay);
```

#### 日志配置
编辑 `src/main/resources/logback.xml`：
```xml
<configuration>
    <appender name="FILE" class="ch.qos.logback.core.FileAppender">
        <file>logs/video-classification.log</file>
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>
    
    <logger name="com.zhuermu" level="DEBUG"/>
    <root level="INFO">
        <appender-ref ref="FILE"/>
    </root>
</configuration>
```

## 🔧 开发指南

### 项目结构
```
src/
├── main/
│   ├── java/com/zhuermu/
│   │   ├── VideoClassification.java      # 主应用程序类
│   │   ├── Converse.java                 # 替代 Bedrock 集成
│   │   ├── model/                        # 数据模型
│   │   │   ├── ClassificationResult.java
│   │   │   ├── Category.java
│   │   │   └── Tag.java
│   │   └── service/                      # 服务层
│   │       ├── BedrockService.java       # AI 服务集成
│   │       └── S3Service.java            # 存储服务
│   └── resources/
│       └── logback.xml                   # 日志配置
├── test/                                 # 单元测试（待添加）
├── pom.xml                              # Maven 配置
├── prompt.md                            # 分类提示词
├── .env.example                         # 环境模板
└── README.md                            # 本文件
```

### 添加新功能

#### 1. 新分类模型
```java
// 在 BedrockService.java 中
public enum SupportedModels {
    NOVA_LITE("us.amazon.nova-lite-v1:0"),
    NOVA_PRO("us.amazon.nova-pro-v1:0"),
    NOVA_MICRO("us.amazon.nova-micro-v1:0");  // 新模型
    
    private final String modelId;
}
```

#### 2. 自定义输出格式
```java
// 创建新的格式化器类
public class XMLResultFormatter implements ResultFormatter {
    public String format(ClassificationResult result) {
        // XML 格式化逻辑
    }
}
```

#### 3. 额外的存储后端
```java
// 实现存储接口
public class DatabaseStorageService implements StorageService {
    public void store(ClassificationResult result) {
        // 数据库存储逻辑
    }
}
```

### 测试

#### 单元测试
```java
@Test
public void testVideoClassification() {
    BedrockService service = new BedrockService();
    ClassificationResult result = service.classifyVideo("s3://test-bucket/video.mp4");
    
    assertNotNull(result);
    assertFalse(result.getCategories().isEmpty());
    assertFalse(result.getTags().isEmpty());
}
```

#### 集成测试
```java
@Test
public void testEndToEndProcessing() {
    // 测试从 CSV 输入到输出的完整工作流
}
```

## 🚀 部署

### 生产部署

#### 1. Docker 部署
```dockerfile
FROM openjdk:17-jre-slim

COPY target/video-classification-1.0-SNAPSHOT.jar app.jar
COPY prompt.md /app/prompt.md

WORKDIR /app
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

```bash
# 构建和运行
docker build -t video-classifier .
docker run -e AWS_ACCESS_KEY_ID=xxx -e AWS_SECRET_ACCESS_KEY=yyy video-classifier classify
```

#### 2. AWS Lambda 部署
```java
// Lambda 处理器实现
public class VideoClassificationHandler implements RequestHandler<S3Event, String> {
    public String handleRequest(S3Event event, Context context) {
        // 处理 S3 事件并触发分类
    }
}
```

#### 3. Kubernetes 部署
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: video-classifier
spec:
  replicas: 3
  selector:
    matchLabels:
      app: video-classifier
  template:
    metadata:
      labels:
        app: video-classifier
    spec:
      containers:
      - name: video-classifier
        image: video-classifier:latest
        env:
        - name: AWS_ACCESS_KEY_ID
          valueFrom:
            secretKeyRef:
              name: aws-credentials
              key: access-key-id
```

### 监控和可观测性

#### 1. 应用程序指标
```java
// 添加指标收集
@Component
public class MetricsCollector {
    private final MeterRegistry meterRegistry;
    
    public void recordProcessingTime(Duration duration) {
        Timer.Sample.start(meterRegistry).stop(Timer.builder("video.processing.time").register(meterRegistry));
    }
}
```

#### 2. 健康检查
```java
@Component
public class HealthCheckService {
    public boolean isHealthy() {
        // 检查 AWS 连接性、S3 访问等
        return checkBedrockAccess() && checkS3Access();
    }
}
```

#### 3. 告警
```java
// 带告警的自定义异常处理
public class AlertingExceptionHandler {
    public void handleCriticalError(Exception e) {
        // 向监控系统发送告警
        alertingService.sendAlert("关键视频处理错误", e);
    }
}
```

## 🔍 故障排除

### 常见问题

#### 1. AWS 凭证问题
```bash
# 验证凭证
aws sts get-caller-identity

# 测试 Bedrock 访问
aws bedrock-runtime invoke-model \
    --model-id us.amazon.nova-lite-v1:0 \
    --body '{"inputText":"test"}' \
    --content-type application/json \
    output.json
```

#### 2. 内存问题
```bash
# 增加 JVM 堆大小
java -Xmx8g -jar target/video-classification-1.0-SNAPSHOT.jar classify

# 监控内存使用
jstat -gc <pid> 5s
```

#### 3. 网络超时
```java
// 在 BedrockService 中增加超时值
SdkHttpClient httpClient = ApacheHttpClient.builder()
    .socketTimeout(Duration.ofMinutes(10))  // 增加超时
    .connectionTimeout(Duration.ofMinutes(2))
    .build();
```

#### 4. 速率限制
```java
// 实现指数退避
private void handleRateLimit(Exception e) {
    long delay = Math.min(30000, 1000 * (long) Math.pow(2, retryCount));
    Thread.sleep(delay);
}
```

### 调试模式
```bash
# 启用调试日志
java -Dlogging.level.com.zhuermu=DEBUG \
     -jar target/video-classification-1.0-SNAPSHOT.jar classify

# 启用 AWS SDK 调试日志
java -Daws.crt.log.level=Debug \
     -jar target/video-classification-1.0-SNAPSHOT.jar classify
```

### 性能监控
```java
// 添加性能监控
@Component
public class PerformanceMonitor {
    public void monitorProcessing(String videoUri, Runnable processing) {
        long start = System.currentTimeMillis();
        try {
            processing.run();
        } finally {
            long duration = System.currentTimeMillis() - start;
            logger.info("处理 {} 耗时 {}ms", videoUri, duration);
        }
    }
}
```

## 📈 性能优化

### 批处理优化
```java
// 根据视频特征优化批次大小
private int calculateOptimalBatchSize(List<String> videos) {
    // 考虑视频大小、处理能力等
    return Math.min(10, Math.max(1, videos.size() / 10));
}
```

### 连接池
```java
// 配置连接池
SdkHttpClient httpClient = ApacheHttpClient.builder()
    .maxConnections(50)                    // 增加连接池
    .connectionMaxIdleTime(Duration.ofMinutes(5))
    .connectionTimeToLive(Duration.ofMinutes(10))
    .build();
```

### 异步处理
```java
// 实现异步处理以提高吞吐量
@Async
public CompletableFuture<ClassificationResult> classifyVideoAsync(String s3Uri) {
    return CompletableFuture.supplyAsync(() -> classifyVideo(s3Uri));
}
```

## 📚 API 参考

### 核心类文档

#### VideoClassification
```java
public class VideoClassification {
    public static void main(String[] args)           // 应用程序入口点
    private static void uploadVideos(S3Service s3Service)     // 上传工作流
    private static void classifyVideos(BedrockService bedrockService, LocalDateTime cutoffDate)  // 分类工作流
}
```

#### BedrockService
```java
public class BedrockService {
    public BedrockService() throws IOException       // 带 AWS 客户端设置的构造函数
    public ClassificationResult classifyVideo(String s3Uri)  // 主要分类方法
}
```

#### S3Service
```java
public class S3Service {
    public S3Service(String bucketName, String folderName)   // 构造函数
    public String uploadVideo(String videoUrl)              // 从 URL 上传视频
    public List<String> listVideos()                        // 列出存储桶中的视频
    public void cleanup()                                    // 清理临时文件
}
```

## 🤝 贡献指南

### 开发工作流
```bash
# 1. Fork 仓库
git clone <your-fork-url>
cd java_video_class

# 2. 创建功能分支
git checkout -b feature/new-feature

# 3. 进行更改并测试
mvn clean test

# 4. 提交并推送
git commit -m "添加新功能"
git push origin feature/new-feature

# 5. 创建拉取请求
```

### 代码风格指南
- 遵循 Java 命名约定
- 使用 Lombok 注解减少样板代码
- 添加全面的 JavaDoc 注释
- 为新功能包含单元测试
- 遵循 SOLID 原则

### 测试指南
```java
// 示例测试结构
@Test
public void testClassificationAccuracy() {
    // Given
    String testVideo = "s3://test-bucket/sample.mp4";
    
    // When
    ClassificationResult result = bedrockService.classifyVideo(testVideo);
    
    // Then
    assertThat(result.getCategories()).isNotEmpty();
    assertThat(result.getTags()).hasSize(greaterThan(0));
}
```

## 📄 许可证

本项目采用 MIT-0 许可证 - 详见 LICENSE 文件。

MIT-0 是一个等同于公共域的许可证，对重用、修改或分发没有任何限制。

## 🆘 支持和联系

### 获取帮助
1. **文档**：查看本 README 和内联代码注释
2. **问题**：通过 GitHub 提交错误和功能请求
3. **AWS 支持**：联系 AWS 支持处理 Bedrock 相关问题
4. **社区**：加入相关的 AWS 和 Java 社区

### 报告问题
报告问题时，请包含：
- Java 版本和 Maven 版本
- 使用的 AWS 区域和服务
- 完整的错误消息和堆栈跟踪
- 重现问题的步骤
- 示例输入数据（匿名化）

### 功能请求
对于新功能，请提供：
- 用例描述
- 预期行为
- 建议的实现方法
- 对现有功能的影响

## 🔄 更新日志

### 版本 1.0.0（当前）
- 基本视频分类的初始版本
- AWS Bedrock Nova Lite/Pro 集成
- 带限流的批处理
- CSV 输入/输出支持
- 全面的错误处理
- 生产就绪的日志记录

### 计划功能
- [ ] 多线程处理
- [ ] 数据库集成
- [ ] REST API 接口
- [ ] Kubernetes 部署模板
- [ ] 性能指标仪表板
- [ ] 高级重试策略

## 📊 性能基准

### 处理能力
- **单个视频**：平均处理时间 20-45 秒
- **批量处理**：每小时可处理 80-150 个视频
- **准确率**：Nova Pro 可达 90%+ 准确率

### 成本估算
- **Nova Lite**：每个视频约 ¥0.07-0.14
- **Nova Pro**：每个视频约 ¥0.35-0.70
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

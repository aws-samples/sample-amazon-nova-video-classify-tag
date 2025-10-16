# AWS Bedrock Video Classification System (Java)

⚠️ **Security Notice**: This is sample code for demonstration purposes. Before using in production:
- Update all dependencies to latest secure versions
- Conduct security review appropriate for your environment  
- Follow your organization's security and compliance requirements

A robust Java-based video classification system that leverages AWS Bedrock Runtime service to automatically categorize and tag video content stored in Amazon S3. The system processes videos in batches with intelligent throttling and generates detailed content classifications including hierarchical categories and tags with confidence scores.

## 🎯 Overview

This enterprise-grade video classification system provides automated content analysis for large-scale video processing workflows. Built with Java and Maven, it integrates seamlessly with AWS services to deliver high-performance video content understanding and categorization.

### Key Features

- **Enterprise Java Architecture**: Built with Spring Boot patterns and industry best practices
- **AWS Bedrock Integration**: Native support for Amazon Nova Pro and Nova Lite models
- **Batch Processing**: Intelligent batch processing with configurable throttling protection
- **Hierarchical Classification**: Three-level category structure with confidence scoring
- **Robust Error Handling**: Comprehensive retry mechanisms and failure recovery
- **CSV-Based Workflow**: Simple input/output format for easy integration
- **Scalable Design**: Designed for high-volume video processing workloads
- **Production Ready**: Comprehensive logging, monitoring, and error handling

## 🏗️ Architecture

### System Components

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   CSV Input     │───▶│  Video Upload    │───▶│  S3 Storage     │
│   (URLs)        │    │  Service         │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                                         │
┌─────────────────┐    ┌──────────────────┐             │
│   CSV Output    │◀───│  Classification  │◀────────────┘
│  (Results)      │    │  Service         │
└─────────────────┘    └──────────────────┘
                                │
                       ┌──────────────────┐
                       │  AWS Bedrock     │
                       │  Runtime API     │
                       └──────────────────┘
```

### Core Classes

#### 1. VideoClassification (Main Application)
- **Purpose**: Application entry point and workflow orchestration
- **Responsibilities**: 
  - Command-line argument processing
  - Batch processing coordination
  - Error handling and recovery
  - Progress tracking and logging

#### 2. BedrockService (AI Integration)
- **Purpose**: AWS Bedrock Runtime API integration
- **Responsibilities**:
  - Video content analysis using Nova models
  - JSON response parsing and validation
  - Error handling for API failures
  - Token usage tracking

#### 3. S3Service (Storage Management)
- **Purpose**: Amazon S3 operations handler
- **Responsibilities**:
  - Video upload from URLs
  - Temporary file management
  - S3 object listing and management
  - Cleanup operations

#### 4. Data Models
- **ClassificationResult**: Main result container
- **Category**: Hierarchical category structure
- **Tag**: Content tags with confidence scores

## 📋 System Requirements

### Prerequisites
- **Java Development Kit (JDK)**: 17 or later
- **Apache Maven**: 3.6 or later
- **AWS Account**: With appropriate service access
- **AWS CLI**: Configured with credentials (optional)

### Required AWS Services
- **Amazon Bedrock**: Nova Pro/Lite model access
- **Amazon S3**: Video storage and management
- **IAM**: Appropriate permissions configuration

### AWS Permissions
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

## 🚀 Quick Start

### 1. Environment Setup
```bash
# Clone repository
git clone <repository-url>
cd java_video_class

# Verify Java version
java -version  # Should be 17+

# Verify Maven installation
mvn -version
```

### 2. AWS Configuration
```bash
# Option 1: Environment variables
export AWS_ACCESS_KEY_ID=your_access_key
export AWS_SECRET_ACCESS_KEY=your_secret_key
export AWS_REGION=us-east-1
export AWS_S3_BUCKET_NAME=your-bucket-name
export AWS_S3_BUCKET_FOLDER_NAME=your-folder-name
export AWS_S3_BUCKET_OWNER=your-bucket-owner

# Option 2: Copy and edit environment file
cp .env.example .env
# Edit .env with your AWS credentials
```

### 3. Build Project
```bash
# Clean and compile
mvn clean compile

# Run tests (if available)
mvn test

# Package application
mvn clean package
```

### 4. Prepare Input Data
Create `classify-video-input.csv`:
```csv
URLmp4
https://example.com/video1.mp4
https://example.com/video2.mp4
https://example.com/video3.mp4
```

### 5. Run Application
```bash
# Upload videos to S3
java -jar target/video-classification-1.0-SNAPSHOT.jar upload

# Classify videos
java -jar target/video-classification-1.0-SNAPSHOT.jar classify
```

## 📖 Detailed Usage Guide

### Command Line Interface

The application supports two main operations:

#### 1. Video Upload Mode
```bash
java -jar target/video-classification-1.0-SNAPSHOT.jar upload
```

**Process**:
1. Reads video URLs from `classify-video-input.csv`
2. Downloads videos to temporary storage
3. Uploads videos to configured S3 bucket
4. Updates `classify-video-output.csv` with S3 URIs
5. Cleans up temporary files

#### 2. Video Classification Mode
```bash
java -jar target/video-classification-1.0-SNAPSHOT.jar classify
```

**Process**:
1. Reads S3 URIs from `classify-video-output.csv`
2. Processes videos in configurable batches
3. Calls AWS Bedrock for content analysis
4. Parses and formats classification results
5. Updates CSV with results and timestamps

### Configuration Options

#### Batch Processing Configuration
```java
// In VideoClassification.java
private static final int BATCH_SIZE = 1;           // Videos per batch
private static final long BATCH_DELAY_MS = 5000;   // Delay between batches (ms)
```

#### Date-Based Processing
```java
// Process only videos before specific date
LocalDateTime cutoffDate = LocalDateTime.parse("2025-01-01 00:00:00", DATE_FORMATTER);
```

#### Model Configuration
```java
// In BedrockService.java
var modelId = "us.amazon.nova-lite-v1:0";  // or nova-pro
```

## 📊 Data Formats

### Input CSV Format (`classify-video-input.csv`)
```csv
URLmp4
https://example.com/video1.mp4
https://example.com/video2.mp4
```

### Output CSV Format (`classify-video-output.csv`)
```csv
URL,S3,Output,DateTime
https://example.com/video1.mp4,s3://bucket/folder/video1.mp4,"Categories: Lifestyle > Vlog & Daily Life > Daily Journals | Tags: cat(100), beach(90)",2025-01-30 10:30:45
```

### Classification Result JSON Structure
```json
{
    "categories": [{
        "category1": "Entertainment",
        "category2": "Variety Shows", 
        "category3": ["Show Updates", "Behind-the-Scenes Highlights"],
        "weight": {
            "Entertainment": 85,
            "Variety Shows": 80,
            "Show Updates": 75
        }
    }],
    "tags": [{
        "name": "comedy",
        "score": 95
    }, {
        "name": "entertainment", 
        "score": 88
    }]
}
```

## ⚙️ Advanced Configuration

### Custom Prompt Configuration

Edit `prompt.md` to customize classification behavior:
```markdown
Understand the video content. Output 2 pieces of information: categories and tags.

1. Categories should follow hierarchical structure...
2. Tags should include confidence scores...

Output in JSON format:
{
    "categories": [...],
    "tags": [...]
}
```

### Performance Tuning

#### JVM Options
```bash
# Increase heap size for large batches
java -Xmx4g -Xms2g -jar target/video-classification-1.0-SNAPSHOT.jar classify

# Enable garbage collection logging
java -XX:+UseG1GC -XX:+PrintGC -jar target/video-classification-1.0-SNAPSHOT.jar classify
```

#### HTTP Client Configuration
```java
// In BedrockService.java
SdkHttpClient httpClient = ApacheHttpClient.builder()
    .socketTimeout(Duration.ofMinutes(5))      // Increase for large videos
    .connectionTimeout(Duration.ofSeconds(30))  // Connection timeout
    .maxConnections(10)                        // Connection pool size
    .build();
```

#### Batch Processing Optimization
```java
// Adjust batch size based on video size and processing capacity
private static final int BATCH_SIZE = 5;           // Increase for smaller videos
private static final long BATCH_DELAY_MS = 10000;  // Increase to avoid throttling
```

### Error Handling Configuration

#### Retry Logic
```java
// Custom retry configuration
private static final int MAX_RETRIES = 3;
private static final long RETRY_DELAY_MS = 2000;

// Exponential backoff
long delay = RETRY_DELAY_MS * (long) Math.pow(2, retryCount);
Thread.sleep(delay);
```

#### Logging Configuration
Edit `src/main/resources/logback.xml`:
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

## 🔧 Development Guide

### Project Structure
```
src/
├── main/
│   ├── java/com/zhuermu/
│   │   ├── VideoClassification.java      # Main application class
│   │   ├── Converse.java                 # Alternative Bedrock integration
│   │   ├── model/                        # Data models
│   │   │   ├── ClassificationResult.java
│   │   │   ├── Category.java
│   │   │   └── Tag.java
│   │   └── service/                      # Service layer
│   │       ├── BedrockService.java       # AI service integration
│   │       └── S3Service.java            # Storage service
│   └── resources/
│       └── logback.xml                   # Logging configuration
├── test/                                 # Unit tests (to be added)
├── pom.xml                              # Maven configuration
├── prompt.md                            # Classification prompt
├── .env.example                         # Environment template
└── README.md                            # This file
```

### Adding New Features

#### 1. New Classification Models
```java
// In BedrockService.java
public enum SupportedModels {
    NOVA_LITE("us.amazon.nova-lite-v1:0"),
    NOVA_PRO("us.amazon.nova-pro-v1:0"),
    NOVA_MICRO("us.amazon.nova-micro-v1:0");  // New model
    
    private final String modelId;
}
```

#### 2. Custom Output Formats
```java
// Create new formatter class
public class XMLResultFormatter implements ResultFormatter {
    public String format(ClassificationResult result) {
        // XML formatting logic
    }
}
```

#### 3. Additional Storage Backends
```java
// Implement storage interface
public class DatabaseStorageService implements StorageService {
    public void store(ClassificationResult result) {
        // Database storage logic
    }
}
```

### Testing

#### Unit Tests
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

#### Integration Tests
```java
@Test
public void testEndToEndProcessing() {
    // Test complete workflow from CSV input to output
}
```

## 🚀 Deployment

### Production Deployment

#### 1. Docker Deployment
```dockerfile
FROM openjdk:17-jre-slim

COPY target/video-classification-1.0-SNAPSHOT.jar app.jar
COPY prompt.md /app/prompt.md

WORKDIR /app
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

```bash
# Build and run
docker build -t video-classifier .
docker run -e AWS_ACCESS_KEY_ID=xxx -e AWS_SECRET_ACCESS_KEY=yyy video-classifier classify
```

#### 2. AWS Lambda Deployment
```java
// Lambda handler implementation
public class VideoClassificationHandler implements RequestHandler<S3Event, String> {
    public String handleRequest(S3Event event, Context context) {
        // Process S3 event and trigger classification
    }
}
```

#### 3. Kubernetes Deployment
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

### Monitoring and Observability

#### 1. Application Metrics
```java
// Add metrics collection
@Component
public class MetricsCollector {
    private final MeterRegistry meterRegistry;
    
    public void recordProcessingTime(Duration duration) {
        Timer.Sample.start(meterRegistry).stop(Timer.builder("video.processing.time").register(meterRegistry));
    }
}
```

#### 2. Health Checks
```java
@Component
public class HealthCheckService {
    public boolean isHealthy() {
        // Check AWS connectivity, S3 access, etc.
        return checkBedrockAccess() && checkS3Access();
    }
}
```

#### 3. Alerting
```java
// Custom exception handling with alerts
public class AlertingExceptionHandler {
    public void handleCriticalError(Exception e) {
        // Send alert to monitoring system
        alertingService.sendAlert("Critical video processing error", e);
    }
}
```

## 🔍 Troubleshooting

### Common Issues

#### 1. AWS Credentials Issues
```bash
# Verify credentials
aws sts get-caller-identity

# Test Bedrock access
aws bedrock-runtime invoke-model \
    --model-id us.amazon.nova-lite-v1:0 \
    --body '{"inputText":"test"}' \
    --content-type application/json \
    output.json
```

#### 2. Memory Issues
```bash
# Increase JVM heap size
java -Xmx8g -jar target/video-classification-1.0-SNAPSHOT.jar classify

# Monitor memory usage
jstat -gc <pid> 5s
```

#### 3. Network Timeouts
```java
// Increase timeout values in BedrockService
SdkHttpClient httpClient = ApacheHttpClient.builder()
    .socketTimeout(Duration.ofMinutes(10))  // Increase timeout
    .connectionTimeout(Duration.ofMinutes(2))
    .build();
```

#### 4. Rate Limiting
```java
// Implement exponential backoff
private void handleRateLimit(Exception e) {
    long delay = Math.min(30000, 1000 * (long) Math.pow(2, retryCount));
    Thread.sleep(delay);
}
```

### Debug Mode
```bash
# Enable debug logging
java -Dlogging.level.com.zhuermu=DEBUG \
     -jar target/video-classification-1.0-SNAPSHOT.jar classify

# Enable AWS SDK debug logging
java -Daws.crt.log.level=Debug \
     -jar target/video-classification-1.0-SNAPSHOT.jar classify
```

### Performance Monitoring
```java
// Add performance monitoring
@Component
public class PerformanceMonitor {
    public void monitorProcessing(String videoUri, Runnable processing) {
        long start = System.currentTimeMillis();
        try {
            processing.run();
        } finally {
            long duration = System.currentTimeMillis() - start;
            logger.info("Processed {} in {}ms", videoUri, duration);
        }
    }
}
```

## 📈 Performance Optimization

### Batch Processing Optimization
```java
// Optimize batch size based on video characteristics
private int calculateOptimalBatchSize(List<String> videos) {
    // Consider video sizes, processing capacity, etc.
    return Math.min(10, Math.max(1, videos.size() / 10));
}
```

### Connection Pooling
```java
// Configure connection pooling
SdkHttpClient httpClient = ApacheHttpClient.builder()
    .maxConnections(50)                    // Increase connection pool
    .connectionMaxIdleTime(Duration.ofMinutes(5))
    .connectionTimeToLive(Duration.ofMinutes(10))
    .build();
```

### Async Processing
```java
// Implement async processing for better throughput
@Async
public CompletableFuture<ClassificationResult> classifyVideoAsync(String s3Uri) {
    return CompletableFuture.supplyAsync(() -> classifyVideo(s3Uri));
}
```

## 📚 API Reference

### Core Classes Documentation

#### VideoClassification
```java
public class VideoClassification {
    public static void main(String[] args)           // Application entry point
    private static void uploadVideos(S3Service s3Service)     // Upload workflow
    private static void classifyVideos(BedrockService bedrockService, LocalDateTime cutoffDate)  // Classification workflow
}
```

#### BedrockService
```java
public class BedrockService {
    public BedrockService() throws IOException       // Constructor with AWS client setup
    public ClassificationResult classifyVideo(String s3Uri)  // Main classification method
}
```

#### S3Service
```java
public class S3Service {
    public S3Service(String bucketName, String folderName)   // Constructor
    public String uploadVideo(String videoUrl)              // Upload video from URL
    public List<String> listVideos()                        // List videos in bucket
    public void cleanup()                                    // Cleanup temporary files
}
```

## 🤝 Contributing

### Development Workflow
```bash
# 1. Fork repository
git clone <your-fork-url>
cd java_video_class

# 2. Create feature branch
git checkout -b feature/new-feature

# 3. Make changes and test
mvn clean test

# 4. Commit and push
git commit -m "Add new feature"
git push origin feature/new-feature

# 5. Create pull request
```

### Code Style Guidelines
- Follow Java naming conventions
- Use Lombok annotations for boilerplate code
- Add comprehensive JavaDoc comments
- Include unit tests for new features
- Follow SOLID principles

### Testing Guidelines
```java
// Example test structure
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

## 📄 License

This project is licensed under the MIT-0 License - see the LICENSE file for details.

MIT-0 is a public domain equivalent license that places no restrictions on reuse, modification, or distribution.

## 🆘 Support and Contact

### Getting Help
1. **Documentation**: Check this README and inline code comments
2. **Issues**: Submit GitHub issues for bugs and feature requests
3. **AWS Support**: Contact AWS support for Bedrock-related issues
4. **Community**: Join relevant AWS and Java communities

### Reporting Issues
When reporting issues, please include:
- Java version and Maven version
- AWS region and services used
- Complete error messages and stack traces
- Steps to reproduce the issue
- Sample input data (anonymized)

### Feature Requests
For new features, please provide:
- Use case description
- Expected behavior
- Proposed implementation approach
- Impact on existing functionality

## 🔄 Changelog

### Version 1.0.0 (Current)
- Initial release with basic video classification
- AWS Bedrock Nova Lite/Pro integration
- Batch processing with throttling
- CSV input/output support
- Comprehensive error handling
- Production-ready logging

### Planned Features
- [ ] Multi-threaded processing
- [ ] Database integration
- [ ] REST API interface
- [ ] Kubernetes deployment templates
- [ ] Performance metrics dashboard
- [ ] Advanced retry strategies

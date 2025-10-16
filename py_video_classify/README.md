# AWS Bedrock Video Classification System

⚠️ **Security Notice**: This is sample code for demonstration purposes. Before using in production:
- Update all dependencies to latest secure versions
- Conduct security review appropriate for your environment  
- Follow your organization's security and compliance requirements

An advanced video classification tool built with AWS Boto3 SDK that leverages Amazon Bedrock's Nova multimodal models for intelligent video content analysis and categorization.

## 🎯 Overview

This comprehensive video classification system provides automated content analysis for video files stored in Amazon S3. It utilizes AWS Bedrock's Nova Pro and Nova Lite models to classify videos into hierarchical categories and generate relevant tags with confidence scores.

### Key Features

- **Multimodal AI Analysis**: Direct video processing using Amazon Bedrock Nova models without preprocessing
- **Hierarchical Classification**: Three-level category structure with confidence scoring
- **Dual Classification Methods**: One-step and two-step classification approaches
- **Result Calibration**: Enhanced accuracy using Amazon Titan Embeddings for semantic similarity
- **Batch Processing**: Efficient processing of large video datasets
- **Performance Evaluation**: Built-in accuracy assessment and model comparison tools
- **Flexible Architecture**: Modular design supporting various deployment scenarios

## 🏗️ Architecture

The system consists of four main modules:

### 1. Common Module (`src/common.py`)
Core utilities and shared functionality:
- **LLM Integration**: Bedrock API calls with video input support
- **Video-to-Text**: Audio transcription using Amazon Transcribe (30-second clips)
- **Result Calibration**: Semantic similarity matching using Titan Embeddings
- **JSON Parsing**: Robust JSON extraction with automatic error correction

### 2. Video Classification Module (`src/video_classifier.py`)
Primary classification engine:
- **One-Step Classification**: Single API call for direct categorization
- **Two-Step Classification**: Content understanding followed by classification
- **Result Processing**: JSON parsing, validation, and calibration
- **Token Tracking**: Cost monitoring and usage analytics
- **CSV Output**: Structured result storage

### 3. Video Evaluation Module (`src/video_evaluator.py`)
Performance assessment tools:
- **Accuracy Calculation**: Precision metrics for categories and tags
- **Ground Truth Comparison**: Validation against reference datasets
- **Performance Metrics**: Detailed accuracy reporting

### 4. Comparison Testing Module (`src/comparison_tester.py`)
Model and method benchmarking:
- **Multi-Model Testing**: Nova Pro vs Nova Lite comparison
- **Method Comparison**: One-step vs two-step analysis
- **Performance Benchmarking**: Speed and accuracy metrics
- **Cost Analysis**: Token usage and processing time tracking

## 📋 System Requirements

### Prerequisites
- Python 3.8 or higher
- AWS Account with appropriate permissions
- FFmpeg (for video processing)
- AWS CLI configured with credentials

### Required AWS Services
- Amazon Bedrock (Nova Pro/Lite models)
- Amazon S3 (video storage)
- Amazon Transcribe (audio processing)
- Amazon Titan Embeddings (result calibration)

### AWS Permissions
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

## 🚀 Installation

### 1. Clone Repository
```bash
git clone <repository-url>
cd py_video_classify
```

### 2. Install FFmpeg
```bash
# macOS
brew install ffmpeg

# Ubuntu/Debian
sudo apt-get install ffmpeg

# CentOS/RHEL
sudo yum install ffmpeg  # CentOS 7
sudo dnf install ffmpeg  # CentOS 8/Amazon Linux 2023
```

### 3. Install Python Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure AWS Credentials
```bash
aws configure
# or set environment variables
export AWS_ACCESS_KEY_ID=your_access_key
export AWS_SECRET_ACCESS_KEY=your_secret_key
export AWS_DEFAULT_REGION=us-east-1
```

## 📖 Usage Guide

### Command Line Interface

The system provides a comprehensive CLI through `video_classify.py`:

```bash
python video_classify.py <command> [options]
```

### Available Commands

#### 1. Single Video Classification
```bash
# One-step classification
python video_classify.py classify s3://bucket-name/video.mp4 \
    --method one_step \
    --model-id amazon.nova-lite-v1:0

# Two-step classification
python video_classify.py classify s3://bucket-name/video.mp4 \
    --method two_step \
    --model-id amazon.nova-pro-v1:0
```

#### 2. Batch Video Processing
```bash
# Process all videos in classification_data.csv
python video_classify.py process \
    --method one_step \
    --model-id amazon.nova-pro-v1:0 \
    --input-csv data/classification_data.csv
```

#### 3. Video Transcription
```bash
python video_classify.py transcribe s3://bucket-name/video.mp4 \
    --max-duration 30 \
    --output-file transcript.txt
```

#### 4. Performance Evaluation
```bash
python video_classify.py evaluate \
    classification_results.csv \
    ground_truth.csv \
    --output-csv evaluation_results.csv
```

#### 5. Model Comparison
```bash
python video_classify.py compare \
    videos.csv \
    ground_truth.csv \
    --model-ids amazon.nova-lite-v1:0,amazon.nova-pro-v1:0 \
    --methods one_step,two_step \
    --output-dir comparison_results
```

### Utility Scripts

#### Video Preprocessing
```bash
# Trim videos to 30 seconds and upload to S3
python trim_videos.py \
    --input data/video-input.csv \
    --output data/video-output.csv
```

#### Result Reordering
```bash
# Reorder classification results based on input order
python reorder_results.py
```

## 📊 Data Formats

### Input CSV Format
```csv
S3 URI,category,tags,result
"s3://bucket/video.mp4","","","",
```

### Output CSV Format
```csv
S3 URI,category,tags,result,new_category,new_tags,Input_Tokens,Output_Tokens
"s3://bucket/video.mp4","","","","[{\"category1\":\"Lifestyle\",...}]","[{\"tag\":\"cat\",\"scores\":90}]","11646","221"
```

### Classification Result Structure
```json
{
    "categories": [{
        "category1": "Lifestyle",
        "category2": "Vlog & Daily Life", 
        "category3": ["Daily Journals", "Travel & Exploration"],
        "weight": {
            "Lifestyle": 80,
            "Vlog & Daily Life": 75,
            "Daily Journals": 70,
            "Travel & Exploration": 68
        }
    }],
    "tags": [{
        "tag": "cat",
        "scores": 100
    }]
}
```

## ⚙️ Configuration Options

### Command Line Parameters

#### Classification Parameters
- `--method`: Classification method (`one_step` | `two_step`)
- `--model-id`: Bedrock model ID (default: `amazon.nova-lite-v1:0`)
- `--region`: AWS region (default: `us-east-1`)
- `--categories-path`: Category definitions file (default: `category.json`)
- `--output-csv`: Output file path (auto-generated if not specified)

#### Prompt Configuration
- `--prompt`: One-step prompt file (default: `prompt/one_step_prompt.md`)
- `--first-prompt`: Two-step first prompt (default: `prompt/two_step1_prompt.md`)
- `--second-prompt`: Two-step second prompt (default: `prompt/two_stop2_prompt.md`)

#### Processing Options
- `--max-duration`: Maximum video duration for transcription (default: 30s)
- `--input-csv`: Input CSV file path
- `--output-dir`: Output directory for comparison results

## 🔧 Advanced Configuration

### Model Selection Guidelines

| Model | Accuracy | Speed | Cost | Use Case |
|-------|----------|-------|------|----------|
| Nova Lite | ~50% | Fast | Low | High-volume, cost-sensitive |
| Nova Pro | ~90% | Moderate | Higher | High-accuracy requirements |

### Classification Method Comparison

| Method | API Calls | Accuracy | Processing Time | Token Usage |
|--------|-----------|----------|-----------------|-------------|
| One-Step | 1 | Lower | Faster | Less |
| Two-Step | 2 | Higher | Slower | More |

### Performance Optimization

#### Rate Limiting
```python
# Built-in rate limiting (1 second between calls)
time.sleep(1.0)  # Configurable in common.py
```

#### Batch Processing
```python
# Process videos in batches to manage costs
BATCH_SIZE = 10  # Configurable batch size
```

#### Error Handling
- Automatic retry for transient failures (503, 424 errors)
- JSON repair using Nova Lite for malformed responses
- Comprehensive logging for debugging

## 🐳 Docker Support

### Build and Run
```bash
# Build Docker image
docker build -t video-classifier .

# Run container
docker run -e AWS_ACCESS_KEY_ID=your_key \
           -e AWS_SECRET_ACCESS_KEY=your_secret \
           -v $(pwd)/data:/app/data \
           video-classifier process --method one_step
```

## 📈 Monitoring and Analytics

### Token Usage Tracking
All operations track input/output tokens for cost analysis:
```csv
S3 URI,Input Tokens,Output Tokens
"s3://bucket/video.mp4","11646","221"
```

### Performance Metrics
- Processing time per video
- Accuracy scores by category
- Model comparison statistics
- Error rates and retry counts

## 🔍 Troubleshooting

### Common Issues

#### 1. AWS Credentials
```bash
# Verify credentials
aws sts get-caller-identity

# Check Bedrock access
aws bedrock list-foundation-models --region us-east-1
```

#### 2. FFmpeg Installation
```bash
# Verify FFmpeg
ffmpeg -version

# Test video processing
ffmpeg -i input.mp4 -t 30 -c copy output.mp4
```

#### 3. Rate Limiting
- Error: "Too many requests"
- Solution: Increase sleep time in `common.py`
- Monitor CloudWatch for API throttling

#### 4. Memory Issues
```bash
# Increase Python memory limit
export PYTHONHASHSEED=0
ulimit -v 4194304  # 4GB virtual memory
```

### Debug Mode
```bash
# Enable detailed logging
export PYTHONPATH=.
python -m logging.basicConfig level=DEBUG
python video_classify.py classify s3://bucket/video.mp4 --method one_step
```

## 🏛️ System Architecture Diagrams

### Processing Pipeline
```
[S3 Video] → [Video Trimming] → [Bedrock Analysis] → [Result Calibration] → [CSV Output]
     ↓              ↓                    ↓                    ↓                ↓
[30s Clips] → [API Calls] → [JSON Parsing] → [Titan Embeddings] → [Structured Data]
```

### Lambda Integration Architecture
![Architecture Diagram](image.png)

The system supports serverless deployment with:
- S3 event triggers
- Lambda function processing
- Step Functions orchestration
- DynamoDB result storage
- SQS for error handling

## 📚 API Reference

### Core Classes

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

### Utility Functions

#### call_bedrock_llm
```python
response, tokens = call_bedrock_llm(
    s3_uri="s3://bucket/video.mp4",
    prompt="Classify this video",
    system="You are a video expert",
    model_id="amazon.nova-lite-v1:0"
)
```

## 🤝 Contributing

### Development Setup
```bash
# Install development dependencies
pip install -r requirements-dev.txt

# Run tests
python -m pytest tests/

# Code formatting
black src/
flake8 src/
```

### Adding New Models
1. Update model configurations in `src/common.py`
2. Add model-specific prompts in `prompt/` directory
3. Update documentation and examples

## 📄 License

This project is licensed under the MIT-0 License - see the LICENSE file for details.

MIT-0 is a public domain equivalent license that places no restrictions on reuse, modification, or distribution.

## 🆘 Support

For issues and questions:
1. Check the troubleshooting section
2. Review AWS Bedrock documentation
3. Submit issues via GitHub
4. Contact the development team

## 🔄 Version History

- **v1.0.0**: Initial release with basic classification
- **v1.1.0**: Added two-step classification method
- **v1.2.0**: Integrated result calibration with Titan Embeddings
- **v1.3.0**: Added batch processing and evaluation tools
- **v1.4.0**: Docker support and performance optimizations

# AWS Bedrock Video Classification Sample Projects

⚠️ **Security Notice**: This is sample code for demonstration purposes. Before using in production:
- Update all dependencies to latest secure versions
- Conduct security review appropriate for your environment
- Follow your organization's security and compliance requirements

This repository contains sample implementations for video classification using AWS Bedrock's Nova multimodal models. The project demonstrates how to build scalable video content analysis systems using different programming languages and architectural approaches.

## 🎯 Overview

This repository provides two complete implementations of video classification systems:

- **Python Implementation** (`py_video_classify/`) - A comprehensive Python-based solution with advanced features
- **Java Implementation** (`java_video_class/`) - An enterprise-grade Java solution for production environments

Both implementations leverage AWS Bedrock's Nova Pro and Nova Lite models to automatically categorize video content into hierarchical categories and generate relevant tags with confidence scores.

## 📁 Repository Structure

```
sample-for-nova-video-classify-tag/
├── py_video_classify/          # Python implementation
│   ├── README.md              # English documentation
│   ├── README_CN.md           # Chinese documentation
│   ├── LICENSE                # MIT-0 License
│   ├── src/                   # Source code
│   ├── prompt/                # Classification prompts
│   ├── data/                  # Sample data and results
│   └── ...
├── java_video_class/          # Java implementation
│   ├── README.md              # English documentation
│   ├── README_CN.md           # Chinese documentation
│   ├── LICENSE                # MIT-0 License
│   ├── src/                   # Source code
│   ├── pom.xml                # Maven configuration
│   └── ...
└── LICENSE                    # Project-wide MIT-0 License
```

## 🚀 Quick Start

### Python Implementation
```bash
cd py_video_classify
pip install -r requirements.txt
python video_classify.py classify s3://your-bucket/video.mp4 --method one_step
```

### Java Implementation
```bash
cd java_video_class
mvn clean package
java -jar target/video-classification-1.0-SNAPSHOT.jar classify
```

## 🔧 Key Features

### Common Features
- **AWS Bedrock Integration**: Native support for Nova Pro and Nova Lite models
- **Hierarchical Classification**: Three-level category structure with confidence scoring
- **Batch Processing**: Efficient processing of large video datasets
- **CSV Workflow**: Simple input/output format for easy integration
- **Error Handling**: Comprehensive retry mechanisms and failure recovery

### Python-Specific Features
- **Dual Classification Methods**: One-step and two-step classification approaches
- **Result Calibration**: Enhanced accuracy using Amazon Titan Embeddings
- **Performance Evaluation**: Built-in accuracy assessment and model comparison tools
- **Docker Support**: Containerized deployment options
- **Lambda Integration**: Serverless architecture support

### Java-Specific Features
- **Enterprise Architecture**: Built with Spring Boot patterns and best practices
- **Production Ready**: Comprehensive logging, monitoring, and deployment options
- **JVM Optimization**: Performance tuning for high-volume processing
- **Multiple Deployment Options**: Docker, Kubernetes, and Lambda support

## 📊 Performance Comparison

| Feature | Python Implementation | Java Implementation |
|---------|----------------------|---------------------|
| **Processing Speed** | 15-30s per video | 20-45s per video |
| **Memory Usage** | Lower | Higher (JVM overhead) |
| **Scalability** | Good (Lambda/Docker) | Excellent (Enterprise) |
| **Development Speed** | Faster prototyping | Robust enterprise development |
| **Deployment Options** | Docker, Lambda | Docker, K8s, Lambda, Enterprise |

## 🎯 Use Cases

### Python Implementation Best For:
- **Rapid Prototyping**: Quick development and testing of video classification workflows
- **Research Projects**: Academic research and experimentation with different models
- **Serverless Deployments**: Lambda-based processing for cost-effective scaling
- **Data Science Workflows**: Integration with Jupyter notebooks and data analysis tools

### Java Implementation Best For:
- **Enterprise Applications**: Large-scale production systems with high reliability requirements
- **Microservices Architecture**: Integration with existing Java-based enterprise systems
- **High-Volume Processing**: Batch processing of thousands of videos with optimal performance
- **Compliance Requirements**: Enterprise-grade logging, monitoring, and audit trails

## 🛠️ Prerequisites

### Common Requirements
- AWS Account with Bedrock access
- Amazon S3 bucket for video storage
- Appropriate IAM permissions

### Python-Specific
- Python 3.10+
- FFmpeg for video processing
- pip package manager

### Java-Specific
- Java 17+
- Apache Maven 3.6+
- Enterprise Java development environment

## 📚 Documentation

Each implementation includes comprehensive documentation:

- **English Documentation**: Complete technical documentation in English
- **Chinese Documentation**: Full Chinese translation for Chinese-speaking developers
- **API Reference**: Detailed API documentation and code examples
- **Deployment Guides**: Step-by-step deployment instructions for various environments

## 🤝 Contributing

We welcome contributions to both implementations! Please see the individual project README files for specific contribution guidelines.

### Development Workflow
1. Fork the repository
2. Choose the implementation you want to contribute to
3. Create a feature branch
4. Make your changes with appropriate tests
5. Submit a pull request

## 📄 License

This project is licensed under the MIT-0 License - see the [LICENSE](LICENSE) file for details.

MIT-0 is a public domain equivalent license that places no restrictions on reuse, modification, or distribution. You are free to use this code in any way you see fit, including commercial applications, without any attribution requirements.

## 🆘 Support

For support and questions:

1. **Documentation**: Check the README files in each implementation directory
2. **Issues**: Submit GitHub issues for bugs and feature requests
3. **AWS Support**: Contact AWS support for Bedrock-related questions
4. **Community**: Join AWS developer communities for broader discussions

## 🔗 Related Resources

- [AWS Bedrock Documentation](https://docs.aws.amazon.com/bedrock/)
- [Amazon Nova Models](https://aws.amazon.com/bedrock/nova/)
- [AWS SDK Documentation](https://aws.amazon.com/tools/)
- [Video Processing Best Practices](https://aws.amazon.com/media/)

## 🏷️ Tags

`aws` `bedrock` `nova` `video-classification` `machine-learning` `ai` `python` `java` `s3` `serverless` `enterprise` `open-source` `mit-0`

### **Index**
1. **Overview of Deployment**
2. **Integration with Larger Systems**
3. **Support for Multiple Stages**
4. **Technical Details**
5. **Conclusion**

---

### **1. Overview of Deployment**

This project is built using **AWS Cloud Development Kit (CDK)** with **TypeScript** as the primary language. It leverages AWS services like **Lambda**, **DynamoDB**, **S3**, **Step Functions**, and **IAM** to create a scalable and serverless architecture for a **text-to-speech workflow**. The deployment environment is highly modular and designed to support multiple stages of deployment.

---

### **2. Integration with Larger Systems** 🌐

The application is designed to integrate seamlessly into a larger system. Below are the key points:

| **Aspect**                | **Details**                                                                                 |
|---------------------------|---------------------------------------------------------------------------------------------|
| **Workflow Integration**  | The application uses **AWS Step Functions** to orchestrate workflows like Polly-based text-to-speech processing. |
| **Event-Driven Design**   | DynamoDB streams trigger Lambda functions, enabling real-time processing of content updates. |
| **Data Handling**         | DynamoDB tables (`Tasks` and `Content`) are used for storing and managing task-related data. |
| **Third-Party APIs**      | The application fetches content from external sources (e.g., CNN) for processing.           |

The system operates as a **modular component**, making it suitable for integration into larger ecosystems, such as content management systems or media platforms.

---

### **3. Support for Multiple Stages** 🚀

The project supports **multiple stages** of deployment (e.g., Development, Staging, Production). This is evident from the configuration options and deployment scripts:

| **Stage**       | **Details**                                                                                     |
|------------------|-----------------------------------------------------------------------------------------------|
| **Development**  | Local testing and debugging are facilitated using tools like **Jest** for unit testing.       |
| **Staging**      | A staging environment can be configured using AWS CDK by specifying different account/region combinations. |
| **Production**   | The deployment to production ensures high availability and scalability using AWS services.    |

**AWS CDK Configuration:**
The `guggiana.ts` file in the `bin` directory allows for environment-specific configurations. Uncommenting specific lines enables targeting a particular AWS account and region for deployment:

```typescript
// env: { account: '123456789012', region: 'us-east-1' },
```

---

### **4. Technical Details** 📋

#### **Deployment Workflow**
1. **Infrastructure as Code (IaC):**
   - The entire infrastructure is defined using AWS CDK in TypeScript.
   - Services like DynamoDB, Lambda, S3, and Step Functions are provisioned programmatically.

2. **Deployment Commands:**
   The `package.json` includes scripts for deployment:
   ```json
   "scripts": {
     "build": "tsc",
     "deploy": "npm run build && cdk deploy",
     "watch": "tsc -w",
     "test": "jest --config jest.config.ts"
   }
   ```

3. **Multi-Stage Configuration:**
   The `GuggianaStack` class in `guggiana-stack.ts` supports defining resources that can be reused across all stages (dev, staging, prod).

#### **Key AWS Services Utilized**
| **Service**         | **Purpose**                                                                                   |
|----------------------|-----------------------------------------------------------------------------------------------|
| **AWS Lambda**       | Executes functions for pre-processing, Polly integration, and merging audio files.            |
| **DynamoDB**         | Stores task and content metadata, with features like TTL and global secondary indexes.        |
| **S3**               | Manages input/output files for Polly and stores merged audio files.                           |
| **Step Functions**   | Orchestrates the workflow for text-to-speech processing.                                      |
| **IAM Roles**        | Ensures secure access to AWS resources via granular permissions.                              |

#### **Environment Variables**
The application relies on environment variables for dynamic configuration:
- `TABLE_NAME`: Specifies the DynamoDB table name.
- `STATE_MACHINE_ARN`: Points to the Step Functions ARN.
- `BUCKET_NAME`: Specifies the S3 bucket name.

---

### **5. Conclusion** 🎉

This application is a robust and scalable solution designed to process content into speech using AWS services. It integrates well into larger systems and supports multiple stages of deployment. With its modular design and reliance on AWS CDK, it ensures ease of maintenance and extensibility.

The deployment environment is flexible, making it suitable for diverse use cases in media processing, content delivery, and beyond.

---

### **6. Observability deployment dependency**

Guggiana's application Lambdas emit AWS Embedded Metric Format events into
their private CloudWatch Logs streams. Deployment does not expose a public
metrics endpoint. The central `gaulatti/prometheus` stack is responsible for
collecting the `Gaulatti/Guggiana` CloudWatch namespace with read-only IAM
permissions and exporting it to Prometheus. Dashboards and alerts are managed
there, not in this repository.

Every application Lambda receives the controlled `GUGGIANA_BUILD_VERSION`
environment value. Keep that value aligned with the deployed package version so
the `guggiana_build_identity` metric identifies the running build.

# **Troubleshooting Guide for AWS CDK Deployment Issues** 🚀

This guide provides solutions to common issues encountered during the deployment of AWS Cloud Development Kit (CDK) applications. It is tailored for the project utilizing **TypeScript** and **AWS CDK** framework, as evidenced by the file structure and dependencies.

---

## **Index** 📋
1. [Common Issues and Solutions](#common-issues-and-solutions)
   - [Missing Permissions Error During `cdk deploy`](#missing-permissions-error-during-cdk-deploy)
2. [General Best Practices](#general-best-practices)
3. [Helpful Commands](#helpful-commands)

---

## **Common Issues and Solutions** 🔧

### **Issue: Missing Permissions Error During `cdk deploy`** 🛑

**Symptom:**
When running `cdk deploy`, you encounter an error indicating that the IAM role or user lacks sufficient permissions to deploy the stack.

**Root Cause:**
The AWS Identity and Access Management (IAM) role or user does not have the required permissions to perform certain actions, such as creating resources like DynamoDB tables, Lambda functions, or S3 buckets.

---

### **Solution Steps** 🛠️

| **Step** | **Description**                                                                                      | **Command/Action**                                                                                       |
|----------|------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| 1️⃣       | **Verify IAM Role/User Permissions**                                                                | Ensure the IAM role or user has policies like `AdministratorAccess` or custom policies granting required permissions. |
| 2️⃣       | **Check Required Policies**                                                                         | Add the following permissions if not already present:                                                   |
|          | - `dynamodb:*`                                                                                       |                                                                                                          |
|          | - `s3:*`                                                                                             |                                                                                                          |
|          | - `lambda:*`                                                                                         |                                                                                                          |
|          | - `cloudformation:*`                                                                                 |                                                                                                          |
|          | - `iam:PassRole` for roles being passed to resources like Lambda or Step Functions                   |                                                                                                          |
| 3️⃣       | **Update Role/User Policies**                                                                       | Use the AWS Management Console or CLI to attach policies.                                               |
| 4️⃣       | **Validate Environment Variables**                                                                  | Ensure `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` are set correctly in your environment.            |
| 5️⃣       | **Retry Deployment**                                                                                | Run the deployment again:                                                                                |
|          | ```bash                                                                                              |
|          | cdk deploy                                                                                           |
|          | ```                                                                                                  |

---

### **Example IAM Policy JSON** 📝

Use the following JSON as a reference to create a custom policy for your deployment:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:*",
        "s3:*",
        "lambda:*",
        "cloudformation:*",
        "iam:PassRole"
      ],
      "Resource": "*"
    }
  ]
}
```

---

## **General Best Practices** 🌟

1. **Use Environment-Specific Configurations**:
   - Define specific `account` and `region` in your stack to avoid deployment errors.
   - Example:
     ```typescript
     env: { account: '123456789012', region: 'us-east-1' }
     ```

2. **Enable CDK Watch**:
   - Use the `cdk watch` command during development to detect changes and deploy them automatically.

3. **Unit Test Resources**:
   - Write tests to verify that required resources (e.g., DynamoDB tables) are created with correct properties.
   - Example test from the project:
     ```typescript
     template.hasResourceProperties('AWS::DynamoDB::Table', {
       TableName: `${stack.stackName}Content`,
       BillingMode: 'PAY_PER_REQUEST',
     });
     ```

4. **Grant Least Privilege**:
   - While `AdministratorAccess` is convenient, restrict permissions to only those required for deployment in production.

---

## **Helpful Commands** 💻

| **Command**                  | **Description**                                                                 |
|------------------------------|---------------------------------------------------------------------------------|
| `cdk synth`                  | Synthesizes the CloudFormation template for your app.                          |
| `cdk deploy`                 | Deploys the specified stack(s) to your AWS account.                            |
| `cdk destroy`                | Destroys the specified stack(s).                                               |
| `cdk diff`                   | Compares the deployed stack with the current state in your code.               |
| `cdk watch`                  | Automatically deploys changes in your app.                                     |

---

**💡 Tips:**
- Always **test** your deployment in a sandbox environment before deploying to production.
- Use `AWS CloudFormation` console to debug stack creation failures.

By following the steps and practices outlined above, you can resolve permission-related issues and ensure smooth deployments using AWS CDK! 🚀
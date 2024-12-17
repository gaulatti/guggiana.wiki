
This project is a **Text-to-Speech (TTS) Workflow** built using **AWS CDK**, **TypeScript**, and AWS services such as Lambda, S3, DynamoDB, and Polly. The system converts text content into audio files using Polly and manages the workflow using Step Functions.

---

### **Index**
1. **Overview**
2. **Sample JSON Payload for Lambda**
3. **How It Works**
4. **Detailed Example: Converting a Short Article**
5. **Code Highlights**

---

### 1. **Overview**
The workflow:
- Accepts text content via an API.
- Processes it through multiple AWS Lambda functions.
- Stores intermediate data in DynamoDB.
- Converts text to audio using Amazon Polly.
- Merges audio files if necessary and stores them in an S3 bucket.

---

### 2. **Sample JSON Payload for a Lambda Function**
Below is an example of a JSON payload for the **Trigger Lambda Function**, which initiates the content-to-speech workflow:

```json
{
  "contentId": "12345",
  "url": "https://example.com/article",
  "language": "en-US"
}
```

---

### 3. **How It Works**
The workflow is divided into several steps:
1. **Pre-Processing**: Text is prepared for translation or speech synthesis.
2. **Translation**: If the text is not in English, it is translated using AWS Translate.
3. **Speech Synthesis**: The title, byline, and paragraphs are synthesized into audio using Polly.
4. **Audio Merging**: The generated audio files are concatenated into a single file using FFmpeg.
5. **Storage and Delivery**: The final audio is stored in S3 and made available via a public URL.

---

### 4. **Detailed Example: Converting a Short Article**

#### **Input**
A short article:
```text
Title: "The Future of AI"
Byline: "By John Doe"
Content: "Artificial Intelligence (AI) is transforming industries worldwide."
Language: English (en-US)
```

#### **Workflow Execution**
1. **Pre-Processing**:
   - The input text is sanitized, and the language is identified as `en-US`.
   - No translation is required.

2. **Speech Synthesis**:
   - The title, byline, and content are converted to audio using Polly.
   - Polly uses the **Matthew** voice for the `en-US` language.

3. **Audio Merging**:
   - The audio files for the title, byline, and content are merged into a single file using FFmpeg.

4. **Storage**:
   - The final audio file is uploaded to an S3 bucket.

#### **Output**
The final audio file URL:
```text
https://s3.us-east-1.amazonaws.com/<bucket-name>/audio/TheFutureOfAI.mp3
```

---

### 5. **Code Highlights**

#### **Key Lambda Function: Pre-Polly Lambda**
This function prepares the text for Polly by converting it into SSML format:
```typescript
const buildPrePollyLambda = (stack: Stack) => {
  const prePollyLambda = new NodejsFunction(stack, `${stack.stackName}TextToSpeechPrePollyLambda`, {
    functionName: `${stack.stackName}TextToSpeechPrePolly`,
    entry: './src/functions/tts/pre_polly.ts',
    handler: 'main',
    runtime: Runtime.NODEJS_20_X,
    timeout: Duration.minutes(1),
  });
  return prePollyLambda;
};
```

#### **Audio Merging: Using FFmpeg**
The `mergeFilesLambda` concatenates multiple audio files into one:
```typescript
const command = `ffmpeg -f concat -safe 0 -i ${fileListPath} -c copy ${outputFile}`;
const exec = require('child_process').execSync;
exec(command);
```

---

### **Table of AWS Services Used** 🎉

| **Service**      | **Purpose**                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **Lambda**        | Execute functions for processing, translation, synthesis, and merging.     |
| **S3**            | Store and serve audio files.                                               |
| **DynamoDB**      | Persist workflow data and track task statuses.                             |
| **Polly**         | Convert text to speech.                                                    |
| **Step Functions**| Orchestrate the workflow.                                                  |

---

### **Visual Workflow Diagram**

| **Step**                | **Description**                              |
|--------------------------|----------------------------------------------|
| 🟢 Start                | Receive input and identify language.         |
| 🔄 Translate           | Translate text if not in English.            |
| 🔊 Synthesize Audio    | Generate audio for each text section.         |
| 🔗 Merge Audio         | Combine audio files into a single file.       |
| 📤 Upload to S3        | Store the final audio file in an S3 bucket.   |
| ✅ Finish              | Provide the audio file URL.                   |

---

This example demonstrates how the system processes text content into an audio file URL using AWS services. The modular design ensures scalability and maintainability.
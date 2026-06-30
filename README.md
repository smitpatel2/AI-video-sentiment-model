# AI Video Sentiment Model
A multimodal deep learning system that analyzes video content to predict sentiment and emotion. The model processes video frames, audio features, and transcribed text simultaneously, fusing them into a unified representation for classification.
---
## What It Does
Most sentiment analysis tools work on text alone. This project takes a different approach — it captures how something is said (audio tone), what is shown (facial expressions and motion), and what is spoken (transcribed text), then combines all three signals to produce a more accurate emotional prediction.
The result is a trained PyTorch model deployed as an AWS SageMaker endpoint, wrapped in a SaaS API that lets users submit videos and receive sentiment and emotion scores in return.
---
## Features
- **Multimodal fusion** — combines text, video, and audio encodings into a single feature vector
- **Text embedding** — uses BERT to encode speech transcriptions
- **Video frame extraction** — samples keyframes and extracts visual features
- **Audio feature extraction** — captures prosody, tone, and energy signals
- **Emotion classification** — predicts one of seven emotions (anger, disgust, fear, joy, neutral, sadness, surprise)
- **Sentiment classification** — predicts positive, negative, or neutral
- **TensorBoard logging** — tracks training loss, accuracy, and evaluation metrics
- **AWS SageMaker training** — scalable GPU training on cloud infrastructure
- **AWS SageMaker endpoint** — model served as a REST-accessible inference endpoint
- **SaaS API layer** — user authentication, API key management, and usage quota tracking
- **Modern UI** — built with Tailwind CSS for submitting videos and viewing results
---
## Tech Stack
| Layer | Technology |
|---|---|
| Model | PyTorch |
| Text encoding | HuggingFace BERT |
| Training infrastructure | AWS SageMaker |
| Model storage | AWS S3 |
| API | Next.js / Node.js |
| Auth | Auth.js |
| UI | Tailwind CSS |
| Monitoring | TensorBoard |
---
## Dataset
This project trains on the **MELD dataset** (Multimodal EmotionLines Dataset), which contains over 13,000 utterances from the TV show Friends, annotated with emotion and sentiment labels.
Download it here: [https://affective-meld.github.io](https://affective-meld.github.io)
For context on state-of-the-art benchmarks on this dataset: [Emotion Recognition in Conversation – MELD Benchmark](https://paperswithcode.com/sota/emotion-recognition-in-conversation-on-meld)
---
## Local Setup
### Prerequisites
- Python 3.8+
- AWS account with SageMaker and S3 access
- Node.js 18+
### 1. Clone the repository
```bash
git clone https://github.com/smitpatel2/ai-video-sentiment-model.git
cd ai-video-sentiment-model

2. Install Python dependencies
pip install -r training/requirements.txt

3. Prepare the dataset
Download the MELD dataset and extract it into the dataset/ directory at the project root.

Training
Training runs on AWS SageMaker to take advantage of GPU instances (recommended: ml.g5.xlarge).

Step 1 — Request a SageMaker quota
In the AWS console, request a quota increase for ml.g5.xlarge instances under SageMaker training jobs.

Step 2 — Upload dataset to S3
Upload the contents of your dataset/ folder to an S3 bucket of your choice.

Step 3 — Create an IAM role for SageMaker
Attach the following policies to the role:

AmazonSageMakerFullAccess
A custom inline policy granting S3 access to your bucket:
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:GetObject", "s3:ListBucket", "s3:DeleteObject"],
      "Resource": [
        "arn:aws:s3:::your-bucket-name",
        "arn:aws:s3:::your-bucket-name/*"
      ]
    }
  ]
}

Step 4 — Start the training job
python train_sagemaker.py

This submits the job to SageMaker. Monitor progress in the AWS console or via TensorBoard (see below).

Deployment
Step 1 — Create a deployment IAM role
Attach:

AmazonSageMakerFullAccess
CloudWatchLogsFullAccess
The same S3 inline policy from the training step above
Step 2 — Upload the trained model to S3
After training completes, upload the model artifact to your S3 bucket.

Step 3 — Deploy the endpoint
python deployment/deploy_endpoint.py

This provisions a SageMaker real-time inference endpoint.

Invoking the Endpoint
Step 1 — Create an IAM user
Create a user with the following inline policy:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject"],
      "Resource": ["arn:aws:s3:::your-bucket-name/inference/*"]
    },
    {
      "Effect": "Allow",
      "Action": ["sagemaker:InvokeEndpoint"],
      "Resource": ["arn:aws:sagemaker:us-east-1:YOUR_ACCOUNT_ID:endpoint/sentiment-analysis-endpoint"]
    }
  ]
}

Step 2 — Call the endpoint from JavaScript
Install the AWS SDK:

npm install @aws-sdk/client-sagemaker-runtime

Use the SDK to upload a video to S3 and invoke the endpoint with the S3 URI as input.

Monitoring Training with TensorBoard
1. Sync logs from S3
aws s3 sync s3://your-bucket-name/tensorboard ./tensorboard_logs

2. Start the TensorBoard server
tensorboard --logdir tensorboard_logs

3. Open in browser
http://localhost:6006

Project Structure
ai-video-sentiment-model/
├── training/               # PyTorch model, data loaders, feature extractors
│   ├── requirements.txt
│   └── ...
├── deployment/
│   └── deploy_endpoint.py  # SageMaker endpoint deployment script
├── dataset/                # Place MELD dataset here
├── train_sagemaker.py      # Entry point for submitting SageMaker training job
└── README.md

License
MIT

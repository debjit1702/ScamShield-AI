
# 🛡️ ScamShield AI

### AI-Powered Multilingual Scam Detection for India

ScamShield AI is an AI-powered cybersecurity application designed to help Indian citizens identify potentially fraudulent messages and take appropriate preventive action.

## 🚀 Live Demo

https://scamshield-ai.adaptionlabs.app

## 🎯 Problem Statement

Indian citizens frequently encounter digital fraud through SMS, WhatsApp, emails, fake job offers, UPI refund scams, KYC phishing, and digital arrest threats.

Language barriers make identifying these scams particularly challenging.

ScamShield AI aims to address this problem through multilingual AI-powered fraud analysis.

## ✨ Key Features

- Multilingual scam message analysis
- English, Hindi, Hinglish and Bengali support
- AI-powered risk classification
- Human-readable explanations
- Recommended preventive actions
- Indian cybercrime reporting resources
- Mobile-responsive web application

## 🧠 Model Architecture

- Base Model: Qwen3.5-2B
- Fine-tuning Platform: Adaption AutoScientist
- Fine-tuning Method: LoRA
- LoRA Rank: 32
- LoRA Alpha: 64
- Testing Environment: Google Colab
- GPU: NVIDIA Tesla T4
- Frameworks: PyTorch, Transformers and PEFT

## ⚙️ System Workflow

```mermaid
flowchart TD
    A[User submits suspicious message] --> B[ScamShield AI Application]
    B --> C[AI Message Analysis]
    C --> D[Risk Classification]
    C --> E[Fraud Explanation]
    C --> F[Recommended Safe Action]
    D --> G[User Dashboard]
    E --> G
    F --> G
    G --> H[Cybercrime Reporting Resources]
```

## 🔍 Supported Scam Categories

- UPI and payment fraud
- Fake recruitment and job offers
- Digital arrest scams
- Banking and KYC phishing
- Government scheme impersonation
- OTP and credential theft
- SMS and WhatsApp scams

## 📊 Prototype Evaluation

The deployed application was manually tested using five demonstration scenarios.

| Scenario | Language | Result |
|---|---|---|
| UPI refund scam | English | Passed |
| Digital arrest scam | Hindi | Passed |
| Fake job offer | Hinglish | Passed |
| KYC phishing | Bengali | Passed |
| Normal delivery notification | English | Passed |

All five demonstration scenarios produced the expected risk classification.

### Experimental Model Benchmark

| Metric | Base Model | Fine-tuned Model |
|---|---:|---:|
| Strict classification accuracy | 70% | 20% |
| JSON validity | 100% | 50% |
| Schema validity | 100% | 50% |
| Average inference latency | 6.38s | 12.56s |

The preliminary benchmark consisted of ten test cases. Inconsistent output labels and JSON formatting affected the fine-tuned model's measured performance.

Further evaluation and output standardization are required.

## 🛠️ Technology Stack

- Qwen3.5-2B
- Adaption AutoScientist
- LoRA / PEFT
- Hugging Face Transformers
- PyTorch
- Google Colab
- Adaption Application Builder

## 🌍 Social Impact

ScamShield AI aims to improve digital safety and cybersecurity awareness by making scam analysis accessible across multiple Indian languages.

## 🔮 Future Scope

- Additional Indian regional languages
- Screenshot-based scam detection
- Browser extension
- WhatsApp integration
- Improved structured model outputs
- Larger independent evaluation dataset

## ⚠️ Disclaimer

ScamShield AI is an experimental hackathon prototype. Its predictions are advisory and do not guarantee the authenticity of any message.

Always verify suspicious communications through official channels.

- National Cybercrime Helpline: 1930
- https://cybercrime.gov.in

## 👨‍💻 Developer

Debjit Biswas

GitHub: https://github.com/debjit1702

---

Built for a safer digital India 🇮🇳

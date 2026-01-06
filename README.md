# AWS Lex Chatbot

An AWS Lex V2 based chatbot integrated with a custom web interface using HTML, CSS, and JavaScript.

## 🔹 Features
- Amazon Lex V2 chatbot with multiple intents
- English (US) locale support
- Bot versions and aliases for production deployment
- Secure browser access using Amazon Cognito Identity Pool
- Custom chat UI with modern design
- Infrastructure created using AWS CloudFormation

## 🔹 AWS Services Used
- Amazon Lex V2
- Amazon Cognito
- AWS IAM
- AWS CloudFormation

## 🔹 Project Structure

aws-lex-chatbot/
├── frontend/
│ └── index.html
├── cloudformation/
│ └── lex-chatbot-infra.yaml
└── README.md


## 🔹 How It Works
1. User interacts with chatbot via browser
2. Cognito provides temporary AWS credentials
3. Frontend sends messages to Amazon Lex
4. Lex processes intents and returns responses

## 🔹 Output
A fully functional chatbot responding in real-time from the browser.

## 🔹 Project Demo
[aws-lex-chatbotv1.webm](https://github.com/user-attachments/assets/2440eeab-08a7-4f67-a3ca-ce684920b54b)



## 🔹 Author
Kirti

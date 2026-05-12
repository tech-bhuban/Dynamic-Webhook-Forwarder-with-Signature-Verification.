# 🛡️ Secure Webhook Dispatcher

A robust Node.js middleware service designed to receive, verify, and forward webhooks between distributed systems. This project focuses on **cryptographic integrity** and **fault-tolerant dispatching**.

## 🛠 Advanced Features
- **HMAC Verification**: Implements `crypto.createHmac` to validate incoming requests against a pre-shared secret, preventing "Man-in-the-Middle" attacks.
- **Timing-Safe Comparisons**: Uses `crypto.timingSafeEqual` to prevent side-channel timing attacks during signature validation.
- **Dynamic Proxying**: Forwards verified payloads to downstream microservices with enriched metadata.
- **Middleware Chain**: Separates security logic from business logic using a custom Express middleware pattern.

## 🚀 Setup
1. **Install dependencies**:
   ```bash
   npm install express axios
   ```
2. **Start the server**:
   ```bash
   node server.js
   ```

## 🧪 Testing
To test the verification logic, you must send a `POST` to `/webhook/incoming` with a valid `X-Hub-Signature-256` header generated using the secret `super-secret-key-123`.

## 📜 Technical Motivation
Built to demonstrate proficiency in **API Security** and **Network Reliability**. By intercepting webhooks at this proxy layer, we can implement retry logic and payload sanitization before data reaches critical internal services.

## License
MIT


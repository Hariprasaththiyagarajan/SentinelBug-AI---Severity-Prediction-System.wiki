# 🌐 API Documentation

## Predict Severity

Endpoint:
POST /predict

Request Body:
{
  "title": "Application crashes on login",
  "description": "System throws null pointer exception"
}

Response:
{
  "severity": "High",
  "confidence": 0.92
}
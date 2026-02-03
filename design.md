# Design: KrishiSahayak AI

## Architecture Overview
The system follows a serverless, event-driven architecture powered by AWS. It uses a multi-agent orchestration pattern where different specialized agents handle specific domains (Voice, Vision, Market, Weather).

## Component Diagram
- **Mobile App**: React Native frontend for user interaction.
- **API Gateway**: Entry point for all mobile requests.
- **Orchestrator (AWS Step Functions)**: Manages the flow between different agents.
- **Agents (AWS Lambda + Bedrock)**:
    - **Linguistic Agent**: Handles STT/TTS and translation.
    - **Agronomy Agent**: Analyzes crop health and provides farming advice.
    - **Market Agent**: Fetches and analyzes commodity prices.
    - **Weather Agent**: Processes hyper-local weather data.

## Data Flow (Sequence Diagram)
1. **User** sends voice query to **Mobile App**.
2. **Mobile App** uploads audio to **S3** and triggers **API Gateway**.
3. **API Gateway** starts **Step Functions** execution.
4. **Linguistic Agent** calls **Transcribe** to get text.
5. **Orchestrator** passes text to **Bedrock** to determine intent.
6. **Specialized Agent** (e.g., Market Agent) fetches data from **Aurora/External API**.
7. **Bedrock** synthesizes a personalized response.
8. **Linguistic Agent** calls **Polly** to generate audio.
9. **Mobile App** plays audio and displays relevant cards.

## Data Models
### User Profile
- `user_id`: UUID
- `name`: String
- `location`: GeoPoint
- `preferred_language`: String
- `crops_grown`: List<String>

### Market Price
- `commodity_id`: String
- `mandi_id`: String
- `price`: Decimal
- `timestamp`: DateTime

## Security Considerations
- **Authentication**: AWS Cognito for user sign-up and login.
- **Data Encryption**: All data encrypted at rest (KMS) and in transit (TLS).
- **IAM Roles**: Least privilege access for all Lambda functions.

## Scalability & Performance
- **Serverless**: Automatic scaling with AWS Lambda and Bedrock.
- **Caching**: Amazon ElastiCache for frequently accessed market and weather data.
- **CDN**: Amazon CloudFront for fast delivery of static assets and audio files.

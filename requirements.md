# Requirements: KrishiSahayak AI

## User Stories

### Farmer Interaction
- **As a farmer**, I want to ask questions about my crops in my native language so that I can get advice without needing to type or know English.
- **As a farmer**, I want to upload a photo of a diseased leaf so that I can identify the pest and get treatment recommendations.

### Market & Weather
- **As a farmer**, I want to receive alerts about sudden weather changes so that I can take preventive measures for my harvest.
- **As a farmer**, I want to know the current market price of my produce in nearby mandis so that I can sell at the best price.

## Functional Requirements (EARS Notation)

### Language Support
- **WHEN** a user speaks in a supported regional language **THE SYSTEM SHALL** transcribe the speech to text using AWS Transcribe.
- **WHEN** the system generates a response **THE SYSTEM SHALL** convert it to audio using AWS Polly in the user's preferred language.

### Image Analysis
- **WHEN** a user uploads a crop image **THE SYSTEM SHALL** analyze it using AWS Rekognition to identify potential diseases.
- **WHEN** a disease is identified **THE SYSTEM SHALL** retrieve treatment protocols from the agricultural knowledge base.

### Market Data
- **WHEN** a user requests market prices **THE SYSTEM SHALL** fetch real-time data from the Agmarknet API or equivalent AWS-hosted data source.

## Non-Functional Requirements
- **Latency**: Voice responses should be delivered within 3 seconds.
- **Availability**: The system should be available 99.9% of the time.
- **Scalability**: The system should handle up to 100,000 concurrent users during peak harvest seasons.

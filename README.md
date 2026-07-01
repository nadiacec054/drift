 Drift
Behavioral Authentication System

overview - Drift is a proof-of-concept behavioral authentication system that analyzes user interaction patterns during login using machine learning. By collecting mouse, keyboard, and session telemetry, it estimates whether a login attempt is likely performed by a human or an automated script, providing an additional layer of authentication alongside traditional login methods.

Motivation- Passwords and CAPTCHAs alone cannot always prevent automated login attempts such as credential stuffing and brute-force attacks. Drift explores behavioral biometrics as an additional authentication signal by analyzing how users interact with a login page rather than relying solely on their credentials.

Core Objectives
- Capture behavioral telemetry during authentication
- Extract mouse, keyboard, and session-based features
- Classify login attempts using machine learning
- Generate a risk score for each authentication attempt
- Demonstrate behavioral authentication as an additional security layer

workflow :
flowchart TD

A[User Opens Login Page] --> B[Enter Username & Password]

B --> C[Complete CAPTCHA]

C --> D[Collect Behavioral Telemetry]

D --> E[Mouse Features]

D --> F[Keyboard Features]

D --> G[Session Features]

E --> H[Feature Engineering]

F --> H

G --> H

H --> I[Machine Learning Classifier]

I --> J[Generate Risk Score]

J --> K{Risk Level}

K -->|Low| L[Allow Login]

K -->|Medium| M[Additional Verification]

K -->|High| N[Flag Suspicious Attempt]

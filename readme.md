# Email Triage RL Agent - OpenEnv Hackathon Submission

OpenEnv-compatible Gymnasium environment for email triage with Indian context.

## Features
- 6 email categories: spam, primary, social, promo, urgent, reply
- Indian context scenarios (IRCTC, Flipkart, EMI alerts, etc.)
- Shaped reward matrix for realistic email classification
- 3 difficulty levels: easy, medium, hard

## Running

### CLI Mode (OpenEnv Validation)
```bash
docker build -t email-triage .
docker run email-triage
```

Output: [START] task=email_triage
[STEP] step=1 reward=0.69
[STEP] step=2 reward=0.56
...
[END] task=email_triage score=0.62 steps=50

### Server Mode (API)
```bash
docker run -e CLI_MODE=false -p 7860:7860 email-triage
```

## Agent Types
- `random`: Random action selection
- `rule_based`: Threshold-based classification
- `llm`: Weighted score-based decision making

## Environment
- State space: 10-dimensional continuous [0,1]
- Action space: 6 discrete actions
- Max steps: 50 (configurable)
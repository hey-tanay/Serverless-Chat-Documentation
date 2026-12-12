# Serverless WebSocket Chat on AWS

A realtime chat room with no servers to manage. A CloudFormation template creates a DynamoDB table and four Lambda functions, API Gateway carries the WebSocket connections, and two `wscat` terminals chat with each other live.

![Cover](images/cover.png)

## Tech stack

| Service | Role |
|---|---|
| AWS CloudFormation | Deploys the table and Lambda functions from `template/starter.yaml` |
| Amazon API Gateway (WebSocket API) | Keeps connections open and routes messages by the `action` field |
| AWS Lambda (Node.js 20.x) | One function per route, using the AWS SDK for JavaScript v3 |
| Amazon DynamoDB | Stores the connection ID of every client that is online |
| wscat | Command-line WebSocket client used for testing |

## Architecture

![Architecture](images/architecture.png)

Each connected client gets a connection ID. `$connect` saves it, `$disconnect` removes it, and `sendmessage` reads every stored ID and pushes the message to everyone except the sender.

## Routes

| Route | Lambda | What it does |
|---|---|---|
| `$connect` | ConnectHandler | Saves the connection ID in DynamoDB |
| `$disconnect` | DisconnectHandler | Removes the connection ID |
| `sendmessage` (custom) | SendMessageHandler | Scans the table and posts the message to every other connection |
| `$default` | DefaultHandler | Replies with usage help and connection info |

Route selection expression: `$request.body.action`

## Getting started

### Prerequisites
- An AWS account and access to the console
- Node.js and npm (tested with Node v24.18.0 and npm 11.16.0)

### 1. Deploy the template
In the CloudFormation console choose **Create stack > With new resources** and upload `template/starter.yaml`. Wait until all resources are created.

### 2. Create the WebSocket API
In API Gateway create a **WebSocket API** and set the route selection expression to `$request.body.action`.

### 3. Add the routes
Add `$connect`, `$disconnect` and `$default`, then a custom route named `sendmessage`. Attach each route to its Lambda function (use Lambda proxy integration and allow API Gateway to invoke the function).

### 4. Deploy a stage
Create a stage named `production` and copy the `wss://` URL.

### 5. Install the client
```bash
npm install -g wscat
```

### 6. Connect two terminals
Run this in two separate terminal windows:
```bash
wscat -c "wss://<api-id>.execute-api.<region>.amazonaws.com/production/"
```

### 7. Send a message
```json
{"action":"sendmessage","message":"Hello AWS"}
```
The other terminal receives `Hello AWS`.

## Test result

| Check | Result |
|---|---|
| Both clients connect over `wss` | Passed |
| Message from A reaches B | Passed |
| Message from B reaches A | Passed |
| Sender does not get an echo | Passed |
| Unknown action goes to `$default` | Passed |
| Clean disconnect (code 1001) | Passed |

Tested on 12 December 2026 in `eu-north-1`.

## Limits and ideas
- `sendmessage` uses a DynamoDB `Scan`, which is fine for a small demo. For many users, add chat rooms with a `roomId` key and use `Query`.
- Posting to a closed connection returns `410 Gone`. The template only logs it, so you could also delete stale IDs.
- API Gateway closes idle WebSocket connections (about 10 minutes) and limits total duration (2 hours). Real clients should send pings and reconnect. Check the current AWS documentation for exact limits.
- Next steps: chat rooms, user names, an authorizer on `$connect`.

## Documentation
The full visual guide (architecture, build flow, message sequence, tech stack and interview Q&A) is in [`docs/websocket-chat-documentation.pdf`](docs/websocket-chat-documentation.pdf).

## Clean up
Delete the WebSocket API first, then delete the CloudFormation stack.

## Repository structure
```
.
├── README.md
├── LICENSE
├── .gitignore
├── template/
│   └── starter.yaml
├── docs/
│   └── websocket-chat-documentation.pdf
└── images/
    ├── cover.png
    └── architecture.png
```

## License
MIT, see [LICENSE](LICENSE).

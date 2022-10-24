
# v0.1 (Initial)
## Architecture Diagram

```mermaid
flowchart TB
telegram(Telegram Bot) --- api(API Gateway)
discord("(Probably) Discord Bot") --- api
api --- accs(Accounts Service)
accs --- mongoAccs[(Accounts MongoDB)]
api --- guilds(Guilds Service)
guilds --- mongoGuilds[(Guilds MongoDB)]
accs --- swgohApi(SWGOH API Connector)
guilds --- swgohApi
swgohApi --- refresher(Scheduled Refresh Tasks)
refresher -.- kafka{{"Kafka"}}
accs -.- kafka
guilds -.- kafka
```

## Main Workflows
### Register player account
```mermaid
sequenceDiagram
actor User
participant client as Client (tg/Discord bot)
participant api as API Gateway
participant accs as Accounts Service
participant swgohApi as SWGOH API Connector
User ->> client: Register with ally code
client ->> api: Register request
api ->> accs: Create account
accs ->> swgohApi: Fetch Info by ally code
swgohApi ->> accs: Player Info
accs ->> accs: Create an account, save fetched snapshot
accs ->> api: Created account info
api ->> client: Register response
client ->> User: Confirmation with Account info
```
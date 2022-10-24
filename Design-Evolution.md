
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
refresher --- refresherMongo[(Refresher MongoDB)]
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
participant Kafka
participant refresher as Scheduled Refresh Tasks

User ->> client: Register with ally code
client ->> api: Register request
api ->> accs: Create account
accs ->> swgohApi: Fetch Info by ally code
swgohApi ->> accs: Player Info
accs ->> accs: Create an account, save fetched snapshot
accs -->> Kafka: Player registered message
accs ->> api: Created account info
api ->> client: Register response
client ->> User: Confirmation with Account info
Kafka -->> refresher: Player registered message
refresher ->> refresher: Register Player for Refresh Task
```

### Register Guild
```mermaid
sequenceDiagram
actor User
participant client as Client (tg/Discord bot) in Group Chat
participant api as API Gateway
participant guilds as Guilds Service
participant accs as Accounts Service
participant swgohApi as SWGOH API Connector
participant Kafka
participant refresher as Scheduled Refresh Tasks

User ->> client: Register guild
client ->> api: Register request
api ->> guilds: Create guild record
guilds ->> swgohApi: Fetch Guild info
swgohApi ->> guilds: Guild Info
guilds ->> guilds: Create a record, save fetched snapshot
guilds -->>+ Kafka: Guild registered message
guilds ->> api: Created guild record info
api ->> client: Register response
client ->> User: Confirmation with Guild info
Kafka -->> refresher: Guild registered message
refresher ->> refresher: Register Guild for Refresh Task
Kafka -->> accs: Guild registered message
accs ->> swgohApi: Get Guild members info
swgohApi ->> accs: Accounts Snapshot
accs ->> accs: Save Accounts Info
```

### Refresh Tasks for Registered Records (Accounts, Guilds)
```mermaid
sequenceDiagram
participant swgohApi as SWGOH API Connector
participant refresher as Scheduled Refresh Tasks
participant Kafka
participant service as Accounts/Guilds Service
participant api as API Gateway
participant client as Client (tg/Discord bot) in Group Chat
actor User

loop Every minute
 client -->> api: Any notification?
 api -->> service: check for new notifications
 service -->> api: no new notifications
 api -->> client: nope
end
refresher ->> swgohApi: Get new record snapshot
swgohApi ->> refresher: Record snapshot
refresher ->> service: Get previous record snapshot
service ->> refresher: Previous Record snapshot
refresher ->> refresher: Calculate Diff
refresher -->> Kafka: Found Diff messages
Kafka -->> service: Found Diff messages
service ->> service: Save new snapshot with Diff
service ->> service: register notification message
client ->> api: Any notification?
api ->> service: check for new notifications
service ->> api: New notification for you!
api ->> client: New notification
client ->> User: Take a look!
```
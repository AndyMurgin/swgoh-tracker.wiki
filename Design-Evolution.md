
### Let's try to visualise the expected design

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
refresher -.- kafka{{"   Kafka   "}}
accs -.- kafka
guilds -.- kafka
```
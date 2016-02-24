## Pushbullet
Log into your Pushbullet account. Next, click on [Settings](https://www.pushbullet.com/#settings) on the left sidebar. Scroll down to "Access Tokens" and click "Create Access Token". The text that appears will be what you'll set `NOTI_PUSHBULLET_TOK` to.

## Pushover
Log into your [Pushover](https://pushover.net/) account. Next, look for the "User Key". That's what you'll set `NOTI_PUSHOVER_DEST` to. 

Next [create a new application](https://pushover.net/apps/build). Fill in the fields. Under "Type", select "Script". Finally, go to the application page. Look for "API Token/Key". This is what you'll set `NOTI_PUSHOVER_TOK` to.

## Slack
Log into your Slack account. Then go to the [OAuth Tokens for Testing and Development](https://api.slack.com/docs/oauth-test-tokens) page. Create a token. This is what you'll set `NOTI_SLACK_TOK` to.

The variable `NOTI_SLACK_DEST` can be set to a channel like `#general` or `#random`. You can also set it to someone's username, like `@juan` or `@variadico`.
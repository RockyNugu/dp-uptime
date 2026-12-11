# dp-uptime

Outage check for https://devilsplayground.app. A GitHub Actions job loads `/api/config` on a schedule and posts to Slack once when the site goes down and once when it is back. Needs the repo secret `DP_SLACK_WEBHOOK`.

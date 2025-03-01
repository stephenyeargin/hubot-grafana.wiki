> [!NOTE]
> The [deprecation](https://api.slack.com/methods/files.upload#markdown) of `files.upload` in March 2025 has changed how Hubot handles uploads to Slack. We recommend checking out the [alternative adapter](https://github.com/hubot-friends/hubot-slack) for v5 and above of Hubot. If you have configured [[Amazon S3 Image Hosting]], that service will be used instead.

If you are using the [Hubot Slack Adapter](https://github.com/hubot-friends/hubot-slack), you should not need to take any additional steps for uploading images to a third party service.

## Configuration

Verify the following environment variables are set.

| Configuration Variable         | Required | Description                |
| ------------------------------ | -------- | -------------------------- |
| `HUBOT_SLACK_APP_TOKEN`        | **Yes**  | Obtained from your configured Slack App (Hubot >= v5) |
| `HUBOT_SLACK_BOT_TOKEN`        | **Yes**  | Created after you've installed the Slack App (Hubot >= v5) |
| `HUBOT_SLACK_TOKEN`            | **Yes**  | Token to connect to Slack (already configured with the adapter) |

## Troubleshooting

### `An API error occurred: missing_scope`

The default `@hubot-friends/hubot-slack` manifest may not include the necessary `files:write` scope. Update the `oauth_config.scopes.bot` to include `files:write` and reinstall the app to your Workspace.


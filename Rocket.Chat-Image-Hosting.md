If you are using the [Rocket.Chat Adapter](https://github.com/RocketChat/hubot-rocketchat), you do not need to take any additional steps for uploading images to a third party service.

Note that if you have configured [[Amazon S3 Image Hosting]], that service will be used instead.

| Configuration Variable | Required | Description                |
| ---------------------- | -------- | -------------------------- |
| `ROCKETCHAT_URL`       | **Yes**  | URL to your Rocket.Chat instance (already configured with the adapter) |
| `ROCKETCHAT_USER`      | **Yes**  | Bot username (already configured with the adapter) |
| `ROCKETCHAT_PASSWORD`  | **Yes**  | Bot password (already configured with the adapter) |
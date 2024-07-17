Welcome to the Respotter wiki!

## Deployment and configuration

For detailed information on configuration options, please refer to the [deployment documentation](https://github.com/lawndoc/Respotter/wiki/Deploying-Respotter).
 
## Creating webhooks

To receive alerts from Respotter, you can set up webhooks in the following collaboration apps:
* [Discord](https://github.com/lawndoc/Respotter/wiki/Creating-a-Discord-webhook)
* [Slack](https://github.com/lawndoc/Respotter/wiki/Creating-a-Slack-webhook)
* [Teams](https://github.com/lawndoc/Respotter/wiki/Creating-a-Teams-webhook)

## Forward events to syslog server

You can also forward events from Respotter to a syslog server for eventual ingestion into a SIEM.

Make sure that your syslog server is accessible on UDP/514 from the Respotter app.
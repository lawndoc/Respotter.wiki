The recommended deployment method is to use the container image and deploy it with Docker Compose (`docker compose up -d`).

## Deployment

This repository includes an example `docker-compose.yaml` file in the root of the repository. Its contents are also shown below:

```yaml
version: "3.9"
services:
  plexms:
    container_name: respotter
    image: ghcr.io/lawndoc/respotter:latest
    network_mode: host
    restart: always
    volumes:
      - ./config:/config
      - ./state:/state
```

The container image will use `/config/config.json` as the default configuration file and `/state/state.json` as the default state file.

`network_mode: host` is required so that Respotter can perform privileged socket operations when crafting and sniffing UDP network packets.

By bind mounting those locations to a local directory, you can edit `config.json` to include your arguments and persist `state.json` across container restarts to remember which hosts have already triggered alerts.

## Configuration

There are various configuration options you can set when launching Respotter. You can set these options in `config.json` or pass them in as a command line argument (use the `-h` flag to see all command line flags).

The order of precedence for configuration overrides is:

Defaults < Config File < CLI Arguments

Each option is described in detail below:

| Variable | Default | Description |
| -------- | ------- | ----------- |
| __delay__ | `30` | time in seconds to wait between sending scans for Responder |
| __discord_webhook__ | `""` | URL for Discord webhook to receive alerts from Respotter |
| __exclude__ | `""` | comma separated list of protocols to exclude from Responder scans -- options are `llmnr,mdns,nbns` |
| __hostname__ | `"Loremipsumdolorsitamet"` | fake hostname to query when scanning for Responder -- it's recommended to set to a more believable hostname |
| __slack_webhook__ | `""` | URL for Slack webhook to receive alerts from Respotter |
| __subnet__ | `""` | local subnet for the container host in CIDR notation -- required for Netbios (nbns) scans |
| __syslog_address__ | `""` | hostname or IP of syslog server to receive alerts from Respotter |
| __teams_webhook__ | `""` | URL for Teams webhook to receive alerts from Respotter |
| __timeout__ | `1` | time in seconds to wait for a response to our Responder scans |
| __verbosity__ | `2` | log level (0-Critical, 1-Error, 2-Warning, 3-Informational, 4-Debug) |
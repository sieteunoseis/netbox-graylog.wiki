Welcome to the NetBox Graylog Plugin documentation!

This plugin displays recent [Graylog](https://graylog.org/) logs directly in [NetBox](https://netbox.dev/) Device and VirtualMachine detail pages, providing quick access to device logs without leaving NetBox.

## Quick Links

- [Installation](Installation)
- [Configuration](Configuration)
- [Search Behavior](Search-Behavior)
- [Permissions](Permissions)
- [Troubleshooting](Troubleshooting)
- [Changelog](https://github.com/sieteunoseis/netbox-graylog/blob/main/CHANGELOG.md)

## Features

### Logs Tab
- **Device Integration**: Adds a "Logs" tab to Device detail pages
- **VM Integration**: Also works on VirtualMachine detail pages
- **Real-time Display**: Shows recent logs from Graylog

### Time Range Selection
- **Quick Buttons**: 5 minutes, 15 minutes, 1 hour, 4 hours, 24 hours, 7 days
- **Configurable Default**: Set your preferred default time range

### Smart Search
- **Hostname First**: Searches by device hostname (source field)
- **IP Fallback**: Automatically tries primary IP if no hostname results
- **Configurable Field**: Choose between `source` or `gl2_remote_ip`

### Performance
- **Caching**: Reduces API calls to Graylog with configurable timeout
- **Error Handling**: Graceful degradation when Graylog is unavailable
- **Configurable Limit**: Control how many log entries to display

## Requirements

| Component | Version |
|-----------|---------|
| NetBox | 4.0+ |
| Python | 3.10+ |
| Graylog | 4.0+ |

> **Note:** This plugin is developed and tested exclusively on NetBox 4.x. It is **not compatible** with NetBox 3.x due to API and model changes.

## Quick Start

1. Install the plugin:
   ```bash
   pip install netbox-graylog
   ```

2. Add to NetBox configuration:
   ```python
   PLUGINS = ['netbox_graylog']

   PLUGINS_CONFIG = {
       'netbox_graylog': {
           'graylog_url': 'http://graylog:9000',
           'graylog_api_token': 'your-api-token-here',
       }
   }
   ```

3. Restart NetBox

4. Navigate to any Device or VM and click the **Logs** tab

## Screenshots

### Settings Page
![Settings](https://raw.githubusercontent.com/sieteunoseis/netbox-graylog/main/screenshots/netbox-graylog-settings.png)

### Logs Tab
![Logs Tab](https://raw.githubusercontent.com/sieteunoseis/netbox-graylog/main/screenshots/netbox-graylog-logs.png)

## Graylog API Token Setup

1. Log into Graylog as an admin user
2. Go to **System** → **Users and Teams** → **Your User**
3. Click **Edit Tokens**
4. Create a new token with permissions:
   - `searches:relative`
   - `streams:read` (if filtering by stream)

## Support

- **Issues**: [GitHub Issues](https://github.com/sieteunoseis/netbox-graylog/issues)
- **Discussions**: [GitHub Discussions](https://github.com/sieteunoseis/netbox-graylog/discussions)

## Credits

Inspired by the [LibreNMS Graylog integration](https://docs.librenms.org/Extensions/Graylog/).

## License

This plugin is licensed under the [Apache License 2.0](https://github.com/sieteunoseis/netbox-graylog/blob/main/LICENSE).

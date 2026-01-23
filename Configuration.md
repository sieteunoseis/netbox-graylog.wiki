# Configuration

Add the plugin to your NetBox configuration file (`configuration.py` or `plugins.py`):

```python
PLUGINS = [
    'netbox_graylog',
]

PLUGINS_CONFIG = {
    'netbox_graylog': {
        # Required: Graylog API URL
        'graylog_url': 'http://graylog:9000',

        # Required: Graylog API token
        'graylog_api_token': 'your-api-token-here',

        # Optional settings with defaults:
        'log_limit': 50,           # Max logs to display
        'time_range': 3600,        # Default time range in seconds (1 hour)
        'timeout': 10,             # API timeout in seconds
        'cache_timeout': 60,       # Cache duration in seconds
        'search_field': 'source',  # Field to search (source or gl2_remote_ip)
        'use_fqdn': True,          # Use FQDN for hostname matching
        'fallback_to_ip': True,    # Try primary IP if hostname not found
    }
}
```

## Required Settings

| Setting | Description |
|---------|-------------|
| `graylog_url` | Full URL to your Graylog instance (e.g., `http://graylog:9000`) |
| `graylog_api_token` | API token for Graylog authentication |

## Optional Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `log_limit` | 50 | Maximum number of log entries to display |
| `time_range` | 3600 | Default time range in seconds (1 hour) |
| `timeout` | 10 | API request timeout in seconds |
| `cache_timeout` | 60 | How long to cache API responses (seconds) |
| `search_field` | `source` | Field to search (`source` or `gl2_remote_ip`) |
| `use_fqdn` | True | Use FQDN for hostname matching |
| `fallback_to_ip` | True | Try primary IP if hostname search returns no results |

## Creating a Graylog API Token

1. Log into Graylog as an admin user
2. Go to **System** → **Users and Teams** → **Your User**
3. Click **Edit Tokens**
4. Create a new token with these permissions:
   - `searches:relative` - Required for log searches
   - `streams:read` - Optional, for filtering by stream

## Environment Variables

For security, use environment variables for sensitive values:

```python
import os

PLUGINS_CONFIG = {
    'netbox_graylog': {
        'graylog_url': os.environ.get('GRAYLOG_URL'),
        'graylog_api_token': os.environ.get('GRAYLOG_API_TOKEN'),
    }
}
```

## Docker Network

If running NetBox and Graylog in Docker, ensure both containers are on the same network:

```yaml
# docker-compose.override.yml
networks:
  default:
    external:
      name: graylog_network
```

## Verifying Configuration

Navigate to **Plugins > Graylog > Settings** to view current configuration and test the connection.

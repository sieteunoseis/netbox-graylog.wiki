# Troubleshooting

## Common Issues

### Tab Not Showing

**Symptoms:** The Logs tab doesn't appear on device pages.

**Causes:**
1. Plugin not properly installed
2. Plugin not in `PLUGINS` list

**Solutions:**
- Verify the plugin is listed in `PLUGINS`
- Restart NetBox after configuration changes
- Check for import errors in logs

### No Logs Appearing

**Symptoms:** Tab appears but shows "No logs found".

**Causes:**
1. Device name doesn't match Graylog `source` field
2. No logs in the selected time range
3. FQDN/shortname mismatch
4. Graylog connection issues

**Solutions:**
- Verify the device name matches the `source` field in Graylog
- Expand the time range (try 24h or 7d)
- Try disabling `use_fqdn` if devices use shortnames
- Enable `fallback_to_ip` and assign a primary IP
- Check Graylog connection in Settings

See [Search Behavior](Search-Behavior) for detailed search strategies.

### Connection Errors

**Symptoms:** "Connection refused" or "Timeout" errors.

**Causes:**
1. Graylog URL incorrect or unreachable
2. Network/firewall blocking access
3. Docker network issues

**Solutions:**
- Verify `graylog_url` is accessible from NetBox container
- Test connectivity: `curl http://graylog:9000/api`
- For Docker, ensure both containers are on the same network
- Increase `timeout` value for slow networks

### Authentication Errors

**Symptoms:** "401 Unauthorized" or "403 Forbidden" errors.

**Causes:**
1. Invalid API token
2. Token doesn't have required permissions
3. Token expired or deleted

**Solutions:**
- Verify the API token is valid in Graylog
- Check token has `searches:relative` permission
- Generate a new token if needed

### Stale Data / Cache Issues

**Symptoms:** Logs appear outdated or don't reflect recent activity.

**Causes:**
1. API responses are cached (default: 60 seconds)

**Solutions:**
- Wait for cache to expire
- Reduce `cache_timeout` in configuration
- Clear Django cache:
  ```bash
  python manage.py shell -c "from django.core.cache import cache; cache.clear()"
  ```

## Checking Logs

### NetBox Container Logs

```bash
docker-compose logs -f netbox
```

### Enable Debug Logging

```python
# In configuration.py
LOGGING = {
    'version': 1,
    'handlers': {
        'console': {'class': 'logging.StreamHandler'},
    },
    'loggers': {
        'netbox_graylog': {
            'handlers': ['console'],
            'level': 'DEBUG',
        },
    },
}
```

## Testing Graylog Connection

### From NetBox Container

```bash
docker exec -it netbox python manage.py shell
```

```python
from netbox_graylog.graylog_client import get_client
client = get_client()
if client:
    result = client.test_connection()
    print(result)
```

### Using curl

```bash
# Test Graylog API connectivity
curl -u "token:YOUR_API_TOKEN" \
  "http://graylog:9000/api/system"

# Test search endpoint
curl -u "token:YOUR_API_TOKEN" \
  "http://graylog:9000/api/search/universal/relative?query=*&range=300&limit=1"
```

## Settings Page

Navigate to **Plugins > Graylog > Settings** to:

- View current configuration
- Test API connectivity
- See cache statistics

## Getting Help

- **Issues:** [GitHub Issues](https://github.com/sieteunoseis/netbox-graylog/issues)
- **Discussions:** [GitHub Discussions](https://github.com/sieteunoseis/netbox-graylog/discussions)

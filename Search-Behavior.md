# Search Behavior

The plugin uses a multi-step search strategy to find logs for a device.

## Search Strategy

The plugin searches for logs in this order:

1. **Hostname search**: `source:{device.name}`
2. **IP fallback** (if enabled and no results): `gl2_remote_ip:{primary_ip}`
3. **Source IP fallback**: `source:{primary_ip}`

## Configuration Options

### `search_field`

Controls which Graylog field to search:

| Value | Graylog Field | Use Case |
|-------|---------------|----------|
| `source` | `source` | Devices sending logs with hostname as source |
| `gl2_remote_ip` | `gl2_remote_ip` | Devices identified by sending IP |

### `use_fqdn`

Controls hostname format:

| Value | Behavior |
|-------|----------|
| `True` | Uses full hostname (e.g., `switch01.example.com`) |
| `False` | Uses short hostname (e.g., `switch01`) |

### `fallback_to_ip`

Enables IP-based search when hostname search returns no results:

| Value | Behavior |
|-------|----------|
| `True` | Try primary IP if hostname not found |
| `False` | Only search by hostname |

## Time Range Options

The Logs tab provides quick time range buttons:

| Button | Time Range |
|--------|------------|
| 5m | Last 5 minutes |
| 15m | Last 15 minutes |
| 1h | Last 1 hour |
| 4h | Last 4 hours |
| 24h | Last 24 hours |
| 7d | Last 7 days |

The default time range is configurable via `time_range` setting (in seconds).

## Query Examples

### Hostname Search
```
source:"switch01.example.com"
```

### IP Search
```
gl2_remote_ip:"10.0.0.1"
```

### Combined Search (OR)
```
source:"switch01" OR gl2_remote_ip:"10.0.0.1"
```

## Matching Tips

### Ensure Hostname Matches

Check that the device name in NetBox matches the `source` field in Graylog:

1. View a sample log message in Graylog
2. Note the value in the `source` field
3. Update the device name in NetBox to match

### Check FQDN vs Short Name

If logs show `switch01` but NetBox has `switch01.example.com`:
- Set `use_fqdn: False` in configuration, OR
- Update device names to match Graylog

### Use IP Fallback

If device names don't match but IPs do:
- Enable `fallback_to_ip: True`
- Ensure devices have primary IPs assigned in NetBox

## Troubleshooting

### No Logs Found

1. Verify the device name matches the Graylog `source` field
2. Check if logs exist for the time range
3. Enable `fallback_to_ip` and assign a primary IP
4. Try different `use_fqdn` setting

### Wrong Logs Showing

1. Make device names unique to avoid matching wrong devices
2. Use specific hostname patterns
3. Consider using IP-based search for better accuracy

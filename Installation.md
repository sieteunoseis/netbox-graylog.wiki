# Installation

## Requirements

| Component | Version |
|-----------|---------|
| NetBox | 4.0+ |
| Python | 3.10+ |
| Graylog | 4.0+ with API access |

> **Note:** This plugin is developed and tested exclusively on NetBox 4.x. It is not compatible with NetBox 3.x.

## From PyPI (Recommended)

```bash
pip install netbox-graylog
```

## From Source

```bash
git clone https://github.com/sieteunoseis/netbox-graylog.git
cd netbox-graylog
pip install -e .
```

## Docker Installation

Add to your NetBox Docker requirements file:

```bash
# requirements-extra.txt
netbox-graylog
```

Or for development, mount the plugin directly:

```yaml
# In docker-compose.override.yml
volumes:
  - /path/to/netbox-graylog:/opt/netbox/netbox/netbox_graylog
```

## Post-Installation

After installing:

1. Add the plugin to your NetBox configuration (see [Configuration](Configuration))
2. Create a Graylog API token
3. Restart NetBox
4. Navigate to any Device or VirtualMachine and click the **Logs** tab

## Upgrading

```bash
pip install --upgrade netbox-graylog
```

Then restart NetBox.

## Verifying Installation

Check that the plugin is loaded:

```python
# From Django shell (python manage.py shell)
from netbox_graylog import __version__
print(__version__)
```

Or check the NetBox admin interface under Plugins.

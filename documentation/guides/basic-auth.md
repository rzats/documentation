---
title: Basic Authentication
description: Learn how to configure and use HTTP Basic Authentication with QuestDB for secure access to the database.
---

import Screenshot from "@theme/Screenshot"

QuestDB supports HTTP Basic Authentication. Although more advanced methods of authentication are recommended for production, this is a simple way to secure your instance by requiring username and password credentials for access.

## Configuring Basic Authentication

To enable basic authentication, you need to configure it in your `server.conf` file by uncommenting the following lines:

```properties
# Enable HTTP server (if not already enabled)
http.enabled=true
http.net.bind.to=0.0.0.0:9000

# Uncomment to enable HTTP Basic authentication
http.user=admin
http.password=quest
```

:::warning
**Always** change these default credentials - they are publically known and should never be used!
:::

### Custom Credentials

You can set custom credentials by modifying the `server.conf` file:

```properties
# Custom credentials
http.user=myuser
http.password=mypassword
```

However, hardcoding credentials in config files is not a recommended practice - they're stored in plain text and likely to be committed into version control by accident, as well as create other security risks. For better security, consider using environment variables for credentials instead:

```bash
export QDB_HTTP_USER=myuser
export QDB_HTTP_PASSWORD=mypassword
```

:::info
QuestDB uses a specific format for environment variables: `QDB_<KEY_OF_THE_PROPERTY>`, where the configuration key is converted to uppercase with periods replaced by underscores. For HTTP authentication, use `QDB_HTTP_USER` and `QDB_HTTP_PASSWORD`.

For more details on environment variable configuration, see the [Configuration documentation](/docs/configuration/#environment-variables).
:::

## Using Basic Authentication

### With HTTP API

When making HTTP requests to QuestDB, include the credentials in the `Authorization` header:

```bash
curl -u myuser:mypassword "http://localhost:9000/exec?query=SELECT * FROM my_table LIMIT 10"
```

Or with explicit Authorization header:

```bash
curl -H "Authorization: Basic bXl1c2VyOm15cGFzc3dvcmQ=" "http://localhost:9000/exec?query=SELECT * FROM my_table LIMIT 10"
```

:::info
The Base64-encoded string `bXl1c2VyOm15cGFzc3dvcmQ=` represents the credentials `myuser:mypassword`. In HTTP Basic Authentication, credentials are encoded as `username:password` in Base64 format.
:::

### With Python Client

```python
import requests
from requests.auth import HTTPBasicAuth

# Using requests with basic auth
response = requests.get(
    "http://localhost:9000/exec",
    params={"query": "SELECT * FROM my_table LIMIT 10"},
    auth=HTTPBasicAuth("myuser", "mypassword")
)

print(response.json())
```

### With JavaScript/Node.js

```javascript
const axios = require('axios');

// Using axios with basic auth
  const response = await axios.get('http://localhost:9000/exec', {
    params: { query: 'SELECT * FROM my_table LIMIT 10' },
    auth: {
      username: 'myuser',
      password: 'mypassword'
    }
  });

console.log(response.data);
```

### With InfluxDB Clients

When using InfluxDB clients with QuestDB, you can pass the credentials:

```python
from influxdb_client import InfluxDBClient

# Create client with basic auth
client = InfluxDBClient(
    url="http://localhost:9000",
    username="myuser",
    password="mypassword"
)

# Use the client for writes
write_api = client.write_api()
```

## Web Console Access

When basic authentication is enabled, accessing the web console at `http://localhost:9000` will prompt for credentials:

<Screenshot
  alt="QuestDB web console login prompt"
  src="images/docs/auth/web-console-login.webp"
  width={400}
  title="Web console login prompt"
/>

Enter your configured username and password to access the web console.

## Next Steps

- Review [Security Best Practices](/docs/guides/architecture/security/) for a comprehensive guide
- Explore [TLS Configuration](/docs/operations/tls/) for encrypted connections (Enterprise-exclusive)
- Check out [Role-Baced Access Control](/docs/operations/rbac/) for a more advanced security setup (Enterprise-exclusive)

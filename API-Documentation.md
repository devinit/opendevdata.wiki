# API

***

## Overview

This describes the resources that make up the official Open Dev Data API v1. If you have any problems, please contact support by [creating an issue.](https://github.com/devinit/opendevdata/issues/new).

1. Current Version
2. Schema
3. Parameters
4. Root Endpoint
5. Client Errors
6. HTTP Redirects
7. HTTP Verbs
8. Authentication
9. Hypermedia
10. Pagination
11. Rate Limiting
12. User Agent Required
13. Conditional requests
14. Cross Origin Resource Sharing
15. JSON-P Callbacks


### 1. Current Version
By default, all requests receive the **v1** version of the API. We encourage you to 
explicitly request this version via the `Accept` header.

```code
Accept: application/vnd.opendevdata.v1
```

### 2. Schema

All API access is over HTTP (soon we'll move to HTTPS), and access from the `api.opendevdata.ug`. 
All data is sent and received as JSON.
All timestamps are returned in ISO 8601 format:

```code
YYYY-MM-DDTHH:MM:SSz
```
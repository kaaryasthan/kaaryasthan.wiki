# User Registration

```shell
curl "https://example.com/api/v1/register"
  -X POST
  -d '{"name": "Joe Smith", "email": "joe.smith@example.com", "password": "secret"}'
```

# Authentication

```shell
curl "https://example.com/api/v1/authorize"
  -X GET
  -H "Authorization: <email>:<password>"
```

The above API call returns the access token (JWT) as a JSON.

```json
{
  "access_token": "[JWT...]",
}
```

# Email Verification

```shell
curl "https://example.com/api/v1/verify_email"
  -X POST
  -d '{"code": "<verification code>"}'
```

# Initiate Reset Password

```shell
curl "https://example.com/api/v1/initiate_reset_password"
  -X POST
  -d '{"email": "joe.smith@example.com"}'
```

# Reset Password

```shell
curl "https://example.com/api/v1/reset_password"
  -X POST
  -d '{"secret": "<secret code>", "email": "joe.smith@example.com", "password": "<secret>"}'
```

# Generate API Key and Secret

```shell
curl "https://example.com/api/v1/users/<ID>/keys"
  -X POST
  -H 'Authorization: Bearer <JWT...>'
  -d '{"purpose": "<Purpose>"}'
```

The above API call returns the API key and secret.

```json
{
  "api_key": "[...]",
  "api_secret": "[...]"
}
```

# Revoke API Key

```shell
curl "https://example.com/api/v1/users/<ID>/keys/<API-KEY>"
  -X DELETE
  -H 'Authorization: Bearer <JWT...>'
```

# List API Keys

```shell
curl "https://example.com/api/v1/users/<ID>/keys"
  -X GET
  -H 'Authorization: Bearer <JWT...>'
```
```
{
  "links": {
    "self": "https://example.com/api/v1/users/3245/keys"
  },
  "data": [{
    "type": "keys",
    "id": 1,
    "attributes": {
      "purpose": "Some purpose"
    },
    "links": {
      "self": "https://example.com/api/v1/users/3245/keys/1"
    },
  },
  {
    "type": "keys",
    "id": 2,
    "attributes": {
      "purpose": "Some other purpose"
    },
    "links": {
      "self": "https://example.com/api/v1/users/3245/keys/2"
    },
  }]   
}
```
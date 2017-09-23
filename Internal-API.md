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


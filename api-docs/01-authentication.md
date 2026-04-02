# Authentication API

Authentication endpoints for user login, logout, and token management.

## Base URL

```
https://app.bmdrm.com
```

## Endpoints

### POST /login

Authenticate a user and receive access tokens.

**Request Body:**

```json
{
  "email": "user@example.com",
  "password": "your_password",
  "twoFactorCode": "",
  "twoFactorRecoveryCode": ""
}
```

**Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| email | string | Yes | User's email address |
| password | string | Yes | User's password |
| twoFactorCode | string | No | 2FA code if enabled (empty string if not used) |
| twoFactorRecoveryCode | string | No | 2FA recovery code (empty string if not used) |

**Response (200 OK):**

```json
{
  "tokenType": "Bearer",
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 3600,
  "refreshToken": "def50200a1b2c3d4e5f6..."
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| tokenType | string | Token type (always "Bearer") |
| accessToken | string | JWT access token for API requests |
| expiresIn | integer | Token lifetime in seconds (typically 3600 = 1 hour) |
| refreshToken | string | Token used to refresh expired access tokens |

**Error Responses:**

- **400 Bad Request**: Invalid request format
- **401 Unauthorized**: Invalid email or password
- **429 Too Many Requests**: Rate limit exceeded

**Example:**

```python
import requests

response = requests.post(
    "https://app.bmdrm.com/login",
    json={
        "email": "user@example.com",
        "password": "your_password",
        "twoFactorCode": "",
        "twoFactorRecoveryCode": ""
    }
)

if response.status_code == 200:
    data = response.json()
    access_token = data["accessToken"]
    refresh_token = data["refreshToken"]
    print(f"Login successful! Token expires in {data['expiresIn']} seconds")
else:
    print(f"Login failed: {response.status_code}")
```

---

### POST /refresh

Refresh an expired access token using a refresh token.

**Request Body:**

```json
{
  "refreshToken": "def50200a1b2c3d4e5f6..."
}
```

**Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| refreshToken | string | Yes | The refresh token from login response |

**Response (200 OK):**

```json
{
  "tokenType": "Bearer",
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 3600,
  "refreshToken": "def50200a1b2c3d4e5f6..."
}
```

**Response Fields:**

Same as login response. A new refresh token is provided.

**Error Responses:**

- **400 Bad Request**: Invalid request format
- **401 Unauthorized**: Invalid or expired refresh token

**Example:**

```python
response = requests.post(
    "https://app.bmdrm.com/refresh",
    json={"refreshToken": refresh_token}
)

if response.status_code == 200:
    data = response.json()
    new_access_token = data["accessToken"]
    new_refresh_token = data["refreshToken"]
    print("Token refreshed successfully!")
else:
    print("Refresh failed - user must login again")
```

**Best Practices:**

- Refresh tokens proactively before expiration (5 minutes before)
- Store new refresh token after each refresh
- Clear credentials and require re-login if refresh fails
- Implement automatic retry with refresh on 401 responses

---

### GET /api/ApiKey

Retrieve API keys for the authenticated user.

**Headers:**

```
Authorization: Bearer {accessToken}
```

**Response (200 OK):**

```json
[
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "subscriptionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "key": "bmdrm_live_abc123def456...",
    "signature": "sig_abc123def456...",
    "name": "Production Key",
    "description": "API key for production environment",
    "createdAt": "2026-03-15T10:30:00Z",
    "expireAt": "2027-03-15T10:30:00Z"
  }
]
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| id | string (UUID) | Unique identifier for the API key |
| subscriptionId | string (UUID) | Associated subscription ID |
| key | string | The API key for upload operations |
| signature | string | API key signature for verification |
| name | string | User-defined name for the key |
| description | string | User-defined description |
| createdAt | string | ISO 8601 timestamp of creation |
| expireAt | string | ISO 8601 timestamp of expiration |

**Error Responses:**
**Example:**

```python
headers = {"Authorization": f"Bearer {access_token}"}
response = requests.get(
    "https://app.bmdrm.com/api/ApiKey",
    headers=headers
)

if response.status_code == 200:
    keys = response.json()
    if keys:
        api_key = keys[0]["key"]
        key_name = keys[0]["name"]
        expires_at = keys[0]["expireAt"]
        print(f"Using API key: {api_key[:20]}...")
        print(f"Key name: {key_name}")
        print(f"Expires at: {expires_at}")
else:
    print("No API keys found - generate one in the web app")
```

**Important Notes:**

- API keys have an expiration date (`expireAt`)
- Check expiration before using the key
- Generate new keys before expiration
- Multiple keys can exist per user (array response)
```
if response.status_code == 200:
    keys = response.json()
    if keys:
        api_key = keys[0]["key"]
        print(f"Using API key: {api_key[:20]}...")
else:
    print("No API keys found - generate one in the web app")
```

---

## Authentication Flow Diagram

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │
       │ POST /login
       │ {email, password}
       ▼
┌─────────────┐
│   Server    │
└──────┬──────┘
       │
       │ 200 OK
       │ {accessToken, refreshToken, expiresIn}
       ▼
┌─────────────┐
│   Client    │ Store tokens securely
└──────┬──────┘
       │
       │ GET /api/videos
       │ Authorization: Bearer {accessToken}
       ▼
┌─────────────┐
│   Server    │
└──────┬──────┘
       │
       │ 401 Unauthorized (token expired)
       ▼
┌─────────────┐
│   Client    │ POST /refresh {refreshToken}
└──────┬──────┘
       │
       │ 200 OK
       │ {new accessToken, new refreshToken}
       ▼
┌─────────────┐
│   Client    │ Retry original request with new token
└─────────────┘
```

## Security Best Practices

1. **Never log tokens** - Tokens are sensitive credentials
2. **Use HTTPS only** - Never send tokens over HTTP
3. **Store securely** - Use system keychain/credential manager
4. **Implement token refresh** - Handle 401 responses automatically
5. **Clear on logout** - Remove all stored credentials
6. **Validate expiration** - Check token expiry before requests
7. **Handle refresh failures** - Require re-login if refresh fails
8. **Remember me option** - Let users choose credential persistence

## Token Lifecycle

- **Access Token**: Valid for 1 hour (3600 seconds)
- **Refresh Token**: Valid for extended period (typically 30 days)
- **Expiration Buffer**: Refresh 5 minutes before expiration
- **Refresh on 401**: Automatically refresh and retry on unauthorized responses

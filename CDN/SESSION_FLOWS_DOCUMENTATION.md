# BMDRM Video Session API Documentation

## Overview

This document describes how to obtain video sessions from the Load Balancer and use the returned data to access video content on Edge servers.

---

## Table of Contents

1. [Session URL Flow](#session-url-flow)
2. [Session Data Flow](#session-data-flow)
3. [Edge Server Interactions](#edge-server-interactions)
4. [API Reference Summary](#api-reference-summary)

---

## Session URL Flow

### Purpose
Returns a complete URL to the Edge server's player interface. Suitable for web browsers where you want to redirect users directly to the player.

### Endpoint
```
GET /api/sessions
```

### Request Parameters

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| videoId | GUID | Query | Yes | The unique identifier of the video |
| userId | string | Query | No | User identifier for tracking |
| apiKey | string | Header | Yes | API authentication key |

### Example Request

```bash
curl -X GET "https://cdn-lb.video-crypt.com/api/sessions?videoId=123e4567-e89b-12d3-a456-426614174000&userId=user123" \
  -H "apiKey: your_api_key_here"
```

### Response

```json
{
  "urlToEdge": "https://edge-9.video-crypt.com/player?userId=user123&subscriptionId=abc-def-ghi&sessionId=session-guid&videoId=123e4567-e89b-12d3-a456-426614174000&nonce=random-nonce&date=1234567890&signature=signed-data"
}
```

### Response Fields

- **urlToEdge**: Complete URL to redirect the user to the Edge player

### Usage Flow

```
Client Application
    │
    ├─> 1. Request session URL from LB
    │      GET /api/sessions?videoId=xxx&userId=yyy
    │      Header: apiKey: your_key
    │
    ├─> 2. Receive complete URL
    │      { "urlToEdge": "https://edge-9.video-crypt.com/player?..." }
    │
    └─> 3. Redirect user to the URL
           Browser navigates to Edge player
```

### Error Responses

- **401 Unauthorized**: Invalid API Key or Video not found
- **500 Internal Server Error**: Server error during session generation

---

## Session Data Flow

### Purpose
Returns raw session data that you can use to construct your own requests to the Edge server. Suitable for custom player implementations or mobile apps.

### Endpoint
```
GET /api/v2.0/sessions
```

### Request Parameters

| Parameter | Type | Location | Required | Description |
|-----------|------|----------|----------|-------------|
| videoId | GUID | Query | Yes | The unique identifier of the video |
| userId | string | Query | No | User identifier for tracking |
| apiKey | string | Header | Yes | API authentication key |

### Example Request

```bash
curl -X GET "https://cdn-lb.video-crypt.com/api/v2.0/sessions?videoId=123e4567-e89b-12d3-a456-426614174000&userId=user123" \
  -H "apiKey: your_api_key_here"
```

### Response

```json
{
  "edge": "https://edge-9.video-crypt.com",
  "videoId": "123e4567-e89b-12d3-a456-426614174000",
  "signature": "base64-encoded-signature",
  "userId": "user123",
  "subscriptionId": "abc-def-ghi",
  "sessionId": "session-guid",
  "nonce": "random-nonce-32-chars",
  "date": 1234567890
}
```

### Response Fields

- **edge**: Base URL of the assigned Edge server
- **videoId**: The video identifier
- **signature**: Cryptographic signature for request validation
- **userId**: User identifier
- **subscriptionId**: Subscription identifier
- **sessionId**: Unique session identifier
- **nonce**: Random nonce for replay protection
- **date**: Unix timestamp of session creation

### Usage Flow

```
Client Application
    │
    ├─> 1. Request session data from LB
    │      GET /api/v2.0/sessions?videoId=xxx&userId=yyy
    │      Header: apiKey: your_key
    │
    ├─> 2. Receive session data
    │      { edge, videoId, signature, userId, ... }
    │
    └─> 3. Use data to access Edge server
           See "Edge Server Interactions" section
```

### Error Responses

- **401 Unauthorized**: Invalid API Key, Video not found, or Invalid Signature
- **500 Internal Server Error**: Server error during session generation

---

## Edge Server Interactions

Once you have session data from the Load Balancer, you can interact with the Edge server in different ways:

### Option 1: Web Player (Browser)

Navigate to the player endpoint with session parameters:

```
GET {edge}/player?videoId={videoId}&userId={userId}&subscriptionId={subscriptionId}&sessionId={sessionId}&nonce={nonce}&signature={signature}&date={date}
```

**Example:**
```
https://edge-9.video-crypt.com/player?videoId=123e4567-e89b-12d3-a456-426614174000&userId=user123&subscriptionId=abc-def&sessionId=session-guid&nonce=random-nonce&signature=base64-sig&date=1234567890
```

This loads the HTML player interface with embedded Shaka Player.

### Option 2: Mobile SDK Integration

For mobile applications using the BMDRM Mobile SDK, simply pass the complete session response from the Load Balancer directly to the SDK initialization method. The SDK handles all Edge server communication, DRM configuration, and playback automatically.

## Conclusion

This documentation covers two main flows for obtaining video sessions:

1. **Session URL Flow**: Best for web browsers, returns complete player URL for direct navigation
2. **Session Data Flow**: Best for custom implementations, returns raw session data for flexible integration

Choose the flow that best matches your use case and implementation requirements.


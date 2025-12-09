# BMDRM Video Session API Documentation

## Overview

This document describes how to obtain video sessions from the Load Balancer and use the returned data to access video content on Edge servers.

---

## Table of Contents

1. [Session URL Flow](#session-url-flow)
2. [Session Data Flow](#session-data-flow)
3. [Edge Server Interactions](#edge-server-interactions)
4. [Session Data Structure](#session-data-structure)
5. [Best Practices](#best-practices)
6. [Troubleshooting](#troubleshooting)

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
curl -X GET "https://lb.video-crypt.com/api/sessions?videoId=123e4567-e89b-12d3-a456-426614174000&userId=user123" \
  -H "apiKey: your_api_key_here"
```

### Response

```json
{
  "urlToEdge": "https://edge1.video-crypt.com/player?userId=user123&subscriptionId=abc-def-ghi&sessionId=session-guid&videoId=123e4567-e89b-12d3-a456-426614174000&nonce=random-nonce&date=1234567890&signature=signed-data"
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
    │      { "urlToEdge": "https://edge1.video-crypt.com/player?..." }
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
curl -X GET "https://lb.video-crypt.com/api/v2.0/sessions?videoId=123e4567-e89b-12d3-a456-426614174000&userId=user123" \
  -H "apiKey: your_api_key_here"
```

### Response

```json
{
  "edge": "https://edge1.video-crypt.com",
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
https://edge1.video-crypt.com/player?videoId=123e4567-e89b-12d3-a456-426614174000&userId=user123&subscriptionId=abc-def&sessionId=session-guid&nonce=random-nonce&signature=base64-sig&date=1234567890
```

This loads the HTML player interface with embedded Shaka Player.

### Option 2: Mobile Player Initialization

For custom mobile players, initialize with the Edge server:

#### Endpoint
```
GET {edge}/api/MobilePlayer/init
```

#### Request Parameters

All parameters from the session response:

| Parameter | Type | Location | Required |
|-----------|------|----------|----------|
| videoId | GUID | Query | Yes |
| userId | string | Query | Yes |
| subscriptionId | GUID | Query | Yes |
| sessionId | GUID | Query | Yes |
| nonce | string | Query | Yes |
| signature | string | Query | Yes |
| date | long | Query | Yes |

#### Example Request

```bash
curl -X GET "https://edge1.video-crypt.com/api/MobilePlayer/init?videoId=123e4567-e89b-12d3-a456-426614174000&userId=user123&subscriptionId=abc-def&sessionId=session-guid&nonce=random-nonce&signature=base64-sig&date=1234567890"
```

#### Response

```json
{
  "kid": "123e4567-e89b-12d3-a456-426614174000",
  "edgeName": "edge1.video-crypt.com",
  "userData": [1, 2, 3, 4, ...],
  "token": "session-token",
  "drmServerUrl": "https://edge1.video-crypt.com/token/widevine",
  "fairplayDrmServerUrl": "https://edge1.video-crypt.com/token/fairplay/license",
  "fairplayCertificateUrl": "https://edge1.video-crypt.com/token/fairplay/cert",
  "watermark": {
    "text": "user123",
    "position": "top-right",
    "opacity": 0.5
  }
}
```

#### Response Fields

- **kid**: Key ID for DRM
- **edgeName**: Edge server hostname
- **userData**: Encrypted user data for watermarking
- **token**: Session token for subsequent requests
- **drmServerUrl**: Widevine license server URL
- **fairplayDrmServerUrl**: FairPlay license server URL
- **fairplayCertificateUrl**: FairPlay certificate URL
- **watermark**: Watermark configuration (if enabled)

### Option 3: Direct Manifest Access

Access video manifests directly using the token:

#### Widevine (DASH)
```
GET {edge}/{token}/widevine/h264.mpd
```

#### PlayReady (DASH)
```
GET {edge}/{token}/playready/h264.mpd
```

#### FairPlay (HLS)
```
GET {edge}/{token}/fairplay/h264.m3u8
```

**Example:**
```bash
curl -X GET "https://edge1.video-crypt.com/session-token/widevine/h264.mpd"
```

### Option 4: Segment Access

Access individual video segments:

```
GET {edge}/{token}/{drm-type}/{resolution}/{segment-file}
```

**Example:**
```
https://edge1.video-crypt.com/session-token/widevine/1080p/segment-00001.m4s
```

---

## Session Data Structure

### SessionResponse (from LB)

```csharp
public class SessionResponse
{
    public required string Edge { get; set; }
    public required Guid VideoId { get; set; }
    public required string Signature { get; set; }
    public required string UserId { get; set; }
    public required string SubscriptionId { get; set; }
    public required Guid SessionId { get; set; }
    public required string Nonce { get; set; }
    public required long Date { get; set; }
}
```

### MobilePlayerInitResponse (from Edge)

```csharp
public class MobilePlayerInitResponse
{
    public required Guid Kid { get; set; }
    public required string? EdgeName { get; set; }
    public required byte[] UserData { get; set; }
    public required string Token { get; set; }
    public required string DrmServerUrl { get; set; }
    public required string FairplayDrmServerUrl { get; set; }
    public required string FairplayCertificateUrl { get; set; }
    public WaterMark? Watermark { get; set; }
}
```

### SessionInfo (stored in Edge grain)

```csharp
public class SessionInfo
{
    public Guid sessionId { get; set; }
    public string? videoId { get; set; }
    public string? userId { get; set; }
    public string? serverIp { get; set; }
    public string? countryCode { get; set; }
    public string? sourceIp { get; set; }
    public string? platform { get; set; }
    public long? totalBandwidth { get; set; }
    public long? downloadSpeed { get; set; }
    public string? profile { get; set; }
    public long? duration { get; set; }
    public string? subscriptionId { get; set; }
    public string? serverLabel { get; set; }
    public int segmentNumber { get; set; }
    public int resolution { get; set; }
    public long segmentSize { get; set; }
    public string userAgent { get; set; }
    public string clientIp { get; set; }
}
```

---

## Session Lifecycle

### 1. Session Creation
- Client requests session from Load Balancer
- LB validates API key and video ID
- LB generates session with signature
- LB assigns Edge server
- Session stored in Orleans grain

### 2. Session Validation
- Edge server receives request with session parameters
- Edge validates signature using session data
- Edge checks session expiration
- Edge creates session grain if valid

### 3. Active Session
- Client streams video segments
- Edge tracks bandwidth, segments, resolution
- Stats collected every 5 segments (via Service Worker)
- Session info updated in grain

### 4. Session Termination
- Session expires after inactivity
- Final stats sent to Edge
- Session data persisted to database
- Grain deactivated

---

## Best Practices

### For Web Applications
1. Use **Session URL Flow** for quick integration with browser redirects
2. Use **Session Data Flow** for custom player implementations
3. Always validate session expiration on client side
4. Handle 401 errors by requesting new session

### For Mobile Applications
1. Use **Session Data Flow** for custom mobile players
2. Implement session refresh logic
3. Handle network interruptions gracefully
4. Cache session data locally with proper expiration

### Security Considerations
1. Never expose API keys in client code
2. Use HTTPS for all requests
3. Validate signatures on Edge server
4. Implement rate limiting on session requests
5. Monitor for suspicious session patterns
6. Rotate API keys regularly

### Performance Optimization
1. Cache session data locally (with expiration)
2. Reuse sessions when possible
3. Implement adaptive bitrate streaming
4. Monitor bandwidth and adjust quality
5. Use Service Worker for efficient stats collection

---

## Troubleshooting

### Common Issues

#### "Invalid API Key"
- Verify API key is correct
- Check API key is sent in header (not query)
- Ensure API key has access to the video

#### "Video not found"
- Verify video ID is correct GUID format
- Check video exists in system
- Ensure video is published/active

#### "Invalid Signature"
- Session may have expired
- Request new session from LB
- Check system clock synchronization

#### "Session expired"
- Sessions have limited lifetime
- Request new session from LB
- Implement automatic session refresh

---

## API Reference Summary

### Load Balancer Endpoints

| Endpoint | Method | Purpose | Auth |
|----------|--------|---------|------|
| `/api/sessions` | GET | Get session URL | API Key |
| `/api/v2.0/sessions` | GET | Get session data | API Key |

### Edge Server Endpoints

| Endpoint | Method | Purpose | Auth |
|----------|--------|---------|------|
| `/player` | GET | Web player | Session params |
| `/api/MobilePlayer/init` | GET | Mobile init | Session params |
| `/{token}/{drm}/h264.mpd` | GET | DASH manifest | Token |
| `/{token}/{drm}/h264.m3u8` | GET | HLS manifest | Token |
| `/{token}/{drm}/{res}/{file}` | GET | Video segment | Token |
| `/api/Session` | POST | Submit stats | Token |

---

## Conclusion

This documentation covers two main flows for obtaining video sessions:

1. **Session URL Flow**: Best for web browsers, returns complete player URL for direct navigation
2. **Session Data Flow**: Best for custom implementations, returns raw session data for flexible integration

Choose the flow that best matches your use case and implementation requirements.


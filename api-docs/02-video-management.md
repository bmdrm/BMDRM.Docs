# Video Management API

Endpoints for managing videos - listing, searching, viewing details, updating, and deleting.

## Base URL

```
https://app.bmdrm.com
```

## Authentication

All endpoints require Bearer token authentication:

```
Authorization: Bearer {accessToken}
```

---

## Endpoints

### GET /api/videos

Retrieve a paginated list of videos with optional filtering.

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| pageNumber | integer | Yes | Page number (1-based) |
| pageSize | integer | Yes | Number of videos per page (1-100) |
| term | string | No | Search term (searches title and description) |
| status | string | No | Filter by status: `Ready`, `Processing`, `Pending`, `Failed`, `Uploading` |

**Example Request:**

```
GET /api/videos?pageNumber=1&pageSize=25
GET /api/videos?pageNumber=2&pageSize=50&term=tutorial
GET /api/videos?pageNumber=1&pageSize=25&status=Ready
GET /api/videos?pageNumber=1&pageSize=25&term=demo&status=Processing
```

**Response (200 OK):**

```json
{
  "items": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "status": "Ready",
      "duration": "00:03:00",
      "progress": 100,
      "views": 1250,
      "thumbnail": "https://cdn.bmdrm.com/thumbnails/abc123.jpg",
      "date": "2026-03-15T10:30:00Z",
      "title": "Introduction Video",
      "description": "Getting started tutorial",
      "tags": [
        {
          "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
          "label": "tutorial",
          "color": "#3b82f6"
        }
      ],
      "probe": "video_probe_data",
      "subscriptionId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "currentPage": 1,
  "totalPages": 5
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| items | array | Array of video objects |
| currentPage | integer | Current page number (0-based in response) |
| totalPages | integer | Total number of pages |

**Video Object Fields:**

| Field | Type | Description |
|-------|------|-------------|
| id | string (UUID) | Unique video identifier |
| status | string | Video status: `Ready`, `Processing`, `Pending`, `Failed`, `Uploading` |
| duration | string | Video duration in HH:MM:SS format |
| progress | integer | Processing progress (0-100) |
| views | integer | Number of times video was viewed |
| thumbnail | string | URL to video thumbnail image |
| date | string | ISO 8601 timestamp of creation |
| title | string | Video title |
| description | string | Video description |
| tags | array | Array of tag objects with id, label, and color |
| probe | string | Video probe/metadata information |
| subscriptionId | string (UUID) | Associated subscription ID |

**Tag Object Fields:**

| Field | Type | Description |
|-------|------|-------------|
| id | string (UUID) | Unique tag identifier |
| label | string | Tag label/name |
| color | string | Tag color (hex format) |

**Error Responses:**

- **401 Unauthorized**: Invalid or expired token
- **400 Bad Request**: Invalid parameters

---

### GET /api/videos/{videoId}

Get detailed information for a specific video.

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| videoId | string (UUID) | Yes | The video ID |

**Example Request:**

```
GET /api/videos/550e8400-e29b-41d4-a716-446655440000
```

**Response (200 OK):**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": "Ready",
  "duration": "00:03:00",
  "progress": 100,
  "views": 1250,
  "thumbnail": "https://cdn.bmdrm.com/thumbnails/abc123.jpg",
  "date": "2026-03-15T10:30:00Z",
  "title": "Introduction Video",
  "description": "Getting started tutorial",
  "tags": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "label": "tutorial",
      "color": "#3b82f6"
    }
  ],
  "probe": {
    "streams": [
      {
        "index": 0,
        "codec_name": "h264",
        "codec_long_name": "H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10",
        "profile": "High",
        "codec_type": "video",
        "codec_time_base": "1/60",
        "codec_tag_string": "avc1",
        "codec_tag": "0x31637661",
        "width": 1920,
        "height": 1080,
        "coded_width": 1920,
        "coded_height": 1088,
        "has_b_frames": 2,
        "sample_aspect_ratio": "1:1",
        "display_aspect_ratio": "16:9",
        "pix_fmt": "yuv420p",
        "level": 40,
        "color_range": "tv",
        "color_space": "bt709",
        "color_transfer": "bt709",
        "color_primaries": "bt709",
        "chroma_location": "left",
        "field_order": "progressive",
        "timecode": "00:00:00:00",
        "refs": 1
      }
    ],
    "format": {
      "nb_streams": 2,
      "nb_programs": 0,
      "format_name": "mov,mp4,m4a,3gp,3g2,mj2",
      "format_long_name": "QuickTime / MOV",
      "start_time": "0.000000",
      "duration": "180.000000",
      "size": "52428800",
      "bit_rate": "2330000",
      "probe_score": 100,
      "tags": {
        "major_brand": "isom",
        "minor_version": "512",
        "compatible_brands": "isomiso2avc1mp41"
      }
    }
  }
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| id | string (UUID) | Unique video identifier |
| status | string | Video status |
| duration | string | Video duration in HH:MM:SS format |
| progress | integer | Processing progress (0-100) |
| views | integer | Number of views |
| thumbnail | string | Thumbnail URL |
| date | string | ISO 8601 timestamp |
| title | string | Video title |
| description | string | Video description |
| tags | array | Array of tag objects |
| probe | object | Detailed video probe information (FFmpeg format) |

**Probe Object:**

Contains detailed technical information about the video file:

- **streams**: Array of stream objects (video, audio tracks)
  - Video stream properties: codec, resolution, frame rate, color space, etc.
  - Audio stream properties: codec, sample rate, channels, etc.
- **format**: Container format information
  - Format name, duration, size, bitrate
  - Metadata tags

**Error Responses:**

- **401 Unauthorized**: Invalid or expired token
- **404 Not Found**: Video not found

---

### PUT /api/Videos/{videoId}

Update video metadata (title and description).

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| videoId | string (UUID) | Yes | The video ID |

**Request Body:**

```json
{
  "title": "Updated Video Title",
  "description": "Updated description"
}
```

**Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| title | string | Yes | New video title |
| description | string | Yes | New video description |

**Response (200 OK):**

```json
{
  "success": true,
  "message": "Video updated successfully"
}
```

**Error Responses:**

- **401 Unauthorized**: Invalid or expired token
- **404 Not Found**: Video not found
- **400 Bad Request**: Invalid request body

**Example:**

```python
import requests

headers = {"Authorization": f"Bearer {access_token}"}
response = requests.put(
    f"https://app.bmdrm.com/api/Videos/{video_id}",
    headers=headers,
    json={
        "title": "My Updated Video",
        "description": "New description here"
    }
)

if response.status_code == 200:
    print("Video updated successfully!")
```

---

### DELETE /api/Videos/{videoId}

Delete a video permanently.

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| videoId | string (UUID) | Yes | The video ID |

**Example Request:**

```
DELETE /api/Videos/550e8400-e29b-41d4-a716-446655440000
```

**Response (204 No Content):**

No response body. Success indicated by 204 status code.

**Error Responses:**

- **401 Unauthorized**: Invalid or expired token
- **404 Not Found**: Video not found
- **403 Forbidden**: User doesn't have permission to delete this video

**Example:**

```python
import requests

headers = {"Authorization": f"Bearer {access_token}"}
response = requests.delete(
    f"https://app.bmdrm.com/api/Videos/{video_id}",
    headers=headers
)

if response.status_code == 204:
    print("Video deleted successfully!")
```

**Important Notes:**

- Deletion is permanent and cannot be undone
- All associated data (thumbnails, analytics) will be deleted
- Shareable links will stop working immediately

---

### GET /api/Videos/GenerateLink

Generate a shareable link for a video.

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| videoId | string (UUID) | Yes | The video ID |

**Example Request:**

```
GET /api/Videos/GenerateLink?videoId=550e8400-e29b-41d4-a716-446655440000
```

**Response (200 OK):**

```json
{
  "link": "https://bmdrm.com/v/abc123def456",
  "message": "Link generated successfully"
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| link | string | The shareable video link |
| message | string | Success message |

**Error Responses:**

- **401 Unauthorized**: Invalid or expired token
- **404 Not Found**: Video not found
- **400 Bad Request**: Video status is not "Ready"

**Important Notes:**

- Only videos with status "Ready" can have links generated
- Links are DRM-protected and require authentication to view
- Links can be shared publicly but video content is protected

**Example:**

```python
import requests

headers = {"Authorization": f"Bearer {access_token}"}
response = requests.get(
    f"https://app.bmdrm.com/api/Videos/GenerateLink?videoId={video_id}",
    headers=headers
)

if response.status_code == 200:
    data = response.json()
    shareable_link = data["link"]
    message = data["message"]
    print(f"Shareable link: {shareable_link}")
    print(f"Message: {message}")
```

---

### GET /api/Videos/Storage/{videoId}

Get storage and bandwidth information for a specific video.

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| videoId | string (UUID) | Yes | The video ID |

**Example Request:**

```
GET /api/Videos/Storage/550e8400-e29b-41d4-a716-446655440000
```

**Response (200 OK):**

```json
{
  "storageUsed": 52428800,
  "bandwidthUsed": 157286400,
  "views": 1250,
  "lastViewed": "2026-04-01T08:30:00Z"
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| storageUsed | integer | Storage used in bytes |
| bandwidthUsed | integer | Total bandwidth consumed in bytes |
| views | integer | Number of times video was viewed |
| lastViewed | string | ISO 8601 timestamp of last view |

**Error Responses:**

- **401 Unauthorized**: Invalid or expired token
- **404 Not Found**: Video not found

---

## Video Status Values

Videos progress through these statuses:

| Status | Description |
|--------|-------------|
| Uploading | Video is currently being uploaded |
| Pending | Upload complete, waiting for processing |
| Processing | Video is being processed and encoded |
| Ready | Video is ready for viewing and sharing |
| Failed | Processing failed (requires re-upload) |

## Pagination Best Practices

1. **Default page size**: 25 videos per page
2. **Maximum page size**: 100 videos per page
3. **Cache results**: Cache pages to reduce API calls
4. **Prefetch next page**: Load next page in background for smooth UX
5. **Handle empty results**: Check if `items` array is empty

## Search Best Practices

1. **Debounce search input**: Wait 300-500ms after user stops typing
2. **Minimum search length**: Consider 2-3 character minimum
3. **Clear cache on search**: Invalidate cached results when searching
4. **Show search feedback**: Display "Searching..." indicator
5. **Handle no results**: Show helpful message when no videos match

## Filtering Best Practices

1. **Combine filters**: Use both `term` and `status` together
2. **Clear cache on filter change**: Invalidate cached results
3. **Persist filter state**: Remember user's filter preferences
4. **Show active filters**: Display which filters are applied
5. **Reset option**: Provide easy way to clear all filters

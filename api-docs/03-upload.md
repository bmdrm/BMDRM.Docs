# Upload API

Chunked video upload with resumability and parallel processing.

## Base URL

```
https://uploads.bmdrm.com/api/public/fileupload
```

**Note**: This is a different base URL from the main API.

## Authentication

Upload endpoints use API Key authentication (not Bearer tokens):

```
API-KEY: bmdrm_live_abc123def456...
Accept: text/plain
```

## Upload Flow

The upload process consists of two steps:

1. **Initialize Upload** - Register the upload job and get an upload job ID
2. **Upload Chunks** - Upload file in chunks with MD5 verification

---

## Endpoints

### POST /Init

Initialize a new video upload and receive an upload job ID.

**Headers:**

```
API-KEY: bmdrm_live_abc123def456...
Accept: text/plain
Content-Type: application/json
```

**Request Body:**

```json
{
  "totalChunks": 50,
  "fileSize": 52428800,
  "title": "My Video Title",
  "description": "Video description",
  "tags": ["tutorial", "demo"]
}
```

**Parameters:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| totalChunks | integer | Yes | Total number of chunks (calculated as `ceil(fileSize / chunkSize)`) |
| fileSize | integer | Yes | Total file size in bytes |
| title | string | Yes | Video title |
| description | string | No | Video description |
| tags | array[string] | No | Array of tags for categorization |

**Response (200 OK):**

```json
{
  "uploadJobId": "job_abc123def456",
  "status": "initialized",
  "expiresAt": "2026-04-01T12:00:00Z"
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| uploadJobId | string | Unique identifier for this upload job |
| status | string | Upload job status |
| expiresAt | string | ISO 8601 timestamp when job expires |

**Error Responses:**

- **401 Unauthorized**: Invalid API key
- **400 Bad Request**: Invalid request body
- **413 Payload Too Large**: File size exceeds limit

**Example:**

```python
import requests
import math

file_size = os.path.getsize("video.mp4")
chunk_size = 1 * 1024 * 1024  # 1 MB
total_chunks = math.ceil(file_size / chunk_size)

headers = {
    "API-KEY": api_key,
    "Accept": "text/plain",
    "Content-Type": "application/json"
}

response = requests.post(
    "https://uploads.bmdrm.com/api/public/fileupload/Init",
    headers=headers,
    json={
        "totalChunks": total_chunks,
        "fileSize": file_size,
        "title": "My Video",
        "description": "Video description",
        "tags": ["tutorial"]
    }
)

if response.status_code == 200:
    data = response.json()
    upload_job_id = data["uploadJobId"]
    print(f"Upload initialized: {upload_job_id}")
```

---

### POST /Upload

Upload a single chunk of the video file.

**Headers:**

```
API-KEY: bmdrm_live_abc123def456...
Accept: text/plain
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| chunkNumber | integer | Yes | Chunk number (1-based, must match totalChunks from init) |
| hash | string | Yes | MD5 hash of the chunk data (hex string) |
| uploadJobId | string | Yes | Upload job ID from /Init response |

**Request Body:**

Multipart form data with the chunk file:

```
Content-Type: multipart/form-data

chunkFile: <binary chunk data>
```

**Example Request:**

```
POST /Upload?chunkNumber=1&hash=5d41402abc4b2a76b9719d911017c592&uploadJobId=job_abc123def456
Content-Type: multipart/form-data

chunkFile: <binary data>
```

**Response (200 OK):**

```json
{
  "success": true,
  "chunkNumber": 1,
  "received": true
}
```

**Error Responses:**

- **401 Unauthorized**: Invalid API key
- **400 Bad Request**: Invalid parameters or hash mismatch
- **404 Not Found**: Upload job not found or expired
- **409 Conflict**: Chunk already uploaded

**Example:**

```python
import requests
import hashlib

def upload_chunk(file_path, upload_job_id, chunk_number, chunk_size, api_key):
    # Read chunk
    with open(file_path, 'rb') as f:
        f.seek((chunk_number - 1) * chunk_size)
        chunk_data = f.read(chunk_size)
    
    # Calculate MD5 hash
    chunk_hash = hashlib.md5(chunk_data).hexdigest()
    
    # Upload
    headers = {
        "API-KEY": api_key,
        "Accept": "text/plain"
    }
    
    files = {'chunkFile': ('chunk', chunk_data)}
    
    params = {
        "chunkNumber": chunk_number,
        "hash": chunk_hash,
        "uploadJobId": upload_job_id
    }
    
    response = requests.post(
        "https://uploads.bmdrm.com/api/public/fileupload/Upload",
        headers=headers,
        files=files,
        params=params
    )
    
    return response.status_code == 200

# Upload all chunks
chunk_size = 1 * 1024 * 1024  # 1 MB
total_chunks = math.ceil(file_size / chunk_size)

for chunk_num in range(1, total_chunks + 1):
    success = upload_chunk(file_path, upload_job_id, chunk_num, chunk_size, api_key)
    if success:
        print(f"Chunk {chunk_num}/{total_chunks} uploaded")
    else:
        print(f"Chunk {chunk_num} failed")
        break
```

---

## Upload Configuration

### Chunk Size Options

| Size | Bytes | Use Case |
|------|-------|----------|
| 256 KB | 262,144 | Slow/unstable connections |
| 512 KB | 524,288 | Mobile/moderate connections |
| 1 MB | 1,048,576 | **Default** - Good balance |
| 2 MB | 2,097,152 | Fast connections |
| 3 MB | 3,145,728 | Very fast connections |
| 4 MB | 4,194,304 | Maximum - enterprise connections |

**Recommendations:**

- **< 5 Mbps**: Use 256 KB or 512 KB
- **5-20 Mbps**: Use 1 MB (default)
- **20-50 Mbps**: Use 2 MB
- **> 50 Mbps**: Use 3-4 MB

### Parallel Upload Settings

| Setting | Description |
|---------|-------------|
| 1 | Sequential uploads (most reliable) |
| 2-4 | **Default** - Good balance |
| 5-8 | Fast connections only |
| 9-16 | Enterprise connections only |

**Recommendations:**

- **Unstable connection**: Use 1 parallel upload
- **Normal connection**: Use 2-4 parallel uploads
- **Fast connection (> 50 Mbps)**: Use 4-8 parallel uploads
- **Enterprise (> 100 Mbps)**: Use 8-16 parallel uploads

---

## Upload Process Flow

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │
       │ 1. Calculate chunks
       │    totalChunks = ceil(fileSize / chunkSize)
       │
       │ 2. POST /Init
       │    {totalChunks, fileSize, title, description, tags}
       ▼
┌─────────────┐
│   Server    │
└──────┬──────┘
       │
       │ 200 OK
       │ {uploadJobId}
       ▼
┌─────────────┐
│   Client    │
└──────┬──────┘
       │
       │ 3. For each chunk (1 to totalChunks):
       │    a. Read chunk from file
       │    b. Calculate MD5 hash
       │    c. POST /Upload?chunkNumber=N&hash=...&uploadJobId=...
       │       multipart/form-data: chunkFile
       │
       ▼
┌─────────────┐
│   Server    │ Verify hash, store chunk
└──────┬──────┘
       │
       │ 200 OK (for each chunk)
       ▼
┌─────────────┐
│   Client    │ Update progress
└──────┬──────┘
       │
       │ 4. All chunks uploaded
       │    Video status: Uploading → Pending → Processing → Ready
       ▼
┌─────────────┐
│   Server    │ Process and encode video
└─────────────┘
```

---

## Implementation Best Practices

### 1. Chunk Size Selection

```python
def get_optimal_chunk_size(connection_speed_mbps):
    """Select optimal chunk size based on connection speed"""
    if connection_speed_mbps < 5:
        return 256 * 1024  # 256 KB
    elif connection_speed_mbps < 20:
        return 1 * 1024 * 1024  # 1 MB
    elif connection_speed_mbps < 50:
        return 2 * 1024 * 1024  # 2 MB
    else:
        return 4 * 1024 * 1024  # 4 MB
```

### 2. MD5 Hash Calculation

```python
import hashlib

def calculate_chunk_hash(chunk_data: bytes) -> str:
    """Calculate MD5 hash of chunk data"""
    return hashlib.md5(chunk_data).hexdigest()
```

### 3. Progress Tracking

```python
def calculate_progress(uploaded_bytes, total_bytes):
    """Calculate upload progress percentage"""
    if total_bytes == 0:
        return 0
    return int((uploaded_bytes / total_bytes) * 100)
```

### 4. Error Handling

```python
def upload_with_retry(chunk_data, chunk_number, max_retries=3):
    """Upload chunk with exponential backoff retry"""
    for attempt in range(max_retries):
        try:
            success = upload_chunk(chunk_data, chunk_number)
            if success:
                return True
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            wait_time = 2 ** attempt  # Exponential backoff
            time.sleep(wait_time)
    return False
```

### 5. Parallel Upload Management

```python
import concurrent.futures

def upload_multiple_files(file_paths, max_workers=4):
    """Upload multiple files in parallel"""
    with concurrent.futures.ThreadPoolExecutor(max_workers=max_workers) as executor:
        futures = []
        for file_path in file_paths:
            future = executor.submit(upload_single_file, file_path)
            futures.append(future)
        
        for future in concurrent.futures.as_completed(futures):
            success, file_path, error = future.result()
            if success:
                print(f"Completed: {file_path}")
            else:
                print(f"Failed: {file_path} - {error}")
```

---

## Error Handling

### Common Upload Errors

**Hash Mismatch (400)**
- Chunk data corrupted during transmission
- Recalculate hash and retry upload

**Upload Job Not Found (404)**
- Job expired (typically after 24 hours)
- Reinitialize upload with POST /Init

**Network Timeout**
- Reduce chunk size
- Reduce parallel uploads
- Implement retry with exponential backoff

**Chunk Already Uploaded (409)**
- Skip this chunk and continue with next
- This enables resumability

### Retry Strategy

```python
def upload_with_exponential_backoff(chunk_data, chunk_number, max_retries=3):
    for attempt in range(max_retries):
        try:
            return upload_chunk(chunk_data, chunk_number)
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            wait_time = min(2 ** attempt, 30)  # Max 30 seconds
            print(f"Retry {attempt + 1}/{max_retries} in {wait_time}s...")
            time.sleep(wait_time)
```

---

## Performance Optimization

### 1. Parallel Chunk Uploads

Upload multiple chunks simultaneously for faster uploads:

```python
# Don't do this (sequential):
for chunk in chunks:
    upload_chunk(chunk)

# Do this (parallel):
with ThreadPoolExecutor(max_workers=4) as executor:
    futures = [executor.submit(upload_chunk, chunk) for chunk in chunks]
    for future in as_completed(futures):
        future.result()
```

### 2. Connection Pooling

Reuse HTTP connections for better performance:

```python
session = requests.Session()
# Use session for all requests instead of requests.post()
```

### 3. Progress Batching

Update UI progress in batches to avoid overwhelming the UI thread:

```python
# Update every 5 chunks instead of every chunk
if chunk_number % 5 == 0:
    emit_progress_update(chunk_number, total_chunks)
```

---

## Resumable Uploads

To implement resumable uploads:

1. **Track uploaded chunks**: Store which chunks completed successfully
2. **On failure**: Don't reinitialize, just retry failed chunks
3. **Handle 409 responses**: Skip chunks that are already uploaded
4. **Implement checkpointing**: Save progress periodically

```python
def resume_upload(file_path, upload_job_id, completed_chunks):
    """Resume an interrupted upload"""
    total_chunks = calculate_total_chunks(file_path)
    
    for chunk_num in range(1, total_chunks + 1):
        if chunk_num in completed_chunks:
            print(f"Skipping chunk {chunk_num} (already uploaded)")
            continue
        
        success = upload_chunk(file_path, upload_job_id, chunk_num)
        if success:
            completed_chunks.add(chunk_num)
            save_checkpoint(upload_job_id, completed_chunks)
```

---

## Upload Limits

| Limit | Value |
|-------|-------|
| Maximum file size | Varies by plan (typically 5-50 GB) |
| Maximum chunk size | 4 MB |
| Minimum chunk size | 256 KB |
| Upload job expiration | 24 hours |
| Maximum parallel uploads | 16 |
| Maximum concurrent chunks per file | Unlimited (limited by client) |

---

## Complete Upload Example

```python
import os
import math
import hashlib
import requests
from concurrent.futures import ThreadPoolExecutor, as_completed

class VideoUploader:
    def __init__(self, api_key, chunk_size=1*1024*1024):
        self.api_key = api_key
        self.chunk_size = chunk_size
        self.base_url = "https://uploads.bmdrm.com/api/public/fileupload"
        self.session = requests.Session()
    
    def upload_video(self, file_path, title, description="", tags=None):
        """Upload a video file with chunked upload"""
        if tags is None:
            tags = []
        
        # Step 1: Calculate file info
        file_size = os.path.getsize(file_path)
        total_chunks = math.ceil(file_size / self.chunk_size)
        
        print(f"Uploading {title}: {file_size} bytes in {total_chunks} chunks")
        
        # Step 2: Initialize upload
        upload_job_id = self._initialize_upload(
            total_chunks, file_size, title, description, tags
        )
        
        if not upload_job_id:
            raise Exception("Failed to initialize upload")
        
        # Step 3: Upload chunks
        success = self._upload_chunks(file_path, upload_job_id, total_chunks)
        
        if success:
            print(f"Upload completed: {title}")
            return True
        else:
            print(f"Upload failed: {title}")
            return False
    
    def _initialize_upload(self, total_chunks, file_size, title, description, tags):
        """Initialize upload and get job ID"""
        headers = {
            "API-KEY": self.api_key,
            "Accept": "text/plain",
            "Content-Type": "application/json"
        }
        
        response = self.session.post(
            f"{self.base_url}/Init",
            headers=headers,
            json={
                "totalChunks": total_chunks,
                "fileSize": file_size,
                "title": title,
                "description": description,
                "tags": tags
            }
        )
        
        if response.status_code == 200:
            data = response.json()
            return data["uploadJobId"]
        return None
    
    def _upload_chunks(self, file_path, upload_job_id, total_chunks):
        """Upload all chunks for a file"""
        for chunk_num in range(1, total_chunks + 1):
            success = self._upload_single_chunk(
                file_path, upload_job_id, chunk_num
            )
            if not success:
                return False
            
            # Update progress
            progress = int((chunk_num / total_chunks) * 100)
            print(f"Progress: {progress}%")
        
        return True
    
    def _upload_single_chunk(self, file_path, upload_job_id, chunk_number):
        """Upload a single chunk"""
        # Read chunk
        with open(file_path, 'rb') as f:
            f.seek((chunk_number - 1) * self.chunk_size)
            chunk_data = f.read(self.chunk_size)
        
        # Calculate hash
        chunk_hash = hashlib.md5(chunk_data).hexdigest()
        
        # Upload
        headers = {
            "API-KEY": self.api_key,
            "Accept": "text/plain"
        }
        
        files = {'chunkFile': ('chunk', chunk_data)}
        
        params = {
            "chunkNumber": str(chunk_number),
            "hash": chunk_hash,
            "uploadJobId": upload_job_id
        }
        
        response = self.session.post(
            f"{self.base_url}/Upload",
            headers=headers,
            files=files,
            params=params
        )
        
        return response.status_code == 200

# Usage
uploader = VideoUploader(api_key="bmdrm_live_abc123...")
uploader.upload_video(
    file_path="video.mp4",
    title="My Video",
    description="Video description",
    tags=["tutorial", "demo"]
)
```

---

## Video Processing

After all chunks are uploaded:

1. **Status: Uploading → Pending** - Upload complete, queued for processing
2. **Status: Pending → Processing** - Video encoding and DRM protection started
3. **Status: Processing → Ready** - Video ready for viewing and sharing
4. **Status: Processing → Failed** - Processing failed (requires re-upload)

Processing time varies based on:
- Video duration
- Video resolution
- Server load
- Encoding settings

Typical processing time: 1-5 minutes per minute of video.

---

## Monitoring Upload Progress

### Overall Progress Calculation

```python
def calculate_overall_progress(files_progress):
    """Calculate overall progress for multiple files"""
    total_size = sum(f["size"] for f in files_progress)
    uploaded_size = sum(f["uploaded"] for f in files_progress)
    
    if total_size == 0:
        return 0
    
    return int((uploaded_size / total_size) * 100)
```

### Per-File Progress

```python
def calculate_file_progress(chunk_number, total_chunks):
    """Calculate progress for a single file"""
    return int((chunk_number / total_chunks) * 100)
```

---

## Troubleshooting

### Upload Fails or Stalls

1. Reduce chunk size to 512 KB or 256 KB
2. Reduce parallel uploads to 1
3. Check network stability
4. Implement retry logic with exponential backoff

### Hash Mismatch Errors

1. Verify chunk data is read correctly
2. Ensure no data corruption during transmission
3. Recalculate hash before retry
4. Check file hasn't changed during upload

### Upload Job Expired

1. Jobs expire after 24 hours of inactivity
2. Reinitialize upload with POST /Init
3. Upload all chunks again (no resume possible after expiration)

### Slow Upload Speed

1. Increase chunk size (2-4 MB)
2. Increase parallel uploads (4-8)
3. Check network upload speed
4. Ensure no bandwidth throttling


---

## Thumbnail Upload

Upload custom thumbnails for your videos.

### POST /api/Image/Upload

Upload a custom thumbnail image for a video.

**Base URL**: `https://app.bmdrm.com` (Main API, not upload API)

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| videoId | string (UUID) | Yes | The video ID to upload thumbnail for |

**Headers:**

```
Authorization: Bearer {accessToken}
Content-Type: multipart/form-data
```

**Request Body:**

Multipart form data with the image file:

```
Content-Type: multipart/form-data

imageFile: <binary image data>
```

**Example Request:**

```
POST /api/Image/Upload?videoId=550e8400-e29b-41d4-a716-446655440000
Content-Type: multipart/form-data
Authorization: Bearer {accessToken}

imageFile: <binary data>
```

**Response (200 OK):**

```json
{
  "url": "https://cdn.bmdrm.com/thumbnails/abc123def456.jpg",
  "width": 1920,
  "height": 1080,
  "format": "jpg",
  "size": 245760
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| url | string | CDN URL of the uploaded thumbnail |
| width | integer | Image width in pixels |
| height | integer | Image height in pixels |
| format | string | Image format (jpg, png, webp) |
| size | integer | File size in bytes |

**Error Responses:**

- **401 Unauthorized**: Invalid or expired token
- **404 Not Found**: Video not found
- **400 Bad Request**: Invalid image format or size
- **413 Payload Too Large**: Image file too large

---

## Thumbnail Requirements

### Supported Formats

| Format | Extension | Max Size | Recommended |
|--------|-----------|----------|-------------|
| JPEG | .jpg, .jpeg | 5 MB | ✅ Yes (best compression) |
| PNG | .png | 5 MB | ✅ Yes (transparency support) |
| WebP | .webp | 5 MB | ✅ Yes (modern format) |

### Recommended Specifications

- **Aspect Ratio**: 16:9 (widescreen)
- **Resolution**: 1920x1080 (Full HD) or 1280x720 (HD)
- **File Size**: < 500 KB (optimized for fast loading)
- **Format**: JPEG with 80-90% quality

### Minimum Requirements

- **Resolution**: 640x360 minimum
- **File Size**: < 5 MB maximum
- **Format**: JPEG, PNG, or WebP

---

## Thumbnail Upload Example

### Python Implementation

```python
import requests
import os

def upload_thumbnail(video_id, image_path, access_token):
    """Upload a thumbnail for a video"""
    url = f"https://app.bmdrm.com/api/Image/Upload?videoId={video_id}"
    
    headers = {
        "Authorization": f"Bearer {access_token}"
        # Don't set Content-Type - requests will set it automatically for multipart
    }
    
    with open(image_path, 'rb') as f:
        files = {'imageFile': (os.path.basename(image_path), f)}
        
        response = requests.post(
            url,
            headers=headers,
            files=files,
            timeout=60
        )
    
    if response.status_code == 200:
        data = response.json()
        thumbnail_url = data["url"]
        print(f"Thumbnail uploaded: {thumbnail_url}")
        return thumbnail_url
    else:
        print(f"Upload failed: {response.status_code}")
        return None

# Usage
thumbnail_url = upload_thumbnail(
    video_id="550e8400-e29b-41d4-a716-446655440000",
    image_path="thumbnail.jpg",
    access_token=access_token
)
```

### NestJS Implementation

```typescript
import { Controller, Post, Query, UseInterceptors, UploadedFile } from '@nestjs/common';
import { FileInterceptor } from '@nestjs/platform-express';
import axios from 'axios';
import FormData from 'form-data';

@Controller('thumbnails')
export class ThumbnailController {
  @Post('upload')
  @UseInterceptors(FileInterceptor('file'))
  async uploadThumbnail(
    @Query('videoId') videoId: string,
    @UploadedFile() file: Express.Multer.File,
    @Headers('authorization') authHeader: string
  ) {
    const formData = new FormData();
    formData.append('imageFile', file.buffer, file.originalname);
    
    const response = await axios.post(
      `https://app.bmdrm.com/api/Image/Upload?videoId=${videoId}`,
      formData,
      {
        headers: {
          'Authorization': authHeader,
          ...formData.getHeaders()
        }
      }
    );
    
    return response.data;
  }
}
```

### FastAPI Implementation

```python
from fastapi import FastAPI, File, UploadFile, Header
import httpx

app = FastAPI()

@app.post("/upload-thumbnail")
async def upload_thumbnail(
    video_id: str,
    file: UploadFile = File(...),
    authorization: str = Header(...)
):
    files = {"imageFile": (file.filename, await file.read())}
    
    async with httpx.AsyncClient() as client:
        response = await client.post(
            f"https://app.bmdrm.com/api/Image/Upload?videoId={video_id}",
            headers={"Authorization": authorization},
            files=files,
            timeout=60.0
        )
    
    return response.json()
```

---

## Image Optimization

### Before Upload

Optimize images before uploading to reduce file size and improve loading speed:

```python
from PIL import Image

def optimize_thumbnail(input_path, output_path, max_width=1920, quality=85):
    """Optimize image for thumbnail upload"""
    with Image.open(input_path) as img:
        # Convert to RGB if necessary
        if img.mode in ('RGBA', 'LA', 'P'):
            background = Image.new('RGB', img.size, (255, 255, 255))
            if img.mode == 'P':
                img = img.convert('RGBA')
            background.paste(img, mask=img.split()[-1] if img.mode == 'RGBA' else None)
            img = background
        
        # Resize if too large
        if img.width > max_width:
            ratio = max_width / img.width
            new_height = int(img.height * ratio)
            img = img.resize((max_width, new_height), Image.LANCZOS)
        
        # Save with optimization
        img.save(output_path, 'JPEG', quality=quality, optimize=True)

# Usage
optimize_thumbnail("original.png", "thumbnail.jpg")
```

### Extract Frame from Video

Generate thumbnail from video file using FFmpeg:

```python
import subprocess

def extract_video_frame(video_path, output_path, timestamp="00:00:05"):
    """Extract a frame from video as thumbnail"""
    command = [
        'ffmpeg',
        '-i', video_path,
        '-ss', timestamp,
        '-vframes', '1',
        '-vf', 'scale=1920:1080:force_original_aspect_ratio=decrease',
        '-q:v', '2',
        output_path
    ]
    
    try:
        subprocess.run(command, check=True, capture_output=True)
        print(f"Thumbnail extracted: {output_path}")
        return True
    except subprocess.CalledProcessError as e:
        print(f"Failed to extract frame: {e}")
        return False

# Usage
extract_video_frame("video.mp4", "thumbnail.jpg", timestamp="00:00:05")
```

---

## Thumbnail Best Practices

### 1. Upload Timing

Upload thumbnail after video upload completes:

```python
# Step 1: Upload video
upload_job_id = upload_video(video_path, title)

# Step 2: Wait for video initialization
time.sleep(2)

# Step 3: Upload thumbnail
upload_thumbnail(video_id, thumbnail_path, access_token)
```

### 2. Error Handling

```python
def upload_thumbnail_safe(video_id, image_path, access_token):
    """Upload thumbnail with error handling"""
    try:
        # Validate file exists
        if not os.path.exists(image_path):
            raise FileNotFoundError(f"Image not found: {image_path}")
        
        # Validate file size
        file_size = os.path.getsize(image_path)
        if file_size > 5 * 1024 * 1024:  # 5 MB
            raise ValueError(f"Image too large: {file_size} bytes")
        
        # Upload
        return upload_thumbnail(video_id, image_path, access_token)
        
    except Exception as e:
        print(f"Thumbnail upload failed: {e}")
        return None
```

### 3. Fallback Handling

```python
def get_thumbnail_url(video):
    """Get thumbnail URL with fallback to placeholder"""
    return video.get("thumbnail") or "https://cdn.bmdrm.com/placeholder.jpg"
```

---

## Thumbnail Integration Notes

1. **Optional feature**: Thumbnails are optional - videos work without custom thumbnails
2. **Auto-generated**: Server may auto-generate thumbnails from video
3. **Update anytime**: Thumbnails can be updated after video upload
4. **CDN delivery**: Thumbnails are served from CDN for fast loading
5. **Cache-friendly**: Thumbnail URLs are stable and can be cached
6. **Different authentication**: Uses Bearer token (not API key like video upload)

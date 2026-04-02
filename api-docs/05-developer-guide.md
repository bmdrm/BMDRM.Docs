# Developer Integration Guide

Complete guide for integrating BMDRM DRM solution into your platform.

## Overview

BMDRM provides enterprise-grade DRM (Digital Rights Management) for video content protection. This guide helps you integrate BMDRM into web applications, mobile apps, or custom platforms.

**Target Audience**: Web developers using NestJS, FastAPI, or similar frameworks.

---

## Quick Reference

### Base URLs

```
Main API:   https://app.bmdrm.com
Upload API: https://uploads.bmdrm.com/api/public/fileupload
```

### Authentication

```
Login/Videos/Stats: Authorization: Bearer {accessToken}
Upload:             API-KEY: bmdrm_live_...
```

### Key Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| /login | POST | Authenticate user |
| /refresh | POST | Refresh access token |
| /api/ApiKey | GET | Get API key for uploads |
| /api/videos | GET | List videos (paginated) |
| /api/videos/{id} | GET | Get video details |
| /api/Videos/{id} | PUT | Update video |
| /api/Videos/{id} | DELETE | Delete video |
| /api/Videos/GenerateLink | GET | Generate shareable link |
| /api/Home/Stats | GET | Get dashboard statistics |
| /Init | POST | Initialize upload |
| /Upload | POST | Upload chunk |
| /api/Image/Upload | POST | Upload thumbnail |

---

## Integration Steps

### 1. Authentication

Authenticate users to get access tokens:

**NestJS Example:**

```typescript
import axios from 'axios';

async function login(email: string, password: string) {
  const response = await axios.post('https://app.bmdrm.com/login', {
    email,
    password,
    twoFactorCode: '',
    twoFactorRecoveryCode: ''
  });
  
  return {
    accessToken: response.data.accessToken,
    refreshToken: response.data.refreshToken,
    expiresIn: response.data.expiresIn
  };
}
```

**FastAPI Example:**

```python
import httpx

async def login(email: str, password: str):
    async with httpx.AsyncClient() as client:
        response = await client.post(
            "https://app.bmdrm.com/login",
            json={
                "email": email,
                "password": password,
                "twoFactorCode": "",
                "twoFactorRecoveryCode": ""
            }
        )
        data = response.json()
        return {
            "access_token": data["accessToken"],
            "refresh_token": data["refreshToken"],
            "expires_in": data["expiresIn"]
        }
```

[Full Authentication Documentation →](./01-authentication.md)

### 2. Get API Key

Retrieve API key for upload operations:

**NestJS Example:**

```typescript
async function getApiKey(accessToken: string) {
  const response = await axios.get('https://app.bmdrm.com/api/ApiKey', {
    headers: { 'Authorization': `Bearer ${accessToken}` }
  });
  
  const activeKey = response.data.find(k => k.isActive);
  return activeKey?.key;
}
```

**FastAPI Example:**

```python
async def get_api_key(access_token: str):
    async with httpx.AsyncClient() as client:
        response = await client.get(
            "https://app.bmdrm.com/api/ApiKey",
            headers={"Authorization": f"Bearer {access_token}"}
        )
        keys = response.json()
        active_key = next((k for k in keys if k.get("isActive")), None)
        return active_key["key"] if active_key else None
```

### 3. Upload Videos

Implement chunked video upload:

**NestJS Example:**

```typescript
import * as crypto from 'crypto';
import * as fs from 'fs';
import FormData from 'form-data';

async function uploadVideo(
  filePath: string,
  title: string,
  apiKey: string,
  chunkSize = 1024 * 1024 // 1 MB
) {
  const fileSize = fs.statSync(filePath).size;
  const totalChunks = Math.ceil(fileSize / chunkSize);
  
  // Initialize upload
  const initResponse = await axios.post(
    'https://uploads.bmdrm.com/api/public/fileupload/Init',
    {
      totalChunks,
      fileSize,
      title,
      description: '',
      tags: []
    },
    {
      headers: {
        'API-KEY': apiKey,
        'Accept': 'text/plain'
      }
    }
  );
  
  const uploadJobId = initResponse.data.uploadJobId;
  
  // Upload chunks
  for (let chunkNum = 1; chunkNum <= totalChunks; chunkNum++) {
    const start = (chunkNum - 1) * chunkSize;
    const chunk = fs.readFileSync(filePath, {
      start,
      end: Math.min(start + chunkSize, fileSize)
    });
    
    const hash = crypto.createHash('md5').update(chunk).digest('hex');
    
    const formData = new FormData();
    formData.append('chunkFile', chunk, 'chunk');
    
    await axios.post(
      `https://uploads.bmdrm.com/api/public/fileupload/Upload?chunkNumber=${chunkNum}&hash=${hash}&uploadJobId=${uploadJobId}`,
      formData,
      {
        headers: {
          'API-KEY': apiKey,
          'Accept': 'text/plain',
          ...formData.getHeaders()
        }
      }
    );
    
    console.log(`Progress: ${Math.round((chunkNum / totalChunks) * 100)}%`);
  }
  
  return uploadJobId;
}
```

**FastAPI Example:**

```python
import hashlib
import math
import httpx
from pathlib import Path

async def upload_video(
    file_path: str,
    title: str,
    api_key: str,
    chunk_size: int = 1024 * 1024  # 1 MB
):
    file_size = Path(file_path).stat().st_size
    total_chunks = math.ceil(file_size / chunk_size)
    
    async with httpx.AsyncClient(timeout=300.0) as client:
        # Initialize upload
        init_response = await client.post(
            "https://uploads.bmdrm.com/api/public/fileupload/Init",
            json={
                "totalChunks": total_chunks,
                "fileSize": file_size,
                "title": title,
                "description": "",
                "tags": []
            },
            headers={
                "API-KEY": api_key,
                "Accept": "text/plain"
            }
        )
        
        upload_job_id = init_response.json()["uploadJobId"]
        
        # Upload chunks
        with open(file_path, 'rb') as f:
            for chunk_num in range(1, total_chunks + 1):
                f.seek((chunk_num - 1) * chunk_size)
                chunk_data = f.read(chunk_size)
                
                chunk_hash = hashlib.md5(chunk_data).hexdigest()
                
                files = {"chunkFile": ("chunk", chunk_data)}
                
                await client.post(
                    f"https://uploads.bmdrm.com/api/public/fileupload/Upload",
                    params={
                        "chunkNumber": chunk_num,
                        "hash": chunk_hash,
                        "uploadJobId": upload_job_id
                    },
                    headers={
                        "API-KEY": api_key,
                        "Accept": "text/plain"
                    },
                    files=files
                )
                
                progress = int((chunk_num / total_chunks) * 100)
                print(f"Progress: {progress}%")
        
        return upload_job_id
```

[Full Upload Documentation →](./03-upload.md)

### 4. Manage Videos

List, search, update, and delete videos:

**NestJS Example:**

```typescript
async function getVideos(accessToken: string, page = 1, search = '') {
  const response = await axios.get('https://app.bmdrm.com/api/videos', {
    params: {
      pageNumber: page,
      pageSize: 25,
      term: search,
      status: 'Ready'
    },
    headers: { 'Authorization': `Bearer ${accessToken}` }
  });
  
  return response.data;
}

async function updateVideo(videoId: string, title: string, accessToken: string) {
  await axios.put(
    `https://app.bmdrm.com/api/Videos/${videoId}`,
    { title, description: '' },
    { headers: { 'Authorization': `Bearer ${accessToken}` } }
  );
}

async function deleteVideo(videoId: string, accessToken: string) {
  await axios.delete(`https://app.bmdrm.com/api/Videos/${videoId}`, {
    headers: { 'Authorization': `Bearer ${accessToken}` }
  });
}
```

[Full Video Management Documentation →](./02-video-management.md)

### 5. Display Statistics

Show dashboard statistics:

**NestJS Example:**

```typescript
async function getStats(accessToken: string) {
  const response = await axios.get('https://app.bmdrm.com/api/Home/Stats', {
    headers: { 'Authorization': `Bearer ${accessToken}` }
  });
  
  const stats = response.data;
  return {
    videos: stats.videoCount,
    users: stats.nbUsers,
    sessions: stats.nbSessions,
    storageGB: stats.usedStorage / (1024 ** 3),
    bandwidthGB: stats.bandwidth / (1024 ** 3),
    platforms: stats.platforms,
    countries: stats.coutries  // Note: API has typo
  };
}
```

[Full Statistics Documentation →](./04-statistics.md)

---

## Configuration

### Environment Variables

Set API URLs via environment variables for different environments:

**Development:**
```bash
export BMDRM_API_URL="http://localhost:5000"
export BMDRM_UPLOAD_URL="http://localhost:5001/api/public/fileupload"
```

**Production:**
```bash
export BMDRM_API_URL="https://app.bmdrm.com"
export BMDRM_UPLOAD_URL="https://uploads.bmdrm.com/api/public/fileupload"
```

**NestJS (.env):**
```
BMDRM_API_URL=https://app.bmdrm.com
BMDRM_UPLOAD_URL=https://uploads.bmdrm.com/api/public/fileupload
```

**FastAPI (.env):**
```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    bmdrm_api_url: str = "https://app.bmdrm.com"
    bmdrm_upload_url: str = "https://uploads.bmdrm.com/api/public/fileupload"
    
    class Config:
        env_file = ".env"

settings = Settings()
```

---

## Production Checklist

### Security

- [ ] Use HTTPS for all API calls
- [ ] Store tokens securely (encrypted database, secure cookies)
- [ ] Implement token refresh logic
- [ ] Never log sensitive data (tokens, passwords)
- [ ] Validate all user inputs
- [ ] Use environment variables for configuration
- [ ] Implement rate limiting on your endpoints
- [ ] Add request timeout handling

### Reliability

- [ ] Implement retry logic with exponential backoff
- [ ] Handle network errors gracefully
- [ ] Validate API responses
- [ ] Add health check endpoints
- [ ] Monitor error rates
- [ ] Log errors for debugging
- [ ] Implement graceful degradation

### Performance

- [ ] Use connection pooling
- [ ] Implement response caching
- [ ] Batch operations when possible
- [ ] Use appropriate chunk sizes (1-4 MB)
- [ ] Implement parallel uploads (2-4 concurrent)
- [ ] Optimize thumbnail loading
- [ ] Debounce search inputs (300-500ms)

### User Experience

- [ ] Show upload progress (percentage, speed, ETA)
- [ ] Provide clear error messages
- [ ] Implement loading states
- [ ] Add retry buttons for failures
- [ ] Show connection status
- [ ] Implement search debouncing
- [ ] Add pagination controls

---

## Error Handling Patterns

### Token Refresh on 401

```typescript
// NestJS Interceptor
import { Injectable, NestInterceptor, ExecutionContext, CallHandler } from '@nestjs/common';
import { Observable, throwError } from 'rxjs';
import { catchError, switchMap } from 'rxjs/operators';

@Injectable()
export class TokenRefreshInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    return next.handle().pipe(
      catchError(error => {
        if (error.response?.status === 401) {
          // Refresh token and retry
          return this.refreshToken().pipe(
            switchMap(newToken => {
              // Retry original request with new token
              return next.handle();
            })
          );
        }
        return throwError(() => error);
      })
    );
  }
}
```

### Retry with Exponential Backoff

```python
# FastAPI
import asyncio
from functools import wraps

def retry_with_backoff(max_retries=3):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            for attempt in range(max_retries):
                try:
                    return await func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_retries - 1:
                        raise
                    wait_time = 2 ** attempt
                    await asyncio.sleep(wait_time)
            return None
        return wrapper
    return decorator

@retry_with_backoff(max_retries=3)
async def upload_chunk(chunk_data, chunk_number):
    # Upload implementation
    pass
```

---

## Best Practices

### 1. Token Management

Store tokens securely and refresh automatically:

```typescript
// NestJS Service
@Injectable()
export class BmdrmAuthService {
  private accessToken: string;
  private refreshToken: string;
  private expiresAt: Date;
  
  async ensureValidToken(): Promise<string> {
    if (this.isTokenExpired()) {
      await this.refreshAccessToken();
    }
    return this.accessToken;
  }
  
  private isTokenExpired(): boolean {
    return new Date() >= this.expiresAt;
  }
  
  private async refreshAccessToken() {
    const response = await axios.post('https://app.bmdrm.com/refresh', {
      refreshToken: this.refreshToken
    });
    
    this.accessToken = response.data.accessToken;
    this.refreshToken = response.data.refreshToken;
    this.expiresAt = new Date(Date.now() + response.data.expiresIn * 1000);
  }
}
```

### 2. Upload Progress Tracking

Provide real-time feedback to users:

```typescript
// NestJS with WebSocket
@WebSocketGateway()
export class UploadGateway {
  @WebSocketServer()
  server: Server;
  
  async uploadWithProgress(file: Buffer, title: string, clientId: string) {
    const chunkSize = 1024 * 1024; // 1 MB
    const totalChunks = Math.ceil(file.length / chunkSize);
    
    for (let i = 1; i <= totalChunks; i++) {
      await this.uploadChunk(file, i, chunkSize);
      
      const progress = Math.round((i / totalChunks) * 100);
      this.server.to(clientId).emit('uploadProgress', {
        progress,
        chunk: i,
        totalChunks
      });
    }
  }
}
```

### 3. Caching Strategy

Cache frequently accessed data:

```python
# FastAPI with Redis
from redis import asyncio as aioredis
import json

class BmdrmCache:
    def __init__(self, redis_url: str):
        self.redis = aioredis.from_url(redis_url)
    
    async def get_videos(self, access_token: str, page: int):
        cache_key = f"videos:{page}"
        cached = await self.redis.get(cache_key)
        
        if cached:
            return json.loads(cached)
        
        # Fetch from API
        videos = await fetch_videos_from_api(access_token, page)
        
        # Cache for 5 minutes
        await self.redis.setex(cache_key, 300, json.dumps(videos))
        
        return videos
```

### 4. Error Messages

Provide clear, actionable error messages:

```typescript
function handleBmdrmError(error: any): string {
  if (error.response?.status === 401) {
    return 'Authentication failed. Please log in again.';
  } else if (error.response?.status === 404) {
    return 'Video not found. It may have been deleted.';
  } else if (error.response?.status === 413) {
    return 'File too large. Maximum size is 50 GB.';
  } else if (error.code === 'ECONNABORTED') {
    return 'Request timed out. Please check your connection.';
  } else {
    return 'An unexpected error occurred. Please try again.';
  }
}
```

---

## Performance Optimization

### 1. Connection Pooling

Reuse HTTP connections:

```typescript
// NestJS
import { HttpModule } from '@nestjs/axios';

@Module({
  imports: [
    HttpModule.register({
      timeout: 30000,
      maxRedirects: 5,
      // Connection pooling
      httpAgent: new http.Agent({ keepAlive: true }),
      httpsAgent: new https.Agent({ keepAlive: true })
    })
  ]
})
export class BmdrmModule {}
```

### 2. Parallel Operations

Process multiple operations concurrently:

```python
# FastAPI
import asyncio

async def delete_multiple_videos(video_ids: list[str], access_token: str):
    tasks = [delete_video(vid, access_token) for vid in video_ids]
    results = await asyncio.gather(*tasks, return_exceptions=True)
    return results
```

### 3. Response Caching

Cache API responses appropriately:

| Endpoint | Cache Duration | Invalidate On |
|----------|----------------|---------------|
| /api/videos | 30-60 seconds | Upload, delete, update |
| /api/Home/Stats | 60 seconds | Upload, delete |
| /api/videos/{id} | 5 minutes | Update |
| /api/ApiKey | 1 hour | Key regeneration |

---

## Testing Your Integration

### Unit Tests

**NestJS (Jest):**

```typescript
describe('BmdrmService', () => {
  it('should login successfully', async () => {
    const result = await service.login('test@example.com', 'password');
    expect(result.accessToken).toBeDefined();
    expect(result.expiresIn).toBeGreaterThan(0);
  });
  
  it('should handle login failure', async () => {
    await expect(
      service.login('invalid@example.com', 'wrong')
    ).rejects.toThrow('Invalid email or password');
  });
});
```

**FastAPI (pytest):**

```python
import pytest
from httpx import AsyncClient

@pytest.mark.asyncio
async def test_login_success():
    async with AsyncClient() as client:
        response = await client.post(
            "https://app.bmdrm.com/login",
            json={"email": "test@example.com", "password": "password"}
        )
        assert response.status_code == 200
        data = response.json()
        assert "accessToken" in data

@pytest.mark.asyncio
async def test_get_videos():
    # Test implementation
    pass
```

---

## Monitoring and Logging

### Metrics to Track

- **API Response Time**: Track latency for all endpoints
- **Error Rate**: Monitor 4xx and 5xx responses
- **Upload Success Rate**: Track successful vs failed uploads
- **Token Refresh Rate**: Monitor authentication health
- **Bandwidth Usage**: Track data transfer

### Logging Best Practices

Log these events:

```typescript
// NestJS Logger
import { Logger } from '@nestjs/common';

export class BmdrmService {
  private readonly logger = new Logger(BmdrmService.name);
  
  async login(email: string, password: string) {
    this.logger.log(`Login attempt for ${email}`);
    
    try {
      const result = await this.authClient.login(email, password);
      this.logger.log(`Login successful for ${email}`);
      return result;
    } catch (error) {
      this.logger.error(`Login failed for ${email}: ${error.message}`);
      throw error;
    }
  }
}
```

**Log Events:**
- Authentication attempts (success/failure)
- API errors with context
- Upload progress and completion
- Token refresh events
- Configuration changes

**Don't Log:**
- Passwords or tokens
- API keys
- Personal user data
- Full request/response bodies

---

## Common Integration Patterns

### Pattern 1: Web Application Backend

**Stack**: NestJS + PostgreSQL + Redis

```typescript
@Injectable()
export class VideoService {
  constructor(
    private bmdrmClient: BmdrmClient,
    private cacheManager: CacheManager,
    @InjectRepository(Video) private videoRepo: Repository<Video>
  ) {}
  
  async syncVideos(userId: string) {
    const accessToken = await this.getAccessToken(userId);
    const videos = await this.bmdrmClient.getVideos(accessToken);
    
    // Store in local database
    await this.videoRepo.save(videos.items);
    
    // Cache for quick access
    await this.cacheManager.set(`videos:${userId}`, videos, 300);
    
    return videos;
  }
}
```

### Pattern 2: Serverless Functions

**Stack**: AWS Lambda + API Gateway

```python
# FastAPI on AWS Lambda
from mangum import Mangum
from fastapi import FastAPI

app = FastAPI()

@app.post("/upload")
async def upload_video(file: UploadFile):
    # Upload to BMDRM
    result = await bmdrm_client.upload(file)
    return {"uploadJobId": result}

handler = Mangum(app)
```

### Pattern 3: Background Job Processing

**Stack**: Bull Queue (NestJS) or Celery (Python)

```typescript
// NestJS with Bull
@Processor('video-upload')
export class VideoUploadProcessor {
  @Process('upload')
  async handleUpload(job: Job) {
    const { filePath, title, userId } = job.data;
    
    await job.progress(0);
    
    const result = await this.uploadVideo(filePath, title, (progress) => {
      job.progress(progress);
    });
    
    await job.progress(100);
    return result;
  }
}
```

---

## Troubleshooting

### Authentication Issues

**Problem**: Login fails with "Invalid email or password"

**Solutions**:
- Verify API URL is correct (`https://app.bmdrm.com`)
- Check credentials are correct
- Ensure request body format matches API spec
- Check for network/firewall issues

### Upload Issues

**Problem**: Hash mismatch errors during upload

**Solutions**:
- Verify chunk data is read correctly
- Ensure no data corruption during transmission
- Recalculate hash before retry
- Check file hasn't changed during upload

**Problem**: Slow upload speeds

**Solutions**:
- Increase chunk size (2-4 MB)
- Increase parallel uploads (4-8)
- Check network upload speed
- Ensure no bandwidth throttling

### Video Status Issues

**Problem**: Video stuck in "Processing" status

**Solutions**:
- Wait 5-10 minutes (processing takes time)
- Check video format is supported (MP4 recommended)
- Verify file isn't corrupted
- Contact support if stuck > 30 minutes

---

## API Limits and Quotas

| Limit | Value | Notes |
|-------|-------|-------|
| Max file size | 50 GB | Varies by plan |
| Max chunk size | 4 MB | Recommended: 1-2 MB |
| Upload job expiration | 24 hours | Reinitialize if expired |
| Token expiration | 1 hour | Implement auto-refresh |
| Refresh token expiration | 30 days | Re-login required |
| Max parallel uploads | 16 | Recommended: 2-4 |
| Thumbnail max size | 5 MB | Recommended: < 500 KB |

---

## Support Resources

- [Quick Start Guide](./00-quick-start.md) - Get started in 5 minutes
- [Authentication API](./01-authentication.md) - Login and token management
- [Video Management API](./02-video-management.md) - Video operations
- [Upload API](./03-upload.md) - Chunked upload with thumbnails
- [Statistics API](./04-statistics.md) - Dashboard analytics

---

## FAQ

**Q: Do I need separate credentials for API access?**  
A: No, use your regular BMDRM account credentials.

**Q: How do I get an API key?**  
A: Generate API keys in the BMDRM web dashboard under Settings → API Keys.

**Q: What's the maximum file size?**  
A: Varies by plan, typically 5-50 GB. Contact support for custom limits.

**Q: How long does video processing take?**  
A: Typically 1-5 minutes per minute of video, depending on resolution and server load.

**Q: Is there a rate limit?**  
A: No explicit rate limits, but implement exponential backoff for reliability.

**Q: Can I upload multiple videos simultaneously?**  
A: Yes, recommended 2-4 parallel uploads for optimal performance.

**Q: What video formats are supported?**  
A: MP4, MOV, AVI, MKV, WebM. MP4 is recommended for best compatibility.

**Q: How do I handle token expiration?**  
A: Implement automatic token refresh on 401 responses. Tokens expire after 1 hour.

# Quick Start Guide

Get started with BMDRM API in 5 minutes.

## Prerequisites

- BMDRM account
- API key (generate in web dashboard: Settings → API Keys)
- HTTPS-capable environment

## Base URLs

```
Main API:   https://app.bmdrm.com
Upload API: https://uploads.bmdrm.com/api/public/fileupload
```

## 5-Minute Integration

### Step 1: Authenticate

```javascript
// Login
const response = await fetch('https://app.bmdrm.com/login', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({
    email: 'user@example.com',
    password: 'your_password',
    twoFactorCode: '',
    twoFactorRecoveryCode: ''
  })
});

const {accessToken, refreshToken} = await response.json();
```

```python
# Python
import requests

response = requests.post('https://app.bmdrm.com/login', json={
    'email': 'user@example.com',
    'password': 'your_password',
    'twoFactorCode': '',
    'twoFactorRecoveryCode': ''
})

data = response.json()
access_token = data['accessToken']
refresh_token = data['refreshToken']
```

### Step 2: Get API Key

```javascript
// Get API key for uploads
const response = await fetch('https://app.bmdrm.com/api/ApiKey', {
  headers: {'Authorization': `Bearer ${accessToken}`}
});

const keys = await response.json();
const apiKey = keys[0].key;
```

```python
# Python
headers = {'Authorization': f'Bearer {access_token}'}
response = requests.get('https://app.bmdrm.com/api/ApiKey', headers=headers)
api_key = response.json()[0]['key']
```

### Step 3: List Videos

```javascript
// Get videos
const response = await fetch(
  'https://app.bmdrm.com/api/videos?pageNumber=1&pageSize=25',
  {headers: {'Authorization': `Bearer ${accessToken}`}}
);

const {items, currentPage, totalPages} = await response.json();
```

```python
# Python
response = requests.get(
    'https://app.bmdrm.com/api/videos?pageNumber=1&pageSize=25',
    headers=headers
)
videos = response.json()
```

### Step 4: Upload Video

```javascript
// Initialize upload
const fileSize = file.size;
const chunkSize = 1 * 1024 * 1024; // 1 MB
const totalChunks = Math.ceil(fileSize / chunkSize);

const initResponse = await fetch('https://uploads.bmdrm.com/api/public/fileupload/Init', {
  method: 'POST',
  headers: {
    'API-KEY': apiKey,
    'Accept': 'text/plain',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    totalChunks,
    fileSize,
    title: 'My Video',
    description: '',
    tags: []
  })
});

const {uploadJobId} = await initResponse.json();

// Upload chunks
for (let i = 0; i < totalChunks; i++) {
  const start = i * chunkSize;
  const chunk = file.slice(start, start + chunkSize);
  
  const formData = new FormData();
  formData.append('chunkFile', chunk);
  
  // Calculate MD5 hash (use crypto-js or similar library)
  const hash = calculateMD5(chunk);
  
  await fetch(
    `https://uploads.bmdrm.com/api/public/fileupload/Upload?chunkNumber=${i+1}&hash=${hash}&uploadJobId=${uploadJobId}`,
    {
      method: 'POST',
      headers: {'API-KEY': apiKey, 'Accept': 'text/plain'},
      body: formData
    }
  );
}
```

```python
# Python
import math
import hashlib

file_size = os.path.getsize('video.mp4')
chunk_size = 1 * 1024 * 1024  # 1 MB
total_chunks = math.ceil(file_size / chunk_size)

# Initialize
init_response = requests.post(
    'https://uploads.bmdrm.com/api/public/fileupload/Init',
    headers={'API-KEY': api_key, 'Accept': 'text/plain'},
    json={
        'totalChunks': total_chunks,
        'fileSize': file_size,
        'title': 'My Video',
        'description': '',
        'tags': []
    }
)

upload_job_id = init_response.json()['uploadJobId']

# Upload chunks
for chunk_num in range(1, total_chunks + 1):
    with open('video.mp4', 'rb') as f:
        f.seek((chunk_num - 1) * chunk_size)
        chunk_data = f.read(chunk_size)
    
    chunk_hash = hashlib.md5(chunk_data).hexdigest()
    
    files = {'chunkFile': ('chunk', chunk_data)}
    params = {
        'chunkNumber': chunk_num,
        'hash': chunk_hash,
        'uploadJobId': upload_job_id
    }
    
    requests.post(
        'https://uploads.bmdrm.com/api/public/fileupload/Upload',
        headers={'API-KEY': api_key, 'Accept': 'text/plain'},
        files=files,
        params=params
    )
```

## NestJS Integration

```typescript
// auth.service.ts
import { Injectable } from '@nestjs/common';
import { HttpService } from '@nestjs/axios';
import { firstValueFrom } from 'rxjs';

@Injectable()
export class BmdrmAuthService {
  private readonly baseUrl = 'https://app.bmdrm.com';
  
  constructor(private httpService: HttpService) {}
  
  async login(email: string, password: string) {
    const response = await firstValueFrom(
      this.httpService.post(`${this.baseUrl}/login`, {
        email,
        password,
        twoFactorCode: '',
        twoFactorRecoveryCode: ''
      })
    );
    
    return response.data;
  }
  
  async getVideos(accessToken: string, page = 1, pageSize = 25) {
    const response = await firstValueFrom(
      this.httpService.get(
        `${this.baseUrl}/api/videos?pageNumber=${page}&pageSize=${pageSize}`,
        {headers: {Authorization: `Bearer ${accessToken}`}}
      )
    );
    
    return response.data;
  }
}
```

## FastAPI Integration

```python
# bmdrm_client.py
from fastapi import HTTPException
import httpx

class BmdrmClient:
    def __init__(self):
        self.base_url = "https://app.bmdrm.com"
        self.upload_url = "https://uploads.bmdrm.com/api/public/fileupload"
    
    async def login(self, email: str, password: str):
        async with httpx.AsyncClient() as client:
            response = await client.post(
                f"{self.base_url}/login",
                json={
                    "email": email,
                    "password": password,
                    "twoFactorCode": "",
                    "twoFactorRecoveryCode": ""
                }
            )
            
            if response.status_code != 200:
                raise HTTPException(status_code=401, detail="Login failed")
            
            return response.json()
    
    async def get_videos(self, access_token: str, page: int = 1, page_size: int = 25):
        async with httpx.AsyncClient() as client:
            response = await client.get(
                f"{self.base_url}/api/videos",
                params={"pageNumber": page, "pageSize": page_size},
                headers={"Authorization": f"Bearer {access_token}"}
            )
            
            return response.json()
```

## Configuration

### Environment Variables

```bash
export BMDRM_API_URL="https://app.bmdrm.com"
export BMDRM_UPLOAD_URL="https://uploads.bmdrm.com/api/public/fileupload"
```

### NestJS Config

```typescript
// config/bmdrm.config.ts
export default () => ({
  bmdrm: {
    apiUrl: process.env.BMDRM_API_URL || 'https://app.bmdrm.com',
    uploadUrl: process.env.BMDRM_UPLOAD_URL || 'https://uploads.bmdrm.com/api/public/fileupload'
  }
});
```

### FastAPI Config

```python
# config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    bmdrm_api_url: str = "https://app.bmdrm.com"
    bmdrm_upload_url: str = "https://uploads.bmdrm.com/api/public/fileupload"
    
    class Config:
        env_file = ".env"

settings = Settings()
```

## Next Steps

- [Authentication API](./01-authentication.md) - Complete auth documentation
- [Video Management API](./02-video-management.md) - Video operations
- [Upload API](./03-upload.md) - Chunked upload with thumbnails
- [Statistics API](./04-statistics.md) - Analytics and stats
- [Developer Guide](./05-developer-guide.md) - Best practices and patterns

## Quick Reference

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/login` | POST | None | Authenticate user |
| `/refresh` | POST | None | Refresh token |
| `/api/ApiKey` | GET | Bearer | Get API keys |
| `/api/videos` | GET | Bearer | List videos |
| `/api/videos/{id}` | GET | Bearer | Get video details |
| `/api/Videos/{id}` | PUT | Bearer | Update video |
| `/api/Videos/{id}` | DELETE | Bearer | Delete video |
| `/api/Videos/GenerateLink` | GET | Bearer | Generate link |
| `/api/Home/Stats` | GET | Bearer | Get statistics |
| `/Init` | POST | API-KEY | Initialize upload |
| `/Upload` | POST | API-KEY | Upload chunk |
| `/api/Image/Upload` | POST | Bearer | Upload thumbnail |

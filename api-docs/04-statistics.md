# Statistics API

Endpoints for retrieving dashboard statistics and analytics.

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

### GET /api/Home/Stats

Retrieve dashboard statistics including users, sessions, storage, bandwidth, and video count.

**Example Request:**

```
GET /api/Home/Stats
Authorization: Bearer {accessToken}
```

**Response (200 OK):**

```json
{
  "nbUsers": 150,
  "nbSessions": 3420,
  "bandwidth": 536870912000,
  "videoCount": 245,
  "usedStorage": 107374182400,
  "platforms": [
    {
      "name": "Windows",
      "count": 1250
    },
    {
      "name": "macOS",
      "count": 890
    },
    {
      "name": "iOS",
      "count": 780
    },
    {
      "name": "Android",
      "count": 500
    },
    {
      "name": "Others",
      "count": 75
    }
  ],
  "coutries": [
    {
      "code": "US",
      "count": 1850
    },
    {
      "code": "GB",
      "count": 620
    },
    {
      "code": "CA",
      "count": 450
    },
    {
      "code": "DE",
      "count": 400
    }
  ]
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| nbUsers | integer | Total number of users |
| nbSessions | integer | Total number of viewing sessions |
| bandwidth | integer | Total bandwidth consumed in bytes |
| videoCount | integer | Total number of videos |
| usedStorage | integer | Total storage used in bytes |
| platforms | array | Array of platform statistics |
| coutries | array | Array of country statistics (note: typo in API - "coutries") |

**Platform Object Fields:**

| Field | Type | Description |
|-------|------|-------------|
| name | string | Platform name (e.g., "Windows", "macOS", "iOS", "Android") |
| count | integer | Number of sessions from this platform |

**Country Object Fields:**

| Field | Type | Description |
|-------|------|-------------|
| code | string | ISO 3166-1 alpha-2 country code (e.g., "US", "GB", "CA") |
| count | integer | Number of sessions from this country |

**Error Responses:**

- **401 Unauthorized**: Invalid or expired token

**Example:**

```python
import requests

headers = {"Authorization": f"Bearer {access_token}"}
response = requests.get(
    "https://app.bmdrm.com/api/Home/Stats",
    headers=headers
)

if response.status_code == 200:
    stats = response.json()
    print(f"Total Videos: {stats['videoCount']}")
    print(f"Storage Used: {stats['usedStorage'] / (1024**3):.2f} GB")
    print(f"Bandwidth: {stats['bandwidth'] / (1024**3):.2f} GB")
    print(f"Users: {stats['nbUsers']}")
    print(f"Sessions: {stats['nbSessions']}")
    
    # Platform breakdown
    print("\nPlatform Distribution:")
    for platform in stats['platforms']:
        print(f"  {platform['name']}: {platform['count']} sessions")
    
    # Country breakdown
    print("\nTop Countries:")
    for country in stats['coutries']:  # Note: API has typo "coutries"
        print(f"  {country['code']}: {country['count']} sessions")
```

---

## Data Formatting

### Storage and Bandwidth

Convert bytes to human-readable format:

```python
def format_bytes(bytes_value):
    """Format bytes to human-readable string"""
    if bytes_value < 1024:
        return f"{bytes_value} B"
    elif bytes_value < 1024 ** 2:
        return f"{bytes_value / 1024:.2f} KB"
    elif bytes_value < 1024 ** 3:
        return f"{bytes_value / (1024 ** 2):.2f} MB"
    elif bytes_value < 1024 ** 4:
        return f"{bytes_value / (1024 ** 3):.2f} GB"
    else:
        return f"{bytes_value / (1024 ** 4):.2f} TB"

# Usage
storage_gb = stats['usedStorage'] / (1024 ** 3)
bandwidth_gb = stats['bandwidth'] / (1024 ** 3)

print(f"Storage: {format_bytes(stats['usedStorage'])}")
print(f"Bandwidth: {format_bytes(stats['bandwidth'])}")
```

### Number Formatting

Format large numbers with separators:

```python
def format_number(number):
    """Format number with thousand separators"""
    return f"{number:,}"

# Usage
print(f"Sessions: {format_number(stats['nbSessions'])}")
# Output: Sessions: 3,420
```

### Platform Distribution

Analyze platform usage:

```python
def get_platform_percentages(platforms, total_sessions):
    """Calculate percentage for each platform"""
    return [
        {
            "name": platform["name"],
            "count": platform["count"],
            "percentage": (platform["count"] / total_sessions * 100) if total_sessions > 0 else 0
        }
        for platform in platforms
    ]

# Usage
platform_stats = get_platform_percentages(stats['platforms'], stats['nbSessions'])
for platform in platform_stats:
    print(f"{platform['name']}: {platform['count']} ({platform['percentage']:.1f}%)")
```

### Country Distribution

Get top countries and map country codes:

```python
# Country code to name mapping (ISO 3166-1 alpha-2)
COUNTRY_NAMES = {
    "US": "United States",
    "GB": "United Kingdom",
    "CA": "Canada",
    "DE": "Germany",
    "FR": "France",
    "JP": "Japan",
    "AU": "Australia",
    # Add more as needed
}

def format_country_stats(countries):
    """Format country statistics with full names"""
    return [
        {
            "code": country["code"],
            "name": COUNTRY_NAMES.get(country["code"], country["code"]),
            "count": country["count"]
        }
        for country in countries
    ]

# Usage
country_stats = format_country_stats(stats['coutries'])  # Note: API typo
for country in country_stats:
    print(f"{country['name']} ({country['code']}): {country['count']}")
```

**Note**: The API response contains a typo - the field is named `coutries` instead of `countries`. Use `stats['coutries']` when accessing this field.

---

## Dashboard Display

### Recommended Layout

Display statistics in a dashboard card format:

```
┌─────────────────────────────────────┐
│         Dashboard Statistics        │
├─────────────────────────────────────┤
│  📹 Videos: 245                     │
│  👥 Users: 150                      │
│  📊 Sessions: 3,420                 │
│  💾 Storage: 100.00 GB              │
│  📡 Bandwidth: 500.00 GB            │
├─────────────────────────────────────┤
│  Platform Distribution:             │
│    Windows: 1,250                   │
│    macOS: 890                       │
│    iOS: 780                         │
│    Android: 500                     │
│    Others: 75.                      │
├─────────────────────────────────────┤
│  Top Countries:                     │
│    🇺🇸 US: 1,850                     │
│    🇬🇧 GB: 620                       │
│    🇨🇦 CA: 450                       │
│    🇩🇪 DE: 400                       │
└─────────────────────────────────────┘
```

### Refresh Strategy

1. **On dashboard load**: Fetch stats immediately
2. **Periodic refresh**: Update every 30-60 seconds
3. **After upload**: Refresh stats after successful upload
4. **After delete**: Refresh stats after video deletion
5. **Manual refresh**: Provide refresh button for user

```python
import time
import threading

class StatsManager:
    def __init__(self, http_client):
        self.http_client = http_client
        self.stats = {}
        self.refresh_interval = 60  # seconds
        self.is_running = False
    
    def start_auto_refresh(self):
        """Start automatic stats refresh"""
        self.is_running = True
        threading.Thread(target=self._refresh_loop, daemon=True).start()
    
    def _refresh_loop(self):
        """Background refresh loop"""
        while self.is_running:
            self.refresh_stats()
            time.sleep(self.refresh_interval)
    
    def refresh_stats(self):
        """Fetch latest stats"""
        try:
            response = self.http_client.get("/api/Home/Stats")
            if response:
                self.stats = response
                return self.stats
        except Exception as e:
            print(f"Failed to refresh stats: {e}")
        return self.stats
    
    def stop(self):
        """Stop auto-refresh"""
        self.is_running = False
```

---

## Caching Strategy

Cache statistics to reduce API calls:

```python
import time

class StatsCache:
    def __init__(self, ttl=60):
        self.ttl = ttl  # Time to live in seconds
        self.cache = {}
        self.last_fetch = 0
    
    def get_stats(self, http_client):
        """Get stats from cache or fetch if expired"""
        now = time.time()
        
        if now - self.last_fetch < self.ttl and self.cache:
            return self.cache
        
        # Cache expired or empty, fetch new data
        response = http_client.get("/api/Home/Stats")
        if response:
            self.cache = response
            self.last_fetch = now
        
        return self.cache
    
    def invalidate(self):
        """Force cache refresh on next request"""
        self.last_fetch = 0
```

---

## Error Handling

### Default Values

If stats fetch fails, use default values to prevent UI errors:

```python
def get_stats_with_fallback(http_client):
    """Get stats with fallback to defaults"""
    try:
        return http_client.get("/api/Home/Stats")
    except Exception as e:
        print(f"Stats fetch failed: {e}")
        return {
            "nbUsers": 0,
            "nbSessions": 0,
            "bandwidth": 0,
            "videoCount": 0,
            "usedStorage": 0,
            "platforms": [],
            "coutries": []
        }
```

### Retry Logic

```python
def fetch_stats_with_retry(http_client, max_retries=3):
    """Fetch stats with retry"""
    for attempt in range(max_retries):
        try:
            return http_client.get("/api/Home/Stats")
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            time.sleep(2 ** attempt)
    return None
```

---

## Integration Notes

1. **Lightweight endpoint**: Stats endpoint is fast and can be called frequently
2. **No pagination**: Returns aggregate statistics only
3. **Real-time updates**: Stats reflect current state (no delay)
4. **Multi-tenant**: Stats are scoped to authenticated user's account
5. **No filtering**: Returns all stats for the account (no date ranges or filters)

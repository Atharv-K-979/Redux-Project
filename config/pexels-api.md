# Pexels API Configuration

## Overview
Pexels API is used for fetching videos in this project.

## Setup
1. Visit https://www.pexels.com/api/
2. Sign up for a free account
3. Generate an API key
4. Copy your API key

## Usage
Add your API key to `.env.local` as:
```
VITE_PEXELS_KEY=your_pexels_api_key_here
```

## Documentation
- API Docs: https://www.pexels.com/api/documentation/
- Rate Limits: 200 requests per hour (free tier), 200/hour per IP
- Endpoint: https://api.pexels.com/videos/search



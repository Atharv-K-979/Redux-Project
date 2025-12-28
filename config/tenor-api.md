# Tenor API Configuration

## Overview
Tenor API is used for fetching GIFs in this project.

## Setup
1. Visit https://developers.google.com/tenor/guides/quickstart
2. Create a Google Cloud project
3. Enable the Tenor API
4. Create credentials and get your API key

## Usage
Add your API key to `.env.local` as:
```
VITE_TENOR_KEY=your_tenor_api_key_here
```

## Documentation
- Quickstart: https://developers.google.com/tenor/guides/quickstart
- API Reference: https://developers.google.com/tenor/guides/endpoints
- Rate Limits: Varies by plan (free tier available)
- Endpoint: https://tenor.googleapis.com/v2/search


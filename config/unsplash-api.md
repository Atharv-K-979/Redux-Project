# Unsplash API Configuration

## Overview
Unsplash API is used for fetching high-quality photos/images in this project.

## Setup
1. Visit https://unsplash.com/developers
2. Create a developer account
3. Create a new application
4. Copy your API key (Client ID)

## Usage
Add your API key to `.env.local` as:
```
VITE_UNSPLASH_KEY=your_unsplash_client_id_here
```

## Documentation
- API Docs: https://unsplash.com/documentation
- Rate Limits: 50 requests per hour (demo), 5000/hour (production)
- Endpoint: https://api.unsplash.com/search/photos



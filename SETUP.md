# Quick Setup Guide

## Step 1: Create Environment File

Create a file named `.env.local` in the root directory of the project.

## Step 2: Add Your API Keys

Open `.env.local` and add your API keys in this format:

```env
VITE_UNSPLASH_KEY=your_unsplash_api_key_here
VITE_PEXELS_KEY=your_pexels_api_key_here
VITE_TENOR_KEY=your_tenor_api_key_here
```

## Step 3: Get API Keys

### Unsplash API Key
1. Go to https://unsplash.com/developers
2. Create an account and application
3. Copy your Client ID

### Pexels API Key
1. Go to https://www.pexels.com/api/
2. Sign up for free
3. Generate and copy your API key

### Tenor API Key
1. Go to https://developers.google.com/tenor/guides/quickstart
2. Create a Google Cloud project
3. Enable Tenor API and create credentials
4. Copy your API key

## Step 4: Run the Project

```bash
npm install
npm run dev
```

## Step 5: Deploy

When deploying to platforms like Vercel or Netlify:
1. Go to your project settings
2. Add the three environment variables (VITE_UNSPLASH_KEY, VITE_PEXELS_KEY, VITE_TENOR_KEY)
3. Redeploy your application

That's it! 🚀



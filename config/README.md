# API Configuration

This project uses three media APIs:

## APIs Used

1. **Unsplash** - For photos/images
   - Documentation: https://unsplash.com/documentation
   - Get API Key: https://unsplash.com/developers

2. **Pexels** - For videos
   - Documentation: https://www.pexels.com/api/documentation/
   - Get API Key: https://www.pexels.com/api/

3. **Tenor** - For GIFs
   - Documentation: https://developers.google.com/tenor/guides/quickstart
   - Get API Key: https://developers.google.com/tenor/guides/quickstart

## Setup Instructions

### Local Development

1. Copy `.env.example` to `.env.local`:
   ```bash
   cp .env.example .env.local
   ```

2. Add your API keys to `.env.local`:
   ```
   VITE_UNSPLASH_KEY=your_actual_unsplash_key
   VITE_PEXELS_KEY=your_actual_pexels_key
   VITE_TENOR_KEY=your_actual_tenor_key
   ```

3. Run the development server:
   ```bash
   npm run dev
   ```

### Deployment

For deployment (Vercel, Netlify, etc.), add the environment variables in your deployment platform's settings:

- `VITE_UNSPLASH_KEY`
- `VITE_PEXELS_KEY`
- `VITE_TENOR_KEY`

**Important:** Never commit `.env.local` to version control. It's already added to `.gitignore`.



# Redux Media Search Project

A React + Vite application for searching and collecting photos, videos, and GIFs using Unsplash, Pexels, and Tenor APIs.

## Features

- 🔍 Search for photos (Unsplash), videos (Pexels), and GIFs (Tenor)
- 💾 Save favorite media to collections using Redux
- 🎨 Modern UI with Tailwind CSS
- ⚡ Fast development with Vite

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure API Keys

Create a `.env.local` file in the root directory:

```bash
cp config/api-keys-template.txt .env.local
```

Then edit `.env.local` and add your actual API keys:

```
VITE_UNSPLASH_KEY=your_actual_unsplash_key
VITE_PEXELS_KEY=your_actual_pexels_key
VITE_TENOR_KEY=your_actual_tenor_key
```

**Get API Keys:**
- **Unsplash**: https://unsplash.com/developers (see `config/unsplash-api.md`)
- **Pexels**: https://www.pexels.com/api/ (see `config/pexels-api.md`)
- **Tenor**: https://developers.google.com/tenor/guides/quickstart (see `config/tenor-api.md`)

### 3. Run Locally

```bash
npm run dev
```

The app will be available at `http://localhost:5173`

### 4. Build for Production

```bash
npm run build
```

### 5. Deploy

For deployment (Vercel, Netlify, etc.), add these environment variables in your deployment platform:

- `VITE_UNSPLASH_KEY`
- `VITE_PEXELS_KEY`
- `VITE_TENOR_KEY`

**Note:** `.env.local` is gitignored and will not be committed. Always add environment variables in your deployment platform settings.

## Project Structure

```
src/
  ├── api/          # API integration (Unsplash, Pexels, Tenor)
  ├── components/   # React components
  ├── pages/        # Page components
  └── redux/        # Redux store and slices
config/             # API configuration documentation
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

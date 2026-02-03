# LunarAnime Manga Uploader - Vercel Edition

🚀 **Now with Vercel deployment support and comix.to as source!**

## Changes from Original

### Source Website Changed
- **Before:** bato.to / bato.ing
- **After:** comix.to

### Deployment Platform Changed
- **Before:** Replit
- **After:** Vercel

### Removed Dependencies
- Selenium (not compatible with serverless)
- Replit-specific plugins
- Chrome/ChromeDriver dependencies

### Key Improvements
- ✅ Pure requests-based scraper (no browser needed)
- ✅ Faster execution
- ✅ Serverless-compatible
- ✅ No special browser setup required

---

## 🚀 Deploy to Vercel

### Prerequisites
- Node.js 18+
- npm/yarn
- Vercel account
- Git

### Step 1: Install Vercel CLI
```bash
npm install -g vercel
```

### Step 2: Login to Vercel
```bash
vercel login
```

### Step 3: Deploy
```bash
cd LunarAnime-Uploader
vercel
```

### Step 4: Production Deployment
```bash
vercel --prod
```

---

## 🔧 Local Development

### Install Dependencies
```bash
npm install
pip install -r requirements.txt
```

### Run Development Server
```bash
npm run dev
```

### Build for Production
```bash
npm run build
```

---

## 📝 Environment Variables

Set these in Vercel dashboard or `.env` file:

```env
NODE_ENV=production
PORT=3000
```

---

## 📖 Usage

1. Open the web interface
2. Enter your LunarAnime API token
3. Enter comix.to manga URL (e.g., `https://comix.to/title/manga-slug`)
4. Enter the manga slug for LunarAnime
5. Select language and starting chapter
6. Click "Launch Job"

---

## 🔍 URL Format Examples

### comix.to URL patterns:
```
https://comix.to/title/manga-slug
https://comix.to/title/manga-slug/12345-chapter-1
```

---

## 🛠 Project Structure

```
├── api/                    # Vercel serverless functions (if needed)
├── client/                 # React frontend
│   └── src/
│       ├── components/     # UI components
│       ├── hooks/          # Custom hooks
│       └── pages/          # Page components
├── server/                 # Backend
│   ├── scraper.py          # Comix.to scraper
│   ├── wrapper.py          # Python wrapper
│   └── routes.ts           # API routes
├── shared/                 # Shared types/schemas
├── vercel.json             # Vercel configuration
├── requirements.txt        # Python dependencies
└── package.json            # Node.js dependencies
```

---

## ⚠️ Important Notes

1. **comix.to may require anti-bot handling** - The site uses Cloudflare protection. If you encounter issues, you may need to use proxy or cookie-based authentication.

2. **Rate limiting** - Be mindful of rate limits when scraping. The scraper includes retry logic but excessive requests may get blocked.

3. **Image formats** - Images are compressed to JPEG and stitched into vertical strips for optimal upload.

---

## 🆚 Comparison: Replit vs Vercel

| Feature | Replit | Vercel |
|---------|--------|--------|
| Deployment | Instant | Instant |
| Serverless | No | Yes |
| Browser automation | Yes (Selenium) | No |
| Cost | Free tier limited | Generous free tier |
| Performance | Good | Excellent |
| Scaling | Manual | Auto |

---

## 📜 License

MIT License

---

## 🙏 Credits

- Original project for LunarAnime
- Modified for Vercel deployment and comix.to source

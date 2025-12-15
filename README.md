# Tally — Split Bills Not Friendships

A minimal, premium micro-tool for sharing bill summaries without the awkwardness. No apps. No logins. Just clarity.

## Features

- **Quick bill splitting**: Enter total, select tip, see per-person amount
- **Native sharing**: Uses Web Share API for seamless sharing
- **Receipt reference**: Optional photo/PDF attachment (visual only, no OCR)
- **PWA-ready**: Add to home screen for app-like experience
- **Mobile-first**: Optimized for iPhone and Android

## Deployment

### Vercel (Recommended)

1. Install Vercel CLI:
   ```bash
   npm i -g vercel
   ```

2. Deploy:
   ```bash
   vercel
   ```

3. For production:
   ```bash
   vercel --prod
   ```

The `vercel.json` config ensures:
- Static file serving
- Correct MIME types for manifest and service worker
- Security headers
- HTTPS (required for Web Share API)

### Other Platforms

Any static hosting works (Netlify, GitHub Pages, etc.). Ensure:
- HTTPS is enabled (required for Web Share API)
- All files are served from root (`/`)
- `manifest.webmanifest` has `Content-Type: application/manifest+json`
- `sw.js` has `Content-Type: application/javascript`

## Local Development

```bash
# Start local server
python3 -m http.server 8000

# Or use Node.js
npx serve .
```

**Note**: Web Share API requires HTTPS or `localhost`. For testing on a device, use your computer's IP address or deploy to a staging URL.

## File Structure

```
.
├── index.html              # Main app
├── manifest.webmanifest    # PWA manifest
├── sw.js                   # Service worker
├── vercel.json            # Vercel config
├── icons/
│   ├── icon-192.png       # App icon (192x192)
│   └── icon-512.png       # App icon (512x512)
└── favicon.ico            # Favicon
```

## Browser Support

- **Web Share API**: iOS Safari 12.1+, Chrome Android 61+, Edge 93+
- **Clipboard API**: Modern browsers (fallback to manual copy on iOS HTTP)
- **Service Worker**: All modern browsers (HTTPS only)

## License

Private / All rights reserved

# Tally_Tool

# Personal Portfolio Website

## Quick Start

1. **MongoDB Atlas Setup** (free tier):
   - Go to [mongodb.com/atlas](https://mongodb.com/atlas), sign up.
   - Create cluster (free M0), whitelist IP 0.0.0.0/0 for dev.
   - Create DB user, get connection string → copy to .env:
     ```
     cp .env.example .env
     # Edit .env with your MONGODB_URI
     ```

2. **Install & Run Locally**:
   ```
   npm install
   npm run dev  # Vite on http://localhost:5173 (proxies /api to backend)
   ```

3. **Test**: Submit contact form → check Atlas collection `contacts`.

4. **Deploy to Vercel**:
   ```
   npm i -g vercel
   vercel --prod  # Set env vars in Vercel dashboard
   ```

## Structure
- `frontend/`: Static responsive site.
- `backend/`: Express API + MongoDB for contacts.

Built with ❤️ for full-stack demo.


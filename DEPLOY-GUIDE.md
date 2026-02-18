# Deploy InvestRealty to Vercel - Complete Guide

## What You Need
- A computer with Node.js installed
- A Vercel account (free)
- This project folder

---

## Step 1: Install Node.js

### Windows/Mac:
1. Go to https://nodejs.org
2. Download the **LTS** version (recommended)
3. Install it with default settings
4. Verify by opening Terminal/Command Prompt and typing:
   ```
   node --version
   npm --version
   ```

### Check if Node.js is already installed:
Open your terminal and run:
```bash
node --version
```
If you see a version number (like v18.x.x or v20.x.x), you're good to go!

---

## Step 2: Create Vercel Account

1. Go to https://vercel.com
2. Click **"Sign Up"**
3. Sign up with:
   - **GitHub** (recommended - easiest), OR
   - Email and password
4. Verify your email if required

---

## Step 3: Install Vercel CLI

Open your terminal/command prompt and run:

```bash
npm install -g vercel
```

Verify installation:
```bash
vercel --version
```

---

## Step 4: Deploy Your Website

### Option A: Deploy with CLI (Recommended)

1. **Open terminal** and navigate to this project folder:
   ```bash
   cd path/to/investrealty
   ```
   (Replace `path/to/investrealty` with the actual folder location)

2. **Login to Vercel**:
   ```bash
   vercel login
   ```
   - This will open a browser window
   - Click "Continue" to authorize
   - Close the browser tab when done

3. **Deploy**:
   ```bash
   vercel
   ```
   - When asked "Set up and deploy?", type **Y** and press Enter
   - When asked "Which scope?", press Enter to select your account
   - When asked "Link to existing project?", type **N** and press Enter
   - When asked "What's your project name?", type: **investrealty** (or any name you want)
   - When asked "In which directory is your code located?", press Enter (current directory)
   - Wait for deployment to complete

4. **Your website is live!** 
   - Vercel will show you the URL (like `https://investrealty-xxx.vercel.app`)
   - Open it in your browser

---

### Option B: Deploy via GitHub (Auto-updates)

1. **Create a GitHub repository**:
   - Go to https://github.com
   - Click the **+** icon → "New repository"
   - Name it: `investrealty`
   - Click "Create repository"

2. **Upload your code**:
   - In your terminal, navigate to the project folder
   - Run these commands:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/investrealty.git
   git push -u origin main
   ```
   (Replace `YOUR_USERNAME` with your GitHub username)

3. **Connect to Vercel**:
   - Go to https://vercel.com/dashboard
   - Click **"Add New..."** → **"Project"**
   - Find and select your `investrealty` repository
   - Click **"Import"**
   - Framework Preset: Select **"Vite"**
   - Click **"Deploy"**

4. **Done!** Your site will be live in 1-2 minutes

---

## Step 5: Add a Custom Domain (Optional)

### If you bought a domain (e.g., from Namecheap, GoDaddy):

1. Go to your Vercel dashboard
2. Click on your project
3. Go to **"Settings"** → **"Domains"**
4. Enter your domain (e.g., `yourdomain.com`)
5. Click **"Add"**
6. Vercel will show you DNS records to add
7. Go to your domain provider and add those DNS records
8. Wait 5-60 minutes for DNS to propagate
9. Your site will be live on your custom domain!

---

## Updating Your Website

### If using CLI (Option A):
```bash
cd investrealty
# Make your changes to the code
vercel --prod
```

### If using GitHub (Option B):
```bash
# Make your changes
git add .
git commit -m "Updated website"
git push
```
Vercel will automatically redeploy!

---

## Project Structure

```
investrealty/
├── dist/              # Built files (auto-generated)
├── public/            # Static assets (images)
├── src/               # Source code
│   ├── components/    # UI components
│   ├── sections/      # Page sections
│   ├── App.tsx        # Main app
│   └── index.css      # Styles
├── index.html         # HTML entry
├── package.json       # Dependencies
├── tailwind.config.js # Tailwind config
├── tsconfig.json      # TypeScript config
└── vite.config.ts     # Vite config
```

---

## Common Issues & Solutions

### "command not found: vercel"
**Solution**: Run `npm install -g vercel` again, or try `npx vercel`

### "npm is not recognized"
**Solution**: Reinstall Node.js from https://nodejs.org

### Build fails
**Solution**: 
```bash
rm -rf node_modules
rm package-lock.json
npm install
npm run build
```

### Images not showing
**Solution**: Make sure all images are in the `public/` folder

---

## Need Help?

- Vercel Docs: https://vercel.com/docs
- Vercel Support: https://vercel.com/support
- React Docs: https://react.dev

---

## Your Website Features

✅ Modern React + TypeScript + Vite  
✅ Tailwind CSS styling  
✅ Responsive design (mobile-friendly)  
✅ Smooth animations  
✅ 15 AI-generated images  
✅ 8 complete sections  
✅ Fast loading  
✅ SEO-friendly  

---

**You're all set!** Follow the steps above and your website will be live on the internet permanently. 🚀

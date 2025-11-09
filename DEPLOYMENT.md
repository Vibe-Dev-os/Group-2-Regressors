# 🚀 Deployment Guide - Railway + Vercel

This guide will help you deploy your Student Grade Predictor application with:
- **Backend (FastAPI)** → Railway
- **Frontend (Next.js)** → Vercel

---

## 📋 Prerequisites

1. **GitHub Account** - Your code must be on GitHub
2. **Railway Account** - Sign up at [railway.app](https://railway.app)
3. **Vercel Account** - Sign up at [vercel.com](https://vercel.com)

---

## 🔧 Step 1: Prepare Your Repository

### 1.1 Push to GitHub

```bash
# Initialize git (if not already done)
git init

# Add all files
git add .

# Commit
git commit -m "Prepare for deployment"

# Add remote (replace with your repo URL)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git

# Push to GitHub
git push -u origin main
```

---

## 🚂 Step 2: Deploy Backend to Railway

### 2.1 Create New Project

1. Go to [railway.app](https://railway.app)
2. Click **"New Project"**
3. Select **"Deploy from GitHub repo"**
4. Choose your repository
5. Click **"Deploy Now"**

### 2.2 Configure Backend Service

1. Railway will auto-detect your project
2. Click on the deployed service
3. Go to **"Settings"** tab
4. Set **Root Directory** to: `backend`
5. Set **Start Command** to: `uvicorn main:app --host 0.0.0.0 --port $PORT`

### 2.3 Add Environment Variables (if needed)

1. Go to **"Variables"** tab
2. Add any environment variables your backend needs
3. Railway automatically provides `$PORT`

### 2.4 Get Your Backend URL

1. Go to **"Settings"** tab
2. Scroll to **"Domains"**
3. Click **"Generate Domain"**
4. Copy your Railway URL (e.g., `https://your-app.up.railway.app`)
5. **Save this URL** - you'll need it for Vercel!

### 2.5 Verify Backend Deployment

Visit your Railway URL in browser:
- `https://your-app.up.railway.app` - Should show API info
- `https://your-app.up.railway.app/docs` - Should show Swagger UI

### 2.6 Train the Model

![alt text](image.png)
```

Or use the Swagger UI at `/docs`

---

## ▲ Step 3: Deploy Frontend to Vercel

### 3.1 Install Vercel CLI (Optional)

```bash
npm i -g vercel
```

### 3.2 Deploy via Vercel Dashboard (Recommended)

1. Go to [vercel.com](https://vercel.com)
2. Click **"Add New Project"**
3. Import your GitHub repository
4. Configure project:
   - **Framework Preset**: Next.js (auto-detected)
   - **Root Directory**: `./` (leave as root)
   - **Build Command**: `npm run build` (auto-filled)
   - **Output Directory**: `.next` (auto-filled)

### 3.3 Add Environment Variables

**IMPORTANT:** Before deploying, add this environment variable:

1. In Vercel project settings, go to **"Environment Variables"**
2. Add:
   - **Name**: `NEXT_PUBLIC_API_URL`
   - **Value**: `https://your-app.up.railway.app` (your Railway URL)
   - **Environment**: Production, Preview, Development (select all)
3. Click **"Save"**

### 3.4 Deploy

1. Click **"Deploy"**
2. Wait for build to complete (2-3 minutes)
3. Your app will be live at `https://your-project.vercel.app`

### 3.5 Alternative: Deploy via CLI

```bash
# Login to Vercel
vercel login

# Deploy
vercel

# Follow prompts:
# - Link to existing project? No
# - Project name? [your-project-name]
# - Directory? ./
# - Override settings? No

# Set environment variable
vercel env add NEXT_PUBLIC_API_URL

# Enter your Railway URL when prompted

# Deploy to production
vercel --prod
```

---

## ✅ Step 4: Verify Deployment

### 4.1 Test Backend

Visit your Railway URL:
```
https://your-app.up.railway.app/docs
```

Try the `/dataset/info` endpoint to verify it's working.

### 4.2 Test Frontend

1. Visit your Vercel URL: `https://your-project.vercel.app`
2. Check that the homepage loads
3. Try making a prediction
4. Verify the demographics charts load

### 4.3 Test Integration

1. Fill out the prediction form
2. Click "Predict Final Grade"
3. Verify you get a prediction result
4. Check browser console for any CORS errors

---

## 🔄 Step 5: Update Deployment

### Update Backend (Railway)

Railway auto-deploys on every push to main:

```bash
# Make changes to backend
cd backend
# Edit files...

# Commit and push
git add .
git commit -m "Update backend"
git push origin main

# Railway will automatically redeploy
```

### Update Frontend (Vercel)

Vercel auto-deploys on every push to main:

```bash
# Make changes to frontend
# Edit files...

# Commit and push
git add .
git commit -m "Update frontend"
git push origin main

# Vercel will automatically redeploy
```

---

## 🐛 Troubleshooting

### Backend Issues

**Problem**: Railway build fails

**Solution**:
1. Check `requirements.txt` is in `backend/` folder
2. Verify Python version in `runtime.txt`
3. Check Railway logs for specific errors

---

**Problem**: Model not found error

**Solution**:
1. The model files in `backend/models/` need to be committed to Git
2. Or retrain the model after deployment using `/train` endpoint

---

**Problem**: Port binding error

**Solution**:
Railway provides `$PORT` automatically. Ensure your `main.py` uses:
```python
# This is already configured in your Procfile
uvicorn main:app --host 0.0.0.0 --port $PORT
```

---

### Frontend Issues

**Problem**: API calls fail with CORS error

**Solution**:
1. Verify `NEXT_PUBLIC_API_URL` is set in Vercel
2. Check CORS settings in `backend/main.py`
3. Ensure Railway URL is correct (no trailing slash)

---

**Problem**: Environment variable not working

**Solution**:
1. Redeploy after adding environment variables
2. Verify variable name is exactly `NEXT_PUBLIC_API_URL`
3. Check it's set for Production environment

---

**Problem**: Build fails on Vercel

**Solution**:
1. Check `package.json` has all dependencies
2. Verify Node.js version compatibility
3. Check Vercel build logs for specific errors

---

### Integration Issues

**Problem**: Predictions return 500 error

**Solution**:
1. Check Railway logs for backend errors
2. Verify model is trained (call `/train` endpoint)
3. Ensure all 32 form fields are being sent

---

**Problem**: Slow response times

**Solution**:
1. Railway free tier may have cold starts
2. Consider upgrading Railway plan for better performance
3. First request after inactivity may be slow

---

## 💰 Cost Breakdown

### Railway (Backend)
- **Free Tier**: $5 credit/month (usually sufficient for small projects)
- **Hobby Plan**: $5/month (500 hours)
- **Pro Plan**: $20/month (unlimited)

### Vercel (Frontend)
- **Hobby (Free)**: Perfect for personal projects
- **Pro**: $20/month (for commercial use)

**Total Cost for Small Project**: FREE (using free tiers)

---

## 🔐 Security Best Practices

1. **Never commit `.env` files** - Already in `.gitignore`
2. **Use environment variables** for sensitive data
3. **Enable HTTPS** - Both Railway and Vercel provide this automatically
4. **Review CORS settings** - Only allow your Vercel domain in production
5. **Keep dependencies updated** - Regularly update `requirements.txt` and `package.json`

---

## 📊 Monitoring

### Railway Monitoring
1. Go to your Railway project
2. Click **"Metrics"** tab
3. View CPU, Memory, and Network usage

### Vercel Analytics
1. Go to your Vercel project
2. Click **"Analytics"** tab
3. View page views, performance metrics

---

## 🎯 Production Checklist

Before going live, ensure:

- [ ] Backend deployed to Railway successfully
- [ ] Model trained on Railway (call `/train` endpoint)
- [ ] Frontend deployed to Vercel successfully
- [ ] Environment variable `NEXT_PUBLIC_API_URL` set in Vercel
- [ ] CORS configured correctly in backend
- [ ] Test prediction flow end-to-end
- [ ] Check all pages load correctly
- [ ] Verify demographics charts display
- [ ] Test on mobile devices
- [ ] Check browser console for errors
- [ ] Review Railway and Vercel logs

---

## 📞 Support Resources

- **Railway Docs**: https://docs.railway.app
- **Vercel Docs**: https://vercel.com/docs
- **FastAPI Docs**: https://fastapi.tiangolo.com
- **Next.js Docs**: https://nextjs.org/docs

---

## 🎉 Success!

Your Student Grade Predictor is now live! 

- **Frontend**: `https://your-project.vercel.app`
- **Backend**: `https://your-app.up.railway.app`
- **API Docs**: `https://your-app.up.railway.app/docs`

Share your deployed app with the world! 🚀

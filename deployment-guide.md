# Deployment Guide for Bhumantra Vivah

## Platform-Specific Instructions

### 🌟 Railway (Recommended for Full-Stack)

1. **Connect Repository**
   ```bash
   # Push your code to GitHub first
   git remote add origin https://github.com/YOUR_USERNAME/bhumantra-vivah.git
   git push -u origin main
   ```

2. **Deploy on Railway**
   - Visit [railway.app](https://railway.app)
   - Click "Deploy from GitHub repo"
   - Select your repository
   - Railway will auto-detect Node.js and deploy

3. **Add Environment Variables**
   ```
   DATABASE_URL=postgresql://... (Railway provides this)
   SESSION_SECRET=your-secret-key
   FAST2SMS_API_KEY=your-sms-api-key
   NODE_ENV=production
   ```

4. **Database Setup**
   - Railway automatically provisions PostgreSQL
   - Run: `npm run db:push` to set up tables

### 🚀 Vercel (Frontend + Serverless API)

1. **Project Structure Update**
   ```bash
   # Move API routes to /api folder for Vercel
   mkdir api
   # Convert Express routes to Vercel serverless functions
   ```

2. **Deploy Frontend**
   - Connect GitHub repo to Vercel
   - Build command: `npm run build`
   - Output directory: `dist`

3. **Environment Variables**
   ```
   DATABASE_URL=your-postgresql-url
   SESSION_SECRET=your-secret
   FAST2SMS_API_KEY=your-key
   ```

### 🎯 Render (Production Ready)

1. **Create Services**
   - Web Service: Node.js app
   - PostgreSQL: Managed database

2. **Build Settings**
   ```
   Build Command: npm install && npm run build
   Start Command: npm start
   ```

3. **Environment Variables**
   ```
   DATABASE_URL=internal:postgresql-url
   SESSION_SECRET=generate-strong-secret
   FAST2SMS_API_KEY=your-api-key
   ```

### 💎 Digital Ocean App Platform

1. **App Spec Configuration**
   ```yaml
   name: bhumantra-vivah
   services:
   - name: web
     source_dir: /
     github:
       repo: your-username/bhumantra-vivah
       branch: main
     run_command: npm start
     environment_slug: node-js
     instance_count: 1
     instance_size_slug: basic-xxs
   databases:
   - name: db
     engine: PG
     version: "14"
   ```

## 📊 Cost Comparison

| Platform | Monthly Cost | Features |
|----------|-------------|----------|
| **Railway** | ~$5-20 | Full-stack, PostgreSQL included |
| **Vercel** | Free-$20 | Frontend + Serverless API |
| **Render** | ~$44 | Always-on server + managed DB |
| **DigitalOcean** | ~$27 | Full control, managed services |
| **Netlify + Supabase** | Free-$10 | Serverless, good free tiers |

## 🔧 Pre-Deployment Checklist

### ✅ Code Preparation
- [x] Environment variables configured
- [x] Database schema ready (`npm run db:push`)
- [x] Production build tested (`npm run build`)
- [x] Dependencies updated and secure
- [x] Error handling implemented

### ✅ Database Setup
- [x] PostgreSQL database provisioned
- [x] Connection string configured
- [x] Tables created via Drizzle migrations
- [x] Session store configured

### ✅ Authentication & SMS
- [x] Fast2SMS API key obtained
- [x] Session secret generated
- [x] OTP verification tested
- [x] Phone number validation working

### ✅ Frontend Optimization
- [x] Build process working
- [x] Static assets optimized
- [x] Routes configured properly
- [x] API endpoints tested

## 🚀 Quick Start Commands

### For Railway:
```bash
# 1. Install Railway CLI
npm install -g @railway/cli

# 2. Login and deploy
railway login
railway link
railway up
```

### For Vercel:
```bash
# 1. Install Vercel CLI
npm install -g vercel

# 2. Deploy
vercel --prod
```

### For Render:
1. Connect GitHub repository
2. Configure build settings in dashboard
3. Deploy automatically on push

## 🌐 Domain Setup

### Custom Domain Configuration
1. **Buy domain** (recommended: namecheap.com, godaddy.com)
2. **Configure DNS** pointing to your deployment platform
3. **Enable HTTPS** (automatic on most platforms)
4. **Suggested domains:**
   - bhumantra.com
   - bhumiharmatrimony.com
   - bhumantravivah.com

### SSL Certificate
- All major platforms provide free SSL certificates
- Automatic renewal included
- Custom domains supported

## 📱 Mobile Optimization

Your app is already mobile-optimized with:
- Responsive Tailwind CSS design
- Touch-friendly interactions
- Mobile-first authentication flow
- Optimized form layouts

## 🔍 Monitoring & Analytics

### Recommended Tools
- **Error Tracking:** Sentry (free tier)
- **Analytics:** Google Analytics 4
- **Performance:** Vercel Analytics or Railway metrics
- **Uptime Monitoring:** UptimeRobot (free)

## 🛡️ Security Considerations

### Production Security
- [x] Environment variables secured
- [x] Database connections encrypted
- [x] Session security configured
- [x] Input validation implemented
- [x] Rate limiting ready (credit system)

### Additional Security
- Consider adding Cloudflare for DDoS protection
- Implement proper CORS policies
- Add request rate limiting
- Regular security updates

## 📞 Support

After deployment, your app will have:
- Working authentication system
- SMS OTP verification
- Credit-based profile system
- Beautiful Indian matrimonial design
- Mobile-responsive interface
- Secure database storage

Choose the platform that best fits your budget and technical requirements!
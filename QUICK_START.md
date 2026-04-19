# ⚡ Quick Start - Deploy in 2 Minutes

## Your Configuration
✅ **Android Package**: `com.meaz.app`  
✅ **SHA-256**: `642D820DB88EFE40C1B892657A9CD67FF4DE5F06D224BAC38514908F5E9C441E`  
✅ **Security**: Production-grade headers configured  
✅ **Ready**: Everything is set up!

---

## 🚀 Deploy Now (3 Commands)

```bash
# 1. Navigate to folder
cd vercel-deploy

# 2. Login to Vercel (first time only)
npx vercel login

# 3. Deploy
npx vercel --prod
```

**That's it!** 🎉

---

## 📝 After Deployment

### 1. Copy Your URL
After deployment, you'll see:
```
✅ Production: https://your-project.vercel.app
```
**Copy this URL!**

### 2. Update 2 Files in Your App

#### File 1: `src/services/deepLinkService.ts` (Line 11)
```typescript
const WEB_DOMAIN = 'your-project.vercel.app'; // Paste your URL here
```

#### File 2: `android/app/src/main/AndroidManifest.xml` (Line ~95)
```xml
<data android:host="your-project.vercel.app"/> <!-- Paste your URL here -->
```

### 3. Rebuild App
```bash
npx expo run:android
```

---

## ✅ Test It Works

### Quick Test
Open in browser:
```
https://your-project.vercel.app/.well-known/assetlinks.json
```
Should show JSON with your SHA-256 ✅

### Full Test
1. Generate QR code in your app
2. Scan with Android camera
3. App opens directly! 🎉

---

## 🔒 Security Features Included

✅ Content Security Policy (XSS protection)  
✅ X-Frame-Options (Clickjacking protection)  
✅ X-Content-Type-Options (MIME sniffing protection)  
✅ HTTPS enforced automatically  
✅ Proper CORS headers  
✅ Security headers on all routes

---

## 📚 Need More Help?

- **Full Guide**: Read `DEPLOYMENT_INSTRUCTIONS.md`
- **Details**: Read `README.md`
- **Vercel Docs**: https://vercel.com/docs

---

## 🎯 Summary

1. ✅ Your SHA-256 is already configured
2. ✅ Security headers are production-ready
3. ✅ Just deploy and update 2 files
4. ✅ QR codes will work perfectly!

**Deploy now:**
```bash
cd vercel-deploy && npx vercel --prod
```

# 🚀 Deployment Instructions

## Prerequisites
- Node.js installed
- Vercel account (free): https://vercel.com/signup

---

## Step-by-Step Deployment

### Step 1: Install Vercel CLI
```bash
npm install -g vercel
```

### Step 2: Navigate to Folder
```bash
cd vercel-deploy
```

### Step 3: Login to Vercel
```bash
vercel login
```
Follow the prompts to authenticate.

### Step 4: Deploy
```bash
vercel --prod
```

You'll be asked:
- **Set up and deploy?** → Yes
- **Which scope?** → Your account
- **Link to existing project?** → No
- **Project name?** → meaz-app (or your choice)
- **Directory?** → ./ (current directory)
- **Override settings?** → No

### Step 5: Note Your URL
After deployment, you'll get:
```
✅ Production: https://meaz-app.vercel.app
```

**Copy this URL!** You'll need it for the next steps.

---

## After Deployment

### 1. Verify File is Accessible
Open in browser or use curl:
```bash
curl https://your-project.vercel.app/.well-known/assetlinks.json
```

Should return JSON with your SHA-256 fingerprint.

### 2. Test with Google Validator
1. Go to: https://developers.google.com/digital-asset-links/tools/generator
2. Enter your details:
   - **Domain**: `your-project.vercel.app`
   - **Package**: `com.meaz.app`
   - **SHA-256**: `64:2D:82:0D:B8:8E:FE:40:C1:B8:92:65:7A:9C:D6:7F:F4:DE:5F:06:D2:24:BA:C3:85:14:90:8F:5E:9C:44:1E`
3. Click "Test statement"
4. Should show ✅ Success

---

## Update Your App

### File 1: src/services/deepLinkService.ts
Find line 11 and update:
```typescript
const WEB_DOMAIN = 'your-project.vercel.app'; // Replace with your URL
```

### File 2: android/app/src/main/AndroidManifest.xml
Find the App Links intent filter (around line 95) and update:
```xml
<data android:host="your-project.vercel.app"/>
```

### Rebuild App
```bash
npx expo run:android
```

---

## Test Everything

### Test 1: Landing Page
Open in browser:
```
https://your-project.vercel.app
```
Should show Meaz landing page.

### Test 2: Deep Link
Open in browser:
```
https://your-project.vercel.app/profile/test-123
```
Should redirect to Play Store (if app not installed).

### Test 3: Android Device
```bash
adb shell am start -W -a android.intent.action.VIEW \
  -d "https://your-project.vercel.app/profile/test-123"
```
Should open your app directly.

### Test 4: QR Code
1. Generate QR in your app
2. Scan with Android camera
3. Should open app directly!

---

## Add Custom Domain (Optional)

If you want `meaz.app` instead of `meaz-app.vercel.app`:

### 1. Buy Domain
- Namecheap: https://www.namecheap.com
- GoDaddy: https://www.godaddy.com
- Google Domains: https://domains.google

### 2. Add to Vercel
1. Go to: https://vercel.com/dashboard
2. Select your project
3. Settings → Domains
4. Click "Add"
5. Enter: `meaz.app`
6. Click "Add"

### 3. Configure DNS
Vercel will show DNS records to add:

**A Record:**
```
Type: A
Name: @
Value: 76.76.21.21
```

**CNAME Record:**
```
Type: CNAME
Name: www
Value: cname.vercel-dns.com
```

Add these in your domain registrar's DNS settings.

### 4. Wait for Propagation
- DNS: 5-60 minutes
- SSL: Automatic (Vercel handles it)

### 5. Update App Code
Change `your-project.vercel.app` to `meaz.app` in:
- `src/services/deepLinkService.ts`
- `android/app/src/main/AndroidManifest.xml`

### 6. Rebuild
```bash
npx expo run:android
```

---

## Troubleshooting

### "Command not found: vercel"
```bash
npm install -g vercel
```

### "Authentication required"
```bash
vercel login
```

### "404 Not Found" on assetlinks.json
- Check you deployed from `vercel-deploy` folder
- Check `vercel.json` exists in root
- Redeploy: `vercel --prod`

### App Opens Browser Instead of App
1. Wait 10-15 minutes for Android verification
2. Uninstall and reinstall app
3. Clear app data
4. Test again

---

## Quick Commands Reference

```bash
# Deploy
vercel --prod

# Check deployments
vercel ls

# View logs
vercel logs

# Remove deployment
vercel rm <deployment-url>

# Help
vercel --help
```

---

## Support

- Vercel Docs: https://vercel.com/docs
- Vercel Support: https://vercel.com/support
- Android App Links: https://developer.android.com/training/app-links

---

## ✅ Checklist

- [ ] Vercel CLI installed
- [ ] Logged into Vercel
- [ ] Deployed successfully
- [ ] Verified assetlinks.json accessible
- [ ] Tested with Google validator
- [ ] Updated deepLinkService.ts
- [ ] Updated AndroidManifest.xml
- [ ] Rebuilt app
- [ ] Tested on Android device
- [ ] Tested QR codes

---

## 🎉 Done!

Your Android App Links are live and working!

QR codes will now open your app directly on Android devices.

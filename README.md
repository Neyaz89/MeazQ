# Meaz App Links - Vercel Deployment

## 🚀 Quick Deploy (3 Steps)

### 1. Install Vercel CLI (if not installed)
```bash
npm i -g vercel
```

### 2. Login to Vercel
```bash
vercel login
```

### 3. Deploy
```bash
cd vercel-deploy
vercel --prod
```

That's it! 🎉

---

## 📦 What's Included

### ✅ Android App Links (Fully Configured)
- **Package**: `com.meaz.app`
- **SHA-256**: `642D820DB88EFE40C1B892657A9CD67FF4DE5F06D224BAC38514908F5E9C441E`
- **File**: `.well-known/assetlinks.json`

### ✅ Security Features
- Content Security Policy (CSP)
- X-Frame-Options (Clickjacking protection)
- X-Content-Type-Options (MIME sniffing protection)
- X-XSS-Protection
- Referrer Policy
- Permissions Policy
- HTTPS enforced by Vercel

### ✅ Landing Page
- Responsive design
- Device detection
- Auto-redirect to stores
- Deep link handling
- Professional UI

### ✅ Vercel Configuration
- Proper headers for assetlinks.json
- Security headers for all routes
- Caching optimization
- Rewrite rules

---

## 📁 Folder Structure

```
vercel-deploy/
├── .well-known/
│   └── assetlinks.json          ← Android verification (CONFIGURED ✅)
├── index.html                   ← Landing page
├── vercel.json                  ← Vercel config with security
├── package.json                 ← Project metadata
├── robots.txt                   ← SEO
├── .gitignore                   ← Git ignore
├── .vercelignore                ← Vercel ignore
└── README.md                    ← This file
```

---

## 🔧 After Deployment

### 1. Get Your Vercel URL
After running `vercel --prod`, you'll get a URL like:
```
https://your-project-name.vercel.app
```

### 2. Verify assetlinks.json
Check that the file is accessible:
```bash
curl https://your-project-name.vercel.app/.well-known/assetlinks.json
```

Should return:
```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "com.meaz.app",
    "sha256_cert_fingerprints": [
      "642D820DB88EFE40C1B892657A9CD67FF4DE5F06D224BAC38514908F5E9C441E"
    ]
  }
}]
```

### 3. Update Your App Code

Update these files with your Vercel domain:

#### File 1: `src/services/deepLinkService.ts` (Line 11)
```typescript
// Before:
const WEB_DOMAIN = 'meaz.app';

// After:
const WEB_DOMAIN = 'your-project-name.vercel.app';
```

#### File 2: `android/app/src/main/AndroidManifest.xml` (Line ~95)
```xml
<!-- Before: -->
<data android:host="meaz.app"/>

<!-- After: -->
<data android:host="your-project-name.vercel.app"/>
```

### 4. Rebuild Your App
```bash
npx expo run:android
```

---

## 🎯 Testing

### Test 1: File Accessibility
```bash
curl https://your-project-name.vercel.app/.well-known/assetlinks.json
```
✅ Should return JSON (not 404)

### Test 2: Google Validator
1. Go to: https://developers.google.com/digital-asset-links/tools/generator
2. Enter:
   - **Domain**: `your-project-name.vercel.app`
   - **Package**: `com.meaz.app`
   - **Fingerprint**: `64:2D:82:0D:B8:8E:FE:40:C1:B8:92:65:7A:9C:D6:7F:F4:DE:5F:06:D2:24:BA:C3:85:14:90:8F:5E:9C:44:1E`
3. Click "Test statement"
4. ✅ Should show "Success"

### Test 3: Android Device
```bash
adb shell am start -W -a android.intent.action.VIEW \
  -d "https://your-project-name.vercel.app/profile/test-id"
```
✅ App should open directly

### Test 4: QR Code (Best Test!)
1. Generate QR code in your app
2. Scan with Android camera
3. ✅ App opens directly (no browser)

---

## 🌐 Add Custom Domain (Optional)

### Option 1: Use Vercel Subdomain (Free)
Just use `your-project-name.vercel.app` - works perfectly!

### Option 2: Add Custom Domain
1. Go to Vercel Dashboard
2. Select your project
3. Settings → Domains
4. Add `meaz.app`
5. Follow DNS instructions
6. Update app code with `meaz.app`

---

## 🔒 Security Features

### Headers Applied
- **Content-Security-Policy**: Prevents XSS attacks
- **X-Frame-Options**: Prevents clickjacking
- **X-Content-Type-Options**: Prevents MIME sniffing
- **X-XSS-Protection**: Browser XSS protection
- **Referrer-Policy**: Controls referrer information
- **Permissions-Policy**: Restricts browser features

### HTTPS
- Automatically enforced by Vercel
- Free SSL certificate
- Required for Android App Links

### Input Validation
- Deep link validation in JavaScript
- Path sanitization
- Device detection

---

## 📋 Deployment Checklist

- [x] Android SHA-256 configured
- [x] assetlinks.json created
- [x] Security headers configured
- [x] Landing page created
- [x] Vercel config ready
- [ ] Deploy to Vercel
- [ ] Verify file accessibility
- [ ] Test with Google validator
- [ ] Update app code with domain
- [ ] Rebuild app
- [ ] Test on Android device
- [ ] Test QR codes

---

## 🆘 Troubleshooting

### 404 on assetlinks.json
**Solution**: Check deployment
```bash
vercel ls
vercel inspect <deployment-url>
```

### Google Validator Fails
**Solution**: Check format
- Verify SHA-256 is correct (no colons, uppercase)
- Check JSON syntax
- Ensure file is accessible

### App Opens Browser Instead of App
**Solution**: Wait and reinstall
1. Wait 10-15 minutes for Android verification
2. Uninstall app
3. Reinstall: `npx expo run:android`
4. Test again

### Security Headers Not Applied
**Solution**: Check vercel.json
- Ensure vercel.json is in root
- Redeploy: `vercel --prod`

---

## 💡 Pro Tips

1. **Test with Vercel URL first** before adding custom domain
2. **Use debug SHA-256** for testing (already configured)
3. **Add release SHA-256** when publishing to Play Store
4. **Keep both fingerprints** in assetlinks.json array
5. **Clear app data** if links don't work

---

## 📚 Resources

- [Android App Links Guide](https://developer.android.com/training/app-links)
- [Digital Asset Links](https://developers.google.com/digital-asset-links)
- [Vercel Documentation](https://vercel.com/docs)
- [Vercel Security](https://vercel.com/docs/security)

---

## ✨ You're Ready!

Everything is configured with production-grade security. Just deploy and test!

```bash
cd vercel-deploy
vercel --prod
```

🚀 Your QR codes will work perfectly on Android!

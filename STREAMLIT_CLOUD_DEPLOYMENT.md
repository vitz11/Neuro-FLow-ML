# 🚀 Deploying NeuroFlow on Streamlit Cloud

## **Step-by-Step Deployment Guide**

### **Phase 1: Prepare for Deployment**

#### 1. Add Streamlit Configuration File
Already created: `.streamlit/secrets.toml`

This file contains your Kaggle credentials and should:
- ✅ Be in `.gitignore` (already done)
- ✅ NOT be committed to GitHub
- ✅ Only exist locally for testing

#### 2. Update Your Code
Already updated: `pipelines/data_loader.py`

Now supports both:
- Local: `.env` and `.streamlit/secrets.toml`
- Cloud: Streamlit Cloud Secrets

#### 3. Commit Changes
```bash
cd C:\Users\vitth\Desktop\automl_system
git add .
git commit -m "Add Streamlit secrets configuration for cloud deployment"
git push origin main
```

---

### **Phase 2: Deploy to Streamlit Cloud**

#### Step 1: Go to Streamlit Cloud
1. Open: https://share.streamlit.io
2. Sign in with GitHub (use vitz11)
3. Click "New app"

#### Step 2: Deploy Your App
Fill in:
- **GitHub repository:** `vitz11/neuroflow`
- **Branch:** `main`
- **File path:** `app/main.py`
- Click "Deploy"

Streamlit will:
- Clone your repo
- Install requirements.txt
- Run your app
- Provide a public URL like: `https://neuroflow-xxxxx.streamlit.app`

#### Step 3: Add Secrets to Streamlit Cloud

**IMPORTANT:** This is where you set your Kaggle credentials securely!

1. In Streamlit Cloud dashboard, find your app
2. Click the **three dots (...)** → **Settings**
3. Go to **Secrets** tab
4. Paste this TOML code:

```toml
[kaggle]
username = "vitthalgautam"
key = "KGAT_661230639faecddfcb8fc670721be4c9"
```

5. Click **Save**
6. **Wait ~1 minute** for changes to propagate

---

### **Phase 3: Test Your Deployment**

1. Open your app URL (Streamlit will provide after deployment)
2. Try searching for Kaggle datasets
3. Test uploading a CSV file
4. Train a model

---

## 📝 **Important Notes:**

✅ **Secrets are Encrypted:**
- Stored securely on Streamlit servers
- Not visible in logs
- Never sent to client

✅ **Multiple Environment Support:**
- Local: Uses `.env` or `.streamlit/secrets.toml`
- Cloud: Uses Streamlit Cloud Secrets
- Code automatically detects which to use

✅ **Security:**
- `.streamlit/secrets.toml` is in `.gitignore`
- Never commit real credentials
- Use `secrets.toml.example` for team reference

---

## 🔄 **Troubleshooting**

### Error: "Kaggle API not found"
- ✅ Check secrets are added in Streamlit Cloud settings
- ✅ Wait 1 minute for propagation
- ✅ Redeploy the app

### Error: "Dataset search failed"
- ✅ Verify Kaggle credentials are correct
- ✅ Check internet connection
- ✅ Kaggle API might be rate-limited

### App takes too long to load
- ✅ First load is slower (installs dependencies)
- ✅ Subsequent loads are faster (cached)

---

## 📊 **Performance Notes:**

- **First deployment:** 2-3 minutes
- **Subsequent redeployments:** 30-60 seconds
- **App loading:** 5-10 seconds after deployment
- **Model training:** Varies by dataset size

---

## 💡 **Pro Tips:**

1. **Share Your App:**
   - Copy the URL (e.g., `https://neuroflow-xxxxx.streamlit.app`)
   - Share on LinkedIn, Twitter, portfolio

2. **Add to README:**
   ```markdown
   ## 🚀 Try Live Demo
   [NeuroFlow on Streamlit Cloud](https://neuroflow-xxxxx.streamlit.app)
   ```

3. **Monitor Logs:**
   - Click "Manage app" → "View logs"
   - See errors and debug issues

4. **Custom Domain (Pro):**
   - Streamlit Cloud Pro allows custom domains
   - Turn `https://neuroflow-xxxxx.streamlit.app` → `https://neuroflow.yourdomain.com`

---

## ✨ **After Deployment:**

Your app is now:
- 🌍 Live on the internet
- 🔐 Securely handling your Kaggle credentials
- 📱 Accessible from any device
- 🚀 Automatically updated when you push to GitHub

**Share your live app with the world!** 🎉

---

## 📞 **Helpful Links:**

- Streamlit Cloud: https://share.streamlit.io
- Streamlit Secrets Docs: https://docs.streamlit.io/deploy/streamlit-cloud/manage-your-app/secrets-management
- Streamlit deployment guide: https://docs.streamlit.io/deploy/streamlit-cloud

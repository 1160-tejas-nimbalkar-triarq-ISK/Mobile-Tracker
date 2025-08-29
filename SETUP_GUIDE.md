# 🚀 Google Sheets Backend Setup Guide

## 📋 **Step 1: Create Google Sheet**

1. **Go to [sheets.google.com](https://sheets.google.com)**
2. **Create a new spreadsheet**
3. **Name it**: "Mobile Phone Tracker Database"
4. **Share it**: Make it accessible to anyone with the link

## 🔑 **Step 2: Get Google API Key**

1. **Go to [Google Cloud Console](https://console.cloud.google.com/)**
2. **Create a new project** or select existing
3. **Enable Google Sheets API**:
   - Go to "APIs & Services" → "Library"
   - Search for "Google Sheets API"
   - Click "Enable"
4. **Create API Key**:
   - Go to "APIs & Services" → "Credentials"
   - Click "Create Credentials" → "API Key"
   - Copy the API key

## 📊 **Step 3: Set Up Sheet Structure**

### **Sheet Layout:**
```
A1: Current Phone Holder
A2: Person Name | B2: Action | C2: Timestamp | D2: From
A3: [data]      | B3: [data] | C3: [data]    | D3: [data]
```

### **Column Headers:**
- **Column A**: Person Name
- **Column B**: Action (Received Phone)
- **Column C**: Timestamp
- **Column D**: From (Previous Holder)

## ⚙️ **Step 4: Update App Configuration**

1. **Open `script.js`**
2. **Replace these values:**
   ```javascript
   const GOOGLE_SHEET_ID = 'YOUR_ACTUAL_SHEET_ID'; // From sheet URL
   const GOOGLE_API_KEY = 'YOUR_ACTUAL_API_KEY';   // From Google Cloud Console
   ```

### **How to Get Sheet ID:**
- Open your Google Sheet
- Look at the URL: `https://docs.google.com/spreadsheets/d/SHEET_ID_HERE/edit`
- Copy the `SHEET_ID_HERE` part

## 🔒 **Step 5: Security Settings**

1. **In Google Cloud Console:**
   - Go to "APIs & Services" → "Credentials"
   - Click on your API key
   - Under "Application restrictions": Select "HTTP referrers"
   - Add your domain (or leave unrestricted for testing)

## ✅ **Step 6: Test the App**

1. **Open your app**
2. **Try handovering the phone**
3. **Check Google Sheet** - data should appear automatically
4. **Share the app URL** with team members

## 🌐 **Step 7: Share with Team**

### **Share the App URL:**
- Deploy to GitHub Pages, Netlify, or similar
- Share the URL with your team
- Everyone will see the same data in real-time!

## 📱 **How It Works Now:**

### **✅ Shared Data:**
- **All users see the same information**
- **Real-time updates** across devices
- **Centralized database** (Google Sheets)
- **Automatic synchronization**

### **🔄 Data Flow:**
1. **User A** handovers phone → Data saved to Google Sheet
2. **User B** opens app → Data loaded from Google Sheet
3. **Everyone sees the same current holder**
4. **Complete handover history** shared

## 🚨 **Troubleshooting:**

### **If data doesn't save:**
- Check API key is correct
- Check Sheet ID is correct
- Check Sheet is shared publicly
- Check Google Sheets API is enabled

### **If data doesn't load:**
- Check internet connection
- Check API key permissions
- Check Sheet sharing settings

## 🎯 **Benefits of This Solution:**

- ✅ **No database setup required**
- ✅ **Free Google Sheets storage**
- ✅ **Real-time data sharing**
- ✅ **Easy to manage and backup**
- ✅ **Accessible from anywhere**
- ✅ **Team collaboration enabled**

## 🔄 **Auto-Refresh:**
- App refreshes data every 30 seconds
- Ensures everyone sees latest updates
- No manual refresh needed

---

**🎉 Your app now has a shared backend! All team members will see the same data in real-time!**

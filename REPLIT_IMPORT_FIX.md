# Fix for Replit Import Configuration Issue

## 🚨 When Importing to Another Replit Account

**Common Issue:** "bash: npm: command not found" error when trying to run the project

### **Step 1: Configure Run Command**
In the Replit configuration screen:
- Click **"Configure Run Command"** button
- Enter exactly: `npm run dev`
- Save the configuration

### **Step 2: Add Required Modules**
Click **"Add more modules"** and select:
- `nodejs-20` (Node.js 20 runtime)
- `postgresql-16` (PostgreSQL database)
- `web` (Web development tools)

### **Step 3: Install Dependencies**
**Important:** Don't use `npm install` in the console. Instead:
1. Go to **Packages** tab (📦) in Replit
2. Click **"Install all packages"** 
3. Or wait for Replit to auto-install when you run the project

**Alternative:** Use the reboot/restart option in Replit to refresh the environment

### **Step 4: Environment Variables**
Go to **Secrets** tab (🔒 lock icon) and add these:

```
DATABASE_URL=your_database_connection_string
SESSION_SECRET=your_super_secret_session_key_here
FAST2SMS_API_KEY=your_fast2sms_api_key
NODE_ENV=development
```

### **Step 5: Database Setup**
In the Console, run:
```bash
npm run db:push
```

### **Step 6: Start Application**
Click the **Run** button or execute:
```bash
npm run dev
```

## ✅ **Expected Result**
After following these steps:
- Server starts on port 5000
- Authentication system works
- SMS integration functional
- Database connected
- Full matrimonial app running

## ⚡ **Quick Fix for "npm: command not found"**

If you see `bash: npm: command not found` error:

1. **Restart the Repl:**
   - Click the **three dots menu (⋮)** 
   - Select **"Restart Repl"**

2. **Or refresh the shell:**
   - Close all console tabs
   - Open a new Shell tab
   - The npm command should now work

## 🔧 **Alternative: Manual Configuration**

If the GUI configuration doesn't work, create these files manually:

**Create `.replit` file:**
```toml
modules = ["nodejs-20", "web", "postgresql-16"]
run = "npm run dev"

[nix]
channel = "stable-24_05"

[deployment]
deploymentTarget = "autoscale"
build = ["npm", "run", "build"]
run = ["npm", "run", "start"]

[[ports]]
localPort = 5000
externalPort = 80

[env]
PORT = "5000"
```

**Verify `package.json` scripts:**
```json
{
  "scripts": {
    "dev": "NODE_ENV=development tsx server/index.ts",
    "build": "vite build && esbuild server/index.ts --platform=node --packages=external --bundle --format=esm --outdir=dist",
    "start": "NODE_ENV=production node dist/index.js",
    "db:push": "drizzle-kit push"
  }
}
```

## 🎯 **Troubleshooting**

### **If "npm install" fails:**
```bash
rm -rf node_modules package-lock.json
npm cache clean --force
npm install
```

### **If database connection fails:**
- Check DATABASE_URL in Secrets
- Ensure PostgreSQL module is installed
- Verify connection string format

### **If SMS doesn't work:**
- Verify FAST2SMS_API_KEY in Secrets
- Check API key validity
- Test with a simple signup

## 📱 **Final Test**
1. Open the web preview
2. Try signup with Indian phone number
3. Check if OTP is sent/logged
4. Verify login works
5. Test dashboard access

Your complete matrimonial platform should now work perfectly in the new Replit account!
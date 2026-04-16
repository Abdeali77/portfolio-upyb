# 🚀 Yakoub Benghalleb Portfolio - Setup & Running Guide

## تعليمات الإعداد والتشغيل

---

## English Version

### Prerequisites
- **Node.js** (v18 or higher) - Download from https://nodejs.org/
- **pnpm** (v10 or higher) - Package manager
- **VS Code** - Download from https://code.visualstudio.com/

### Step 1: Extract the ZIP File
1. Extract `yaakoub-portfolio.zip` to your desired location
2. Navigate to the extracted folder

### Step 2: Open in VS Code
1. Open VS Code
2. Click **File → Open Folder**
3. Select the `yaakoub-portfolio` folder
4. Click **Open**

### Step 3: Install Dependencies
1. Open the integrated terminal in VS Code:
   - Press `Ctrl + `` (backtick) on Windows/Linux
   - Press `Cmd + `` on Mac
   
2. Run the following command:
```bash
pnpm install
```

This will install all required packages (~2-3 minutes).

### Step 4: Start the Development Server
Run the development server:
```bash
pnpm run dev
```

You should see output like:
```
➜  Local:   http://localhost:3000/
➜  Network: http://169.254.0.21:3000/
```

### Step 5: Open in Browser
Click on the **Local** link or open your browser and go to:
```
http://localhost:3000
```

Your portfolio website will load with all animations and features active!

### Available Commands
```bash
pnpm run dev      # Start development server
pnpm run build    # Build for production
pnpm run preview  # Preview production build
pnpm run check    # Check TypeScript errors
pnpm run format   # Format code with Prettier
```

---

## النسخة العربية

### المتطلبات
- **Node.js** (v18 أو أحدث) - حمّل من https://nodejs.org/
- **pnpm** (v10 أو أحدث) - مدير الحزم
- **VS Code** - حمّل من https://code.visualstudio.com/

### الخطوة 1: فك ضغط ملف ZIP
1. فك ضغط `yaakoub-portfolio.zip` في المجلد المطلوب
2. انتقل إلى المجلد المستخرج

### الخطوة 2: فتح في VS Code
1. افتح VS Code
2. اضغط على **File → Open Folder**
3. اختر مجلد `yaakoub-portfolio`
4. اضغط **Open**

### الخطوة 3: تثبيت المكتبات
1. افتح Terminal المدمج في VS Code:
   - اضغط `Ctrl + `` على Windows/Linux
   - اضغط `Cmd + `` على Mac

2. أدخل الأمر التالي:
```bash
pnpm install
```

سيتم تثبيت جميع المكتبات المطلوبة (2-3 دقائق تقريباً).

### الخطوة 4: تشغيل خادم التطوير
شغّل خادم التطوير:
```bash
pnpm run dev
```

ستظهر رسالة مثل:
```
➜  Local:   http://localhost:3000/
➜  Network: http://169.254.0.21:3000/
```

### الخطوة 5: فتح في المتصفح
انقر على رابط **Local** أو افتح متصفحك وانتقل إلى:
```
http://localhost:3000
```

سيتم تحميل موقع المحفظة الخاص بك مع جميع الرسوم المتحركة والميزات!

### الأوامر المتاحة
```bash
pnpm run dev      # تشغيل خادم التطوير
pnpm run build    # بناء للإنتاج
pnpm run preview  # معاينة البناء الإنتاجي
pnpm run check    # التحقق من أخطاء TypeScript
pnpm run format   # تنسيق الكود
```

---

## Project Structure

```
yaakoub-portfolio/
├── client/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Home.tsx
│   │   │   ├── About.tsx
│   │   │   ├── Projects.tsx
│   │   │   └── Contact.tsx
│   │   ├── components/
│   │   │   ├── Navigation.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── ProfilePhoto.tsx
│   │   │   ├── ContactForm.tsx
│   │   │   └── ui/ (shadcn/ui components)
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── index.css
│   ├── index.html
│   └── public/
├── package.json
├── pnpm-lock.yaml
├── vite.config.ts
├── tsconfig.json
└── SETUP_INSTRUCTIONS.md (this file)
```

---

## Troubleshooting

### Issue: `pnpm: command not found`
**Solution:** Install pnpm globally
```bash
npm install -g pnpm
```

### Issue: Port 3000 already in use
**Solution:** Kill the process or use a different port
```bash
pnpm run dev -- --port 3001
```

### Issue: Dependencies installation fails
**Solution:** Clear cache and reinstall
```bash
pnpm store prune
pnpm install
```

### Issue: TypeScript errors
**Solution:** Run type check
```bash
pnpm run check
```

---

## Features

✨ **Cyberpunk Noir Design** - Dark aesthetic with neon purple accents
✨ **Smooth Animations** - Framer Motion animations throughout
✨ **Glassmorphism** - Modern glass effect components
✨ **Responsive Design** - Works on all devices
✨ **Contact Form** - Formspree integration for messages
✨ **Professional Typography** - Space Mono + Inter fonts
✨ **Particle Effects** - Animated background particles
✨ **Glow Effects** - Neon glow on interactive elements

---

## Pages

1. **Home** - Hero section with animated headline
2. **About** - Professional story, skills, timeline, and photo
3. **Projects** - Featured projects with descriptions
4. **Contact** - Contact form and social links

---

## Contact & Support

For issues or questions about the portfolio setup, feel free to reach out!

Email: ybengha26@gmail.com
LinkedIn: https://share.google/6QayElhe5VQIhn1jw

---

**Enjoy your premium portfolio! 🎉**

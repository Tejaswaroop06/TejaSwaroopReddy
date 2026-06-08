# Teja Swaroop Portfolio

A professional, multipage portfolio website built with HTML, CSS, and JavaScript.

## 🌙 Theme Features
- **Default Mode:** Dark (Midnight Charcoal & Gold).
- **Switchable Mode:** White (Elegant Cream & Gold).
- Your preference is saved automatically in your browser.

## 🚀 Step-by-Step Deployment Guide

### 1. Enable Message Sending (Contact Form)
I have built the form to work with **Formspree** (no coding required).
1.  **Register:** Create a free account at [Formspree.io](https://formspree.io/).
2.  **Create Form:** Click "New Form", name it "Portfolio Contact", and link it to your email.
3.  **Get your ID:** You will see a "Form ID" (a random string of letters like `mnqyozvq`).
4.  **Update Code:** 
    - Open `contact.html`.
    - Find line 155: `action="https://formspree.io/f/YOUR_FORMSPREE_ID"`.
    - Replace `YOUR_FORMSPREE_ID` with your actual Form ID.
5.  **Test:** Once live, send a message through your site. You'll receive a confirmation email from Formspree to activate it.

### 2. Verify Your Image
Your profile picture is already linked:
- **Location:** `assets/PXL_20260127_073151609_1.jpg`
- If you ever change the photo, just put the new one in the `assets/` folder and update the name in `index.html`.

### 3. Deploying the Site (Live in 2 minutes)

#### Option A: Netlify Drop (Easiest)
1. Go to [Netlify Drop](https://app.netlify.com/drop).
2. Drag the **entire** `teja-portfolio-multipage` folder into the box.
3. It will give you a live URL immediately!

#### Option B: Vercel
1. Install the Vercel CLI or connect your GitHub.
2. Run `vercel` in the project directory.

#### Option C: GitHub Pages
1. Push this folder to a new GitHub repository.
2. Go to **Settings > Pages** in your repo.
3. Select `main` branch and `/root` folder. Click Save.

## 🛠️ Tech Stack & Design
- **Core:** HTML5, Vanilla CSS, Modern JS.
- **Alignment:** Refined, symmetrical "middle-way" grid for hobbies.
- **Narrative:** Indirect storytelling focusing on observational and creative engineering traits.
- **Responsiveness:** Mobile-first design with a custom hamburger menu.

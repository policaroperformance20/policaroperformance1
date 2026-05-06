# Policaro Performance — Website Deployment Guide

This guide walks you through getting the website live on GitHub Pages with a real domain and working contact form. No coding experience needed.

---

## Step 1 — Set Up the Contact Form (Formspree)

The contact form sends emails using Formspree — free, no backend needed.

1. Go to **https://formspree.io** and create a free account
2. Click **New Form**
3. Name it "Policaro Performance Contact"
4. Enter **Giovanni's email address** as the recipient
5. Copy the **Form ID** — it looks like `xpzgkabr`
6. Open `contact.html` in a text editor
7. Find this line:
   ```
   action="https://formspree.io/f/YOUR_FORM_ID"
   ```
8. Replace `YOUR_FORM_ID` with your actual Form ID:
   ```
   action="https://formspree.io/f/xpzgkabr"
   ```
9. Save the file

**Test it:** After deploying, submit a test form and confirm the email arrives.

---

## Step 2 — Create a GitHub Account

1. Go to **https://github.com** and sign up for a free account
2. Choose a username — something like `giovannipolicaro` or `policaroperformance`
3. Verify your email address

---

## Step 3 — Create the GitHub Repository

1. Click the **+** button (top right) → **New repository**
2. Name it exactly: `policaroperformance.github.io`
   - *(Replace "policaroperformance" with your exact GitHub username)*
3. Set it to **Public**
4. Click **Create repository**

---

## Step 4 — Upload the Website Files

1. In your new repository, click **uploading an existing file**
2. Drag and drop ALL the website files:
   - `index.html`
   - `about.html`
   - `services.html`
   - `contact.html`
   - `404.html`
   - `style.css`
   - `main.js`
   - `robots.txt`
   - `sitemap.xml`
   - `policaro_performance.pdf`
3. Click **Commit changes**

Your site is now live at:
`https://YOUR_GITHUB_USERNAME.github.io`

---

## Step 5 — Get a Domain Name

**Recommended registrar: Namecheap (namecheap.com)**

1. Search for `policaroperformance.com` (or `.co`, `.training`, `.sport`)
2. Purchase — usually $10–15/year
3. Go to your Namecheap **Dashboard → Manage → Advanced DNS**
4. Add these DNS records:

| Type | Host | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | YOUR_GITHUB_USERNAME.github.io |

5. In GitHub: Go to your repository → **Settings → Pages**
6. Under **Custom domain**, enter your domain (e.g. `policaroperformance.com`)
7. Check **Enforce HTTPS**
8. DNS changes take 24–48 hours to fully propagate

---

## Step 6 — Update Domain References

Once you have your domain, update these two files:

**robots.txt** — replace `YOUR_DOMAIN` with your actual domain:
```
Sitemap: https://policaroperformance.com/sitemap.xml
```

**sitemap.xml** — replace all `YOUR_DOMAIN` with your actual domain:
```
<loc>https://policaroperformance.com/</loc>
```

Re-upload both files to GitHub.

---

## Making Updates Later

To update any page:
1. Edit the file on your computer
2. Go to your GitHub repository
3. Click the file → click the pencil icon (edit) → paste new content → commit
   *Or* drag the updated file directly into the repository

---

## Summary Checklist

- [ ] Formspree account created and Form ID added to contact.html
- [ ] GitHub account created
- [ ] Repository named `USERNAME.github.io` created
- [ ] All files uploaded to GitHub
- [ ] Domain purchased
- [ ] DNS records pointed at GitHub Pages
- [ ] Custom domain set in GitHub Pages settings
- [ ] HTTPS enforced
- [ ] Test form submission confirmed working
- [ ] robots.txt and sitemap.xml updated with real domain

---

## Recommended Domain Names

- `policaroperformance.com` ← best option
- `policaroperformance.co`
- `policaroperformance.training`
- `gpperformance.com`

---

## Questions?

If anything in this guide gets confusing, the GitHub Pages documentation is excellent:
https://docs.github.com/en/pages

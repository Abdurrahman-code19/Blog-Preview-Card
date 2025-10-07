# Blog Preview Card

This is a responsive **Blog Preview Card** built using **HTML** and **CSS**.  
It’s designed to replicate the Frontend Mentor challenge layout while following accessibility and responsiveness best practices.

---

## 📸 Preview

A clean, modern card component featuring:
- A blog thumbnail illustration  
- A category tag ("Learning")  
- Blog title, publish date, and description  
- Author section with avatar  
- Hover and focus effects for interactivity  
- Attribution footer

---

## 🧱 Project Structure

project/
│
├── index.html
├── style.css
├── illustration-article.svg
├── image-avatar.webp
└── README.md

yaml
Copy code

---

## 🎨 Design & Specs

### Layout
- **Mobile width:** 375px  
- **Desktop width:** 1440px  
- Fully responsive between 320px – 1440px

### Colors (HEX)
| Name | HEX Code | Usage |
|------|-----------|--------|
| Yellow | `#f4d04e` | Background & tag |
| White | `#ffffff` | Card background |
| Gray 500 | `#6b6b6b` | Body text |
| Gray 950 | `#121212` | Title, border, and shadow |

### Typography
- **Font Family:** [Figtree](https://fonts.google.com/specimen/Figtree)
- **Weights:** 500, 800
- **Base Font Size:** 16px

---

## ⚙️ Features
- Clean and semantic HTML5 structure  
- CSS variables for easy theming  
- Hover/focus transitions  
- Fully responsive layout  
- Accessible color contrast and readable typography  

---

## 🧩 Font Loading Explained

In the `<head>` section of the HTML file, three `<link>` tags are used for performance and font loading:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Figtree:wght@500;800&display=swap" rel="stylesheet">
🔹 Explanation
<link rel="preconnect" href="https://fonts.googleapis.com">	Establishes early connection to the Google Fonts server for faster loading.	❌ Optional	Font loads slightly slower.
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>	Preconnects to the server that delivers the actual font files (.woff2). The crossorigin attribute avoids CORS issues.	❌ Optional	Small delay or possible CORS issues.
<link href="https://fonts.googleapis.com/css2?family=Figtree:wght@500;800&display=swap" rel="stylesheet">	This is the actual stylesheet link that imports the Figtree font with weights 500 & 800.	✅ Required	Fonts won’t load; browser will fall back to default fonts.
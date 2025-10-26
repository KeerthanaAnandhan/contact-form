# 💬 Contact Form

A modern and responsive **Contact Form** built using **HTML**, **CSS**, and **Font Awesome** icons.
It features a clean dark theme, interactive input fields, and subtle animations for an elegant user experience.

---

## 🚀 Features

* 🌑 Dark-themed UI with accent colors
* ✨ Smooth fade-in animation on load
* 🧩 Responsive grid layout for inputs
* 🖱️ Interactive focus effects and hover transitions
* 📱 Fully responsive on all screen sizes
* 💡 Uses **Font Awesome** for icons
* 📬 Includes name, email, phone, subject, and message fields

---

## 🛠️ Technologies Used

* **HTML5**
* **CSS3**
* **Font Awesome Icons**

---

## 📁 Project Structure

```
project/
│
├── index.html        # Main HTML file
├── style.css         # Styling file
└── README.md         # Documentation
```

---

## ⚙️ How It Works

1. The form is structured with multiple input fields inside `.input-group`.
2. Each input field has an icon (`<i>` tag) positioned using **absolute positioning**.
3. When an input or textarea is focused, it highlights with a green border and soft glow.
4. The “Send Message” button has hover and active animations for better interactivity.
5. The contact info section below displays address, email, and phone details.

---

## 📸 Preview

The UI includes:

* **Top section:** Heading and description
* **Middle section:** Form fields with icons
* **Bottom section:** Contact information
![alt text](image.png)
---

## 🔧 Customization

You can modify theme colors in the `:root` section of `style.css`:

```css
:root {
    --primay-color: #4ade80;
    --primay-dark: #22c55e;
    --bg-dark: #1a1a1a;
}
```

---

## 📱 Responsive Design

The layout automatically adjusts using:

```css
@media (max-width: 600px)
```

to ensure usability on mobile devices.

---

## 🧑‍💻 Author

**Keerthana Anandhan**
Frontend Developer passionate about crafting responsive and modern web interfaces.

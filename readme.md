# Homework 9 – Coffee Regions Page (Bootstrap)

## Task Definition

The goal of this homework is to **rewrite the coffee regions landing page from Homework-4 using Bootstrap 5**.

The page must adapt to different screen sizes:

- **Extra small screens**: 1 column (all countries stacked)
- **Small screens (`sm` ≥ 576px)**: 2 columns
- **Medium & Large screens (`md` ≥ 768px)**: 3 columns
- **XL & XXL screens (`xl` ≥ 1200px)**: 6 columns (all on one row)

---

## 📝 Description

This project demonstrates **responsive web design using Bootstrap**.

The page presents several coffee-producing countries with:

- Country name
- Description of coffee region
- Link to Wikipedia for more info

The layout adapts automatically using **Bootstrap grid classes** (`col-sm-6`, `col-md-4`, `col-xl`) and **custom CSS** for visual styling.

---

## 📁 Project Structure

```
/
├─ index.html
├─ CSS
│   └─ style.css
├─ Images
│   ├─ coffee.png
│   └─ coffee-bgnd.jpeg
└─ README.md
```

---

## 🎯 Technologies Used

- **HTML5**
- **CSS3**
- **Bootstrap 5 Grid System**
- Google Fonts for typography

Bootstrap is included via CDN:

```html
<link
	href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
	rel="stylesheet"
/>
```

---

## 📐 Layout Behavior

The layout adapts to screen width using Bootstrap breakpoints:

### Extra Small (`<576px`)

```
1
2
3
4
5
6
```

### Small (`sm` ≥ 576px)

```
1 | 2
3 | 4
5 | 6
```

### Medium & Large (`md` ≥ 768px)

```
1 | 2 | 3
4 | 5 | 6
```

### Extra Large (`xl` ≥ 1200px)

```
1 | 2 | 3 | 4 | 5 | 6
```

Each `.region` column adjusts automatically.

---

## 🎨 Styling

Custom CSS is used for:

- Header background image
- Typography (Google Fonts: Bungee, Covered By Your Grace)
- Region card styling: titles, paragraphs, borders, spacing
- Button appearance

Example CSS for region title:

```css
.region-title {
	font-family: var(--body-font);
	font-weight: 600;
	font-size: 1.75em;
	background-color: #aa8eb5;
	padding: 0.5em;
	border-radius: 0.25rem;
	text-align: center;
}
```

---

## ▶️ How to Run

1. Open `index.html` in a browser.
2. Resize the browser to see the responsive layout in action.
3. Click “Learn more” buttons to visit Wikipedia pages for each coffee region.

---

## ✅ Project Status

**Status:** Completed

- Fully responsive layout implemented
- Multiple breakpoints (`sm`, `md`, `xl`)
- Custom CSS styling for titles, paragraphs, and header
- Bootstrap 5 grid system fully utilized

---

## 📄 License

MIT License

---

## 🧮 Conclusion

This homework demonstrates **how to use Bootstrap grid system** to create a fully responsive web page that adapts to multiple screen sizes.

Key concepts practiced:

- Bootstrap **containers, rows, and columns**
- **Responsive breakpoints** (`sm`, `md`, `xl`)
- Combining **Bootstrap and custom CSS** for a polished layout
- Organizing content in semantic HTML (`article`, `header`, `main`)

Made with ❤️ using **HTML + CSS + Bootstrap** by **Sam Malikin**

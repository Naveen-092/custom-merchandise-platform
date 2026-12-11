# Form & Field — Made Personal

### Your Ideas. Worn Your Way.

A modern, responsive custom merchandise e-commerce platform built with React.js and Vite. Form & Field allows customers to explore personalized merchandise, create unique designs using an interactive design studio, and purchase customized products through a seamless shopping experience.

The platform features an advanced Fabric.js-powered customization editor, interactive product previews, persistent shopping carts, wishlists, and a complete demo checkout experience.

---

## ✨ Features

### 🛍️ Shopping Experience
- Responsive storefront with a premium, modern design.
- Searchable product catalog.
- Category-based product browsing.
- Advanced product filtering by price, rating, and color.
- Product sorting and list view.
- Product image gallery with zoom functionality.
- Product variants and related product recommendations.
- Customer reviews with sorting options.

### 🎨 Advanced Design Studio

A powerful product customization experience built using Fabric.js.

- Interactive canvas-based design editor.
- Add and customize multiple text elements.
- Text styling, font selection, colors, and typography controls.
- Upload custom images and add design elements.
- Add shapes and apply colors.
- Drag, resize, rotate, and position canvas elements.
- Layer management with renaming, reordering, and locking.
- Separate front and back product designs.
- Product-specific garment mockups.
- Pre-designed customization templates.
- Undo and redo functionality.
- Save and restore design sessions.
- Export customized designs as PNG images.
- Dynamic pricing based on product, quantity, and print areas.

### 🛒 Cart & Wishlist
- Add regular and customized products to the shopping bag.
- Update product quantities.
- Remove products from the cart.
- Persistent shopping cart using LocalStorage.
- Wishlist management.
- Save customized product information with cart items.
- Automatic price and total calculations.

### 📦 Checkout & Order Management
- Multi-step demo checkout process.
- Customer and delivery information.
- Order summary and pricing breakdown.
- Simulated payment flow.
- Order confirmation with unique order IDs.
- Local order history.
- Order status timeline.
- Demo order progress updates.
- Order cancellation before shipping.

### 👤 User Account
- Demo profile interface.
- Editable delivery addresses.
- My Orders section.
- Saved Designs section.
- Wishlist and shopping bag access.

### 📱 Responsive Design
- Desktop, tablet, and mobile layouts.
- Responsive navigation.
- Mobile-friendly product browsing.
- Adaptive design studio interface.
- Touch-friendly interactions.
- Reduced-motion accessibility support.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Vite | Development and build tooling |
| JavaScript (ES6+) | Application logic |
| Tailwind CSS | Styling |
| Fabric.js | Interactive design editor |
| React Router DOM | Application navigation |
| LocalStorage | Persistent browser data |
| CSS3 | Responsive layouts and styling |

---

## 📸 Screenshots

Add actual screenshots of your application in the `screenshots/` directory.

Recommended screenshots:

| Screenshot | Description |
|---|---|
| `home.png` | Homepage and hero section |
| `products.png` | Product catalog |
| `product-details.png` | Product details and gallery |
| `design-studio.png` | Advanced customization editor |
| `shopping-cart.png` | Shopping cart |
| `checkout.png` | Checkout experience |

Example:

```markdown
## Screenshots

### Homepage
![Homepage](screenshots/home.png)

### Product Catalog
![Products](screenshots/products.png)

### Design Studio
![Design Studio](screenshots/design-studio.png)

### Shopping Cart
![Shopping Cart](screenshots/shopping-cart.png)
```

---

## 🚀 Getting Started

Follow these instructions to run the project locally.

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Naveen-092/custom-merchandise-platform.git
```

### 2. Navigate to the project directory

```bash
cd custom-merchandise-platform
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

Open the local URL displayed in your terminal, usually:

```text
http://localhost:5173
```

### 5. Create a production build

```bash
npm run build
```

### 6. Preview the production build

```bash
npm run preview
```

---

## 📁 Project Structure

```text
custom-merchandise-platform/
│
├── public/
│
├── src/
│   ├── App.jsx
│   │
│   ├── data/
│   │   └── products.js
│   │
│   ├── features/
│   │   ├── Studio.jsx
│   │   └── studio.css
│   │
│   ├── main.jsx
│   └── styles.css
│
├── outputs/
├── work/
│
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── .gitignore
└── README.md
```

---

## 💾 Data Persistence

The application currently uses browser LocalStorage to maintain:

- Shopping cart items.
- Wishlist products.
- Saved design sessions.
- Customer addresses.
- Order history.
- Demo account information.

Data is stored locally in the user's browser and is not synchronized across devices.

---

## ⚠️ Current Limitations

This project currently focuses on frontend functionality and browser-based persistence.

The following integrations are not yet implemented:

- Production backend and database.
- Secure server-side authentication.
- Real payment gateway integration.
- Live shipping rate calculations.
- Production order processing.
- Cloud-based image and design storage.
- Real-time order tracking.

Checkout is a demonstration flow. No real payments are processed, and the application does not accept or store real card details.

Product images and fonts are loaded from Unsplash and Google Fonts, so an internet connection is required for those external resources.

---

## 🔮 Future Enhancements

Potential improvements for future versions:

- Spring Boot backend integration.
- MySQL database integration.
- Secure JWT-based authentication.
- Admin dashboard for product and order management.
- AI-powered design generation.
- Interactive 3D product visualization.
- Cloud storage for uploaded images and saved designs.
- Real payment gateway integration.
- Real-time order tracking.
- Collaborative design sharing.
- Advanced product recommendations.

---

## 🎯 Project Objective

The primary objective of Form & Field is to create a personalized online shopping experience that combines traditional e-commerce functionality with an interactive product customization studio.

The project demonstrates practical frontend development skills, reusable React architecture, interactive canvas manipulation, state management, responsive UI development, and browser-based data persistence.

---

## 👨‍💻 Developer

**Bomma Naveen**

- GitHub: [Naveen-092](https://github.com/Naveen-092)

---

### Made with creativity. Made personal. ♡

**Form & Field — Made Personal.**
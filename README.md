# SHOP.CO

**A React + Tailwind rebuild of a Figma e-commerce storefront design.**

![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38BDF8?logo=tailwindcss&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-v7-CA4245?logo=reactrouter&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?logo=vercel&logoColor=white)

[Live storefront](https://figma-website-smoky.vercel.app/)

---

## About

SHOP.CO rebuilds a Figma e-commerce design as a frontend demo with product browsing, a shopping cart and a checkout step, using client-side routing. It is a hands-on project for practicing React fundamentals by building something end to end.

## Features

- Storefront UI translated from Figma into responsive React components
- Product views load sample products from Fake Store API, so they depend on that external service
- Client-side routing between pages (`/`, `/Shop`, `/ItemDetails`, `/Cart`, `/NewArrivals`, `/TopSelling`, `/Error`, `/OnSale`, `/Ending`) via React Router
- `App.jsx` holds `cartItems` in React state and shares it and its setter through `SIZE.Provider`
- "Go To Checkout" opens a thank-you page. The demo does not collect payments, create backend orders or fulfill purchases
- Utility-first styling with Tailwind CSS v4

## Tech Stack

| Layer | Tool |
|---|---|
| UI | React (Vite) |
| Routing | React Router DOM |
| Styling | Tailwind CSS + @tailwindcss/vite |
| Hosting | Vercel |
| HTTP client | Axios |

## Getting Started

### Prerequisites
- Node.js and npm

### Install and run

    git clone https://github.com/sharjeelzubairy56/Figma-website.git
    cd Figma-website/figma-website
    npm install
    npm run dev

The development server is configured for http://localhost:54482. Open the URL printed by Vite.

### Build for production

    npm run build
    npm run preview

## Project Structure

    src/
        assets/
            TopSelling.jsx
            figma.png
            figmaimage.jpg
            hero.png
            hovered.jpg
            react.svg
            vite.svg
        mycomponents/
            Navbar.jsx
        App.css
        App.jsx
        Browse.jsx
        Cart.jsx
        Context.jsx
        Ending.jsx
        Error.jsx
        Filter.jsx
        Footer.jsx
        HappyCustomers.jsx
        ItemDetails.jsx
        NewArrivals.jsx
        OnSale.jsx
        RealFooter.jsx
        Shop.jsx
        Tailwind.css
        TopSelling.jsx
        Universal.jsx
        index.css
        main.jsx

## Development Notes

- RealFooter.jsx uses component-specific classes such as `rf-display` and `rf-newsletter`, styled in App.css.
- Case sensitivity: Vercel builds on Linux, which is case-sensitive for filenames and imports even when local Windows development is not, so import paths are kept exact-case.
- ItemDetails.jsx and Cart.jsx access the shared cart through the context defined in Context.jsx.

## License

Personal/educational project, no license applied yet.

## Author

**Muhammad Sharjeel Zubairy**, BS Artificial Intelligence, FAST-NUCES Lahore

<div align="center">

# Tech Trail

**A small electronics store: a product catalogue and a cart that survives a reload.**

A single-page shop for cameras, TVs, headphones, consoles and watches. Products come from a JSON API through a Redux Toolkit thunk, and the cart lives in a Redux slice saved to <code>localStorage</code>.

![React](https://img.shields.io/badge/React-18-1a1b26?style=for-the-badge&logo=react&logoColor=7dcfff&labelColor=292e42) ![Redux](https://img.shields.io/badge/Redux-Toolkit-1a1b26?style=for-the-badge&logo=redux&logoColor=bb9af7&labelColor=292e42) ![React Router](https://img.shields.io/badge/React_Router-6-1a1b26?style=for-the-badge&logo=reactrouter&logoColor=f7768e&labelColor=292e42) ![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-1a1b26?style=for-the-badge&logo=tailwindcss&logoColor=7dcfff&labelColor=292e42)

[**Live demo**](https://tech-trail.vercel.app/) &nbsp;·&nbsp; [**Features**](#features) &nbsp;·&nbsp; [**Getting started**](#getting-started) &nbsp;·&nbsp; [**Development**](#development)

</div>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Features</h3>
<p align="center">A store front and a cart.</p>

<table>
  <tr>
    <td width="33%" align="center" valign="top"><b>Hero slider</b><br><sub>Five full-width slides with a headline and a call to action.</sub></td>
    <td width="33%" align="center" valign="top"><b>Products</b><br><sub>Cards with image, category, description and a price in dollars.</sub></td>
    <td width="33%" align="center" valign="top"><b>Cart</b><br><sub>Quantities, line totals and a subtotal; the navbar counts the items.</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><b>Kept on reload</b><br><sub>The cart's slice is saved to <code>localStorage</code>.</sub></td>
    <td align="center" valign="top"><b>Toasts</b><br><sub>A message for every cart action.</sub></td>
    <td align="center" valign="top"><b>Loading and errors</b><br><sub>A status while products load, and a message if the API is down.</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Getting started</h3>
<p align="center">No environment variables needed.</p>

> [!NOTE]
> Products come from a hosted Glitch API that may no longer answer; the grid then says so. Checkout returns to the home page.

```sh
git clone https://github.com/sami999khan999/tech-trail.git
cd tech-trail
npm install
npm start            # http://localhost:3000
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Development</h3>
<p align="center">The commands, and where things are.</p>

```sh
npm start          # dev server
npm run build      # production build into build/
```

```
src/app/           the Redux store
src/features/      the products and cart slices
src/pages/         home, products, cart, not found
src/components/    navbar, slider, product cards, cart items
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Tech Trail</h3>
<p align="center"><a href="#tech-trail">Back to top</a> &nbsp;·&nbsp; <a href="https://tech-trail.vercel.app/">Live demo</a></p>
<p align="center"><sub>Made by <a href="https://github.com/sami999khan999">sami999khan999</a></sub></p>

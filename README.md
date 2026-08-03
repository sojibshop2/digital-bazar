<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>FoodGo - Food Delivery</title>
  <link rel="stylesheet" href="style.css">
</head>

<body>

<header class="header">
  <div class="logo">Food<span>Go</span></div>

  <div class="location">
    📍 <span>Dhaka, Bangladesh</span>
  </div>

  <div class="header-right">
    <button class="login-btn">Login</button>
    <button class="cart-btn" onclick="openCart()">
      🛒 Cart <b id="cartCount">0</b>
    </button>
  </div>
</header>

<section class="hero">
  <div class="hero-content">
    <h1>Delicious food,<br>delivered to you.</h1>
    <p>Order your favorite meals from the best restaurants near you.</p>

    <div class="search-box">
      <input
        type="text"
        id="searchInput"
        placeholder="Search for food or restaurant..."
        onkeyup="searchFood()"
      >
      <button>Search</button>
    </div>
  </div>
</section>

<section class="container">

  <h2>Browse Categories</h2>

  <div class="categories">
    <div class="category" onclick="filterCategory('All')">🍽️<span>All</span></div>
    <div class="category" onclick="filterCategory('Burger')">🍔<span>Burger</span></div>
    <div class="category" onclick="filterCategory('Pizza')">🍕<span>Pizza</span></div>
    <div class="category" onclick="filterCategory('Biryani')">🍛<span>Biryani</span></div>
    <div class="category" onclick="filterCategory('Chicken')">🍗<span>Chicken</span></div>
    <div class="category" onclick="filterCategory('Drinks')">🥤<span>Drinks</span></div>
  </div>

  <div class="section-title">
    <h2>Popular Food</h2>
    <span>See all →</span>
  </div>

  <div class="products" id="products"></div>

</section>

<!-- Cart -->
<div class="cart-overlay" id="cartOverlay" onclick="closeCart()"></div>

<div class="cart-sidebar" id="cartSidebar">

  <div class="cart-header">
    <h2>Your Cart</h2>
    <button onclick="closeCart()">✕</button>
  </div>

  <div id="cartItems"></div>

  <div class="cart-bottom">
    <div class="total">
      <span>Total</span>
      <strong>৳<span id="cartTotal">0</span></strong>
    </div>

    <button class="checkout-btn" onclick="checkout()">
      Proceed to Checkout
    </button>
  </div>

</div>

<footer>
  <div class="logo">Food<span>Go</span></div>
  <p>Delicious food delivered to your doorstep.</p>
  <p>© 2026 FoodGo. All Rights Reserved.</p>
</footer>

<script src="script.js"></script>

</body>
</html>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #f7f7f7;
  color: #222;
}

.header {
  height: 72px;
  background: white;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 7%;
  position: sticky;
  top: 0;
  z-index: 100;
  box-shadow: 0 2px 10px rgba(0,0,0,0.08);
}

.logo {
  font-size: 28px;
  font-weight: 800;
}

.logo span {
  color: #e91e63;
}

.location {
  font-size: 14px;
  color: #555;
}

.header-right {
  display: flex;
  gap: 12px;
}

.login-btn,
.cart-btn {
  border: 0;
  padding: 11px 18px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 600;
}

.login-btn {
  background: #f1f1f1;
}

.cart-btn {
  background: #e91e63;
  color: white;
}

.cart-btn b {
  background: white;
  color: #e91e63;
  padding: 2px 6px;
  border-radius: 50%;
}

.hero {
  min-height: 440px;
  display: flex;
  align-items: center;
  padding: 60px 7%;
  background:
    linear-gradient(90deg, rgba(0,0,0,.72), rgba(0,0,0,.15)),
    url("https://images.unsplash.com/photo-1504674900247-0877df9cc836?auto=format&fit=crop&w=1600&q=80")
    center/cover;
}

.hero-content {
  max-width: 650px;
  color: white;
}

.hero h1 {
  font-size: 55px;
  line-height: 1.1;
  margin-bottom: 18px;
}

.hero p {
  font-size: 18px;
  margin-bottom: 30px;
}

.search-box {
  background: white;
  padding: 7px;
  border-radius: 10px;
  display: flex;
  max-width: 600px;
}

.search-box input {
  flex: 1;
  border: none;
  outline: none;
  padding: 14px;
  font-size: 15px;
}

.search-box button {
  border: none;
  background: #e91e63;
  color: white;
  padding: 0 25px;
  border-radius: 7px;
  cursor: pointer;
}

.container {
  width: 86%;
  max-width: 1250px;
  margin: 45px auto;
}

.container h2 {
  margin-bottom: 22px;
}

.categories {
  display: flex;
  gap: 15px;
  overflow-x: auto;
  padding-bottom: 10px;
}

.category {
  min-width: 110px;
  height: 100px;
  background: white;
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 10px;
  cursor: pointer;
  box-shadow: 0 3px 12px rgba(0,0,0,.06);
  transition: .2s;
}

.category:hover {
  transform: translateY(-4px);
}

.category:first-child {
  border: 2px solid #e91e63;
}

.category span {
  font-size: 14px;
  font-weight: 600;
}

.section-title {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 45px;
}

.section-title span {
  color: #e91e63;
  cursor: pointer;
}

.products {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 22px;
}

.product {
  background: white;
  border-radius: 14px;
  overflow: hidden;
  box-shadow: 0 3px 15px rgba(0,0,0,.07);
  transition: .25s;
}

.product:hover {
  transform: translateY(-5px);
}

.product img {
  width: 100%;
  height: 180px;
  object-fit: cover;
}

.product-info {
  padding: 16px;
}

.product-info h3 {
  margin-bottom: 7px;
}

.restaurant {
  color: #777;
  font-size: 13px;
  margin-bottom: 12px;
}

.price {
  color: #e91e63;
  font-size: 18px;
  font-weight: bold;
}

.add-btn {
  float: right;
  background: #e91e63;
  color: white;
  border: none;
  padding: 8px 13px;
  border-radius: 7px;
  cursor: pointer;
}

.cart-overlay {
  display: none;
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,.5);
  z-index: 199;
}

.cart-sidebar {
  position: fixed;
  right: -420px;
  top: 0;
  width: 400px;
  height: 100vh;
  background: white;
  z-index: 200;
  transition: .3s;
  padding: 25px;
  display: flex;
  flex-direction: column;
}

.cart-sidebar.active {
  right: 0;
}

.cart-overlay.active {
  display: block;
}

.cart-header {
  display: flex;
  justify-content: space-between;
  border-bottom: 1px solid #ddd;
  padding-bottom: 18px;
}

.cart-header button {
  border: none;
  background: none;
  font-size: 22px;
  cursor: pointer;
}

#cartItems {
  flex: 1;
  overflow-y: auto;
  padding-top: 15px;
}

.cart-item {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  padding: 15px 0;
  border-bottom: 1px solid #eee;
}

.cart-item h4 {
  margin-bottom: 7px;
}

.qty button {
  border: none;
  background: #eee;
  padding: 5px 9px;
  cursor: pointer;
}

.cart-bottom {
  border-top: 1px solid #ddd;
  padding-top: 20px;
}

.total {
  display: flex;
  justify-content: space-between;
  font-size: 20px;
  margin-bottom: 15px;
}

.checkout-btn {
  width: 100%;
  border: none;
  background: #e91e63;
  color: white;
  padding: 15px;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
}

footer {
  background: #222;
  color: white;
  text-align: center;
  padding: 40px;
  margin-top: 70px;
}

footer p {
  margin-top: 10px;
  color: #bbb;
}

/* Responsive */

@media (max-width: 900px) {
  .products {
    grid-template-columns: repeat(2, 1fr);
  }

  .hero h1 {
    font-size: 42px;
  }

  .location {
    display: none;
  }
}

@media (max-width: 600px) {

  .header {
    padding: 0 4%;
  }

  .logo {
    font-size: 23px;
  }

  .login-btn {
    display: none;
  }

  .hero {
    min-height: 400px;
    padding: 40px 5%;
  }

  .hero h1 {
    font-size: 38px;
  }

  .container {
    width: 92%;
  }

  .products {
    grid-template-columns: 1fr;
  }

  .cart-sidebar {
    width: 100%;
  }

}
const products = [
  {
    id: 1,
    name: "Classic Beef Burger",
    category: "Burger",
    restaurant: "Burger House",
    price: 250,
    image: "https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=700&q=80"
  },
  {
    id: 2,
    name: "Cheese Pizza",
    category: "Pizza",
    restaurant: "Pizza Corner",
    price: 550,
    image: "https://images.unsplash.com/photo-1574071318508-1cdbab80d002?auto=format&fit=crop&w=700&q=80"
  },
  {
    id: 3,
    name: "Chicken Biryani",
    category: "Biryani",
    restaurant: "Biryani Express",
    price: 220,
    image: "https://images.unsplash.com/photo-1563379091339-03246963d96c?auto=format&fit=crop&w=700&q=80"
  },
  {
    id: 4,
    name: "Fried Chicken",
    category: "Chicken",
    restaurant: "Chicken Point",
    price: 320,
    image: "https://images.unsplash.com/photo-1626082927389-6cd097cdc6ec?auto=format&fit=crop&w=700&q=80"
  },
  {
    id: 5,
    name: "Chicken Burger",
    category: "Burger",
    restaurant: "Food House",
    price: 280,
    image: "https://images.unsplash.com/photo-1606755962773-d324e0a13086?auto=format&fit=crop&w=700&q=80"
  },
  {
    id: 6,
    name: "Pepperoni Pizza",
    category: "Pizza",
    restaurant: "Pizza World",
    price: 650,
    image: "https://images.unsplash.com/photo-1628840042765-356cda07504e?auto=format&fit=crop&w=700&q=80"
  },
  {
    id: 7,
    name: "Cold Coffee",
    category: "Drinks",
    restaurant: "Coffee Shop",
    price: 150,
    image: "https://images.unsplash.com/photo-1461023058943-07fcbe16d735?auto=format&fit=crop&w=700&q=80"
  },
  {
    id: 8,
    name: "Chicken Roast",
    category: "Chicken",
    restaurant: "Deshi Food",
    price: 350,
    image: "https://images.unsplash.com/photo-1598103442097-8b74394b95c6?auto=format&fit=crop&w=700&q=80"
  }
];

let cart = [];

function displayProducts(list) {

  const container = document.getElementById("products");

  if (list.length === 0) {
    container.innerHTML = "<p>No food found.</p>";
    return;
  }

  container.innerHTML = list.map(product => `

    <div class="product">

      <img src="${product.image}" alt="${product.name}">

      <div class="product-info">

        <h3>${product.name}</h3>

        <p class="restaurant">
          ${product.restaurant}
        </p>

        <span class="price">
          ৳${product.price}
        </span>

        <button
          class="add-btn"
          onclick="addToCart(${product.id})">
          + Add
        </button>

      </div>

    </div>

  `).join("");
}

function addToCart(id) {

  const product = products.find(item => item.id === id);

  const existing = cart.find(item => item.id === id);

  if (existing) {
    existing.quantity++;
  } else {
    cart.push({
      ...product,
      quantity: 1
    });
  }

  updateCart();

  openCart();
}

function updateCart() {

  const cartItems = document.getElementById("cartItems");

  document.getElementById("cartCount").innerText =
    cart.reduce((total, item) => total + item.quantity, 0);

  if (cart.length === 0) {

    cartItems.innerHTML =
      "<p>Your cart is empty.</p>";

    document.getElementById("cartTotal").innerText = "0";

    return;
  }

  cartItems.innerHTML = cart.map(item => `

    <div class="cart-item">

      <div>
        <h4>${item.name}</h4>
        <p>৳${item.price} × ${item.quantity}</p>

        <div class="qty">
          <button onclick="changeQuantity(${item.id}, -1)">−</button>

          <span>${item.quantity}</span>

          <button onclick="changeQuantity(${item.id}, 1)">+</button>
        </div>
      </div>

      <strong>
        ৳${item.price * item.quantity}
      </strong>

    </div>

  `).join("");

  const total = cart.reduce(
    (sum, item) => sum + item.price * item.quantity,
    0
  );

  document.getElementById("cartTotal").innerText = total;
}

function changeQuantity(id, amount) {

  const item = cart.find(item => item.id === id);

  if (!item) return;

  item.quantity += amount;

  if (item.quantity <= 0) {
    cart = cart.filter(item => item.id !== id);
  }

  updateCart();
}

function openCart() {

  document
    .getElementById("cartSidebar")
    .classList.add("active");

  document
    .getElementById("cartOverlay")
    .classList.add("active");

}

function closeCart() {

  document
    .getElementById("cartSidebar")
    .classList.remove("active");

  document
    .getElementById("cartOverlay")
    .classList.remove("active");

}

function filterCategory(category) {

  if (category === "All") {
    displayProducts(products);
    return;
  }

  const filtered = products.filter(
    product => product.category === category
  );

  displayProducts(filtered);
}

function searchFood() {

  const search =
    document
      .getElementById("searchInput")
      .value
      .toLowerCase();

  const filtered = products.filter(product =>
    product.name.toLowerCase().includes(search) ||
    product.restaurant.toLowerCase().includes(search) ||
    product.category.toLowerCase().includes(search)
  );

  displayProducts(filtered);
}

function checkout() {

  if (cart.length === 0) {
    alert("Your cart is empty!");
    return;
  }

  alert(
    "Checkout system will be connected here."
  );
}

displayProducts(products);
updateCart();

# Cr-ciun-de-Poveste
<header>
  <h1>🎄 Crăciun Magic 🎁</h1>
  <nav>
    <a href="index.html">Acasă</a>
    <a href="products.html">Produse</a>
    <a href="cart.html">🛒 Coș (<span id="cart-count">0</span>)</a>
    <a href="about.html">Despre noi</a>
    <a href="contact.html">Contact</a>
  </nav>
</header>
<!DOCTYPE html>
<html lang="ro">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Coșul meu - Crăciun Magic</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>🎄 Crăciun Magic 🎁</h1>
    <nav>
      <a href="index.html">Acasă</a>
      <a href="products.html">Produse</a>
      <a href="cart.html" class="active">🛒 Coș (<span id="cart-count">0</span>)</a>
    </nav>
  </header>

  <main class="cart-section">
    <h2>Coșul tău de cumpărături</h2>
    <div id="cart-items"></div>
    <h3 id="cart-total">Total: 0 RON</h3>
    <button id="clear-cart" class="btn">Șterge tot</button>
  </main>

  <footer>
    <p>© 2025 Crăciun Magic - Toate drepturile rezervate</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>
.cart-section {
  padding: 60px 20px;
  text-align: center;
}

.cart-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: white;
  border-radius: 10px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
  margin: 15px auto;
  max-width: 600px;
  padding: 15px;
}

.cart-item img {
  width: 80px;
  border-radius: 8px;
}

.cart-item h4 {
  flex: 1;
  margin-left: 20px;
  text-align: left;
}

.cart-item .price {
  font-weight: bold;
  color: #ffb703;
}

#clear-cart {
  margin-top: 20px;
  background: #d62828;
}
// === Gestionare coș de cumpărături ===
let cart = JSON.parse(localStorage.getItem("cart")) || [];

// Actualizează numărul din coș în meniu
function updateCartCount() {
  document.querySelectorAll("#cart-count").forEach(el => {
    el.textContent = cart.length;
  });
}
updateCartCount();

// Funcție: adaugă un produs în coș
function addToCart(product) {
  cart.push(product);
  localStorage.setItem("cart", JSON.stringify(cart));
  updateCartCount();
  alert(`${product.name} a fost adăugat în coș!`);
}

// === Pentru pagina de produse ===
document.querySelectorAll(".product-card").forEach(card => {
  const name = card.querySelector("h3").textContent;
  const price = card.querySelector(".price").textContent;
  const img = card.querySelector("img").src;

  card.querySelector(".btn").addEventListener("click", () => {
    addToCart({ name, price, img });
  });
});

// === Pentru pagina coșului ===
if (document.getElementById("cart-items")) {
  const container = document.getElementById("cart-items");
  const totalEl = document.getElementById("cart-total");

  function renderCart() {
    container.innerHTML = "";
    let total = 0;

    cart.forEach((item, index) => {
      const price = parseFloat(item.price.replace(" RON", "").replace(",", "."));
      total += price;

      const div = document.createElement("div");
      div.classList.add("cart-item");
      div.innerHTML = `
        <img src="${item.img}" alt="${item.name}">
        <h4>${item.name}</h4>
        <p class="price">${item.price}</p>
        <button class="btn remove-btn" data-index="${index}">Șterge</button>
      `;
      container.appendChild(div);
    });

    totalEl.textContent = `Total: ${total.toFixed(2)} RON`;
    updateCartCount();
  }

  renderCart();

  // Eliminare produs individual
  container.addEventListener("click", e => {
    if (e.target.classList.contains("remove-btn")) {
      const index = e.target.dataset.index;
      cart.splice(index, 1);
      localStorage.setItem("cart", JSON.stringify(cart));
      renderCart();
    }
  });

  // Ștergere completă
  document.getElementById("clear-cart").addEventListener("click", () => {
    if (confirm("Sigur vrei să golești coșul?")) {
      cart = [];
      localStorage.removeItem("cart");
      renderCart();
    }
  });
}
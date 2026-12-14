
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>CULTURE AND NATURE | Official Store</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f5f3ed;
    color: #111;
}

header {
    background: #080808;
    color: white;
    padding: 20px 5%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: sticky;
    top: 0;
    z-index: 100;
}

.logo {
    font-size: 19px;
    font-weight: 900;
    letter-spacing: 2px;
}

nav {
    display: flex;
    gap: 18px;
}

nav a {
    color: white;
    text-decoration: none;
    font-size: 12px;
}

.hero {
    min-height: 480px;
    padding: 70px 7%;
    display: flex;
    flex-direction: column;
    justify-content: center;
    color: white;
    background:
    linear-gradient(#0008,#0009),
    url("https://images.unsplash.com/photo-1523398002811-999ca8dec234?w=1600")
    center/cover;
}

.hero h1 {
    font-size: clamp(40px, 8vw, 85px);
    max-width: 700px;
    margin: 15px 0;
    font-weight: 900;
}

.hero p {
    letter-spacing: 3px;
    font-size: 13px;
}

.btn {
    display: inline-block;
    width: fit-content;
    background: white;
    color: black;
    padding: 15px 25px;
    margin-top: 25px;
    text-decoration: none;
    font-weight: bold;
}

section {
    padding: 55px 6%;
}

.section-title {
    font-size: 30px;
    margin-bottom: 12px;
}

.subtitle {
    color: #777;
    margin-bottom: 25px;
}

.search {
    width: 100%;
    max-width: 450px;
    padding: 14px;
    border: 1px solid #ccc;
    margin-bottom: 20px;
}

.categories {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
    margin-bottom: 25px;
}

.categories button {
    background: transparent;
    border: 1px solid black;
    padding: 11px 18px;
    cursor: pointer;
}

.categories button.active,
.categories button:hover {
    background: black;
    color: white;
}

.products {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
}

.product {
    background: white;
    padding-bottom: 15px;
}

.product img {
    width: 100%;
    height: 270px;
    object-fit: cover;
}

.product h3 {
    margin: 15px 12px 7px;
    font-size: 16px;
}

.product p {
    margin: 8px 12px;
    font-weight: bold;
}

.product button {
    margin: 8px 12px;
    padding: 12px 15px;
    background: black;
    color: white;
    border: none;
    cursor: pointer;
}

.cart {
    background: #e9e5dc;
    padding: 25px;
    margin-top: 40px;
}

.cart-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    margin: 15px 0;
}

.cart-item button {
    padding: 7px 10px;
    cursor: pointer;
}

.primary {
    padding: 13px 20px;
    background: black;
    color: white;
    border: none;
    cursor: pointer;
    margin-top: 15px;
}

.admin {
    background: #111;
    color: white;
}

.admin input,
.admin select {
    display: block;
    width: 100%;
    max-width: 450px;
    padding: 13px;
    margin: 12px 0;
}

.admin button {
    padding: 12px 20px;
    cursor: pointer;
}

.admin-product {
    padding: 12px;
    background: #292929;
    margin: 10px 0;
    max-width: 450px;
}

.admin-product button {
    margin-top: 8px;
    background: #fff;
    color: #111;
    border: none;
}

footer {
    background: black;
    color: white;
    text-align: center;
    padding: 35px 15px;
}

footer p {
    color: #aaa;
    margin-top: 10px;
}

@media(max-width: 850px) {
    .products {
        grid-template-columns: repeat(2, 1fr);
        gap: 12px;
    }
}

@media(max-width: 500px) {
    header {
        flex-direction: column;
        gap: 15px;
    }

    nav {
        gap: 12px;
    }

    nav a {
        font-size: 11px;
    }

    .product img {
        height: 190px;
    }

    section {
        padding: 40px 4%;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">CULTURE & NATURE.</div>

    <nav>
        <a href="#home">HOME</a>
        <a href="#shop">SHOP</a>
        <a href="#cart">BAG</a>
        <a href="#admin">ADMIN</a>
    </nav>
</header>

<main>

<section class="hero" id="home">
    <p>PREMIUM SOUTH AFRICAN STREETWEAR</p>

    <h1>WEAR YOUR CULTURE.</h1>

    <p>EXPRESS YOUR IDENTITY. REPRESENT YOUR ROOTS.</p>

    <a href="#shop" class="btn">SHOP NOW</a>
</section>

<section id="shop">

    <h2 class="section-title">OUR COLLECTION</h2>

    <p class="subtitle">
        Discover your style. Wear your identity.
    </p>

    <input
        class="search"
        id="search"
        type="search"
        placeholder="Search products..."
    >

    <div class="categories">
        <button class="active" data-category="All">ALL</button>
        <button data-category="T-Shirts">T-SHIRTS</button>
        <button data-category="Hoodies">HOODIES</button>
        <button data-category="Tracksuits">TRACKSUITS</button>
    </div>

    <div class="products" id="products"></div>

    <div class="cart" id="cart">

        <h2>YOUR SHOPPING BAG</h2>

        <div id="cartItems">Your bag is empty.</div>

        <h3 id="total">Total: R0.00</h3>

        <button class="primary" id="checkout">
            CHECKOUT ON WHATSAPP
        </button>

    </div>
</section>

<section class="admin" id="admin">

    <h2 class="section-title">STORE MANAGEMENT</h2>

    <p>Add products to your clothing store.</p>

    <form id="productForm">

        <input
            id="name"
            type="text"
            placeholder="Product name"
            required
        >

        <input
            id="price"
            type="number"
            placeholder="Price (R)"
            min="1"
            step="0.01"
            required
        >

        <select id="category">
            <option value="T-Shirts">T-Shirts</option>
            <option value="Hoodies">Hoodies</option>
            <option value="Tracksuits">Tracksuits</option>
        </select>

        <input
            id="image"
            type="url"
            placeholder="Product image URL"
            required
        >

        <button type="submit">ADD PRODUCT</button>

    </form>

    <p id="message"></p>

    <h3 style="margin-top:25px">YOUR PRODUCTS</h3>

    <div id="adminProducts"></div>

</section>

</main>

<footer>
    <h2>CULTURE AND NATURE.</h2>

    <p>PREMIUM LOCAL STREETWEAR.</p>

    <p>SOUTH AFRICA 🇿🇦</p>

    <p>© 2026 CULTURE AND NATURE. ALL RIGHTS RESERVED.</p>
</footer>

<script>

// =================================
// STORE SETTINGS
// =================================

// Replace with your WhatsApp number.
// Example: 27821234567

const WHATSAPP_NUMBER = "27XXXXXXXXX";

const STORAGE_KEY = "culture_nature_products_v2";

// =================================
// STORE DATA
// =================================

let products = [];

let cart = [];

let selectedCategory = "All";

try {
    products = JSON.parse(
        localStorage.getItem(STORAGE_KEY)
    ) || [];
} catch (error) {
    products = [];
}

// =================================
// SAVE PRODUCTS
// =================================

function saveProducts() {
    try {
        localStorage.setItem(
            STORAGE_KEY,
            JSON.stringify(products)
        );
        return true;
    } catch (error) {
        alert("Unable to save products in this browser.");
        return false;
    }
}

// =================================
// DISPLAY PRODUCTS
// =================================

function displayProducts() {

    const container = document.getElementById("products");

    const search = document
        .getElementById("search")
        .value.toLowerCase();

    container.replaceChildren();

    const filtered = products.filter(product => {

        const matchesSearch = product.name
            .toLowerCase()
            .includes(search);

        const matchesCategory =
            selectedCategory === "All" ||
            product.category === selectedCategory;

        return matchesSearch && matchesCategory;
    });

    if (filtered.length === 0) {
        container.textContent = "No products found.";
        return;
    }

    filtered.forEach(product => {

        const card = document.createElement("div");
        card.className = "product";

        const image = document.createElement("img");
        image.src = product.image;
        image.alt = product.name;
        image.loading = "lazy";

        image.onerror = () => {
            image.alt = "Product image unavailable";
        };

        const name = document.createElement("h3");
        name.textContent = product.name;

        const price = document.createElement("p");
        price.textContent =
            "R" + Number(product.price).toFixed(2);

        const button = document.createElement("button");
        button.textContent = "ADD TO BAG";

        button.addEventListener("click", () => {
            addToCart(product.id);
        });

        card.append(image, name, price, button);

        container.appendChild(card);
    });
}

// =================================
// CATEGORY FILTER
// =================================

document.querySelectorAll(".categories button")
.forEach(button => {

    button.addEventListener("click", () => {

        selectedCategory = button.dataset.category;

        document.querySelectorAll(".categories button")
        .forEach(item => item.classList.remove("active"));

        button.classList.add("active");

        displayProducts();
    });
});

// =================================
// SEARCH
// =================================

document.getElementById("search")
.addEventListener("input", displayProducts);

// =================================
// ADD NEW PRODUCT
// =================================

document.getElementById("productForm")
.addEventListener("submit", function(event) {

    event.preventDefault();

    const name = document.getElementById("name").value.trim();

    const price = Number(
        document.getElementById("price").value
    );

    const category = document.getElementById("category").value;

    const image = document.getElementById("image").value.trim();

    let imageURL;

    try {
        imageURL = new URL(image);

        if (!["https:", "http:"].includes(imageURL.protocol)) {
            throw new Error("Invalid image URL");
        }

    } catch {
        alert("Please enter a valid image URL.");
        return;
    }

    if (!name || !Number.isFinite(price) || price <= 0) {
        alert("Please enter valid product information.");
        return;
    }

    const product = {
        id: Date.now() + Math.random(),
        name,
        price,
        category,
        image: imageURL.href
    };

    products.push(product);

    if (!saveProducts()) {
        products.pop();
        return;
    }

    this.reset();

    document.getElementById("message").textContent =
        "Product added successfully!";

    displayProducts();
    displayAdminProducts();
});

// =================================
// ADMIN PRODUCT LIST
// =================================

function displayAdminProducts() {

    const container = document.getElementById("adminProducts");

    container.replaceChildren();

    products.forEach(product => {

        const item = document.createElement("div");
        item.className = "admin-product";

        const title = document.createElement("p");
        title.textContent =
            product.name + " - R" +
            Number(product.price).toFixed(2);

        const remove = document.createElement("button");
        remove.textContent = "DELETE PRODUCT";

        remove.addEventListener("click", () => {
            deleteProduct(product.id);
        });

        item.append(title, remove);
        container.appendChild(item);
    });
}

// =================================
// DELETE PRODUCT
// =================================

function deleteProduct(id) {

    if (!confirm("Are you sure you want to delete this product?")) {
        return;
    }

    const oldProducts = [...products];

    products = products.filter(product => product.id !== id);

    if (!saveProducts()) {
        products = oldProducts;
        return;
    }

    cart = cart.filter(item => item.id !== id);

    displayProducts();
    displayAdminProducts();
    updateCart();
}

// =================================
// SHOPPING CART
// =================================

function addToCart(id) {

    const product = products.find(item => item.id === id);

    if (!product) return;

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
}

// =================================
// UPDATE CART
// =================================

function updateCart() {

    const container = document.getElementById("cartItems");

    container.replaceChildren();

    let total = 0;

    if (cart.length === 0) {

        container.textContent = "Your bag is empty.";

    } else {

        cart.forEach(item => {

            total += item.price * item.quantity;

            const row = document.createElement("div");
            row.className = "cart-item";

            const details = document.createElement("span");

            details.textContent =
                item.name + " x " + item.quantity +
                " - R" +
                (item.price * item.quantity).toFixed(2);

            const remove = document.createElement("button");

            remove.textContent = "REMOVE";

            remove.addEventListener("click", () => {
                removeFromCart(item.id);
            });

            row.append(details, remove);

            container.appendChild(row);
        });
    }

    document.getElementById("total").textContent =
        "Total: R" + total.toFixed(2);
}

// =================================
// REMOVE FROM CART
// =================================

function removeFromCart(id) {

    const item = cart.find(product => product.id === id);

    if (!item) return;

    item.quantity--;

    if (item.quantity <= 0) {
        cart = cart.filter(product => product.id !== id);
    }

    updateCart();
}

// =================================
// WHATSAPP CHECKOUT
// =================================

document.getElementById("checkout")
.addEventListener("click", () => {

    if (cart.length === 0) {
        alert("Your shopping bag is empty.");
        return;
    }

    if (!/^27\d{9}$/.test(WHATSAPP_NUMBER)) {
        alert("Please add your correct WhatsApp business number in the code.");
        return;
    }

    let message =
        "Hello CULTURE AND NATURE! I want to place an order:\n\n";

    let total = 0;

    cart.forEach(item => {

        message +=
            item.name +
            " x " + item.quantity +
            " = R" +
            (item.price * item.quantity).toFixed(2) +
            "\n";

        total += item.price * item.quantity;
    });

    message += "\nTOTAL: R" + total.toFixed(2);

    const url =
        "https://wa.me/" +
        WHATSAPP_NUMBER +
        "?text=" +
        encodeURIComponent(message);

    window.open(url, "_blank");
});

// =================================
// START STORE
// =================================

displayProducts();
displayAdminProducts();
updateCart();

</script>

</body>
</html>

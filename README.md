<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>หอมกรุ่น | Homemade Bakery</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: Arial, "Noto Sans Thai", sans-serif;
    background: #fffaf5;
    color: #4a3025;
}

/* ===== Navbar ===== */

header {
    position: sticky;
    top: 0;
    z-index: 10;
    background: rgba(255,250,245,0.96);
    border-bottom: 1px solid #ead9ca;
}

nav {
    max-width: 1150px;
    margin: auto;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 18px 24px;
}

.logo {
    font-size: 28px;
    font-weight: 800;
    color: #7a4b32;
}

.logo span {
    display: block;
    font-size: 12px;
    color: #b38364;
    letter-spacing: 2px;
}

nav a {
    margin: 0 10px;
    text-decoration: none;
    color: #65483b;
    font-weight: 600;
}

.cart-btn {
    border: none;
    background: #7a4b32;
    color: white;
    border-radius: 25px;
    padding: 11px 18px;
    cursor: pointer;
    font-weight: bold;
}

/* ===== Hero ===== */

.hero {
    max-width: 1150px;
    margin: auto;
    padding: 70px 24px 55px;

    display: grid;
    grid-template-columns: 1.05fr 0.95fr;
    gap: 35px;
    align-items: center;
}

.badge {
    display: inline-block;
    background: #f1dfd0;
    color: #895b3e;
    border-radius: 20px;
    padding: 8px 15px;
    margin-bottom: 18px;
    font-size: 14px;
}

h1 {
    font-size: 58px;
    line-height: 1.08;
    margin-bottom: 18px;
}

.hero p {
    font-size: 18px;
    line-height: 1.8;
    color: #806b60;
}

.hero button {
    margin-top: 25px;
    padding: 14px 25px;
    border: none;
    border-radius: 30px;
    background: #9a6343;
    color: white;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
}

.hero-img {
    min-height: 390px;
    border-radius: 35px;
    overflow: hidden;
    box-shadow: 0 20px 50px #8c624522;
}

.hero-img img {
    width: 100%;
    height: 390px;
    object-fit: cover;
    display: block;
}

/* ===== Section ===== */

section {
    max-width: 1150px;
    margin: auto;
    padding: 50px 24px;
}

.section-title {
    text-align: center;
    margin-bottom: 30px;
}

.section-title h2 {
    font-size: 34px;
}

.section-title p {
    color: #8d776b;
    margin-top: 8px;
}

/* ===== Products ===== */

.products {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
}

.card {
    background: white;
    border: 1px solid #eadfd7;
    border-radius: 22px;
    overflow: hidden;
    box-shadow: 0 10px 30px #6d4b2410;
    transition: 0.2s;
}

.card:hover {
    transform: translateY(-5px);
}

.pic {
    height: 210px;
    overflow: hidden;
    background: #f6e7da;
}

.pic img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
}

.info {
    padding: 18px;
}

.info h3 {
    font-size: 20px;
}

.info p {
    font-size: 13px;
    color: #927e73;
    margin: 7px 0 14px;
    min-height: 35px;
}

.price {
    font-size: 19px;
    font-weight: bold;
    color: #8b5738;
}

.add {
    float: right;
    border: none;
    background: #f0dfd1;
    color: #71452e;
    border-radius: 50%;
    width: 38px;
    height: 38px;
    font-size: 20px;
    cursor: pointer;
}

/* ===== About ===== */

.about {
    background: #f5e6d9;
    border-radius: 30px;

    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 35px;
    align-items: center;
}

.about p {
    line-height: 1.9;
    color: #765f52;
    margin-top: 15px;
}

.features {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
}

.feature {
    background: #fffaf5;
    padding: 18px;
    border-radius: 18px;
}

.feature b {
    display: block;
    margin-bottom: 5px;
}

/* ===== Footer ===== */

footer {
    margin-top: 40px;
    background: #4d3328;
    color: #fff4ed;
    padding: 35px 24px;
    text-align: center;
}

.footer-logo {
    font-size: 25px;
    font-weight: bold;
    margin-bottom: 8px;
}

/* ===== Cart ===== */

.cart-panel {
    position: fixed;
    right: -390px;
    top: 0;

    width: 370px;
    height: 100vh;

    background: white;
    z-index: 30;

    box-shadow: -10px 0 35px #0002;

    padding: 25px;

    transition: 0.3s;
    overflow: auto;
}

.cart-panel.open {
    right: 0;
}

.overlay {
    display: none;
    position: fixed;
    inset: 0;
    background: #0006;
    z-index: 20;
}

.overlay.show {
    display: block;
}

.cart-head {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
}

.close {
    border: none;
    background: none;
    font-size: 25px;
    cursor: pointer;
}

.cart-item {
    display: flex;
    justify-content: space-between;
    border-bottom: 1px solid #eee;
    padding: 14px 0;
}

.total {
    font-size: 21px;
    font-weight: bold;
    margin: 22px 0;
}

.checkout {
    width: 100%;
    padding: 14px;

    border: none;
    border-radius: 25px;

    background: #7a4b32;
    color: white;

    font-weight: bold;
    cursor: pointer;
}

/* ===== Responsive ===== */

@media (max-width: 800px) {

    .hero,
    .about {
        grid-template-columns: 1fr;
    }

    .products {
        grid-template-columns: repeat(2, 1fr);
    }

    h1 {
        font-size: 43px;
    }
}

@media (max-width: 500px) {

    .products {
        grid-template-columns: 1fr;
    }

    nav a {
        display: none;
    }

    .hero-img {
        min-height: 280px;
    }

    .hero-img img {
        height: 280px;
    }

    .cart-panel {
        width: 100%;
        right: -100%;
    }
}
</style>
</head>

<body>

<!-- ================= NAVBAR ================= -->

<header>

<nav>

<div class="logo">
    หอมกรุ่น
    <span>HOMEMADE BAKERY</span>
</div>

<div>
    <a href="#menu">เมนู</a>
    <a href="#about">เกี่ยวกับเรา</a>
    <a href="#contact">ติดต่อ</a>
</div>

<button class="cart-btn" onclick="toggleCart()">
    🛒 ตะกร้า (<span id="count">0</span>)
</button>

</nav>

</header>


<!-- ================= HERO ================= -->

<main>

<div class="hero">

<div>

<div class="badge">
    🍞 อบสดใหม่ทุกวัน
</div>

<h1>
    ขนมที่หอมกรุ่น<br>
    จากเตาถึงมือคุณ
</h1>

<p>
    ขนมโฮมเมดทำสดใหม่ด้วยความตั้งใจ
    คัดสรรวัตถุดิบคุณภาพ
    และอบด้วยความรักในทุกชิ้น
</p>

<button onclick="scrollToMenu()">
    เลือกขนมของคุณ →
</button>

</div>


<div class="hero-img">

<img
src="https://images.unsplash.com/photo-1555507036-ab1f4038808a?auto=format&fit=crop&w=900&q=85"
alt="ขนมอบสดใหม่"
>

</div>

</div>


<!-- ================= MENU ================= -->

<section id="menu">

<div class="section-title">

<h2>
    เมนูยอดนิยม
</h2>

<p>
    หอม อุ่น สดใหม่ เหมือนอบจากครัวที่บ้าน
</p>

</div>


<div class="products" id="products"></div>

</section>


<!-- ================= ABOUT ================= -->

<section id="about">

<div class="about">

<div>

<h2>
    เรื่องราวของ “หอมกรุ่น”
</h2>

<p>
    เราเริ่มต้นจากความชอบในการอบขนมเล็ก ๆ
    ที่อยากแบ่งปันให้คนอื่นได้สัมผัสความสุข
    จากขนมทำมือ
</p>

<p>
    ทุกออเดอร์จึงตั้งใจทำเหมือนทำให้คนในครอบครัว
    ตั้งแต่การเลือกวัตถุดิบ การอบ
    ไปจนถึงการแพ็กส่ง
</p>

</div>


<div class="features">

<div class="feature">
    🍞
    <b>อบสดใหม่</b>
    <small>ทำตามออเดอร์</small>
</div>

<div class="feature">
    🥛
    <b>วัตถุดิบคุณภาพ</b>
    <small>คัดสรรอย่างพิถีพิถัน</small>
</div>

<div class="feature">
    💝
    <b>ทำด้วยใจ</b>
    <small>ใส่ใจทุกขั้นตอน</small>
</div>

<div class="feature">
    📦
    <b>แพ็กอย่างดี</b>
    <small>พร้อมส่งถึงคุณ</small>
</div>

</div>

</div>

</section>

</main>


<!-- ================= FOOTER ================= -->

<footer id="contact">

<div class="footer-logo">
    หอมกรุ่น
</div>

<div>
    Homemade Bakery • เปิดรับออเดอร์ทุกวัน
</div>

<div style="margin-top:12px">
    📱 08X-XXX-XXXX
    &nbsp; | &nbsp;
    💬 LINE: @homkrun
</div>

</footer>


<!-- ================= CART ================= -->

<div
class="overlay"
id="overlay"
onclick="toggleCart()">
</div>


<aside
class="cart-panel"
id="cart">

<div class="cart-head">

<h2>
    ตะกร้าของคุณ 🛒
</h2>

<button
class="close"
onclick="toggleCart()">
    ×
</button>

</div>


<div id="cartItems">

<p style="color:#927e73">
    ยังไม่มีสินค้าในตะกร้า
</p>

</div>


<div class="total">

รวมทั้งหมด:
<span id="total">
    ฿0
</span>

</div>


<button
class="checkout"
onclick="checkout()">

สั่งซื้อสินค้า

</button>

</aside>


<script>

/* ================= PRODUCTS ================= */

const products = [

{
    name: "ครัวซองต์เนยสด",
    desc: "กรอบนอก นุ่มใน หอมเนยแท้",
    price: 65,
    emoji: "🥐",
    image:
    "https://images.unsplash.com/photo-1555507036-ab1f4038808a?auto=format&fit=crop&w=900&q=85"
},

{
    name: "คุกกี้ช็อกโกแลต",
    desc: "ช็อกโกแลตเข้มข้น เนื้อหนึบ",
    price: 45,
    emoji: "🍪",
    image:
    "https://images.unsplash.com/photo-1499636136210-6f4ee915583e?auto=format&fit=crop&w=900&q=85"
},

{
    name: "บราวนี่ช็อกโกแลต",
    desc: "เข้มข้น หนึบหนับ หวานกำลังดี",
    price: 75,
    emoji: "🍫",
    image:
    "https://images.unsplash.com/photo-1606313564200-e75d5e30476b?auto=format&fit=crop&w=900&q=85"
},

{
    name: "เค้กสตรอว์เบอร์รี",
    desc: "เค้กนุ่ม ครีมหอม พร้อมผลไม้สด",
    price: 120,
    emoji: "🍰",
    image:
    "https://images.unsplash.com/photo-1578985545062-69928b1d9587?auto=format&fit=crop&w=900&q=85"
},

{
    name: "มัฟฟินบลูเบอร์รี",
    desc: "เนื้อนุ่ม บลูเบอร์รีเต็มคำ",
    price: 55,
    emoji: "🧁",
    image:
    "https://images.unsplash.com/photo-1558301211-0d8c8ddee6ec?auto=format&fit=crop&w=900&q=85"
},

{
    name: "โดนัทน้ำตาล",
    desc: "นุ่มฟู เคลือบน้ำตาลบาง ๆ",
    price: 40,
    emoji: "🍩",
    image:
    "https://images.unsplash.com/photo-1551024506-0bccd828d307?auto=format&fit=crop&w=900&q=85"
},

{
    name: "ทาร์ตไข่",
    desc: "แป้งกรอบ ไส้คัสตาร์ดหอมละมุน",
    price: 50,
    emoji: "🥧",
    image:
    "https://images.unsplash.com/photo-1488477181946-6428a0291777?auto=format&fit=crop&w=900&q=85"
},

{
    name: "คัพเค้กวานิลลา",
    desc: "วานิลลาหอม ๆ ครีมนุ่มละลาย",
    price: 60,
    emoji: "🧁",
    image:
    "https://images.unsplash.com/photo-1576618148400-f54bed99fcfd?auto=format&fit=crop&w=900&q=85"
}

];


/* ================= CART ================= */

let cart = [];


/* แสดงสินค้า */

const productBox =
document.getElementById("products");


productBox.innerHTML =
products.map((p, i) => `

<div class="card">

<div class="pic">

<img
src="${p.image}"
alt="${p.name}"
loading="lazy"
>

</div>


<div class="info">

<h3>
    ${p.name}
</h3>

<p>
    ${p.desc}
</p>

<span class="price">
    ฿${p.price}
</span>


<button
class="add"
onclick="addToCart(${i})">

+

</button>

</div>

</div>

`).join("");


/* เพิ่มสินค้า */

function addToCart(index) {

    cart.push(products[index]);

    renderCart();

    toggleCart(true);
}


/* แสดงตะกร้า */

function renderCart() {

    document.getElementById("count").textContent =
        cart.length;


    if (cart.length === 0) {

        document.getElementById("cartItems").innerHTML = `
            <p style="color:#927e73">
                ยังไม่มีสินค้าในตะกร้า
            </p>
        `;

    } else {

        document.getElementById("cartItems").innerHTML =

        cart.map((p, i) => `

            <div class="cart-item">

                <span>
                    ${p.emoji}
                    ${p.name}
                </span>

                <b>
                    ฿${p.price}
                </b>

            </div>

        `).join("");

    }


    const total =
        cart.reduce(
            (sum, product) =>
            sum + product.price,
            0
        );


    document.getElementById("total").textContent =
        "฿" + total;
}


/* เปิด/ปิดตะกร้า */

function toggleCart(force) {

    const panel =
        document.getElementById("cart");

    const overlay =
        document.getElementById("overlay");


    const open =
        force === true
        ? true
        : !panel.classList.contains("open");


    panel.classList.toggle(
        "open",
        open
    );

    overlay.classList.toggle(
        "show",
        open
    );
}


/* เลื่อนไปเมนู */

function scrollToMenu() {

    document
        .getElementById("menu")
        .scrollIntoView({
            behavior: "smooth"
        });
}


/* สั่งซื้อ */

function checkout() {

    if (cart.length === 0) {

        alert(
            "กรุณาเลือกสินค้าก่อนสั่งซื้อ"
        );

        return;
    }


    const total =
        cart.reduce(
            (sum, product) =>
            sum + product.price,
            0
        );


    alert(
        "ขอบคุณสำหรับออเดอร์ร้านหอมกรุ่น 💝\n\n" +
        "ยอดรวม ฿" + total +
        "\n\n" +
        "กรุณาติดต่อ LINE: @homkrun " +
        "เพื่อยืนยันการสั่งซื้อ"
    );
}

</script>

</body>
</html>

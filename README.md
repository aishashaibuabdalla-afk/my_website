# my_website
My first website
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Aysha Beauty & Perfumes</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #fff8fa;
    color: #444;
}

header {
    background: #f5dce5;
    text-align: center;
    padding: 25px;
}

header h1 {
    color: #a64d70;
    font-size: 27px;
}

nav {
    background: #a64d70;
    padding: 17px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 12px;
    font-weight: bold;
}

.hero {
    background: linear-gradient(#0005,#0005),
    url('https://images.unsplash.com/photo-1541643600914-78b084683601?w=1200');
    background-size: cover;
    background-position: center;
    text-align: center;
    padding: 120px 20px;
    color: white;
}

.hero h2 {
    font-size: 38px;
    margin-bottom: 15px;
}

.hero p {
    font-size: 18px;
    margin-bottom: 25px;
}

.btn {
    background: #c17a96;
    color: white;
    padding: 13px 25px;
    text-decoration: none;
    border-radius: 25px;
}

.products {
    padding: 50px 20px;
    text-align: center;
}

.products h2 {
    color: #a64d70;
    margin-bottom: 30px;
    font-size: 28px;
}

.container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
}

.card {
    background: white;
    width: 280px;
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0 3px 12px #ddd;
    padding-bottom: 20px;
}

.card img {
    width: 100%;
    height: 230px;
    object-fit: cover;
}

.card h3 {
    color: #a64d70;
    margin: 15px;
}

.card p {
    padding: 0 12px;
    margin-bottom: 15px;
}

.card button {
    background: #a64d70;
    color: white;
    border: none;
    padding: 10px 22px;
    border-radius: 20px;
}

.about {
    background: #f5dce5;
    padding: 50px 20px;
    text-align: center;
}

.about h2 {
    color: #a64d70;
    margin-bottom: 20px;
}

footer {
    background: #a64d70;
    color: white;
    text-align: center;
    padding: 25px;
}
</style>
</head>

<body>

<header>
    <h1>AYSHA BEAUTY & PERFUMES</h1>
    <p>Your Beauty, Our Passion</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#products">Products</a>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
</nav>

<section class="hero" id="home">
    <h2>Welcome to Aysha Beauty</h2>
    <p>Discover Your Beauty With Our Luxury Perfumes & Cosmetics</p>
    <a href="#products" class="btn">Shop Now</a>
</section>

<section class="products" id="products">

    <h2>Our Products</h2>

    <div class="container">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1541643600914-78b084683601?w=600">
            <h3>Luxury Perfumes</h3>
            <p>Beautiful fragrances for every occasion.</p>
            <button>View Product</button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1596462502278-27bfdc403348?w=600">
            <h3>Beauty Cosmetics</h3>
            <p>Discover our beauty and cosmetic products.</p>
            <button>View Product</button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1594035910387-fea47794261f?w=600">
            <h3>Premium Fragrances</h3>
            <p>Enjoy wonderful fragrances and elegance.</p>
            <button>View Product</button>
        </div>

    </div>
</section>

<section class="about" id="about">
    <h2>About Aysha Beauty</h2>
    <p>
        Aysha Beauty & Perfumes is dedicated to providing
        quality perfumes and beauty products.
        We believe every person deserves beauty and elegance.
    </p>
</section>

<section class="products" id="contact">
    <h2>Contact Us</h2>
    <p>Welcome to Aysha Beauty & Perfumes.</p>
    <p>We are happy to serve you!</p>
</section>

<footer>
    <p>Copyright © 2026 Aysha Beauty & Perfumes</p>
    <p>All Rights Reserved.</p>
</footer>

</body>
</html>

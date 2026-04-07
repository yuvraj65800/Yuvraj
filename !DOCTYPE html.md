<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Ankur Bakery</title>  
  
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">  
  
<style>  
body {  
  margin: 0;  
  font-family: 'Poppins', sans-serif;  
  background: #0d0d0d;  
  color: white;  
}  
  
/* HEADER */  
header {  
  background: black;  
  padding: 20px;  
  text-align: center;  
  border-bottom: 2px solid gold;  
}  
header h1 {  
  color: gold;  
  font-size: 32px;  
  text-shadow: 0 0 10px #ffd700;  
}  
  
/* HERO */  
.hero {  
  text-align: center;  
  padding: 60px 20px;  
}  
.hero h2 {  
  color: #00ffe1;  
  font-size: 28px;  
}  
.hero p {  
  color: #ccc;  
}  
  
/* PRODUCTS */  
.products {  
  display: grid;  
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));  
  padding: 30px;  
  gap: 20px;  
}  
  
.card {  
  background: #1a1a1a;  
  border: 1px solid gold;  
  border-radius: 10px;  
  padding: 15px;  
  text-align: center;  
  box-shadow: 0 0 15px rgba(255,215,0,0.2);  
}  
  
.card img {  
  width: 100%;  
  border-radius: 10px;  
}  
  
.card h3 {  
  color: gold;  
}  
  
.btn {  
  display: inline-block;  
  padding: 10px 20px;  
  margin-top: 10px;  
  background: gold;  
  color: black;  
  text-decoration: none;  
  border-radius: 5px;  
  font-weight: bold;  
}  
  
.btn:hover {  
  background: #ffd700;  
}  
  
/* FOOTER */  
footer {  
  text-align: center;  
  padding: 20px;  
  border-top: 1px solid gold;  
  color: #aaa;  
}  
</style>  
</head>  
  
<body>  
  
<header>  
  <h1>✨ Ankur Bakery ✨</h1>  
</header>  
  
<section class="hero">  
  <h2>Fresh Cakes Delivered To Your Door 🎂</h2>  
  <p>Order delicious cakes for birthdays, weddings & special occasions</p>  
</section>  
  
<section class="products">  
  
  <!-- CAKE 1 -->  
  <div class="card">  
    <img src="https://images.unsplash.com/photo-1605478371310-a9f1e96b0a79" alt="Chocolate Cake">  
    <h3>Chocolate Cake</h3>  
    <p>₹500</p>  
    <a href="https://wa.me/918699568909?text=AnkurBakery want to order Chocolate Cake" class="btn">Order Now</a>  
  </div>  
  
  <!-- CAKE 2 -->  
  <div class="card">  
    <img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587" alt="Vanilla Cake">  
    <h3>Vanilla Cake</h3>  
    <p>₹450</p>  
    <a href="https://wa.me/91YOURNUMBER?text=I want to order Vanilla Cake" class="btn">Order Now</a>  
  </div>  
  
  <!-- CAKE 3 -->  
  <div class="card">  
    <img src="https://images.unsplash.com/photo-1559620192-032c4bc4674e" alt="Red Velvet">  
    <h3>Red Velvet Cake</h3>  
    <p>₹700</p>  
    <a href="https://wa.me/91YOURNUMBER?text=I want to order Red Velvet Cake" class="btn">Order Now</a>  
  </div>  
  
</section>  
  
<footer>  
  <p>© 2026 Ankur Bakery | Freshness You Can Taste</p>  
</footer>  
  
</body>  
</html>  

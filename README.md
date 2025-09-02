<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>GreenLeaf Shop</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background: #f1fff1;
    }
    header {
      background: #2e7d32;
      color: white;
      padding: 20px;
      text-align: center;
    }
    header h1 {
      margin: 0;
    }
    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
      padding: 20px;
    }
    .card {
      background: white;
      border-radius: 10px;
      padding: 15px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
      text-align: center;
      transition: 0.3s;
    }
    .card:hover {
      transform: scale(1.05);
    }
    .card img {
      width: 100px;
      height: 100px;
      object-fit: contain;
      margin-bottom: 10px;
    }
    .card h3 {
      margin: 10px 0 5px;
      color: #2e7d32;
    }
    .card p {
      font-size: 14px;
      color: #444;
    }
    .price {
      font-weight: bold;
      margin: 8px 0;
    }
    .btn {
      background: #2e7d32;
      color: white;
      padding: 8px 15px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      text-decoration: none;
      display: inline-block;
    }
    .btn:hover {
      background: #256528;
    }
  </style>
</head>
<body>

<header>
  <h1>🌿 GreenLeaf Shop</h1>
  <p>Bio • Organic • Made in India</p>
</header>

<section class="products">

  <div class="card">
    <img src="https://img.icons8.com/ios/100/shopping-bag.png" alt="Bags">
    <h3>Biodegradable Bags</h3>
    <p>Eco-friendly • Durable</p>
    <div class="price">₹120 (10 pcs)</div>
    <a class="btn" href="https://wa.me/91XXXXXXXXXX?text=Hello%20GreenLeaf!%20I%20want%20to%20order%20Biodegradable%20Bags%20(₹120)">Buy Now</a>
  </div>

  <div class="card">
    <img src="https://img.icons8.com/ios/100/cream-tube.png" alt="Cream">
    <h3>Organic Skincare Cream</h3>
    <p>100% Natural • Chemical Free</p>
    <div class="price">₹250 (50g)</div>
    <a class="btn" href="https://wa.me/91XXXXXXXXXX?text=Hello%20GreenLeaf!%20I%20want%20to%20order%20Organic%20Skincare%20Cream%20(₹250)">Buy Now</a>
  </div>

  <div class="card">
    <img src="https://img.icons8.com/ios/100/tea.png" alt="Green Tea">
    <h3>Herbal Green Tea</h3>
    <p>Rich in Antioxidants</p>
    <div class="price">₹199 (100g)</div>
    <a class="btn" href="https://wa.me/91XXXXXXXXXX?text=Hello%20GreenLeaf!%20I%20want%20to%20order%20Herbal%20Green%20Tea%20(₹199)">Buy Now</a>
  </div>

  <div class="card">
    <img src="https://img.icons8.com/ios/100/toothbrush.png" alt="Toothbrush">
    <h3>Bamboo Toothbrush</h3>
    <p>Sustainable • Plastic-Free</p>
    <div class="price">₹80 (1 pc)</div>
    <a class="btn" href="https://wa.me/91XXXXXXXXXX?text=Hello%20GreenLeaf!%20I%20want%20to%20order%20Bamboo%20Toothbrush%20(₹80)">Buy Now</a>
  </div>

  <div class="card">
    <img src="https://img.icons8.com/ios/100/comb.png" alt="Comb">
    <h3>Neem Wood Comb</h3>
    <p>Natural • Anti-dandruff</p>
    <div class="price">₹150</div>
    <a class="btn" href="https://wa.me/91XXXXXXXXXX?text=Hello%20GreenLeaf!%20I%20want%20to%20order%20Neem%20Wood%20Comb%20(₹150)">Buy Now</a>
  </div>

  <div class="card">
    <img src="https://img.icons8.com/ios/100/straw.png" alt="Straws">
    <h3>Reusable Metal Straw</h3>
    <p>With Cleaner • Stainless Steel</p>
    <div class="price">₹180 (4 pcs)</div>
    <a class="btn" href="https://wa.me/91XXXXXXXXXX?text=Hello%20GreenLeaf!%20I%20want%20to%20order%20Reusable%20Metal%20Straw%20(₹180)">Buy Now</a>
  </div>

  <div class="card">
    <img src="https://img.icons8.com/ios/100/face-mask.png" alt="Face Wash">
    <h3>Aloe Vera Face Wash</h3>
    <p>Gentle • Refreshing</p>
    <div class="price">₹220 (100ml)</div>
    <a class="btn" href="https://wa.me/91XXXXXXXXXX?text=Hello%20GreenLeaf!%20I%20want%20to%20order%20Aloe%20Vera%20Face%20Wash%20(₹220)">Buy Now</a>
  </div>

  <div class="card">
    <img src="https://img.icons8.com/ios/100/notebook.png" alt="Notebook">
    <h3>Recycled Paper Notebook</h3>
    <p>Eco-friendly • Stylish</p>
    <div class="price">₹130</div>
    <a class="btn" href="https://wa.me/919785360983https://github.com/ashokkumar961060/greenleaf-shop.githttps://github.com/ashokkumar961060/greenleaf-shop.githttps://github.com/ashokkumar961060/greenleaf-shop.git?text=Hello%20GreenLeaf!%20I%20want%20to%20order%20Recycled%20Paper%20Notebook%20(₹130)">Buy Now</a>
  </div>

  <div class="card">
    <img src="https://img.icons8.com/ios/100/shopping-basket.png" alt="Jute Bag">
    <h3>Jute Carry Bag</h3>
    <p>Durable • Fashionable</p>
    <div class="price">₹200</div>
    <a class="btn" href="https://wa.me/919785360983?text=Hello%20GreenLeaf!%20I%20want%20to%20order%20Jute%20Carry%20Bag%20(₹200)">Buy Now</a>
  </div>

  <div class="card">
    <img src="https://img.icons8.com/ios/100/soap.png" alt="Soap">
    <h3>Natural Handmade Soap</h3>
    <p>Coconut Oil + Essential Oils</p>
    <div class="price">₹90 (1 pc)</div>
    <a class="btn" href="https://wa.me/919785360983?text=Hello%20GreenLeaf!%20I%20want%20to%20order%20Natural%20Handmade%20Soap%20(₹90)">Buy Now</a>
  </div>

</section>

</body>
</html>￼Enter

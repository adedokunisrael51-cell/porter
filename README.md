# porter
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Porter Fursuit</title>
<style>
/* Basic Reset */
* { margin:0; padding:0; box-sizing:border-box; }
body { font-family: 'Arial', sans-serif; background:#111; color:white; overflow-x:hidden; }

/* Hero Section */
header {
  height:100vh;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  text-align:center;
  background: linear-gradient(-45deg,#42f5ff,#6a5cff,#ff8fa3,#ff4d6d);
  background-size:400% 400%;
  animation: gradientBG 15s ease infinite;
}
header h1 { font-size:4rem; margin-bottom:20px; }
header p { font-size:1.5rem; margin-bottom:30px; }
header a { 
  padding:15px 35px; 
  text-decoration:none; 
  color:white; 
  border-radius:50px;
  background:linear-gradient(45deg,#6a5cff,#42f5ff);
  transition:0.3s;
}
header a:hover { transform: scale(1.1); box-shadow:0 0 20px #42f5ff; }

@keyframes gradientBG {
  0%{background-position:0% 50%;}
  50%{background-position:100% 50%;}
  100%{background-position:0% 50%;}
}

/* Sections */
section { padding:80px 20px; max-width:1200px; margin:auto; text-align:center; }

/* Products Grid */
.products { display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:20px; margin-top:40px; }
.product { background:#222; padding:20px; border-radius:20px; transition:transform 0.3s, box-shadow 0.3s; }
.product:hover { transform:translateY(-10px); box-shadow:0 10px 30px rgba(66,245,255,0.5); }
.product img { width:100%; border-radius:12px; margin-bottom:10px; }
.product p { font-weight:bold; font-size:1.1rem; }

/* Section Titles */
h2 { font-size:2.5rem; margin-bottom:30px; }

/* Commission / Status */
.status-badge {
  display:inline-block;
  padding:15px 40px;
  border-radius:50px;
  font-weight:bold;
  background:linear-gradient(45deg,#ff8fa3,#ff4d6d);
  animation: pulse 2s infinite;
  font-size:1.2rem;
}
@keyframes pulse {
  0%,100%{ transform: scale(1);}
  50%{ transform: scale(1.1);}
}

/* About Cards */
.cards { display:flex; flex-wrap:wrap; gap:20px; justify-content:center; margin-top:40px;}
.card { background:#222; padding:30px; border-radius:20px; flex:1 1 200px; min-width:200px; transition:transform 0.3s, box-shadow 0.3s; }
.card:hover { transform:translateY(-10px); box-shadow:0 15px 30px rgba(66,245,255,0.4); }

/* Contact */
.contact a { 
  display:inline-block; 
  margin-top:20px; 
  padding:15px 35px; 
  border-radius:50px; 
  background:linear-gradient(45deg,#6a5cff,#42f5ff); 
  text-decoration:none; 
  color:white; 
  transition:0.3s; 
}
.contact a:hover { transform:scale(1.1); box-shadow:0 0 20px #42f5ff; }
</style>
</head>
<body>

<header>
  <h1>Porter Fursuit</h1>
  <p>Custom Handmade Fursuits & Digital Avatars</p>
  <a href="#products">View Products</a>
</header>

<section id="products">
  <h2>Our Products</h2>
  <div class="products">
    <div class="product">
      <img src="https://via.placeholder.com/300?text=Kemono+Head" alt="Kemono Head">
      <p>Kemono Head</p>
    </div>
    <div class="product">
      <img src="https://via.placeholder.com/300?text=KIG+Head" alt="KIG Head">
      <p>KIG Head</p>
    </div>
    <div class="product">
      <img src="https://via.placeholder.com/300?text=Tail+%26+Ears" alt="Tail & Ears">
      <p>Tail & Ears</p>
    </div>
    <div class="product">
      <img src="https://via.placeholder.com/300?text=Handpaws" alt="Handpaws">
      <p>Handpaws</p>
    </div>
    <div class="product">
      <img src="https://via.placeholder.com/300?text=Feetpaws" alt="Feetpaws">
      <p>Feetpaws</p>
    </div>
    <div class="product">
      <img src="https://via.placeholder.com/300?text=Custom+Avatar" alt="Custom Avatar">
      <p>Custom Avatar</p>
    </div>
  </div>
</section>

<section id="commissions">
  <h2>Commission Status</h2>
  <div class="status-badge">OPEN</div>
  <p>We offer full and partial fursuits, handmade with premium materials. DM for quotes via Discord or Instagram.</p>
</section>

<section id="about">
  <h2>Why Choose Porter Fursuit?</h2>
  <div class="cards">
    <div class="card">Premium Quality Materials</div>
    <div class="card">Unique Custom Designs</div>
    <div class="card">Attention to Detail</div>
    <div class="card">Friendly Communication</div>
  </div>
</section>

<section id="contact">
  <h2>Contact Us</h2>
  <p>Reach out via Discord or Instagram to start your commission!</p>
  <div class="contact">
    <a href="#">DM Now</a>
  </div>
</section>

<script>
// Animate products when scrolling
const products = document.querySelectorAll('.product');
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if(entry.isIntersecting){
      entry.target.style.opacity = 1;
      entry.target.style.transform = 'translateY(0)';
    }
  });
}, { threshold: 0.2 });
products.forEach(product => {
  product.style.opacity = 0;
  product.style.transform = 'translateY(30px)';
  observer.observe(product);
});
</script>

</body>
</html>

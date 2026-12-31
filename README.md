<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#140c08">
  <meta name="description" content="Chatori Chaska - The Fast Food Point in Salumber. Pizza, burgers, momos, sandwiches, shakes and more. Order on WhatsApp.">
  <title>Chatori Chaska | The Fast Food Point</title>
  <style>
    :root{--bg:#11100e;--panel:#1b1915;--gold:#d8ad62;--cream:#f7f0e4;--muted:#b7aa96;--line:#393126}
    *{box-sizing:border-box} html{scroll-behavior:smooth}
    body{margin:0;background:var(--bg);color:var(--cream);font-family:Arial,Helvetica,sans-serif;line-height:1.55}
    a{color:inherit;text-decoration:none} button{font:inherit;cursor:pointer}
    .wrap{width:min(1120px,92%);margin:auto}
    header{position:sticky;top:0;z-index:10;background:#140c08ee;border-bottom:1px solid var(--line);backdrop-filter:blur(12px)}
    .nav{height:70px;display:flex;align-items:center;justify-content:space-between}
    .brand{font-family:Georgia,serif;font-size:22px;font-weight:bold;color:var(--gold);letter-spacing:.5px}
    .brand small{display:block;font:10px Arial,sans-serif;color:var(--muted);letter-spacing:3px;text-transform:uppercase}
    .links{display:flex;gap:25px;font-size:14px;color:var(--muted)}
    .links a:hover{color:var(--gold)}
    .btn{display:inline-block;border:0;border-radius:999px;padding:12px 21px;background:var(--gold);color:#17120a;font-weight:bold}
    .btn.outline{background:transparent;color:var(--gold);border:1px solid var(--gold)}
    .hero{min-height:590px;display:grid;grid-template-columns:minmax(0,1.05fr) minmax(0,.95fr);align-items:center;gap:35px;padding:65px 0}
    .eyebrow{color:var(--gold);text-transform:uppercase;letter-spacing:3px;font-size:12px;font-weight:bold}
    h1{font:clamp(48px,7vw,82px)/.98 Georgia,serif;margin:18px 0}
    h1 span{color:var(--gold);font-style:italic}
    .lead{max-width:490px;color:var(--muted);font-size:17px;margin-bottom:28px}
    .hero-img{height:430px;border-radius:180px 180px 18px 18px;overflow:hidden;border:1px solid #76603d;box-shadow:0 18px 70px #0008}
    .hero-img{display:flex;overflow-x:auto;scroll-snap-type:x mandatory}
    .hero-img figure{flex:0 0 88%;margin:0;position:relative;scroll-snap-align:start}
    .hero-img img{width:100%;height:100%;object-fit:cover}
    .hero-img figcaption{position:absolute;left:14px;bottom:14px;background:var(--gold);color:#17120a;font-weight:bold;padding:6px 14px;border-radius:20px}
    .hero-actions{display:flex;gap:12px;flex-wrap:wrap}
    .strip{border-block:1px solid var(--line);padding:17px 0;color:var(--gold);text-align:center;letter-spacing:2px;font-size:12px}
    section{padding:75px 0}
    .section-head{text-align:center;margin-bottom:34px}
    .section-head h2{font:42px Georgia,serif;margin:8px 0;color:var(--cream)}
    .section-head p{color:var(--muted);margin:0}
    .about{display:grid;grid-template-columns:1fr 1fr;gap:40px;align-items:center}
    .about-img{height:330px;border-radius:14px;overflow:hidden}
    .about-img img{width:100%;height:100%;object-fit:cover}
    h2{font-family:Georgia,serif}
    .about-copy p{color:var(--muted)}
    .menu-tools{display:flex;gap:12px;justify-content:center;flex-wrap:wrap;margin-bottom:25px}
    .search{width:min(360px,100%);background:var(--panel);border:1px solid var(--line);color:var(--cream);padding:12px 16px;border-radius:30px;outline:none}
    .filters{display:flex;gap:8px;flex-wrap:wrap;justify-content:center;margin-bottom:28px}
    .filter{background:transparent;border:1px solid var(--line);color:var(--muted);padding:9px 15px;border-radius:30px}
    .filter.active,.filter:hover{background:var(--gold);border-color:var(--gold);color:#17120a}
    .menu-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
    .item{background:var(--panel);border:1px solid var(--line);border-radius:13px;padding:18px;display:flex;justify-content:space-between;gap:12px;align-items:center}
    .item h3{font-size:16px;margin:0 0 4px}
    .item p{font-size:12px;color:var(--muted);margin:0}
    .price{color:var(--gold);font-weight:bold;white-space:nowrap}
    .item button{margin-top:9px;background:none;border:1px solid var(--gold);color:var(--gold);border-radius:20px;padding:5px 12px;font-size:12px}
    .specials{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
    .special{background:var(--panel);border:1px solid var(--line);border-radius:14px;overflow:hidden}
    .special img{width:100%;height:185px;object-fit:cover;display:block}
    .special div{padding:17px}.special h3{margin:0;color:var(--gold)}.special p{margin:5px 0 0;color:var(--muted);font-size:14px}
    .order{background:linear-gradient(120deg,#211b12,#14120f);border-block:1px solid var(--line);text-align:center}
    .order h2{font:42px Georgia,serif;margin:8px}.order p{color:var(--muted)}
    .info-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
    .info{background:var(--panel);border:1px solid var(--line);padding:23px;border-radius:12px;text-align:center}
    .info strong{display:block;color:var(--gold);margin-bottom:6px}.info span{font-size:14px;color:var(--muted)}
    footer{border-top:1px solid var(--line);padding:28px 0;color:var(--muted);font-size:13px;text-align:center}
    .float{position:fixed;right:18px;bottom:18px;z-index:9;background:#20b85a;color:white;padding:13px 18px;border-radius:30px;box-shadow:0 5px 22px #0008;font-weight:bold}
    .notice{color:var(--muted);font-size:12px;text-align:center;margin-top:20px}
    #cart{position:fixed;left:0;right:0;bottom:0;z-index:20;background:var(--panel);border-top:2px solid var(--gold);padding:12px 16px calc(12px + env(safe-area-inset-bottom))}
    #cart[hidden]{display:none}
    #cartList{max-height:35vh;overflow:auto;margin-bottom:10px}
    .row{display:flex;align-items:center;gap:10px;padding:5px 0;font-size:14px}
    .row span{flex:1}
    .row button{width:32px;height:32px;border-radius:50%;border:1px solid var(--gold);background:none;color:var(--gold)}
    #sendOrder{width:100%}
    @media(max-width:760px){
      .links{gap:12px;font-size:12px}.links a:nth-child(2),.links a:nth-child(3){display:none}
      .nav{height:62px}.nav>.btn{padding:9px 13px;font-size:12px}
      .hero{grid-template-columns:minmax(0,1fr);padding:45px 0;gap:28px}.hero-img{height:300px;grid-row:1}
      .hero-copy{text-align:center}.lead{margin-inline:auto}.hero-actions{justify-content:center}
      section{padding:55px 0}.about{grid-template-columns:1fr}.about-img{height:240px}
      .menu-grid{grid-template-columns:1fr}.specials{grid-template-columns:1fr 1fr}.info-grid{grid-template-columns:1fr}
      .section-head h2,.order h2{font-size:34px}
    }
    @media(max-width:420px){.specials{grid-template-columns:1fr}.brand{font-size:18px}}
    :root{--gold:#ffb52e;--bg:#140c08;--panel:#22150e;--line:#452c1c}
    #menu{background:#1a100a!important}
    .hero{min-height:0;padding:30px 0 45px}
    .hero-img{border-radius:24px;gap:10px;scrollbar-width:none}
    .hero-img figure{border-radius:24px;overflow:hidden}
    .btn{box-shadow:0 6px 20px #ffb52e40}.btn.outline{box-shadow:none}
    .item{border-left:4px solid var(--gold)}
    .price{font-size:20px}
    .item button{background:var(--gold);color:#17120a;font-weight:bold;padding:8px 16px}
    .item button:active{transform:scale(.95)}
    .filters{position:sticky;top:62px;z-index:5;background:#1a100a;padding:10px 0;flex-wrap:nowrap;overflow-x:auto;justify-content:safe center}
    .filter{flex:none}
    @media(min-width:761px){.filters{top:70px}}
  </style>
</head>
<body>
<header>
  <div class="wrap nav">
    <a class="brand" href="#home">Chatori Chaska<small>The Fast Food Point</small></a>
    <nav class="links"><a href="#home">Home</a><a href="#about">About</a><a href="#menu">Menu</a><a href="#contact">Contact</a></nav>
    <a class="btn" href="#menu">Explore Menu</a>
  </div>
</header>

<main>
  <section class="wrap hero" id="home">
    <div class="hero-copy">
      <div class="eyebrow">A little bite of happiness</div>
      <h1>Good food.<br><span>Great Chaska.</span></h1>
      <p class="lead">Cravings ka perfect destination! Enjoy delicious pizzas, burgers, momos, sandwiches, shakes and more at Chatori Chaska, Salumber.</p>
      <div class="hero-actions">
        <a class="btn" href="#menu">Explore Our Menu</a>
        <a class="btn outline" href="https://wa.me/919462021117?text=Hello%20Chatori%20Chaska%2C%20I%20want%20to%20place%20an%20order." target="_blank" rel="noopener">Order on WhatsApp</a>
      </div>
    </div>
    <div class="hero-img"><figure><img src="pizza.jpg" alt="Pizza" onerror="this.onerror=null;this.src='https://images.unsplash.com/photo-1513104890138-7c749659a591?w=1000'"><figcaption>Pizza</figcaption></figure><figure><img src="burger.jpg" alt="Burger" onerror="this.onerror=null;this.src='https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=1000'"><figcaption>Burger</figcaption></figure><figure><img src="momos.jpg" alt="Momos" onerror="this.parentNode.remove()"><figcaption>Momos</figcaption></figure><figure><img src="mojito.jpg" alt="Mojito" onerror="this.parentNode.remove()"><figcaption>Mojito</figcaption></figure></div>
  </section>

  <div class="strip">FRESHLY PREPARED &nbsp; • &nbsp; GREAT TASTE &nbsp; • &nbsp; HOME DELIVERY</div>

  <section id="menu" style="background:#15130f">
    <div class="wrap">
      <div class="section-head"><div class="eyebrow">Taste the difference</div><h2>Our Menu</h2><p>Choose your favourite and add it to your WhatsApp order.</p></div>
      <div class="menu-tools"><input class="search" id="search" type="search" placeholder="Search pizza, burger, shake..."></div>
      <div class="filters" id="filters">
        <button class="filter active" data-cat="All">All</button>
        <button class="filter" data-cat="Pizza">Pizza</button>
        <button class="filter" data-cat="Burger">Burger</button>
        <button class="filter" data-cat="Snacks">Snacks</button>
        <button class="filter" data-cat="Sandwich">Sandwich</button>
        <button class="filter" data-cat="Momos">Momos</button>
        <button class="filter" data-cat="Drinks">Drinks</button>
      </div>
      <div class="menu-grid" id="menuGrid"></div>
      <p class="notice">Menu and prices are shown as shared on the cafe's Instagram menu. Please confirm availability and current prices while ordering.</p>
    </div>
  </section>

  <section class="wrap about" id="about">
    <div class="about-img"><img src="https://images.unsplash.com/photo-1555396273-367ea4eb4db5?w=1000" alt="Restaurant ambience"></div>
    <div class="about-copy">
      <div class="eyebrow">Welcome to Chatori Chaska</div>
      <h2>More than food,<br><span style="color:var(--gold)">it's an experience.</span></h2>
      <p>From cheesy pizza and crispy fries to refreshing shakes, there's something for every craving. Visit us with friends and family or order your favourites at home.</p>
      <p><strong style="color:var(--gold)">Our promise:</strong> Your meal is our mission, and your smile is our success.</p>
    </div>
  </section>

  

  <section class="wrap">
    <div class="section-head"><div class="eyebrow">Customer favourites</div><h2>Chaska Specials</h2><p>Little reasons to come back again.</p></div>
    <div class="specials">
      <article class="special"><img src="https://images.unsplash.com/photo-1579751626657-72bc17010498?w=800" alt="Pizza"><div><h3>Cheesy Pizza</h3><p>Loaded with flavour and made for sharing.</p></div></article>
      <article class="special"><img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=800" alt="Burger"><div><h3>Delicious Burgers</h3><p>A tasty bite for every burger lover.</p></div></article>
      <article class="special"><img src="https://images.unsplash.com/photo-1542314831-068cd1dbfeeb?w=800" alt="Cold coffee"><div><h3>Cool Shakes</h3><p>Refresh yourself with a chilled favourite.</p></div></article>
    </div>
  </section>

  <section class="order">
    <div class="wrap">
      <div class="eyebrow">Your cravings are one message away</div>
      <h2>Order. Relax. Enjoy.</h2>
      <p>Home delivery available. Please allow approximately 20–25 minutes for preparation.</p>
      <a class="btn" href="https://wa.me/919462021117?text=Hello%20Chatori%20Chaska%2C%20please%20share%20today's%20menu." target="_blank" rel="noopener">Chat on WhatsApp</a>
    </div>
  </section>

  <section class="wrap" id="contact">
    <div class="section-head"><div class="eyebrow">Come say hello</div><h2>Find Us</h2><p>We look forward to serving you.</p></div>
    <div class="info-grid">
      <div class="info"><strong>Visit Us</strong><span>Chatori Chaska, Salumber, Rajasthan</span></div>
      <div class="info"><strong>Call / WhatsApp</strong><span><a href="tel:+919462021117">9462021117</a></span></div>
      <div class="info"><strong>Home Delivery</strong><span>Available — ask us for delivery details</span></div>
    </div>
    <p style="text-align:center;margin-top:25px"><a class="btn outline" href="https://www.google.com/maps/search/?api=1&query=Chatori+Chaska+Salumber+Rajasthan" target="_blank" rel="noopener">Open Google Maps</a></p>
  </section>
</main>

<footer><div class="wrap">© <span id="year"></span> Chatori Chaska · The Fast Food Point · Salumber, Rajasthan</div></footer>
<a class="float" href="https://wa.me/919462021117?text=Hello%20Chatori%20Chaska%2C%20I%20want%20to%20order." target="_blank" rel="noopener">WhatsApp Order</a>
<div id="cart" hidden>
  <div id="cartList"></div>
  <button class="btn" id="sendOrder"></button>
</div>

<script>
const menuItems = [
  ["Margherita Pizza","Pizza",100],["Double Cheese Pizza","Pizza",120],["Creamy Cheese Pizza","Pizza",150],
  ["Cheese Capsicum Pizza","Pizza",110],["Cheese Onion Pizza","Pizza",110],["Cheese Corn Pizza","Pizza",120],
  ["Italian Pizza","Pizza",130],["Classic Veg Pizza","Pizza",140],["Veg Tandoori Pizza","Pizza",150],
  ["Paneer Cheese Pizza","Pizza",160],["Tandoori Paneer Pizza","Pizza",170],["Cheese Mushroom Pizza","Pizza",180],
  ["Aloo Tikki Burger","Burger",60],["Veg Aloo Tikki Burger","Burger",70],["Double Tikki Burger","Burger",80],
  ["Paneer Tikki Burger","Burger",90],["Tandoori Paneer Burger","Burger",100],["Pizza Burger","Burger",120],
  ["Veg Sandwich","Sandwich",60],["Veg Cheese Sandwich","Sandwich",80],["Aloo Masala Sandwich","Sandwich",80],
  ["Cheese Corn Sandwich","Sandwich",100],["Italian Club Sandwich","Sandwich",120],["Tandoori Club Sandwich","Sandwich",140],
  ["Veg Momos (7 pcs)","Momos",70],["Paneer Momos (5 pcs)","Momos",90],["Kurkure Veg Momos","Momos",100],
  ["Kurkure Paneer Momos","Momos",130],["Cheesy Veg Momos","Momos",160],
  ["Classic Maggi","Snacks",50],["Masala Veg Maggi","Snacks",70],["Cheese Butter Maggi","Snacks",100],
  ["Salted Fries","Snacks",70],["Masala Fries","Snacks",80],["Peri Peri Fries","Snacks",90],
  ["Cheese Garlic Bread","Snacks",150],["Paneer Frankie","Snacks",90],["Veg Frankie","Snacks",70],
  ["Oreo Shake","Drinks",100],["KitKat Shake","Drinks",100],["Chocolate Shake","Drinks",90],
  ["Strawberry Shake","Drinks",90],["Butterscotch Shake","Drinks",90],["Cold Coffee","Drinks",90],
  ["Mint Mojito","Drinks",100],["Green Mint Mojito","Drinks",100],["Blue Curacao","Drinks",100]
];
const grid=document.getElementById('menuGrid');
const search=document.getElementById('search');
let category='All';
function renderMenu(){
  const term=search.value.toLowerCase();
  const filtered=menuItems.filter(([name,cat])=>(category==='All'||cat===category)&&name.toLowerCase().includes(term));
  grid.innerHTML=filtered.map(([name,cat,price])=>`<article class="item"><div><h3>${name}</h3><p>${cat}</p><button onclick="orderItem('${name}',${price})">Add to order</button></div><div class="price">₹${price}</div></article>`).join('') || '<p style="color:#b7aa96;text-align:center;grid-column:1/-1">No matching items found.</p>';
}

const cart={};
const cartBox=document.getElementById('cart');
const total=()=>Object.values(cart).reduce((s,i)=>s+i.price*i.qty,0);
function orderItem(name,price){
  if(!cart[name]) cart[name]={price:price,qty:0};
  cart[name].qty++;
  showCart();
}
function changeQty(name,n){
  cart[name].qty+=n;
  if(cart[name].qty<1) delete cart[name];
  showCart();
}
function showCart(){
  const names=Object.keys(cart);
  cartBox.hidden=!names.length;
  document.querySelector('.float').style.display=names.length?'none':'';
  document.getElementById('cartList').innerHTML=names.map(n=>`<div class="row"><span>${n} - ₹${cart[n].price*cart[n].qty}</span><button onclick="changeQty('${n}',-1)">−</button>${cart[n].qty}<button onclick="changeQty('${n}',1)">+</button></div>`).join('');
  document.getElementById('sendOrder').textContent='WhatsApp पर order भेजें - ₹'+total();
  document.body.style.paddingBottom=names.length?cartBox.offsetHeight+'px':'';
}
document.getElementById('sendOrder').onclick=()=>{
  const lines=Object.entries(cart).map(([n,i])=>`${i.qty} x ${n} = ₹${i.price*i.qty}`);
  const msg=`Hello Chatori Chaska! My order:\n${lines.join('\n')}\nTotal: ₹${total()}`;
  window.open('https://wa.me/919462021117?text='+encodeURIComponent(msg),'_blank');
};

document.querySelectorAll('.filter').forEach(btn=>btn.addEventListener('click',()=>{
  document.querySelectorAll('.filter').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');category=btn.dataset.cat;renderMenu();
}));
search.addEventListener('input',renderMenu);
document.getElementById('year').textContent=new Date().getFullYear();
renderMenu();
</script>
</body>
</html>

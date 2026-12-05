# Ex.07 Restaurant Website
## Date: 5/12/2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection. The restaurant chosen is Kaveri Kitchen, a South Indian restaurant in Chennai. The site has four menus: Home, Menu, Administration and Contact Us.

### Step 2:
Creating the layout using HTML and CSS. All pages share one header, one navigation bar and one footer. CSS Grid is used for the card layouts so they adapt to mobile screens.

### Step 3:
Updating the sample content. The Menu page lists 12 food items, the Administration page lists 6 people with photos and designations, and the Contact Us page lists the address, phone and e-mail.

### Step 4:
Choose the appropriate style and color scheme. Colors are taken from a South Indian meal on a banana leaf:

| Role | Name | Hex |
|---|---|---|
| Header, footer, headings | Banana-leaf green | #1F4D3A |
| Banner and call-to-action background | Deep leaf green | #14392B |
| Buttons, card top border, active link | Turmeric gold | #E3A72F |
| Prices | Chilli red | #B3341F |
| Page background | Jasmine white | #F7F9F4 |
| Alternate sections | Mint | #E7EFE4 |

Green gives a fresh, natural feel suited to food. Gold draws attention to buttons and the active menu. Red is used only for prices so they stand out.

### Step 5:
Validate the layout in various browsers (Chrome, Firefox, Edge) and on a mobile-size window.

### Step 6:
Validate the HTML code using the W3C Markup Validator (https://validator.w3.org).

### Step 7:
Publish the website in the given URL using GitHub Pages.

## PROGRAM:

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Kaveri Kitchen</title>
<style>
/* Colour scheme: banana-leaf green, turmeric gold, chilli red on jasmine white */
:root{
  --leaf:#1F4D3A; --leaf-dark:#14392B; --turmeric:#E3A72F;
  --chilli:#B3341F; --jasmine:#F7F9F4; --mint:#E7EFE4; --ink:#1D2A24;
}
*{box-sizing:border-box}
body{margin:0;font-family:"Segoe UI",Tahoma,Arial,sans-serif;line-height:1.6;color:var(--ink);background:var(--jasmine)}
h1,h2,h3,.brand{font-family:Georgia,"Times New Roman",serif;line-height:1.2;color:var(--leaf)}
a{color:var(--leaf)}

/* Header and navigation */
.site-header{position:sticky;top:0;z-index:5;background:var(--leaf);display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:12px;padding:14px 5%}
.brand{color:#fff;font-size:1.6rem;text-decoration:none;font-weight:700}
nav ul{list-style:none;margin:0;padding:0;display:flex;flex-wrap:wrap;gap:6px}
nav a{display:block;padding:8px 14px;color:#fff;text-decoration:none;border-bottom:3px solid transparent}
nav a:hover{border-bottom-color:#ffffff88}
nav a:focus-visible,.btn:focus-visible{outline:3px solid var(--turmeric);outline-offset:3px}

/* Page switching: only the page named in the URL is shown, Home by default */
.page{display:none}
.page:target{display:block}
body:not(:has(.page:target)) #home{display:block}
body:not(:has(.page:target)) a[href="#home"],
body:has(#home:target) a[href="#home"],
body:has(#menu:target) a[href="#menu"],
body:has(#administration:target) a[href="#administration"],
body:has(#contact:target) a[href="#contact"]{border-bottom-color:var(--turmeric)}

/* Banner (drawn with CSS: a plate of food on a leaf-green background) */
.hero{min-height:420px;display:flex;align-items:center;padding:40px 5%;
  background:
   radial-gradient(circle at 74% 42%, var(--chilli) 0 28px, transparent 29px),
   radial-gradient(circle at 84% 60%, var(--turmeric) 0 34px, transparent 35px),
   radial-gradient(circle at 72% 62%, #6B8F3C 0 26px, transparent 27px),
   radial-gradient(circle at 78% 50%, #fff 0 150px, var(--turmeric) 151px 157px, transparent 158px),
   var(--leaf-dark)}
.hero-text{max-width:560px;color:#fff}
.hero h1{color:#fff;font-size:clamp(2rem,5vw,3.2rem);margin:0 0 12px}
.hero p{font-size:1.15rem;margin:0 0 24px}
.page-banner{background:var(--leaf-dark);color:#fff;padding:48px 5%;border-bottom:6px solid var(--turmeric)}
.page-banner h1{color:#fff;margin:0 0 6px;font-size:clamp(1.8rem,4vw,2.6rem)}
.page-banner p{margin:0}

/* Layout */
.band{padding:48px 5%}
.band.alt{background:var(--mint)}
.band h2{margin:0 0 24px;font-size:1.8rem}
.grid{display:grid;gap:20px}
.grid.three{grid-template-columns:repeat(auto-fit,minmax(250px,1fr))}
.grid.two{grid-template-columns:repeat(auto-fit,minmax(300px,1fr))}
.card{background:#fff;border:1px solid #d6e0d3;border-top:4px solid var(--turmeric);border-radius:6px;padding:20px}
.card h3{margin:0 0 8px;font-size:1.2rem}
.card p{margin:0 0 8px}
.card-head{display:flex;justify-content:space-between;align-items:baseline;gap:12px}
.price{color:var(--chilli);font-weight:700;font-size:1.1rem}

/* People: coloured circle with initials stands in for a photo */
.person{text-align:center}
.photo{width:120px;height:120px;border-radius:50%;margin:0 auto 12px;display:flex;align-items:center;justify-content:center;color:#fff;font:700 2.2rem Georgia,serif}

/* Contact */
address{font-style:normal;margin-bottom:16px}
table{border-collapse:collapse;margin-bottom:12px;width:100%}
th,td{text-align:left;padding:8px 6px;border-bottom:1px solid #d6e0d3}

/* Buttons and call-to-action */
.btn{display:inline-block;background:var(--turmeric);color:var(--leaf-dark);padding:12px 24px;border-radius:4px;font-weight:700;text-decoration:none}
.btn:hover{background:#f0b94a}
.btn.light{background:#fff}
.cta{background:var(--leaf);color:#fff;text-align:center}
.cta h2{color:#fff}
.cta p{margin:0 0 20px}

/* Footer */
.site-footer{background:var(--leaf-dark);color:#fff;text-align:center;padding:20px 5%}
.site-footer p{margin:0}
</style>
</head>
<body>

<header class="site-header">
  <a class="brand" href="#home">Kaveri Kitchen</a>
  <nav aria-label="Main">
    <ul>
      <li><a href="#home">Home</a></li>
      <li><a href="#menu">Menu</a></li>
      <li><a href="#administration">Administration</a></li>
      <li><a href="#contact">Contact Us</a></li>
    </ul>
  </nav>
</header>

<!-- HOME -->
<div class="page" id="home">
  <section class="hero">
    <div class="hero-text">
      <h1>Meals served the way Chennai eats them</h1>
      <p>Rice, sambar, rasam and a banana leaf. Cooked fresh every morning in our Mylapore kitchen.</p>
      <a class="btn" href="#menu">See the menu</a>
    </div>
  </section>
  <section class="band">
    <h2>Why people come back</h2>
    <div class="grid three">
      <article class="card"><h3>Cooked from scratch</h3><p>Our masalas are ground in-house each morning. Nothing comes from a packet.</p></article>
      <article class="card"><h3>Served on banana leaf</h3><p>The full meal arrives on a fresh leaf, with refills of rice, sambar and curries.</p></article>
      <article class="card"><h3>Open all day</h3><p>Tiffin from 7 AM, meals from 12 PM and dinner till 10:30 PM, every day.</p></article>
    </div>
  </section>
  <section class="band alt">
    <h2>Today's favourites</h2>
    <div class="grid three">
      <article class="card"><h3>Mini Tiffin Combo</h3><p>Idli, vada, pongal and kesari with filter coffee.</p><p class="price">&#8377;180</p></article>
      <article class="card"><h3>Chettinad Chicken Curry</h3><p>Slow-cooked with freshly roasted kalpasi and pepper.</p><p class="price">&#8377;260</p></article>
      <article class="card"><h3>Full Meals</h3><p>Unlimited rice with seven accompaniments and payasam.</p><p class="price">&#8377;220</p></article>
    </div>
  </section>
  <section class="band cta">
    <h2>Book a table for the family</h2>
    <p>Call us on +91 98765 43210 or write to hello@kaverikitchen.example</p>
    <a class="btn light" href="#contact">Contact us</a>
  </section>
</div>

<!-- MENU -->
<div class="page" id="menu">
  <section class="page-banner"><h1>Our menu</h1><p>Twelve dishes we cook every day. Prices include GST.</p></section>
  <section class="band">
    <h2>Tiffin</h2>
    <div class="grid three">
      <article class="card"><div class="card-head"><h3>Ghee Podi Idli</h3><span class="price">&#8377;90</span></div><p>Four mini idlis tossed in gunpowder and ghee.</p></article>
      <article class="card"><div class="card-head"><h3>Medu Vada</h3><span class="price">&#8377;70</span></div><p>Crisp lentil doughnuts with coconut chutney.</p></article>
      <article class="card"><div class="card-head"><h3>Ghee Pongal</h3><span class="price">&#8377;110</span></div><p>Rice and moong dal with pepper, cumin and cashew.</p></article>
      <article class="card"><div class="card-head"><h3>Masala Dosai</h3><span class="price">&#8377;120</span></div><p>Crisp dosai filled with spiced potato.</p></article>
    </div>
  </section>
  <section class="band alt">
    <h2>Mains</h2>
    <div class="grid three">
      <article class="card"><div class="card-head"><h3>Kothu Parotta</h3><span class="price">&#8377;170</span></div><p>Shredded parotta pan-fried with egg and salna.</p></article>
      <article class="card"><div class="card-head"><h3>Chettinad Chicken Curry</h3><span class="price">&#8377;260</span></div><p>Roasted spices, pepper and curry leaf.</p></article>
      <article class="card"><div class="card-head"><h3>Meen Kuzhambu</h3><span class="price">&#8377;280</span></div><p>Tamarind fish curry, served with rice.</p></article>
      <article class="card"><div class="card-head"><h3>Mutton Biryani</h3><span class="price">&#8377;320</span></div><p>Seeraga samba rice layered with mutton and raita.</p></article>
      <article class="card"><div class="card-head"><h3>Full Meals</h3><span class="price">&#8377;220</span></div><p>Unlimited rice, sambar, rasam, kootu, poriyal and payasam.</p></article>
    </div>
  </section>
  <section class="band">
    <h2>Desserts and drinks</h2>
    <div class="grid three">
      <article class="card"><div class="card-head"><h3>Paal Payasam</h3><span class="price">&#8377;80</span></div><p>Rice and milk pudding with cardamom.</p></article>
      <article class="card"><div class="card-head"><h3>Kesari</h3><span class="price">&#8377;60</span></div><p>Sooji sweet with ghee, saffron and cashew.</p></article>
      <article class="card"><div class="card-head"><h3>Filter Coffee</h3><span class="price">&#8377;40</span></div><p>Decoction coffee served in a davara set.</p></article>
    </div>
  </section>
</div>

<!-- ADMINISTRATION -->
<div class="page" id="administration">
  <section class="page-banner"><h1>Administration</h1><p>The people who run Kaveri Kitchen.</p></section>
  <section class="band">
    <div class="grid three">
      <article class="card person"><div class="photo" style="background:#1F4D3A">MS</div><h3>Meenakshi Sundaram</h3><p>Founder and Managing Director</p></article>
      <article class="card person"><div class="photo" style="background:#B3341F">KR</div><h3>Karthik Raman</h3><p>Head Chef</p></article>
      <article class="card person"><div class="photo" style="background:#C98A0B">LN</div><h3>Lakshmi Narayanan</h3><p>Operations Manager</p></article>
      <article class="card person"><div class="photo" style="background:#2F6F8F">AS</div><h3>Arvind Subramanian</h3><p>Finance Manager</p></article>
      <article class="card person"><div class="photo" style="background:#7A3E8E">DP</div><h3>Divya Prakash</h3><p>Customer Relations Manager</p></article>
      <article class="card person"><div class="photo" style="background:#4E6B2A">SB</div><h3>Suresh Babu</h3><p>Procurement Head</p></article>
    </div>
  </section>
</div>

<!-- CONTACT US -->
<div class="page" id="contact">
  <section class="page-banner"><h1>Contact us</h1><p>Reach us for reservations, catering and feedback.</p></section>
  <section class="band">
    <div class="grid two">
      <article class="card">
        <h3>Address</h3>
        <address>Kaveri Kitchen<br>45, Kutchery Road, Mylapore<br>Chennai, Tamil Nadu 600004</address>
        <h3>Phone</h3>
        <p><a href="tel:+919876543210">+91 98765 43210</a></p>
        <h3>E-mail</h3>
        <p><a href="mailto:hello@kaverikitchen.example">hello@kaverikitchen.example</a></p>
      </article>
      <article class="card">
        <h3>Opening hours</h3>
        <table>
          <tr><th scope="row">Tiffin</th><td>7:00 AM to 11:00 AM</td></tr>
          <tr><th scope="row">Meals</th><td>12:00 PM to 3:30 PM</td></tr>
          <tr><th scope="row">Dinner</th><td>6:30 PM to 10:30 PM</td></tr>
        </table>
        <p>Open all seven days of the week.</p>
      </article>
    </div>
  </section>
</div>

<footer class="site-footer">
  <p>&copy; 2026 Kaveri Kitchen, Chennai. Website designed by <strong>Your Name</strong> (Reg. No. 00000000).</p>
</footer>

</body>
</html>
```

## OUTPUT:
<img width="1907" height="950" alt="Screenshot 2026-12-05 074324" src="https://github.com/user-attachments/assets/313eb2aa-8c75-45ad-bdb0-1c813fefc459" />

## RESULT:
The program for designing a restaurant website using HTML and CSS is completed successfully.

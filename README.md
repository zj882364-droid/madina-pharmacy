<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Madina Pharmacy</title>
  <meta name="description" content="Affordable medicines and health products. Free local delivery." />
  <style>
    :root{
      --bg:#0b1020;         /* dark navy */
      --card:#121833;       /* card background */
      --muted:#9aa4c7;      /* muted text */
      --text:#e8ecff;       /* main text */
      --brand:#7c9dff;      /* accent */
      --brand-2:#09c372;    /* secondary accent */
      --danger:#ff5d5d;     /* error */
      --ring: rgba(124,157,255,.6);
    }
    *{box-sizing:border-box}
    html,body{margin:0;height:100%;background:linear-gradient(180deg,var(--bg),#0e1633);color:var(--text);font:16px/1.6 system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,"Helvetica Neue",Arial}
    a{color:var(--brand);text-decoration:none}
    a:hover{text-decoration:underline}

    .container{max-width:1100px;margin:0 auto;padding:24px}
    .topbar{display:flex;align-items:center;gap:16px;justify-content:space-between}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:40px;height:40px;display:grid;place-items:center;border-radius:12px;background:radial-gradient(120px 60px at 30% 20%,#98b3ff22,transparent),linear-gradient(135deg,var(--brand),#8ef0ff)}
    .logo span{font-weight:900;color:#0b1020}
    .brand h1{font-size:20px;margin:0}

    .actions{display:flex;gap:8px;flex-wrap:wrap}
    .btn{border:0;border-radius:12px;padding:10px 14px;cursor:pointer;color:#0b1020;background:var(--brand);font-weight:600}
    .btn.secondary{background:var(--brand-2)}

    .hero{display:grid;grid-template-columns:1.2fr .8fr;gap:20px;margin-top:24px}
    .panel{background:linear-gradient(180deg,#121833,#0e1633);border:1px solid #2a335a;border-radius:20px;padding:22px;box-shadow:0 15px 40px rgba(0,0,0,.35)}
    .panel h2{margin:0 0 8px;font-size:28px}
    .panel p{color:var(--muted);margin:0}
    .hero .art{min-height:220px;display:grid;place-items:center;background:radial-gradient(60% 60% at 60% 0%,rgba(124,157,255,.2),transparent),
                radial-gradient(70% 90% at 20% 100%,rgba(9,195,114,.18),transparent)}

    .searchbar{margin-top:18px;display:flex;gap:10px}
    .input{flex:1;border:1px solid #2a335a;border-radius:12px;padding:12px 14px;background:#0e1533;color:var(--text)}

    .grid{display:grid;grid-template-columns:repeat( auto-fit, minmax(230px,1fr) );gap:16px;margin-top:22px}
    .card{background:linear-gradient(180deg,#121833 0%, #0f1431 100%);border:1px solid #2a335a;border-radius:18px;overflow:hidden;display:flex;flex-direction:column}
    .card img{width:100%;height:150px;object-fit:cover;background:#0b1020}
    .card .body{padding:14px}
    .price{font-weight:800}
    .pill{background:#1a2147;border:1px solid #2a335a;display:inline-block;padding:4px 8px;border-radius:999px;font-size:12px;color:#c7d2ff}
    .muted{color:var(--muted)}

    .footer{margin:34px 0 10px;color:#9aa4c7;font-size:14px;text-align:center}

    .notice{margin-top:18px;padding:12px;border:1px dashed #2a335a;border-radius:12px;background:#0f1431;color:#bfc7f5}

    @media (max-width:840px){
      .hero{grid-template-columns:1fr}
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- EDIT: Store name & tagline -->
    <header class="topbar">
      <div class="brand">
        <div class="logo" aria-hidden="true"><span>Rx</span></div>
        <div>
          <h1 id="storeName">Madina Pharmacy</h1>
          <div class="muted" id="tagline">Trusted medicines • Free local delivery</div>
        </div>
      </div>
      <div class="actions">
        <!-- EDIT: Add your WhatsApp number below (no + or spaces) -->
        <a id="whatsappTop" class="btn" href="https://wa.me/XXXXXXXXXXX?text=Hello%20Madina%20Pharmacy%2C%20I%20want%20to%20order" target="_blank" rel="noopener">Order on WhatsApp</a>
        <a class="btn secondary" href="#products">Browse Products</a>
      </div>
    </header>

    <section class="hero">
      <div class="panel">
        <h2>Everything for family health</h2>
        <p>OTC medicines, vitamins, baby care, and essentials. Same‑day delivery in your area.</p>
        <div class="searchbar">
          <input id="search" class="input" type="search" placeholder="Search products (e.g., paracetamol)" />
          <button class="btn" onclick="filterProducts()">Search</button>
        </div>
        <div class="notice">💡 <strong>How to edit:</strong> Open this file in any editor and change the text marked with <code>EDIT</code> comments (store name, phone, prices, items).</div>
      </div>
      <div class="panel art" aria-hidden="true">
        <!-- Simple decorative SVG -->
        <svg width="220" height="220" viewBox="0 0 220 220" fill="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Pharmacy icon">
          <defs>
            <linearGradient id="g1" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#7c9dff"/>
              <stop offset="100%" stop-color="#3de6a5"/>
            </linearGradient>
          </defs>
          <rect x="20" y="20" width="180" height="180" rx="28" fill="url(#g1)" opacity="0.25"/>
          <rect x="40" y="40" width="140" height="140" rx="18" stroke="#7c9dff" stroke-width="2" opacity="0.8"/>
          <g transform="translate(65,70)">
            <rect width="90" height="70" rx="12" fill="#0b1020"/>
            <rect x="10" y="18" width="70" height="10" rx="5" fill="#7c9dff"/>
            <rect x="10" y="38" width="50" height="10" rx="5" fill="#09c372"/>
          </g>
        </svg>
      </div>
    </section>

    <a id="products"></a>
    <h2 style="margin-top:26px">Popular products</h2>
    <div id="grid" class="grid" aria-live="polite">
      <!-- EDIT: Duplicate a card to add more items -->
      <article class="card" data-name="paracetamol pain relief">
        <img alt="Paracetamol" src="https://images.unsplash.com/photo-1582719478250-c89cae4dc85b?q=80&w=1200&auto=format&fit=crop" />
        <div class="body">
          <div class="pill">OTC</div>
          <h3>Paracetamol 500mg (16 tablets)</h3>
          <div class="muted">Fast pain & fever relief</div>
          <p class="price">£2.50</p>
          <a class="btn" href="https://wa.me/XXXXXXXXXXX?text=I%20want%20Paracetamol%20500mg%20(16%20tabs)" target="_blank" rel="noopener">Order</a>
        </div>
      </article>

      <article class="card" data-name="vitamin c immune" >
        <img alt="Vitamin C" src="https://images.unsplash.com/photo-1609902726285-005ec602c888?q=80&w=1200&auto=format&fit=crop" />
        <div class="body">
          <div class="pill">Vitamins</div>
          <h3>Vitamin C 1000mg (30 caps)</h3>
          <div class="muted">Immune support</div>
          <p class="price">£4.00</p>
          <a class="btn" href="https://wa.me/XXXXXXXXXXX?text=I%20want%20Vitamin%20C%201000mg%20(30)" target="_blank" rel="noopener">Order</a>
        </div>
      </article>

      <article class="card" data-name="cough syrup" >
        <img alt="Cough Syrup" src="https://images.unsplash.com/photo-1582719478185-2f71aeb85c83?q=80&w=1200&auto=format&fit=crop" />
        <div class="body">
          <div class="pill">Cold & Flu</div>
          <h3>Cough Syrup 150ml</h3>
          <div class="muted">Soothes dry cough</div>
          <p class="price">£5.50</p>
          <a class="btn" href="https://wa.me/XXXXXXXXXXX?text=I%20want%20Cough%20Syrup%20150ml" target="_blank" rel="noopener">Order</a>
        </div>
      </article>

      <article class="card" data-name="hand sanitizer" >
        <img alt="Hand Sanitizer" src="https://images.unsplash.com/photo-1583947581924-860bda6a26c5?q=80&w=1200&auto=format&fit=crop" />
        <div class="body">
          <div class="pill">Hygiene</div>
          <h3>Hand Sanitizer 250ml</h3>
          <div class="muted">70% alcohol</div>
          <p class="price">£3.00</p>
          <a class="btn" href="https://wa.me/XXXXXXXXXXX?text=I%20want%20Hand%20Sanitizer%20250ml" target="_blank" rel="noopener">Order</a>
        </div>
      </article>

      <article class="card" data-name="blood pressure monitor" >
        <img alt="Blood Pressure Monitor" src="https://images.unsplash.com/photo-1611171711856-6a2696f54301?q=80&w=1200&auto=format&fit=crop" />
        <div class="body">
          <div class="pill">Devices</div>
          <h3>Blood Pressure Monitor</h3>
          <div class="muted">Upper‑arm digital</div>
          <p class="price">£26.00</p>
          <a class="btn" href="https://wa.me/XXXXXXXXXXX?text=I%20want%20Blood%20Pressure%20Monitor" target="_blank" rel="noopener">Order</a>
        </div>
      </article>

      <article class="card" data-name="baby diapers" >
        <img alt="Baby Diapers" src="https://images.unsplash.com/photo-1612100452540-39fcf9cba2f0?q=80&w=1200&auto=format&fit=crop" />
        <div class="body">
          <div class="pill">Baby</div>
          <h3>Baby Diapers (M, 34 pack)</h3>
          <div class="muted">Soft & dry</div>
          <p class="price">£7.99</p>
          <a class="btn" href="https://wa.me/XXXXXXXXXXX?text=I%20want%20Baby%20Diapers%20M%2034" target="_blank" rel="noopener">Order</a>
        </div>
      </article>
    </div>

    <section class="panel" style="margin-top:26px">
      <h2>Contact</h2>
      <!-- EDIT: Update address, hours, phone & email -->
      <p><strong>Address:</strong> 12 High Street, Your Town</p>
      <p><strong>Hours:</strong> Mon–Sat 9:00–18:00</p>
      <p><strong>Phone:</strong> <a href="tel:+441234567890">+44 1234 567890</a> &nbsp;|&nbsp; <strong>Email:</strong> <a href="mailto:orders@example.com">orders@example.com</a></p>
      <p class="notice">Medical disclaimer: Always follow label directions or consult a pharmacist/doctor.</p>
    </section>

    <footer class="footer">© <span id="year"></span> <span id="storeNameFoot">Madina Pharmacy</span> • Built with a single HTML file — no installs.</footer>
  </div>

  <script>
    // simple search/filter
    function filterProducts(){
      const q = document.getElementById('search').value.trim().toLowerCase();
      const cards = Array.from(document.querySelectorAll('.card'));
      cards.forEach(c=>{
        const match = c.dataset.name.includes(q);
        c.style.display = !q || match ? '' : 'none';
      });
    }
    document.getElementById('search').addEventListener('input', filterProducts);

    // set year
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>

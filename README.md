<!doctype html>
<html lang="bn">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Free Fire Likes — 1000 Likes in 1 Day</title>
  <style>
    :root{--accent:#ff5a5f;--bg:#0f1724;--card:#0b1220;--muted:#9aa4b2}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,system-ui,Arial;background:linear-gradient(180deg,#071022 0%, #07182a 100%);color:#e6eef6}
    .container{max-width:920px;margin:36px auto;padding:20px}
    header{display:flex;align-items:center;gap:16px}
    .logo{width:64px;height:64px;background:var(--accent);border-radius:12px;display:flex;align-items:center;justify-content:center;font-weight:700;color:#fff}
    h1{margin:0;font-size:20px}
    p.lead{color:var(--muted);margin-top:6px}
    .grid{display:grid;grid-template-columns:1fr 360px;gap:18px;margin-top:20px}
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:18px;border-radius:12px;box-shadow:0 6px 24px rgba(2,6,23,0.6)}
    .service-title{display:flex;justify-content:space-between;align-items:center}
    .price{font-weight:800;color:var(--accent);font-size:18px}
    ul.features{margin:12px 0 0 16px;color:var(--muted)}
    form label{display:block;margin-top:12px;font-size:13px;color:var(--muted)}
    input[type=text], input[type=tel], select{width:100%;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit}
    .btn{display:inline-block;margin-top:14px;padding:10px 14px;border-radius:10px;background:var(--accent);color:#fff;font-weight:700;border:none;cursor:pointer}
    .muted{color:var(--muted);font-size:13px}
    .notice{background:#072431;padding:10px;border-radius:8px;margin-top:12px;color:var(--muted)}
    .summary{background:rgba(255,255,255,0.02);padding:12px;border-radius:8px;margin-top:12px}
    footer{margin-top:18px;color:var(--muted);font-size:13px}
    @media(max-width:880px){.grid{grid-template-columns:1fr;}}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="logo">FF</div>
      <div>
        <h1>Free Fire Likes — দ্রুত (1000 Likes / 1 দিন)</h1>
        <p class="lead">দ্রুত সেবা: 1,000 লাইক — 1 দিনের মধ্যে। দাম: 500 টাকা। নিচে অর্ডার দিন।</p>
      </div>
    </header>

    <div class="grid">
      <div class="card">
        <div class="service-title">
          <div>
            <strong>প্যাকেজ:</strong> 1000 Likes
            <div class="muted">ডেলিভারি টাইম: 1 দিন (সাধারণত দ্রুত)</div>
          </div>
          <div class="price">৳ 500</div>
        </div>

        <ul class="features">
          <li>সীমিত সময়ের দ্রুত ডেলিভারি</li>
          <li>নিরাপদ ও সুরক্ষিত সেবা</li>
          <li>বিকাশ পেমেন্ট সমর্থিত</li>
        </ul>

        <div class="notice">
          <strong>পেমেন্ট তথ্য (বিকাশ):</strong>
          <div>নাম: Seller / Service</div>
          <div>মোবাইল নং: <strong>01936735593</strong></div>
          <div class="muted">পেমেন্ট করে নিচের ফর্মে ট্রানজেকশন আইডি দিন।</div>
        </div>

        <h3 style="margin-top:14px">অর্ডার সাবমিট করুন</h3>
        <form id="orderForm" onsubmit="return submitOrder(event)">
          <label>আপনার ইউজারনেম (Free Fire)</label>
          <input type="text" id="username" placeholder="আপনার গেম/ইউজারনেম লিখুন" required />

          <label>প্রোফাইল লিংক বা আইডি</label>
          <input type="text" id="profile" placeholder="প্রোফাইল লিংক বা আইডি দিন" required />

          <label>প্যাকেজ</label>
          <select id="package">
            <option value="1000" data-price="500">1000 Likes — ৳500</option>
            <option value="500" data-price="300">500 Likes — ৳300</option>
            <option value="2000" data-price="900">2000 Likes — ৳900</option>
          </select>

          <label>পেমেন্ট মোড</label>
          <select id="paymethod">
            <option value="bikash">বিকাশ</option>
            <option value="cash">নগদ/বিকাশ ফোন কলে</option>
          </select>

          <label>ট্রানজেকশন আইডি (যদি পেমেন্ট হয়ে থাকে)</label>
          <input type="text" id="txn" placeholder="TXN ID দিন (বিকাশ ট্রান্সঅ্যাকশন)" />

          <button class="btn" type="submit">অর্ডার করুন — ৳<span id="priceLabel">500</span></button>

          <div class="summary" id="orderSummary" style="display:none">
            <strong>অর্ডার সামারি</strong>
            <div id="summaryContent"></div>
          </div>
        </form>

        <div class="muted" style="margin-top:12px">নোট: অর্ডার সাবমিশনের পরে আপনার দেয়া নম্বরে বা ইউজারনেমে কনফার্মেশন জানা যাবে।</div>
      </div>

      <aside class="card">
        <h3>কিভাবে পেমেন্ট করবেন</h3>
        <ol class="muted">
          <li>বিকাশ অ্যাপ খুলুন</li>
          <li>Send Money -> নম্বর দিন: <strong>01936735593</strong></li>
          <li>পেমেন্ট সম্পন্ন করে TXN আইডি কপি করুন</li>
          <li>এখানে ফর্মে TXN আইডি দিন ও সাবমিট করুন</li>
        </ol>

        <div style="margin-top:14px">
          <h4>গ্রাহক সহযোগীতা</h4>
          <div class="muted">মোবাইল: <strong>01936735593</strong></div>
          <div class="muted">ইমেইল: info@example.com</div>
        </div>

        <div style="margin-top:14px">
          <h4>শর্তাবলী</h4>
          <div class="muted">সার্ভিসটি গেম/প্ল্যাটফর্মের নিয়ম বদলাতে পারে। অর্ডার দেওয়ার আগে সাবধান থাকুন।</div>
        </div>
      </aside>
    </div>

    <footer>
      <div class="muted">© 2025 Free Fire Likes Service — দ্রুত লাইক ডেলিভারি</div>
    </footer>
  </div>

  <script>
    const packageEl = document.getElementById('package');
    const priceLabel = document.getElementById('priceLabel');
    packageEl.addEventListener('change', ()=>{
      const price = packageEl.options[packageEl.selectedIndex].dataset.price;
      priceLabel.textContent = price;
    });

    function submitOrder(e){
      e.preventDefault();
      const data = {
        username: document.getElementById('username').value.trim(),
        profile: document.getElementById('profile').value.trim(),
        pack: packageEl.value,
        price: packageEl.options[packageEl.selectedIndex].dataset.price,
        paymethod: document.getElementById('paymethod').value,
        txn: document.getElementById('txn').value.trim()
      };

      // This is a static page demo — in real use you should send this data to your server.
      const summary = `
        ইউজারনেম: ${data.username}
        \nপ্রোফাইল: ${data.profile}
        \nপ্যাকেজ: ${data.pack} Likes
        \nদাম: ৳${data.price}
        \nপেমেন্ট: ${data.paymethod}
        \nTXN ID: ${data.txn || 'N/A'}
      `;

      document.getElementById('summaryContent').innerText = summary;
      document.getElementById('orderSummary').style.display = 'block';
      alert('আপনার অর্ডার সাবমিট করা হয়েছে (ডেমো)। বাস্তব সাইটে সার্ভার সংযোগ লাগবে।');
      return false;
    }
  </script>
</body>
</html>

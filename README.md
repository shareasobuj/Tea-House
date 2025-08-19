Tea-House

<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>চা-ঘর | Tea Shop - 10 Page App (Signup → Login → Dashboard → View Site)</title>
  <style>
    :root{
      --bg:#0f172a;           /* slate-900 */
      --card:#111827ee;       /* gray-900 */
      --muted:#94a3b8;        /* slate-400 */
      --text:#e5e7eb;         /* gray-200 */
      --brand:#22c55e;        /* green-500 */
      --brand-2:#f59e0b;      /* amber-500 */
      --danger:#ef4444;       /* red-500 */
      --ok:#10b981;           /* emerald-500 */
      --ring:#22c55e55;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0; font-family:Inter,Segoe UI,system-ui,-apple-system,Roboto,Helvetica,Arial,"Noto Sans",sans-serif;
      background: radial-gradient(1200px 600px at 10% -10%, orchid 10%, transparent),
                  radial-gradient(1000px 500px at 100% 0%, orchid 20%, transparent), var(--bg);
      color:var(--text);
    }
    a{color:inherit;text-decoration:none}
    .container{max-width:1100px;margin:0 auto;padding:24px}
    .grid{display:grid;gap:16px}
    .center{display:grid;place-items:center;min-height:100dvh;padding:24px}
    .card{background:linear-gradient(180deg, orchid, green), var(--card); border:1px solid #1f2937; padding:24px; border-radius:18px; box-shadow:0 10px 30px #00000040}
    .title{font-size:28px;letter-spacing:.3px;margin:0 0 8px}
    .muted{color:var(--muted);font-size:14px}
    .row{display:flex;gap:12px;align-items:center;flex-wrap:wrap}
    .btn{padding:12px 16px;border-radius:12px;border:1px solid #1f2937;background:#0b1324;color:var(--text);cursor:pointer;transition:.2s ease; font-weight:600}
    .btn:hover{transform:translateY(-1px); box-shadow:0 8px 24px #00000040}
    .btn.brand{background:linear-gradient(135deg, #1fb56d, #22c55e); border-color:#1fb56d}
    .btn.warn{background:linear-gradient(135deg, #f59e0b, #f59e0b); border-color:#f59e0b}
    .btn.danger{background:linear-gradient(135deg, #ef4444, #dc2626); border-color:#ef4444}
    .btn.ghost{background:transparent;border-color:#263043}
    input,select,textarea{
      width:100%; padding:12px 14px; border-radius:12px; border:1px solid #1f2937; background:#0b1324; color:var(--text);
      outline:none; transition:border .15s, box-shadow .15s; font-size:14px
    }
    input:focus,select:focus,textarea:focus{border-color:var(--brand); box-shadow:0 0 0 4px var(--ring)}
    label{font-size:14px; color:#cbd5e1}
    .two{grid-template-columns:1fr 1fr}
    .three{grid-template-columns:repeat(3,1fr)}
    .four{grid-template-columns:repeat(4,1fr)}
    @media(max-width:900px){.three{grid-template-columns:1fr 1fr}.four{grid-template-columns:1fr 1fr}}
    @media(max-width:640px){.two,.three,.four{grid-template-columns:1fr}}

    /* Topbar for ViewSite */
    .topbar{position:sticky;top:0;background:#0b1324cc;backdrop-filter:blur(8px); border-bottom:1px solid #1f2937; z-index:50}
    .topbar .inner{display:flex;align-items:center;justify-content:space-between;gap:14px;padding:14px 24px}
    .brand{display:flex;align-items:center;gap:10px;font-weight:800}
    .brand .logo{width:34px;height:34px;border-radius:10px;display:grid;place-items:center;background:radial-gradient(circle at 30% 30%, #f59e0b, #22c55e)}

    /* Sidebar for Dashboard */
    .layout{display:grid;grid-template-columns:260px 1fr; min-height:100dvh}
    .sidebar{position:sticky; top:0; height:100dvh; padding:18px; border-right:1px solid #1f2937; background:#0b1324}
    .navbtn{display:flex;gap:10px;align-items:center;padding:12px;border-radius:12px;border:1px solid #1f2937;cursor:pointer}
    .navbtn:hover{border-color:#334155;background:#0f172a}
    .tag{font-size:12px;color:#94a3b8;background:#0b1324;border:1px solid #1f2937;padding:4px 8px;border-radius:999px}
    .badge{font-size:12px;color:#052e16;background:#86efac;padding:2px 8px;border-radius:999px}

    .hidden{display:none!important}
    .right{margin-left:auto}
    .pill{padding:6px 10px;border:1px solid #1f2937;border-radius:999px}
    .card-list{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:16px}
    .product{border:1px solid #1f2937;border-radius:16px;overflow:hidden;background:#0b1324}
    .product .img{aspect-ratio:16/11;background:linear-gradient(135deg,#0ea5e9,#22c55e);display:grid;place-items:center;font-weight:800;font-size:22px}
    .product .body{padding:14px}
    .price{font-weight:800}
    .table{width:100%;border-collapse:collapse}
    .table th,.table td{border-bottom:1px solid #1f2937;padding:10px;text-align:left;font-size:14px}
    .table th{color:#cbd5e1}
    .kpi{display:grid;grid-template-columns:repeat(4,1fr);gap:16px}
    .kpi .k{border:1px solid #1f2937;border-radius:16px;padding:18px;background:#0b1324}
    .k .big{font-size:28px;font-weight:900}
    .footer{padding:30px 0;color:#94a3b8;border-top:1px solid #1f2937;margin-top:40px}
  </style>
</head>
<body>
  <!-- App uses section-based routing. Each section is a "page". -->

  <!-- 1) SIGNUP PAGE -->
  <section id="page-signup" class="center">
    <div class="card" style="max-width:520px;width:100%">
      <h1 class="title">একাউন্ট তৈরি করুন</h1>
      <p class="muted">প্রথমে সাইনআপ করুন, এরপর লগইন করুন।</p>
      <form id="signupForm" class="grid" style="gap:12px;margin-top:12px">
        <div class="grid two">
          <div>
            <label>পুরো নাম</label>
            <input required id="su_name" placeholder="যেমন: মো. আকাশ" />
          </div>
          <div>
            <label>মোবাইল</label>
            <input required id="su_phone" placeholder="01XXXXXXXXX" pattern="01[0-9]{9}" />
          </div>
        </div>
        <div>
          <label>ইমেইল</label>
          <input required id="su_email" type="email" placeholder="you@example.com" />
        </div>
        <div class="grid two">
          <div>
            <label>পাসওয়ার্ড</label>
            <input required id="su_pass" type="password" minlength="4" placeholder="কমপক্ষে ৪ অক্ষর" />
          </div>
          <div>
            <label>পাসওয়ার্ড নিশ্চিত</label>
            <input required id="su_pass2" type="password" minlength="4" placeholder="আবার লিখুন" />
          </div>
        </div>
        <div class="row" style="justify-content:space-between">
          <button class="btn brand" type="submit">সাইনআপ</button>
          <button class="btn ghost" id="toLoginFromSignup" type="button">আগেই একাউন্ট আছে? লগইন</button>
        </div>
      </form>
    </div>
  </section>

  <!-- 2) LOGIN PAGE -->
  <section id="page-login" class="center hidden">
    <div class="card" style="max-width:420px;width:100%">
      <h1 class="title">লগইন করুন</h1>
      <p class="muted">আপনার ইমেইল ও পাসওয়ার্ড দিন</p>
      <form id="loginForm" class="grid" style="gap:12px;margin-top:12px">
        <div>
          <label>ইমেইল</label>
          <input required id="li_email" type="email" placeholder="you@example.com" />
        </div>
        <div>
          <label>পাসওয়ার্ড</label>
          <input required id="li_pass" type="password" minlength="4" />
        </div>
        <div class="row" style="justify-content:space-between">
          <button class="btn brand" type="submit">লগইন</button>
          <button class="btn ghost" id="toSignupFromLogin" type="button">নতুন? সাইনআপ</button>
        </div>
      </form>
    </div>
  </section>

  <!-- 3) DASHBOARD (Protected) -->
  <section id="page-dashboard" class="layout hidden">
    <aside class="sidebar">
      <div class="brand" style="margin-bottom:12px">
        <div class="logo">🍵</div>
        <div>
          <div>চা-ঘর</div>
          <small class="muted">অ্যাডমিন ড্যাশবোর্ড</small>
        </div>
      </div>
      <div class="grid" style="gap:8px">
        <div class="navbtn" data-goto="page-dashboard">🏠 ড্যাশবোর্ড</div>
        <div class="navbtn" data-goto="page-products">🛍️ প্রোডাক্ট</div>
        <div class="navbtn" data-goto="page-orders">📦 অর্ডার</div>
        <div class="navbtn" data-goto="page-customers">👥 কাস্টমার</div>
        <div class="navbtn" data-goto="page-analytics">📈 অ্যানালিটিক্স</div>
        <div class="navbtn" data-goto="page-settings">⚙️ সেটিংস</div>
        <div class="navbtn" data-goto="page-viewsite">🌐 ভিউ সাইট</div>
        <div class="navbtn danger" id="btnLogout">🚪 লগআউট</div>
      </div>
      <div style="margin-top:auto">
        <div class="muted" style="font-size:12px">LocalStorage সক্রিয়</div>
      </div>
    </aside>
    <main class="container">
      <h1 class="title">স্বাগতম, <span id="dashUser">User</span> 👋</h1>
      <p class="muted">এটি আপনার ব্যাক-অফিস। প্রোডাক্ট ম্যানেজ করুন, অর্ডার দেখুন, সাইট আপডেট দিন।</p>

      <div class="kpi" style="margin-top:18px">
        <div class="k"><div class="muted">মোট প্রোডাক্ট</div><div class="big" id="kpiProducts">0</div></div>
        <div class="k"><div class="muted">মোট অর্ডার</div><div class="big" id="kpiOrders">0</div></div>
        <div class="k"><div class="muted">আজকের বিক্রি</div><div class="big" id="kpiToday">৳0</div></div>
        <div class="k"><div class="muted">মোট কাস্টমার</div><div class="big" id="kpiCustomers">0</div></div>
      </div>

      <div class="grid two" style="margin-top:18px">
        <div class="card">
          <div class="row" style="justify-content:space-between">
            <h3 style="margin:0">দ্রুত প্রোডাক্ট যোগ করুন</h3>
            <span class="tag">Admin</span>
          </div>
          <form id="quickProductForm" class="grid two" style="gap:12px;margin-top:12px">
            <input required id="qp_name" placeholder="যেমন: মসলা চা" />
            <input required id="qp_price" type="number" min="0" placeholder="দাম (৳)" />
            <input id="qp_img" placeholder="ইমেজ টেক্সট (ঐচ্ছিক)" />
            <select id="qp_cat">
              <option>দুধ চা</option>
              <option>লেমন টি</option>
              <option>সবুজ চা</option>
              <option>মসলা চা</option>
              <option>আইসড টি</option>
            </select>
            <button class="btn brand" type="submit">➕ যোগ করুন</button>
            <button class="btn ghost" type="button" id="btnSeedProducts">ডেমো সিড</button>
          </form>
        </div>
        <div class="card">
          <div class="row" style="justify-content:space-between">
            <h3 style="margin:0">সাম্প্রতিক অর্ডার</h3>
            <span class="badge" id="recentOrderCount">0</span>
          </div>
          <div style="max-height:220px;overflow:auto;margin-top:8px">
            <table class="table" id="recentOrdersTable">
              <thead><tr><th>#</th><th>কাস্টমার</th><th>মোট</th><th>স্ট্যাটাস</th></tr></thead>
              <tbody></tbody>
            </table>
          </div>
        </div>
      </div>

      <div class="card" style="margin-top:16px">
        <div class="row" style="justify-content:space-between">
          <h3 style="margin:0">প্রোডাক্ট লিস্ট</h3>
          <div class="row">
            <input id="productSearch" placeholder="প্রোডাক্ট সার্চ..." />
            <button class="btn ghost" id="clearProducts">সকল মুছুন</button>
          </div>
        </div>
        <div class="card-list" id="productList" style="margin-top:12px"></div>
      </div>
    </main>
  </section>

  <!-- 4) VIEW SITE (Public Face) -->
  <section id="page-viewsite" class="hidden">
    <header class="topbar">
      <div class="inner">
        <div class="brand"><div class="logo">🍵</div><div>চা-ঘর</div></div>
        <nav class="row">
          <a class="pill" data-goto="page-viewsite">হোম</a>
          <a class="pill" data-goto="page-menu">মেনু</a>
          <a class="pill" data-goto="page-cart">কার্ট</a>
          <a class="pill" data-goto="page-orders">অর্ডার</a>
          <a class="pill" data-goto="page-profile">প্রোফাইল</a>
          <a class="pill" data-goto="page-about">আমাদের সম্পর্কে</a>
          <a class="pill" data-goto="page-contact">যোগাযোগ</a>
          <button class="btn warn" data-goto="page-dashboard">ড্যাশবোর্ড</button>
        </nav>
      </div>
    </header>
    <div class="container">
      <div class="card" style="background:linear-gradient(135deg,#22c55e22,#f59e0b22)">
        <h1 class="title">স্বাগতম চা-ঘর 🍵</h1>
        <p class="muted">তাজা পাতা, খাঁটি স্বাদ — প্রতিদিনের কাপে আনন্দ।</p>
        <div class="row" style="margin-top:8px">
          <button class="btn brand" data-goto="page-menu">এখনই অর্ডার করুন</button>
          <button class="btn ghost" data-goto="page-about">আরও জানুন</button>
        </div>
      </div>

      <h3 style="margin:24px 0 8px">বেস্ট সেলার</h3>
      <div class="card-list" id="bestSeller"></div>

      <div class="footer">
        © <span id="year"></span> চা-ঘর • LocalStorage Powered • <a href="#" data-goto="page-dashboard">Admin</a>
      </div>
    </div>
  </section>

  <!-- 5) MENU PAGE -->
  <section id="page-menu" class="hidden">
    <div class="topbar"><div class="inner">
      <div class="brand"><div class="logo">🍵</div><div>চা-ঘর</div></div>
      <div class="row">
        <input id="menuSearch" placeholder="চা খুঁজুন..." />
        <button class="btn ghost" data-goto="page-cart">কার্ট দেখুন</button>
      </div>
    </div></div>
    <div class="container">
      <h2 class="title" style="font-size:22px">আমাদের মেনু</h2>
      <div class="card-list" id="menuList"></div>
    </div>
  </section>

  <!-- 6) CART PAGE -->
  <section id="page-cart" class="hidden">
    <div class="topbar"><div class="inner">
      <div class="brand"><div class="logo">🧺</div><div>কার্ট</div></div>
      <div class="row">
        <button class="btn ghost" data-goto="page-menu">মেনুতে ফিরে যান</button>
      </div>
    </div></div>
    <div class="container">
      <div class="card">
        <h3 style="margin:0 0 8px">আপনার কার্ট</h3>
        <table class="table" id="cartTable">
          <thead><tr><th>প্রড.</th><th>দাম</th><th>পরিমাণ</th><th>মোট</th><th>—</th></tr></thead>
          <tbody></tbody>
        </table>
        <div class="row" style="justify-content:space-between;margin-top:12px">
          <div class="muted">সাবটোটাল: <b id="cartSubtotal">৳0</b></div>
          <div class="row">
            <button class="btn ghost" id="clearCart">কার্ট খালি</button>
            <button class="btn brand" id="checkoutBtn">চেকআউট</button>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- 7) ORDERS PAGE -->
  <section id="page-orders" class="hidden">
    <div class="topbar"><div class="inner">
      <div class="brand"><div class="logo">📦</div><div>অর্ডার</div></div>
      <div class="row">
        <button class="btn ghost" data-goto="page-viewsite">হোম</button>
      </div>
    </div></div>
    <div class="container">
      <div class="card">
        <h3 style="margin:0 0 8px">আপনার অর্ডারসমূহ</h3>
        <table class="table" id="ordersTable">
          <thead><tr><th>#</th><th>মোট</th><th>স্ট্যাটাস</th><th>তারিখ</th></tr></thead>
          <tbody></tbody>
        </table>
      </div>
    </div>
  </section>

  <!-- 8) PROFILE PAGE -->
  <section id="page-profile" class="hidden">
    <div class="topbar"><div class="inner">
      <div class="brand"><div class="logo">👤</div><div>প্রোফাইল</div></div>
      <div class="row">
        <button class="btn ghost" data-goto="page-viewsite">হোম</button>
        <button class="btn danger" id="logoutFromProfile">লগআউট</button>
      </div>
    </div></div>
    <div class="container">
      <div class="grid two">
        <div class="card">
          <h3 style="margin:0 0 8px">প্রোফাইল তথ্য</h3>
          <form id="profileForm" class="grid two" style="gap:12px">
            <input id="pf_name" placeholder="নাম" />
            <input id="pf_phone" placeholder="মোবাইল" />
            <input id="pf_email" type="email" placeholder="ইমেইল" />
            <input id="pf_addr" placeholder="ঠিকানা" />
            <button class="btn brand" type="submit">সংরক্ষণ</button>
          </form>
        </div>
        <div class="card">
          <h3 style="margin:0 0 8px">পাসওয়ার্ড পরিবর্তন</h3>
          <form id="passForm" class="grid two" style="gap:12px">
            <input id="old_pass" type="password" placeholder="পুরনো পাসওয়ার্ড" />
            <input id="new_pass" type="password" placeholder="নতুন পাসওয়ার্ড" />
            <button class="btn warn" type="submit">আপডেট</button>
          </form>
        </div>
      </div>
    </div>
  </section>

  <!-- 9) ABOUT PAGE -->
  <section id="page-about" class="hidden">
    <div class="topbar"><div class="inner">
      <div class="brand"><div class="logo">ℹ️</div><div>আমাদের সম্পর্কে</div></div>
      <button class="btn ghost" data-goto="page-viewsite">হোম</button>
    </div></div>
    <div class="container">
      <div class="card">
        <h3 style="margin:0 0 8px">চা-ঘর গল্প</h3>
        <p class="muted">আমরা বিশ্বাস করি প্রতিটি কাপে আছে স্মৃতির সুবাস। স্থানীয় খামারের তাজা পাতা দিয়ে আমরা বানাই খাঁটি চা।</p>
      </div>
      <div class="grid three" style="margin-top:12px">
        <div class="card"><h4>সেরা পাতা</h4><p class="muted">হ্যান্ডপিকড টি লিভস, কোনো কৃত্রিম রঙ ছাড়াই।</p></div>
        <div class="card"><h4>স্বচ্ছতা</h4><p class="muted">দাম ও উপকরণ খোলামেলা ভাবে প্রদর্শন।</p></div>
        <div class="card"><h4>দ্রুত ডেলিভারি</h4><p class="muted">শহরের ভেতরে ৩০-৪৫ মিনিট।</p></div>
      </div>
    </div>
  </section>

  <!-- 10) CONTACT PAGE -->
  <section id="page-contact" class="hidden">
    <div class="topbar"><div class="inner">
      <div class="brand"><div class="logo">✉️</div><div>যোগাযোগ</div></div>
      <button class="btn ghost" data-goto="page-viewsite">হোম</button>
    </div></div>
    <div class="container">
      <div class="card">
        <h3 style="margin:0 0 8px">মেসেজ পাঠান</h3>
        <form id="contactForm" class="grid two" style="gap:12px">
          <input id="ct_name" placeholder="আপনার নাম" required />
          <input id="ct_phone" placeholder="মোবাইল" required />
          <input id="ct_email" type="email" placeholder="ইমেইল (ঐচ্ছিক)" />
          <input id="ct_subject" placeholder="বিষয়" required />
          <textarea id="ct_msg" placeholder="মেসেজ" rows="4" required></textarea>
          <button class="btn brand" type="submit">পাঠান</button>
        </form>
      </div>
    </div>
  </section>

  <!-- MANAGEMENT SUBPAGES (within dashboard) -->
  <section id="page-products" class="layout hidden">
    <aside class="sidebar"><div class="grid" style="gap:8px">
      <div class="navbtn" data-goto="page-dashboard">⬅️ ড্যাশবোর্ডে ফিরে যান</div>
    </div></aside>
    <main class="container">
      <div class="row" style="justify-content:space-between">
        <h2 class="title" style="font-size:22px">প্রোডাক্ট ম্যানেজমেন্ট</h2>
        <button class="btn brand" id="exportProducts">প্রোডাক্ট এক্সপোর্ট (JSON)</button>
      </div>
      <form id="productForm" class="grid two" style="gap:12px">
        <input id="pd_name" placeholder="নাম" required />
        <input id="pd_price" type="number" placeholder="দাম" required />
        <input id="pd_img" placeholder="ইমেজ টেক্সট" />
        <select id="pd_cat">
          <option>দুধ চা</option>
          <option>লেমন টি</option>
          <option>সবুজ চা</option>
          <option>মসলা চা</option>
          <option>আইসড টি</option>
        </select>
        <button class="btn brand" type="submit">সেভ</button>
      </form>
      <div class="card-list" id="productManageList" style="margin-top:12px"></div>
    </main>
  </section>

  <section id="page-customers" class="layout hidden">
    <aside class="sidebar"><div class="navbtn" data-goto="page-dashboard">⬅️ ফিরে যান</div></aside>
    <main class="container">
      <h2 class="title" style="font-size:22px">কাস্টমার</h2>
      <table class="table" id="customersTable"><thead><tr><th>#</th><th>নাম</th><th>মোবাইল</th><th>ইমেইল</th></tr></thead><tbody></tbody></table>
    </main>
  </section>

  <section id="page-analytics" class="layout hidden">
    <aside class="sidebar"><div class="navbtn" data-goto="page-dashboard">⬅️ ফিরে যান</div></aside>
    <main class="container">
      <h2 class="title" style="font-size:22px">অ্যানালিটিক্স</h2>
      <div class="kpi" style="margin-top:8px">
        <div class="k"><div class="muted">সর্বোচ্চ বিক্রিত</div><div class="big" id="bestItemTitle">—</div></div>
        <div class="k"><div class="muted">মোট আয়</div><div class="big" id="totalRevenue">৳0</div></div>
        <div class="k"><div class="muted">গড় অর্ডার</div><div class="big" id="avgOrder">৳0</div></div>
        <div class="k"><div class="muted">মোট আইটেম</div><div class="big" id="totalItems">0</div></div>
      </div>
    </main>
  </section>

  <section id="page-settings" class="layout hidden">
    <aside class="sidebar"><div class="navbtn" data-goto="page-dashboard">⬅️ ফিরে যান</div></aside>
    <main class="container">
      <h2 class="title" style="font-size:22px">সাইট সেটিংস</h2>
      <form id="settingsForm" class="grid two" style="gap:12px">
        <input id="st_name" placeholder="শপের নাম" />
        <input id="st_tagline" placeholder="ট্যাগলাইন" />
        <input id="st_delivery" placeholder="ডেলিভারি সময় (মিনিট)" />
        <button class="btn brand" type="submit">সেভ</button>
      </form>
    </main>
  </section>

  <script>
    /********************** UTIL & STORAGE **************************/
    const S = {
      users: 'ts_users',
      session: 'ts_session',
      products: 'ts_products',
      orders: 'ts_orders',
      settings: 'ts_settings',
      messages: 'ts_msgs'
    }
    const qs = sel => document.querySelector(sel);
    const qsa = sel => Array.from(document.querySelectorAll(sel));
    const read = (k, d=[]) => JSON.parse(localStorage.getItem(k) || JSON.stringify(d));
    const write = (k, v) => localStorage.setItem(k, JSON.stringify(v));
    const now = () => new Date().toISOString();

    function toast(msg){
      const t = document.createElement('div');
      t.textContent = msg; t.style.position='fixed'; t.style.bottom='20px'; t.style.right='20px'; t.style.background='#111827'; t.style.border='1px solid #1f2937'; t.style.padding='10px 14px'; t.style.borderRadius='12px'; t.style.zIndex='9999';
      document.body.appendChild(t); setTimeout(()=>t.remove(), 2200);
    }

    /********************** ROUTER **************************/
    const pages = [
      'page-signup','page-login','page-dashboard','page-viewsite','page-menu','page-cart','page-orders','page-profile','page-about','page-contact',
      'page-products','page-customers','page-analytics','page-settings'
    ];
    function showPage(id){
      pages.forEach(p=>qs('#'+p)?.classList.add('hidden'));
      qs('#'+id)?.classList.remove('hidden');
      history.replaceState({}, '', '#'+id);
    }
    // nav links
    document.addEventListener('click', (e)=>{
      const el = e.target.closest('[data-goto]');
      if(!el) return; e.preventDefault();
      const id = el.getAttribute('data-goto');
      if(['page-dashboard','page-products','page-customers','page-analytics','page-settings'].includes(id)){
        if(!read(S.session,null)) { toast('দয়া করে লগইন করুন'); showPage('page-login'); return; }
      }
      showPage(id);
      if(id==='page-viewsite') refreshViewSite();
      if(id==='page-menu') renderMenu();
      if(id==='page-cart') renderCart();
      if(id==='page-orders') renderOrders();
      if(id==='page-products') renderManageProducts();
      if(id==='page-dashboard') refreshDashboard();
      if(id==='page-customers') renderCustomers();
      if(id==='page-analytics') renderAnalytics();
    });

    /********************** AUTH **************************/
    qs('#toLoginFromSignup').onclick=()=>showPage('page-login');
    qs('#toSignupFromLogin').onclick=()=>showPage('page-signup');

    qs('#signupForm').addEventListener('submit', (e)=>{
      e.preventDefault();
      const name=qs('#su_name').value.trim();
      const phone=qs('#su_phone').value.trim();
      const email=qs('#su_email').value.trim().toLowerCase();
      const pass=qs('#su_pass').value; const pass2=qs('#su_pass2').value;
      if(pass!==pass2){ toast('পাসওয়ার্ড মিলছে না'); return; }
      const users = read(S.users,[]);
      if(users.find(u=>u.email===email)){ toast('এই ইমেইলে একাউন্ট আছে'); return; }
      const user = {id:crypto.randomUUID(), name, phone, email, pass, created:now()};
      users.push(user); write(S.users, users); write(S.session, {id:user.id});
      toast('সাইনআপ সফল'); showPage('page-dashboard'); initAfterLogin();
    });

    qs('#loginForm').addEventListener('submit', (e)=>{
      e.preventDefault();
      const email=qs('#li_email').value.trim().toLowerCase();
      const pass=qs('#li_pass').value;
      const users=read(S.users,[]);
      const user=users.find(u=>u.email===email && u.pass===pass);
      if(!user){ toast('ভুল তথ্য'); return; }
      write(S.session,{id:user.id}); toast('লগইন সফল'); showPage('page-dashboard'); initAfterLogin();
    });

    function initAfterLogin(){
      const user=currentUser();
      qs('#dashUser').textContent = user?.name || 'User';
      refreshDashboard();
    }

    function currentUser(){
      const ses=read(S.session,null); if(!ses) return null;
      return read(S.users,[]).find(u=>u.id===ses.id) || null;
    }

    function requireAuth(){
      if(!currentUser()) { showPage('page-login'); return false; }
      return true;
    }

    qsa('#btnLogout, #logoutFromProfile').forEach(b=>b.addEventListener('click',()=>{ localStorage.removeItem(S.session); toast('লগআউট সম্পন্ন'); showPage('page-login'); }));

    /********************** DATA: PRODUCTS, CART, ORDERS **************************/
    function seedProducts(){
      const base=[
        {name:'মসলা চা', price:40, img:'মসলা', cat:'মসলা চা'},
        {name:'দুধ চা', price:25, img:'দুধ', cat:'দুধ চা'},
        {name:'লেমন টি', price:30, img:'লেমন', cat:'লেমন টি'},
        {name:'সবুজ চা', price:35, img:'সবুজ', cat:'সবুজ চা'},
        {name:'আইসড টি', price:60, img:'আইস', cat:'আইসড টি'},
        {name:'আদা চা', price:40, img:'আদা', cat:'মসলা চা'},
        {name:'তুলসী চা', price:45, img:'তুলসী', cat:'সবুজ চা'},
        {name:'মালাই চা', price:55, img:'মালাই', cat:'দুধ চা'}
      ];
      write(S.products, base);
      toast('ডেমো প্রোডাক্ট যোগ হয়েছে');
      refreshDashboard(); renderMenu();
    }

    qs('#btnSeedProducts').addEventListener('click', seedProducts);

    function addProduct(p){
      const list=read(S.products,[]); list.push({...p, id:crypto.randomUUID()}); write(S.products,list);
      refreshDashboard(); renderManageProducts(); renderMenu();
    }

    function deleteProduct(id){
      const list=read(S.products,[]).filter(p=>p.id!==id); write(S.products,list);
      refreshDashboard(); renderManageProducts(); renderMenu();
    }

    function addToCart(pid){
      const user=currentUser(); if(!user){ toast('লগইন করুন'); showPage('page-login'); return; }
      const key='cart_'+user.id; const cart=read(key,[]);
      const p=read(S.products,[]).find(x=>x.id===pid);
      if(!p){ toast('পণ্য পাওয়া যায়নি'); return; }
      const ex=cart.find(c=>c.id===pid); if(ex) ex.qty+=1; else cart.push({id:pid, qty:1});
      write(key,cart); toast('কার্টে যোগ হয়েছে');
      renderCart();
    }

    function cartItems(){
      const user=currentUser(); if(!user) return [];
      const key='cart_'+user.id; return read(key,[]);
    }
    function setCart(items){ const user=currentUser(); if(!user) return; write('cart_'+user.id, items); }

    function placeOrder(){
      const user=currentUser(); if(!user){showPage('page-login');return}
      const items=cartItems(); if(!items.length){ toast('কার্ট খালি'); return; }
      const prods=read(S.products,[]);
      const total=items.reduce((s,it)=>{ const p=prods.find(x=>x.id===it.id); return s + (p?p.price*it.qty:0) },0);
      const order={id:crypto.randomUUID(), userId:user.id, total, status:'Pending', date:now(), items};
      const orders=read(S.orders,[]); orders.unshift(order); write(S.orders,orders);
      setCart([]); toast('অর্ডার সম্পন্ন');
      renderOrders(); refreshDashboard();
    }

    /********************** DASHBOARD RENDER **************************/
    function refreshDashboard(){
      if(!requireAuth()) return;
      const prods=read(S.products,[]); const orders=read(S.orders,[]);
      qs('#kpiProducts').textContent=prods.length;
      qs('#kpiOrders').textContent=orders.length;
      const today = new Date().toISOString().slice(0,10);
      const todaySum = orders.filter(o=>o.date.slice(0,10)===today).reduce((s,o)=>s+o.total,0);
      qs('#kpiToday').textContent='৳'+todaySum;
      const uniqueCustomers=new Set(orders.map(o=>o.userId));
      qs('#kpiCustomers').textContent=uniqueCustomers.size;

      // recent orders
      const tb=qs('#recentOrdersTable tbody'); tb.innerHTML='';
      orders.slice(0,5).forEach((o,i)=>{
        const tr=document.createElement('tr');
        tr.innerHTML=`<td>${i+1}</td><td>${(read(S.users,[]).find(u=>u.id===o.userId)||{}).name||'-'}</td><td>৳${o.total}</td><td>${o.status}</td>`;
        tb.appendChild(tr);
      });
      qs('#recentOrderCount').textContent=Math.min(5,orders.length);

      // product list preview
      renderProductCards('#productList', prods, true);
    }

    function renderProductCards(containerSel, list, allowAdd){
      const box=qs(containerSel); box.innerHTML='';
      list.forEach(p=>{
        const d=document.createElement('div'); d.className='product';
        d.innerHTML=`<div class="img">${p.img||'Tea'}</div>
          <div class="body">
            <div class="row" style="justify-content:space-between">
              <div><b>${p.name}</b><div class="muted" style="font-size:12px">${p.cat||''}</div></div>
              <div class="price">৳${p.price}</div>
            </div>
            <div class="row" style="margin-top:8px;justify-content:space-between">
              <button class="btn brand" ${allowAdd?`data-add="${p.id}"`:''}>${allowAdd?'কার্টে যোগ':'—'}</button>
              <button class="btn ghost" data-del="${p.id}">ডিলিট</button>
            </div>
          </div>`;
        box.appendChild(d);
      });
      box.addEventListener('click', (e)=>{
        const add=e.target.closest('[data-add]'); if(add){ addToCart(add.getAttribute('data-add')); }
        const del=e.target.closest('[data-del]'); if(del){ deleteProduct(del.getAttribute('data-del')); }
      });
    }

    // Quick product add form
    qs('#quickProductForm').addEventListener('submit',(e)=>{
      e.preventDefault();
      const p={name:qs('#qp_name').value.trim(), price:+qs('#qp_price').value, img:qs('#qp_img').value.trim(), cat:qs('#qp_cat').value};
      if(!p.name||isNaN(p.price)){ toast('সঠিক তথ্য দিন'); return; }
      addProduct(p); e.target.reset();
    });

    // Search & clear
    qs('#productSearch').addEventListener('input', (e)=>{
      const q=e.target.value.toLowerCase();
      const list=read(S.products,[]).filter(p=>p.name.toLowerCase().includes(q) || (p.cat||'').toLowerCase().includes(q));
      renderProductCards('#productList', list, true);
    });

    qs('#clearProducts').addEventListener('click', ()=>{ if(confirm('সব প্রোডাক্ট মুছবেন?')){ write(S.products,[]); refreshDashboard(); renderMenu(); }});

    /********************** MANAGE PRODUCTS PAGE **************************/
    function renderManageProducts(){
      if(!requireAuth()) return;
      const list=read(S.products,[]);
      const wrap=qs('#productManageList'); wrap.innerHTML='';
      list.forEach(p=>{
        const d=document.createElement('div'); d.className='product';
        d.innerHTML=`<div class="img">${p.img||'Tea'}</div>
          <div class="body">
            <div class="row" style="justify-content:space-between"><b>${p.name}</b><span class="price">৳${p.price}</span></div>
            <div class="row" style="gap:8px; margin-top:8px">
              <button class="btn ghost" data-edit="${p.id}">এডিট</button>
              <button class="btn danger" data-del="${p.id}">ডিলিট</button>
            </div>
          </div>`;
        wrap.appendChild(d);
      });
      wrap.onclick=(e)=>{
        const del=e.target.closest('[data-del]'); if(del){ deleteProduct(del.getAttribute('data-del')); return; }
        const ed=e.target.closest('[data-edit]'); if(ed){
          const id=ed.getAttribute('data-edit'); const p=read(S.products,[]).find(x=>x.id===id);
          if(!p) return; qs('#pd_name').value=p.name; qs('#pd_price').value=p.price; qs('#pd_img').value=p.img||''; qs('#pd_cat').value=p.cat||''; qs('#productForm').dataset.edit=id;
          window.scrollTo({top:0,behavior:'smooth'});
        }
      };
    }

    qs('#productForm').addEventListener('submit',(e)=>{
      e.preventDefault();
      const id=e.target.dataset.edit; const obj={name:qs('#pd_name').value.trim(), price:+qs('#pd_price').value, img:qs('#pd_img').value.trim(), cat:qs('#pd_cat').value};
      if(!obj.name||isNaN(obj.price)) return toast('সঠিক তথ্য দিন');
      let list=read(S.products,[]);
      if(id){ list=list.map(p=>p.id===id?{...p,...obj}:p); delete e.target.dataset.edit; toast('আপডেট হয়েছে'); }
      else { list.push({...obj, id:crypto.randomUUID()}); toast('যোগ হয়েছে'); }
      write(S.products,list); renderManageProducts(); refreshDashboard(); e.target.reset();
    });

    qs('#exportProducts').addEventListener('click',()=>{
      const blob=new Blob([JSON.stringify(read(S.products,[]),null,2)],{type:'application/json'});
      const url=URL.createObjectURL(blob); const a=document.createElement('a'); a.href=url; a.download='products.json'; a.click(); URL.revokeObjectURL(url);
    });

    /********************** VIEW SITE RENDER **************************/
    function refreshViewSite(){
      const year=new Date().getFullYear(); qs('#year').textContent=year;
      const list=read(S.products,[]); const top=list.slice(0,4);
      const box=qs('#bestSeller'); box.innerHTML='';
      top.forEach(p=>{
        const d=document.createElement('div'); d.className='product';
        d.innerHTML=`<div class="img">${p.img||'Tea'}</div>
          <div class="body">
            <div class="row" style="justify-content:space-between"><b>${p.name}</b><span class="price">৳${p.price}</span></div>
            <button class="btn brand" data-add="${p.id}" style="margin-top:8px">কার্টে যোগ</button>
          </div>`;
        box.appendChild(d);
      });
      box.onclick=(e)=>{ const add=e.target.closest('[data-add]'); if(add) addToCart(add.getAttribute('data-add')); };
    }

    function renderMenu(){
      const list=read(S.products,[]);
      const q=(qs('#menuSearch').value||'').toLowerCase();
      const filtered=list.filter(p=>p.name.toLowerCase().includes(q) || (p.cat||'').toLowerCase().includes(q));
      const box=qs('#menuList'); box.innerHTML='';
      filtered.forEach(p=>{
        const d=document.createElement('div'); d.className='product';
        d.innerHTML=`<div class="img">${p.img||'Tea'}</div>
          <div class="body">
            <div class="row" style="justify-content:space-between"><b>${p.name}</b><span class="price">৳${p.price}</span></div>
            <button class="btn brand" data-add="${p.id}" style="margin-top:8px">কার্টে যোগ</button>
          </div>`;
        box.appendChild(d);
      });
      box.onclick=(e)=>{ const add=e.target.closest('[data-add]'); if(add) addToCart(add.getAttribute('data-add')); };
    }

    qs('#menuSearch').addEventListener('input', renderMenu);

    function renderCart(){
      const tbody=qs('#cartTable tbody'); tbody.innerHTML='';
      const items=cartItems(); const prods=read(S.products,[]);
      let subtotal=0;
      items.forEach(it=>{
        const p=prods.find(x=>x.id===it.id); if(!p) return;
        const total=p.price*it.qty; subtotal+=total;
        const tr=document.createElement('tr');
        tr.innerHTML=`<td>${p.name}</td><td>৳${p.price}</td>
          <td><div class="row"><button class="btn ghost" data-dec="${p.id}">-</button><span class="pill">${it.qty}</span><button class="btn ghost" data-inc="${p.id}">+</button></div></td>
          <td>৳${total}</td>
          <td><button class="btn danger" data-rem="${p.id}">✖</button></td>`;
        tbody.appendChild(tr);
      });
      qs('#cartSubtotal').textContent='৳'+subtotal;
      tbody.onclick=(e)=>{
        const id=(el)=>el && el.getAttribute('data-'+(el.hasAttribute('data-inc')?'inc':el.hasAttribute('data-dec')?'dec':'rem'));
        const inc=e.target.closest('[data-inc]'); const dec=e.target.closest('[data-dec]'); const rem=e.target.closest('[data-rem]');
        let list=cartItems();
        if(inc){ const pid=id(inc); list=list.map(x=>x.id===pid?{...x,qty:x.qty+1}:x); }
        if(dec){ const pid=id(dec); list=list.map(x=>x.id===pid?{...x,qty:Math.max(1,x.qty-1)}:x); }
        if(rem){ const pid=id(rem); list=list.filter(x=>x.id!==pid); }
        setCart(list); renderCart();
      }
    }

    qs('#clearCart').addEventListener('click',()=>{ if(confirm('কার্ট খালি করবেন?')){ setCart([]); renderCart(); }});
    qs('#checkoutBtn').addEventListener('click', placeOrder);

    function renderOrders(){
      const tb=qs('#ordersTable tbody'); tb.innerHTML='';
      const user=currentUser(); if(!user){ tb.innerHTML='<tr><td colspan="4">লগইন করুন</td></tr>'; return; }
      const list=read(S.orders,[]).filter(o=>o.userId===user.id);
      list.forEach((o,i)=>{
        const tr=document.createElement('tr');
        tr.innerHTML=`<td>${i+1}</td><td>৳${o.total}</td><td>${o.status}</td><td>${o.date.slice(0,16).replace('T',' ')}</td>`;
        tb.appendChild(tr);
      });
    }

    function renderCustomers(){
      const tb=qs('#customersTable tbody'); tb.innerHTML='';
      const users=read(S.users,[]);
      users.forEach((u,i)=>{
        const tr=document.createElement('tr');
        tr.innerHTML=`<td>${i+1}</td><td>${u.name}</td><td>${u.phone}</td><td>${u.email}</td>`;
        tb.appendChild(tr);
      });
    }

    function renderAnalytics(){
      const orders=read(S.orders,[]);
      const prods=read(S.products,[]);
      const counts={}; let revenue=0, itemCount=0;
      orders.forEach(o=>{ revenue+=o.total; o.items.forEach(it=>{ itemCount+=it.qty; counts[it.id]=(counts[it.id]||0)+it.qty; }); });
      let bestId=null, bestQty=-1; Object.entries(counts).forEach(([id,q])=>{ if(q>bestQty){bestQty=q; bestId=id;} });
      const best=prods.find(p=>p.id===bestId);
      qs('#bestItemTitle').textContent=best?best.name:'—';
      qs('#totalRevenue').textContent='৳'+revenue;
      qs('#avgOrder').textContent='৳'+(orders.length?Math.round(revenue/orders.length):0);
      qs('#totalItems').textContent=itemCount;
    }

    /********************** PROFILE & SETTINGS **************************/
    function fillProfile(){
      const u=currentUser(); if(!u) return; qs('#pf_name').value=u.name||''; qs('#pf_phone').value=u.phone||''; qs('#pf_email').value=u.email||''; qs('#pf_addr').value=u.addr||'';
    }
    qs('#profileForm').addEventListener('submit',(e)=>{
      e.preventDefault(); const u=currentUser(); if(!u) return;
      const users=read(S.users,[]).map(x=>x.id===u.id?{...x, name:qs('#pf_name').value, phone:qs('#pf_phone').value, email:qs('#pf_email').value, addr:qs('#pf_addr').value}:x);
      write(S.users,users); toast('প্রোফাইল আপডেট হয়েছে');
    });
    qs('#passForm').addEventListener('submit',(e)=>{
      e.preventDefault(); const u=currentUser(); if(!u) return;
      const old=qs('#old_pass').value, nw=qs('#new_pass').value; if(u.pass!==old) return toast('পুরনো পাসওয়ার্ড ভুল');
      const users=read(S.users,[]).map(x=>x.id===u.id?{...x, pass:nw}:x); write(S.users,users); toast('পাসওয়ার্ড আপডেট'); e.target.reset();
    });

    qs('#settingsForm').addEventListener('submit',(e)=>{
      e.preventDefault(); const st={name:qs('#st_name').value, tagline:qs('#st_tagline').value, delivery:qs('#st_delivery').value}; write(S.settings,st); toast('সেটিংস সেভড');
    });

    /********************** CONTACT **************************/
    qs('#contactForm').addEventListener('submit',(e)=>{
      e.preventDefault();
      const obj={name:qs('#ct_name').value, phone:qs('#ct_phone').value, email:qs('#ct_email').value, subject:qs('#ct_subject').value, msg:qs('#ct_msg').value, date:now()};
      const msgs=read(S.messages,[]); msgs.unshift(obj); write(S.messages,msgs); toast('মেসেজ পাঠানো হয়েছে'); e.target.reset();
    }); 

    /********************** INIT **************************/
    (function init(){
      // If session exists, go dashboard else signup
      const ses=read(S.session,null);
      if(ses) { showPage('page-dashboard'); initAfterLogin(); }
      else { showPage('page-signup'); }
      // if no products yet, seed minimal on first visit (optional)
      if(!read(S.products,[]).length){ seedProducts(); }
      // hash routing direct access
      const h=location.hash.replace('#',''); if(pages.includes(h)) showPage(h);
      fillProfile();
    })();
  </script>


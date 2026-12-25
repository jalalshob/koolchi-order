<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>طلب سريع — كلشي أوردر</title>
  <style>
    :root {
      --bg: #f6f7f9;
      --card: #ffffff;
      --text: #18181b;
      --muted: #52525b;
      --accent: #16a34a;
      --accent-dark: #15803d;
      --border: #e4e4e7;
      --soft: #f0fdf4;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); padding: 16px; }
    .wrap { max-width: 560px; margin: 0 auto; }
    .card { background: var(--card); border: 1px solid var(--border); border-radius: 16px; padding: 20px; margin-bottom: 14px; box-shadow: 0 4px 16px rgba(0,0,0,.04); }
    h1 { margin: 0 0 6px; font-size: 22px; }
    p.sub { margin: 0; color: var(--muted); font-size: 14px; }
    h2 { margin: 0 0 12px; font-size: 16px; }
    .option { display: flex; gap: 10px; align-items: flex-start; border: 1px solid var(--border); border-radius: 12px; padding: 12px; margin-bottom: 10px; cursor: pointer; }
    .option:has(input:checked) { border-color: var(--accent); background: var(--soft); }
    .upsell { border: 1.5px dashed var(--accent); background: var(--soft); border-radius: 12px; padding: 12px; margin-top: 8px; }
    .field { margin-bottom: 10px; }
    label.lbl { display: block; font-size: 13px; font-weight: 600; margin-bottom: 4px; }
    input, textarea { width: 100%; padding: 11px 12px; border: 1px solid var(--border); border-radius: 10px; font-size: 14px; background: #fff; }
    .summary { display: flex; justify-content: space-between; align-items: center; padding: 12px; background: #fafafa; border-radius: 10px; margin: 12px 0; font-weight: 700; }
    button { width: 100%; border: 0; border-radius: 12px; padding: 14px; font-size: 15px; font-weight: 700; color: #fff; background: var(--accent); cursor: pointer; }
    button:hover { background: var(--accent-dark); }
    .reviews { display: grid; grid-template-columns: 1fr; gap: 10px; }
    .rev { border: 1px solid var(--border); border-radius: 12px; padding: 12px; background: #fcfcfd; }
    .rev-top { display: flex; justify-content: space-between; font-size: 13px; font-weight: 700; margin-bottom: 4px; }
    .stars { color: #eab308; }
    .rev p { margin: 0; font-size: 13px; color: var(--muted); line-height: 1.5; }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="card">
      <h1>عمّر الفورما وكمّل طلبك دابا</h1>
      <p class="sub">توصيل سريع والدفع عند الاستلام.</p>
    </div>

    <form id="orderForm" class="card">
      <h2>1. اختار المنتوج</h2>

      <label class="option">
        <input type="radio" name="product" value="منتوج 1" data-price="199" checked />
        <div>
          <strong>المنتوج 1 — 199 درهم</strong>
          <div class="sub">جودة عالية واستعمال يومي عملي.</div>
        </div>
      </label>

      <label class="option">
        <input type="radio" name="product" value="منتوج 2" data-price="249" />
        <div>
          <strong>المنتوج 2 — 249 درهم</strong>
          <div class="sub">نسخة إضافية بمزايا أكثر.</div>
        </div>
      </label>

      <label class="option">
        <input type="radio" name="product" value="جوج منتجات (1 + 2)" data-price="399" />
        <div>
          <strong>جوج منتجات معاً (1 + 2) — 399 درهم</strong>
          <div class="sub">عرض أوفر إلى بغيتي تستافد من الجوج.</div>
        </div>
      </label>

      <div class="upsell">
        <label class="option" style="margin:0; border:0; background:transparent; padding:0;">
          <input type="checkbox" id="upsell" data-price="79" />
          <div>
            <strong>عرض إضافي: زيد قطعة ثانية بتخفيض — +79 درهم</strong>
            <div class="sub">إلى بغيتي تهديها لشي حد ولا تخليها احتياط.</div>
          </div>
        </label>
      </div>

      <h2 style="margin-top:16px;">2. معلومات التوصيل</h2>
      <div class="field">
        <label class="lbl" for="fullname">الاسم الكامل</label>
        <input id="fullname" required placeholder="مثال: ياسين العلمي" />
      </div>
      <div class="field">
        <label class="lbl" for="phone">رقم الهاتف (واتساب)</label>
        <input id="phone" type="tel" required placeholder="06XXXXXXXX" />
      </div>
      <div class="field">
        <label class="lbl" for="city">المدينة والعنوان</label>
        <input id="city" required placeholder="مثال: بوزنيقة - حي..." />
      </div>
      <div class="field">
        <label class="lbl" for="notes">ملاحظات (اختياري)</label>
        <textarea id="notes" rows="2" placeholder="اللون أو وقت التوصيل المناسب..."></textarea>
      </div>

      <div class="summary">
        <span>المجموع التقريبي:</span>
        <span id="totalPrice">199 درهم</span>
      </div>

      <button type="submit">تأكيد الطلب عبر واتساب</button>
    </form>

    <div class="card">
      <h2>آراء الزبناء</h2>
      <div class="reviews">
        <div class="rev">
          <div class="rev-top"><span>يوسف ب.</span><span class="stars">★★★★★</span></div>
          <p>وصلني الطلب في الوقت والمنتوج مطابق للوصف، تعامل زوين بزاف.</p>
        </div>
        <div class="rev">
          <div class="rev-top"><span>مهدي ك.</span><span class="stars">★★★★★</span></div>
          <p>خديت الباك ديال جوج منتجات، الثمن مناسب والخدمة سريعة.</p>
        </div>
        <div class="rev">
          <div class="rev-top"><span>سلمى ت.</span><span class="stars">★★★★★</span></div>
          <p>عجبني بزاف التغليف والنتيجة من أول استعمال، أكيد نعاود نطلب.</p>
        </div>
        <div class="rev">
          <div class="rev-top"><span>إيمان ر.</span><span class="stars">★★★★☆</span></div>
          <p>زوين وعملي، وزدت العرض الإضافي كهدية وعجبهم الحال.</p>
        </div>
      </div>
    </div>
  </div>

  <script>
    const WHATSAPP_NUMBER = "212727610862"; // رقم واتساب بيزنس بلا +
    const form = document.getElementById("orderForm");
    const upsell = document.getElementById("upsell");
    const totalEl = document.getElementById("totalPrice");

    function calcTotal() {
      const selected = document.querySelector('input[name="product"]:checked');
      let total = Number(selected.dataset.price || 0);
      if (upsell.checked) total += Number(upsell.dataset.price || 0);
      totalEl.textContent = total + " درهم";
      return total;
    }

    form.addEventListener("change", calcTotal);
    calcTotal();

    form.addEventListener("submit", (e) => {
      e.preventDefault();
      const selected = document.querySelector('input[name="product"]:checked');
      const total = calcTotal();
      const name = document.getElementById("fullname").value.trim();
      const phone = document.getElementById("phone").value.trim();
      const city = document.getElementById("city").value.trim();
      const notes = document.getElementById("notes").value.trim();

      const msg =
`طلب جديد من الفورما:
- الاختيار: ${selected.value}
- العرض الإضافي: ${upsell.checked ? "نعم (+79 درهم)" : "لا"}
- المجموع: ${total} درهم
- الاسم: ${name}
- الهاتف: ${phone}
- المدينة/العنوان: ${city}
- ملاحظات: ${notes || "لا يوجد"}`;

      const url = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(msg)}`;
      window.open(url, "_blank");
    });
  </script>
</body>
</html>

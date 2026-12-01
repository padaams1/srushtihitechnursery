# Nursery Board — Setup (about 10 minutes, one time)

You need: a Google account, and the two files `Code.gs` and `Index.html`.

## 1. Make the Google Sheet
1. Open https://sheets.new — a blank Google Sheet opens.
2. Name it, for example **Nursery Board**.

## 2. Paste the code
1. In the sheet menu click **Extensions → Apps Script**.
2. You will see a file called `Code.gs`. Delete everything in it and paste the full contents of **Code.gs**.
3. Click the **+** next to "Files" → **HTML** → name it exactly `Index`. Delete what's inside and paste the full contents of **Index.html**.
4. Click 💾 **Save**.
5. In the function drop-down at the top choose **`setup`** and click **Run**. Google asks for permission → choose your account → **Advanced → Go to project (unsafe) → Allow**.
   This is your own script; Google shows this warning for every personal script. It asks for:
   your spreadsheet · "connect to an external service" (short links, WhatsApp) · Google Drive (PDF / Excel exports) ·
   "run when you are not present" (only used if you turn on automatic WhatsApp messages).

## 3. Publish it as an app
1. **Deploy → New deployment** → ⚙️ next to "Select type" → **Web app**.
2. **Execute as: Me** · **Who has access: Anyone**
   ("Anyone" lets farmers open the order form without a Google login. The board itself is locked with your PIN.)
3. **Deploy** → copy the **Web app URL**.
4. Open that URL on your phone → browser menu → **Add to Home screen**. It now opens like an app.

## 4. First use
- PIN is **1234**. Change it with ⚙️ **Settings** (top right).
- In ⚙️ **Settings** fill in your **bill details**: business name, address, phone, GSTIN (optional), **UPI ID** (for the payment QR),
  and a thank-you note. You can also set a **credit limit per farmer** there.
- Tap ✏️ next to a nursery name to rename it.
- **🌱 Seeds** tab: days to grow, and (optional) price per plant for each seed.
- **🔗 Share order form** gives a short link (like `tinyurl.com/…`) to send on WhatsApp.

## How an order moves
**New → Confirmed → Growing → Ready → Out for delivery → Delivered**
- Green button on the card = next stage. On a computer you can also drag cards.
- **Growing** asks for the sowing date and **how many trays are in each nursery** (all in one nursery → leave the other at 0).
  If trays are in the other nursery, the order also shows on that nursery's board (marked 🔁), and "Trays here" counts them.
  Change trays later: open the order → 🪴 **Set trays**.
- **Out for delivery** asks for the **vehicle number** and **driver's phone**, then checks payment:
  collect now, or give on credit. If the farmer would go over the credit limit, you must tick "allow anyway".
  Afterwards you can WhatsApp the farmer the vehicle and driver details in one tap.
- **Split order**: open the order → ✂️ **Split order** → type how many plants go later and the second date.
- **Change seeds after confirming**: open the order → ✏️ **Edit order / seeds**.
- **Cancel order** keeps it in the sheet (use "Show cancelled" to see it). **Delete** removes it for good.

## Payments
- Farmer payment terms: **Advance now, rest before dispatch** · **Full payment before dispatch** · **Credit (pays later)**.
  Add payments any time in the order (＋ Add payment). The cards show what is still to collect.
- Seed purchases: **Paid in full (cash)** or **On credit**. Vendors tab shows what you owe each vendor, with a **Pay** button
  (money clears that vendor's oldest bills first).

## 💰 Finance tab
- **Farmers — money to collect**: every farmer with a balance, their bills, and what is already **on credit** (delivered but not paid).
  For each bill: **📱 QR** (show on your phone, farmer scans and pays by UPI → tap **Payment received**),
  **🧾 Send bill** (WhatsApp message with a link to the bill page: items, total, paid, balance, UPI QR, "Pay with UPI app" button, Print / Save PDF),
  **＋ ₹** to note a cash payment.
- **Vendors — money to pay**, with a **Pay** button.
- **This nursery / Both nurseries** switch.
- **Export bills**: Pending bills or All bills, as **PDF** or **Excel**. Files are saved in your Google Drive,
  folder **"Nursery Board Exports"**, with sheets for Bills, Farmers, Payments received, Vendor dues and Seed purchases.

## 📊 Dashboard
- **Weekly / Monthly** and **This nursery / Both nurseries** switches at the top.
- Tiles: sales, money received, money spent, profit, still to collect, deliveries done, out for delivery, plants delivered — each compared with last week / month.
- Charts for the last 12 weeks or months: **Sales vs money spent**, **Sales by nursery**, **Top seedlings delivered**, **Where the money went**.
  Point at (or tap) a bar to see the numbers; "Show as table" lists them.
- **Sales** = amount of orders *delivered* in that week/month. **Spent** = seed purchases + salaries paid + other expenses.
- **＋ Add expense** for fuel, fertilizer, trays, electricity, rent, repairs, extra labour etc.

## 👷 Workers
- **＋ Add worker**: name, phone, nursery, work, **monthly salary** or **daily wage**, and the worker's number in the fingerprint machine.
- **Attendance**: pick a date, tap **P** (present) **½** (half day) **A** (absent) **L** (leave) for each worker, then **Save attendance**.
- **Salary**: pick a month — shows days worked, salary due (monthly = fixed salary; daily = wage × days), paid, balance and
  **Paid / Part paid / Pending**. Tap **Pay salary** to record a payment.
- **Fingerprint machine** — two ways:
  1. **Import fingerprint file** (works with almost every machine): export the attendance log from the machine software
     (eSSL / ZKTeco / Realtime etc.) as CSV, choose the file. First punch of the day = in, last = out; under 4 hours = half day.
  2. **Direct sending**: ⚙ "Fingerprint machine setup" shows the address and secret key. A technician can set the machine software
     or a small bridge program to POST punches there (JSON or ZKTeco ATTLOG lines). Most machines cannot send straight to a
     Google address by themselves — check with your machine supplier.

## 🚚 Vehicles & deliveries
- **Vehicles** tab → **＋ Add vehicle** (number, type, driver name + phone, nursery). When sending an order out, pick the vehicle and the driver details fill in.
- **🔗 Driver link**: send it to the driver on WhatsApp. On his phone he sees his deliveries (farmer, phone, place, 🧭 map, seedlings, amount to collect)
  and taps **Delivered** at the farm. The time, any cash collected and (if his phone allows) the location are saved.
- **Today**: farmers whose delivery date is today, with a **Send WhatsApp** button each (✓ shows when sent).
- **Pending**: everything out for delivery — from which nursery, vehicle, driver, since when. **Completed**: delivered, with time reached and location.

## 💬 Automatic WhatsApp messages (optional)
Tapping "Send WhatsApp" is free and needs nothing. To send **automatically every morning** you need the WhatsApp Business **Cloud API** from Meta
(business verification; Meta charges a small fee per message):
1. In Meta Business Manager create a WhatsApp app, add your business phone number, and get the **Phone number ID** and a **permanent access token**.
2. Create a message template (category *Utility*), e.g. `delivery_today`:
   *"Namaste {{1}}, your seedling order {{2}} from {{3}} will be delivered today ({{4}}). Please be available. Thank you!"* — wait for approval.
3. In the app: ⚙ Settings → WhatsApp → fill Phone number ID, token, template name, language → tick **Send automatically** and choose the time → Save.
4. Vehicles → Today → **Send all automatically now** to test.

## Updating from an older version
1. Paste the new `Code.gs` and `Index.html` over the old ones → Save.
2. Choose **`setup`** → **Run** (it asks for the new short-link permission once).
3. **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy.** The link stays the same.
Your old orders, purchases and vendors are kept. New columns and tabs are added automatically.

## Good to know
- Everything is saved in the Google Sheet tabs (Orders, Payments, Purchases, Vendors, Seeds…). You can read, filter or print them anytime.
  Don't change the **ID** column or the header row.
- Back-up: in the sheet, **File → Make a copy** once a month.
- If the short-link service is ever down, the app shows the full link instead — it still works.

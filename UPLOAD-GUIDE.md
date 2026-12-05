# Cyber Center: Upload and Setup Guide

## 1. Upload to GitHub Pages
1. Open your repo `Cyber-Center/Cyber-Center.github.io` on GitHub.
2. Click **Add file > Upload files**.
3. Drag in everything from this folder (not the zip itself): `index.html`, `404.html`, `robots.txt`, `sitemap.xml`, `favicon.ico`, `.nojekyll`, and the whole `assets` folder. `index.html` must sit at the root.
4. Click **Commit changes**.
5. Go to **Settings > Pages**. Source: **Deploy from a branch**, Branch: **main**, folder **/ (root)**. Save.
6. Wait 1 to 3 minutes. Your site is live at `https://cyber-center.github.io/`.

Note: the live URL uses the owner name in lowercase, `cyber-center.github.io`. The repo must be named exactly `Cyber-Center.github.io` and be public.

## 2. Edit your settings (top of the `<script>` in index.html)
| Setting | What to do |
|---|---|
| `SITE.email` | Add your support email when you create it. It then appears in the footer and chat. |
| `PAYMENT_METHODS[].url` | Replace both `REPLACE...` links with your real payment links (section 3). |
| `ENROLL_FORM_URL` | Order notification (section 4). |
| `LIVE_CHAT` | Tawk.to live chat (section 5). |
| `SITE.accessTime` | How fast you promise to send access. Only promise what you can keep. |
| `FAQ` last item | Write your real refund policy. |
| `REVIEWS` | Add real student feedback only, with permission. Empty means the section stays hidden. |

Also confirm the course facts (10 modules, 60+ hours) match what you really deliver.

## 3. How payment works
This is a static site. It cannot take money or verify payments by itself. It sends the buyer to a hosted payment page that you create.

**Flow for the customer**
1. Clicks Enroll, enters name and email, optional coupon and referral code.
2. Picks **Card or online banking** or **Payoneer**.
3. Clicks Continue. The payment page opens in a new tab with the order number shown on the site.
4. Pays on the provider's secure page. The site never sees card details.
5. The site shows a confirmation with the order number, and you receive the order details (section 4).

**Your setup**
- *Card or online banking*: create a hosted payment link or checkout page with a provider that works for your country. Stripe is generally not available for Bangladesh businesses, so check current options (for example Paddle, Lemon Squeezy, 2Checkout/Verifone, PayPal, or a local gateway with international cards such as SSLCommerz or AamarPay). Confirm availability yourself before relying on any.
- *Payoneer*: use Payoneer's payment request or checkout link in your account, or your Payoneer receiving details if you invoice manually.
- Fixed-price links charge the full price. If you want the coupon discount to apply, create a second link at the discounted price and pick it in code, or use a provider that supports coupon codes. Tell me and I can wire it.

**Your daily routine**
1. A new order email arrives (section 4).
2. Check the payment dashboard (provider or Payoneer) for a matching payment.
3. If it matches, send course access to the buyer's email.
4. Reply to chat questions.

**Be honest about limits**
- The coupon and countdown run in the visitor's browser and can be bypassed by technical users. Payment is verified by you, so this only affects price display. For strict enforcement, use coupons inside your payment provider.
- Do not publish your bank account number on the site. Use payment links.

## 4. Order notifications (free, using FormSubmit)
1. Create your support email first.
2. In index.html set `ENROLL_FORM_URL = "https://formsubmit.co/ajax/YOUR_EMAIL"`.
3. Make one test enrollment. FormSubmit emails you an activation link the first time. Click it.
4. From then on, every enrollment emails you: name, email, order number, method, coupon, referral, amount.
5. The customer also gets an automatic confirmation email with their order number (the `_autoresponse` field). Check FormSubmit's current docs to confirm this feature is still free.

If you skip this step, the site cannot tell you about orders, and buyers see a warning with a mailto option only if `SITE.email` is set.

## 5. Live chat (free, Tawk.to)
1. Sign up at tawk.to and create a property.
2. Go to Administration > Channels > Chat Widget and copy the widget code. The embed URL looks like `https://embed.tawk.to/AAAA1111/BBBB2222`.
3. Set `LIVE_CHAT = { propertyId: "AAAA1111", widgetId: "BBBB2222" }`.
4. Install the Tawk.to phone app to answer visitors anywhere.
5. Until then, a placeholder chat bubble with an owner note is shown. Remove it by adding the IDs.

## 6. What the customer experiences
1. **On site**: confirmation screen with an order number and next steps.
2. **Email**: automatic order confirmation (if FormSubmit is set), plus the provider's payment receipt.
3. **After payment is confirmed**: you email course access within the time you promised.
4. **While learning**: live chat support.

## 7. Before you go public checklist
- Payment links replaced and tested with a real small payment.
- Notification test email received and activated.
- Live chat opens on your phone.
- Refund policy written.
- Course facts match reality.
- Only real reviews added.
- Open the site on mobile and desktop.

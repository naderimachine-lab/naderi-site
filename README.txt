راهنمای نصب سایت نادری (GitHub Pages)

۱) در گیت‌هاب یک مخزن (Repository) جدید بسازید، مثلاً: naderimachine-site  (حالت Public)
۲) همهٔ فایل‌های این پوشه (index.html ، data.json ، پوشهٔ media ، .nojekyll) را در مخزن آپلود کنید
۳) Settings > Pages > Source: «Deploy from a branch» ، Branch: main ، پوشه: /(root) ، Save
   بعد از ۱ تا ۲ دقیقه آدرس سایت: https://USERNAME.github.io/naderimachine-site/

ساخت توکن (فقط یک بار):
۱) GitHub > Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token
۲) Repository access: Only select repositories ← فقط همین مخزن
۳) Permissions > Repository permissions > Contents: Read and write
۴) Expiration را روی بیشترین مدت بگذارید، توکن را کپی و جایی امن نگه دارید

استفاده:
- پایین صفحهٔ سایت روی «ورود مدیر» بزنید، آدرس مخزن (USERNAME/naderimachine-site) و توکن را وارد کنید
- بعد از ورود، نوار «حالت مدیر» بالای صفحه می‌آید: پست جدید، ویرایش پروفایل (عکس، بیو، آدرس، واتساپ، لینک نقشه)، و دکمهٔ + برای هایلایت
- ورود فقط روی همان دستگاه ذخیره می‌شود. روی گوشی و کامپیوتر جدا وارد شوید
- هر تغییر حدود ۱ تا ۲ دقیقه بعد برای بازدیدکننده‌ها نمایش داده می‌شود
- توکن را به کسی ندهید. هر کس آن را داشته باشد می‌تواند سایت را تغییر دهد
- حجم فیلم تا ۴۵ مگابایت (بهتر ۲۰ مگابایت یا کمتر). عکس‌ها خودکار کم‌حجم می‌شوند

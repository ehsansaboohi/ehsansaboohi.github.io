ehsansaboohi-site

site/    محتوای نهایی. همهٔ فایل‌های داخل این پوشه را در ریشهٔ مخزن ehsansaboohi.github.io بگذارید.
         portrait.jpg را از مخزن فعلی نگه دارید (در این بسته نیست).
source/  داده و اسکریپت ساخت. برای بازسازی سایت لازم است، برای انتشار لازم نیست.

تغییر ایمیل، دامنه یا آثار منتخب:
  ویرایش source/config.json، سپس
  python3 build.py --base https://ehsansaboohi.com --email you@ehsansaboohi.com
  (نیازمند Python 3، Pillow و xelatex؛ بدون xelatex فقط PDFها ساخته نمی‌شوند: --no-cv)

فونت محلی (اختیاری):
  python3 tools/fetch_fonts.py && python3 build.py
  این دستور یک بار فونت‌ها را دانلود می‌کند و درخواست به Google Fonts حذف می‌شود.

پیش‌نمایش محلی:
  cd site && python3 -m http.server 8000

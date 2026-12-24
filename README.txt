DAYFLOW V5
این نسخه بر پایه فایل‌های DayFlow V4 ساخته شده و کلید ذخیره‌سازی df-events و سایر کلیدهای قبلی را حفظ می‌کند.

فایل‌ها:
- index.html
- v3.js
- manifest.webmanifest
- sw.js
- icon.png

تغییرات:
- خوشامدگویی در ابتدای صفحه و امضای سازنده در انتهای صفحه
- خلاصه روزانه خلوت‌تر و حذف فهرست تکراری برنامه‌های آینده از صفحه خانه
- تقویم هفتگی با کنترل هفته قبل/بعد و انتخاب روز
- نمایش جزئیات و ویرایش هر مورد از تقویم هفتگی
- حذف چک‌باکس تکمیل برای کلاس‌ها و امتحان‌ها؛ تکلیف و برنامه شخصی همچنان قابل تکمیل‌اند
- فرم امتحان بدون ساعت
- انتقال دکمه ذخیره به انتهای فرم
- Daya با درک چند دستور ساده فارسی به‌صورت محلی و بدون هوش مصنوعی آنلاین
- حفظ پشتیبان‌گیری JSON، بازیابی، خروجی ICS، پروفایل، تکرار کلاس‌ها و ذخیره محلی

نکته:
اعلان کلاس در Samsung Calendar از طریق خروجی ICS و با هشدارهای تنظیم‌شده در بخش تنظیمات انجام می‌شود. مرورگر نمی‌تواند اعلان پس‌زمینه را هنگام بسته بودن کامل تضمین کند.
اطلاعات قبلی در localStorage با کلید df-events حفظ می‌شود. داده‌های سایت/مرورگر را پاک نکنید و قبل از به‌روزرسانی از تنظیمات نسخه پشتیبان بگیرید.

نصب روی GitHub:
فایل‌های ZIP را استخراج و پنج فایل اجرایی (به‌علاوه icon.png) را در ریشه مخزن جایگزین کنید و Commit changes بزنید.


----------------------------------------
DayFlow V5 - Stability/performance patch
----------------------------------------
This package includes a performance patch for the Persian date conversion
and a Service Worker cache refresh.

Changes:
- Reuses one Intl.DateTimeFormat instance instead of constructing a new
  formatter for every date conversion.
- Caches converted Persian date parts and Jalali-to-Gregorian dates.
- Replaces the old 380-day linear scan in fromJ() with a binary search.
- Updates the Service Worker cache version and prefers fresh app assets
  when online, while retaining an offline cache fallback.

Validation performed:
- JavaScript syntax checks passed for index.html inline script and v3.js.
- Persian date round-trip test passed for 1,461 consecutive Gregorian days.
- A local conversion benchmark for 210 sample dates changed from about
  6,859 ms with the old implementation to about 2 ms on the first optimized
  run (and effectively 0 ms for cached repeats) in this test environment.

Important:
- Existing localStorage keys and data formats were not changed.
- No task, class, profile, or preference data is deleted or migrated.
- The original v3.js, manifest, and icon are retained.
- Replace the deployed files with the files in this ZIP. Keep a backup of
  the current deployment before replacing it.

----------------------------------------
Factory reset option
----------------------------------------
A new "Factory reset DayFlow" section is available in Settings.
It requires two confirmations, then removes only DayFlow-owned localStorage
and sessionStorage keys (keys beginning with "df-") from this browser profile.
It does not clear other websites' data, browser history, installed app files,
or the Service Worker cache. The app reloads with an empty profile and no
saved plans. Notification permission is controlled by the browser/OS and is
not revoked by this reset.

The reset is intentionally destructive. Export a JSON backup first if you
want to keep the current data.

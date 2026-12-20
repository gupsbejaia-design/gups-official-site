# GUPS Official Website (Cloudflare Pages + Supabase)

## الملفات
- `index.html` — الموقع الرئيسي التفاعلي (مربوط مباشرة بـ Supabase)
- `admin.html` — لوحة الإدارة المحمية (الأخبار، الفروع، الفرص، الفعاليات، المكتبة، والطلبات الواردة)
- `config.js` — إعدادات الاتصال العامة بـ Supabase (`Publishable key` فقط، محمي بـ RLS)
- `assets/` — الصور الفوتوغرافية وملفات التطريز الفلسطيني المستخرجة (`SVG`)

## الرفع على GitHub ثم Cloudflare Pages
1. افتح مستودع `gups-official-site` على GitHub.
2. اضغط `Add file` ← `Upload files`، وارفع كل هذه الملفات (ومجلد `assets`).
3. افتح `dash.cloudflare.com` ← `Workers & Pages` ← `Create` ← `Pages` ← `Connect to Git`.
4. اختر المستودع `gups-official-site` واضغط `Save and Deploy` (لا تغيّر أي إعدادات build).

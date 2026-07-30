# Admin panelni ishga tushirish — qo'llanma

Bu sayt endi ikki qismdan iborat:
- **Asosiy sayt** (`index.html`) — hammaga ko'rinadi
- **Admin panel** (`/admin`) — faqat siz taklif qilgan odamlar kira oladi, u yerdan loyiha qo'shish, o'chirish va rang/dizaynni o'zgartirish mumkin

Admin panel **Netlify Identity + Decap CMS** asosida ishlaydi — bu Netlify'ning o'zi taqdim etadigan, bepul, tayyor tizim. Bittagina HTML fayl buni o'zi qila olmaydi, chunki haqiqiy login/parol tizimi uchun "server" kerak — Netlify buni sizga bepul beradi.

## 1-qadam: Loyihani GitHub'ga joylash

Netlify Identity faqat **Git orqali** (GitHub/GitLab) ulangan saytlarda ishlaydi — to'g'ridan-to'g'ri fayl tashlash (drag & drop) usulida ishlamaydi.

1. GitHub'da yangi repository yarating (masalan `1003-studio`)
2. Shu papkadagi barcha fayllarni (`index.html`, `admin/`, `content/`) o'sha repositoryga yuklang

## 2-qadam: Netlify'da saytni GitHub'dan ulash

1. Netlify dashboard → **Add new site → Import an existing project**
2. GitHub repositoryingizni tanlang
3. Build sozlamalari kerak emas (statik sayt) — **Deploy** tugmasini bosing

## 3-qadam: Identity'ni yoqish

1. Netlify dashboard → saytingiz → **Site configuration → Identity**
2. **Enable Identity** tugmasini bosing
3. **Registration** bo'limida — **Invite only** ni tanlang (bu juda muhim: shu orqali faqat siz taklif qilgan odamlar ro'yxatdan o'ta oladi, link tarqalib ketsa ham boshqalar kira olmaydi)

## 4-qadam: Git Gateway'ni yoqish

1. Identity sahifasida pastga tushing → **Services → Git Gateway**
2. **Enable Git Gateway** tugmasini bosing (bu CMS'ga GitHub'ga o'zgartirish yozish huquqini beradi, sizning shaxsiy GitHub parolingizni oshkor qilmasdan)

## 5-qadam: O'zingizni birinchi admin qilib taklif qilish

1. Identity sahifasida **Invite users** tugmasini bosing
2. O'z emailingizni kiriting
3. Emailingizga link keladi — uni bosib, parol o'rnating
4. Endi `https://saytingiz.netlify.app/admin/` manziliga kiring va login qiling

## Boshqa admin qo'shish

Xuddi shu **Invite users** tugmasi orqali istalgan vaqtda yangi odamning emailini kiritib, unga ham admin huquqi berishingiz mumkin. Kimnidir olib tashlash uchun Identity ro'yxatidan foydalanuvchini o'chirasiz.

## Admin panelda nima qila olasiz

- **Loyihalar (Selected Work)** — yangi poster/loyiha qo'shish, tahrirlash, o'chirish, tartibini o'zgartirish, har biriga rasm yuklash
- **Rang sxemasi** — fon, matn va urg'u (accent) rangini o'zgartirish — bu butun saytga darhol ta'sir qiladi

Admin panelda "Save" (Saqlash) va "Publish" (Nashr qilish) tugmalarini bosganingizdan so'ng, o'zgarish to'g'ridan-to'g'ri saytga GitHub orqali yoziladi va bir necha soniyada jonli saytda ko'rinadi.

## Muhim eslatma

- `/admin/` sahifasiga har kim kira oladi, lekin **login qila olmaydi** — faqat siz taklif qilgan, parol o'rnatgan odamlar kira oladi. Shu sababli linkni kimgadir tashlab yuborsangiz ham, ular hech narsani o'zgartira olmaydi.
- Agar saytni hozircha GitHub'siz, faqat fayl sifatida ko'rmoqchi bo'lsangiz (masalan Netlify'ga drag & drop bilan) — sayt normal ishlaydi, lekin `/admin/` ishlamaydi, chunki Git Gateway'ga ulanish uchun repository kerak.

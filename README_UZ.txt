IAN MEBEL — MIJOZLAR SAYTI + ADMIN DASHBOARD (YANGILANGAN)

Fayllar:
- public/index.html : mijozlar sayti, tungi/kunduzgi rejim, mahsulot taqqoslash, konfigurator, buyurtma kuzatuvi, rasmli sharh formasi
- public/admin.html : dark admin dashboard, sotuv statistikasi, ombor, xodimlar, eksport va avtomatik chegirma qoidalari
- server.js : umumiy API va JSON ma’lumotlar bazasi
- .env.example : server maxfiy sozlamalari namunasi

Ishga tushirish:
1) Node.js 18+ o‘rnating.
2) .env.example nusxasini .env deb nomlang.
3) ADMIN_USER, ADMIN_PASSWORD_HASH, TELEGRAM_BOT_TOKEN, TELEGRAM_CHAT_ID ni sozlang.
4) npm install
5) npm start
6) Mijozlar sayti: http://localhost:3000/
   Admin: http://localhost:3000/admin.html

YANGI FUNKSIYALAR:
- Mebel konfiguratori: rang, material va o‘lcham tanlash; tanlov savatga yoziladi.
- 3D/AR: mahsulotga GLB model URL kiritilganda model-viewer orqali 3D va qo‘llab-quvvatlovchi qurilmalarda AR ochiladi. GLB fayl bo‘lmasa oddiy mahsulot rasmi ko‘rsatiladi; haqiqiy 3D model fayllari ushbu paketga kiritilmagan.
- Mebel taqqoslash: 4 tagacha mahsulotni narx, o‘lcham va material bo‘yicha solishtirish.
- Buyurtmani kuzatish: buyurtma ID orqali server holatini tekshirish.
- Rasmli sharhlar: rasm (650 KB gacha) va matn yuboriladi; admin tasdiqlaydi.
- Sotuvlar statistikasi: buyurtma soni va topshirilgan buyurtmalardan tushum.
- Ombor: mahsulot qoldig‘ini admin orqali yangilash.
- Xodimlar: login/parol bilan xodim akkauntini yaratish va faollashtirish/o‘chirish.
- Eksport: buyurtmalar CSV (Excel ochadi); PDF uchun admin sahifasida Chop etish → PDF sifatida saqlash.
- Avtomatik chegirma: qoldiq belgilangan chegaradan past bo‘lganda mahsulot narxiga bir martalik chegirma qo‘llash.

CHEKLOVLAR VA ISHLATISHGA TAYYORLASH:
- Bu yangilangan loyiha paketi, hali internetga joylanmagan. Hosting, domen, HTTPS va .env sozlamalari kerak.
- Katalog va buyurtmalar server API bilan bog‘langan, lekin savat/sevimlilar kabi ayrim mijoz sessiyasi ma’lumotlari brauzer localStorage’da qoladi.
- 3D/AR uchun har bir mahsulotga mos, litsenziyali GLB model URL kerak. AR hamma brauzer/qurilmada ishlamasligi mumkin.
- Xodim rollari hozircha asosiy darajada; nozik ruxsatlar, audit jurnali va kuchli sessiya boshqaruvi production oldidan mustahkamlanishi kerak.
- Telegram OTP oqimi ham production xavfsizlik tekshiruvidan o‘tkazilishi kerak.
- JSON faylli DB demo/kichik sinov uchun; real savdo uchun PostgreSQL, zaxira nusxa va tranzaksion ombor nazorati tavsiya qilinadi.
- Click/Payme to‘lovlari uchun merchant shartnomasi va server callback integratsiyasi alohida kerak.

XAVFSIZLIK: .env va bot tokenini hech kimga yubormang. Serverni HTTPS orqali ishlating. ADMIN_PASSWORD_HASH yaratish: node -e "console.log(require('crypto').createHash('sha256').update('YOUR_PASSWORD').digest('hex'))"

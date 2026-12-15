# Eda — shaxsiy ovqat kundaligi

Telefon uchun mos, o‘rnatiladigan web ilova prototipi. Kunlik ovqat yozuvlari va kaloriya maqsadi shu qurilmaning brauzerida saqlanadi.

## Ishga tushirish

`index.html` ni brauzerda oching. O‘rnatish (PWA), kamera orqali rasm olish va offline rejim uchun sahifani HTTPS manzilida yoki lokal web server orqali oching. Masalan, Python 3 o‘rnatilgan kompyuterda loyiha papkasida `python -m http.server 8000` buyrug‘ini bajaring, telefon va kompyuterni bir Wi-Fi tarmog‘iga ulang va telefonda `http://KOMPYUTER-IP:8000` manzilini oching.

## Hozirgi imkoniyatlar

- Kunlik kaloriya, oqsil, uglevod va yog‘ yig‘indisi
- Ovqatni qo‘lda kiritish va kundalikdan o‘chirish
- Kunlik kaloriya maqsadini sozlash
- Rasmni kamera/galereyadan tanlab ovqat yozuviga biriktirish (faqat shu sahifa davomida; rasm doimiy saqlanmaydi)
- Ma’lumotlarni qurilmadagi `localStorage` da saqlash
- PWA manifesti va offline ilova qobig‘i

## Avtomatik rasm tahlili

Ilova Food-101 toifalaridagi ovqatlarni brauzer ichida tasniflash uchun ochiq ONNX modelidan foydalanadi. Meva va sabzavotlarni aniqlash modeli birinchi marta taxminan 15 MB yuklanadi. Tayyor taom rasmlarida qo‘shimcha Food-101 modeli taxminan 95 MB yuklanishi mumkin. Rasm tahlil uchun serverga yuborilmaydi. Rasmni tahlil qilish qurilma brauzerida bajariladi. Model taom nomini taxmin qiladi; porsiya miqdori va oziq qiymatlari umumiy jadvaldan hisoblanadi va qo‘lda tekshirib tuzatilishi kerak. O‘zbek taomlari va aralash ovqatlarda aniqlik cheklangan bo‘lishi mumkin.

## Qo‘shimcha imkoniyatlar

- Yosh, jins, bo‘y, vazn, faollik va maqsadga mos taxminiy kunlik me’yor
- Kiritilgan taomlarni tahrirlash va o‘chirish
- Oylik kalendar, kunlik arxiv va haftalik statistika
- O‘zbek, rus va ingliz tilidagi asosiy ko‘rinish
- O‘rnatiladigan PWA va ilova qobig‘ini offline ochish

Yozuvlar shu qurilmaning brauzer xotirasida saqlanadi. Brauzer ma’lumotlarini tozalash yozuvlarni o‘chirishi mumkin; qurilmalararo sinxronlash mavjud emas. Oziqlanish sonlari taxminiy va tibbiy maslahat emas.

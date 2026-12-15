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

## Cheklov

Bu demo suratdan taomni yoki kaloriyani avtomatik aniqlamaydi. Buning uchun model/API xizmati va server tomondagi ulash kerak bo‘ladi. Kaloriya maqsadi va kiritilgan qiymatlar umumiy kuzatuv uchun; tibbiy tavsiya emas.

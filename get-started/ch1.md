# You Don't Know JS Yet: Get Started - 2nd Edition
# 1-Bob: JavaScript *Nima*?

Siz hali JS ni bilmaysiz. Men ham to'liq bilmayman. Hech birimiz bilmaymiz. Lekin barchamiz JS ni yaxshiroq tanishni boshlashimiz mumkin.

*You Don't Know JS Yet* (YDKJSY) seriyasining birinchi kitobining ushbu birinchi bobida biz oldinga siljish uchun asos yaratishga biroz vaqt ajratamiz. Biz tilning aslida nima ekanligi (va nima emasligi!) haqidagi ba'zi afsonalar va noto'g'ri tushunchalarni aniqlash orqali turli xil muhim background tafsilotlarini ko'rib chiqishdan boshlashimiz kerak.

Bu JS qanday tashkil etilgan va qo'llab-quvvatlanishi haqidagi identifikatsiya va jarayonga qimmatli tushuncha; barcha JS dasturchilari buni tushunishi kerak. Agar siz JS ni tanishni istasangiz, bu sayohatda birinchi qadamlarni qo'yish uchun qanday *boshlash* kerakligi.

## Ushbu Kitob Haqida

Men sayohat so'zini ta'kidlayman, chunki *JS ni bilish* manzil emas, yo'nalishdir. Siz til bilan qancha vaqt o'tkazsangiz ham, har doim o'rganish va biroz yaxshiroq tushunish uchun boshqa narsani topishingiz mumkin. Shuning uchun bu kitobni tez yutuq uchun shoshilib o'tiladigan narsa sifatida qaramang. Buning o'rniga, sabr va qat'iyat bu birinchi bir necha qadamlarni qo'yganingizda eng yaxshisidir.

Ushbu background bobdan keyin, kitobning qolgan qismi siz YDKJSY kitoblari bilan JS ni chuqur o'rganishda nimani topishingiz haqida yuqori darajadagi xaritani taqdim etadi.

Xususan, 4-bob JS tili qanday tashkil etilgan uchta asosiy ustunni aniqlaydi: scope/closure'lar, prototype'lar/object'lar va type'lar/coercion. JS keng va murakkab til bo'lib, ko'plab xususiyatlar va imkoniyatlarga ega. Lekin barcha JS ushbu uchta asosiy ustun asosida qurilgan.

Shuni yodda tutingki, bu kitob "Get Started" deb nomlangan bo'lsa ham, u **boshlang'ich/kirish kitobi sifatida mo'ljallanmagan**. Bu kitobning asosiy vazifasi sizni seriyaning qolgan qismida JS ni chuqur o'rganishga tayyorlashdir; u siz allaqachon YDKJSY da davom etishdan oldin kamida bir necha oylik tajribaga ega JS bilan tanish ekanligingizni taxmin qilgan holda yozilgan. Shunday qilib, *Get Started* dan maksimal foyda olish uchun, tajribangizni oshirish uchun JS kod yozishga ko'p vaqt ajratishingizga ishonch hosil qiling.

Agar siz allaqachon oldin ko'p JS yozgan bo'lsangiz ham, bu kitob yuzaki ko'rib chiqilmasligi yoki o'tkazib yuborilmasligi kerak; bu yerdagi materialni to'liq qayta ishlash uchun vaqtingizni oling. **Yaxshi boshlanish har doim mustahkam birinchi qadamga bog'liq.**

## Bu Nom Nima?

JavaScript nomi ehtimol eng noto'g'ri tushunilgan va xato qilingan dasturlash tili nomidir.

Bu til Java bilan bog'liqmi? Bu faqat Java uchun script shaklimi? Bu faqat scriptlar yozish uchunmi va haqiqiy dasturlar uchun emasmi?

Haqiqat shundaki, JavaScript nomi marketing hiyla-nayrangining artefaktidir. Brendan Eich birinchi marta tilni o'ylab topganida, u uni Mocha kod nomi bilan atagan. Netscape ichida LiveScript brendi ishlatilgan. Lekin tilni ommaviy ravishda nomlash vaqti kelganida, "JavaScript" ovoz oldi.

Nima uchun? Chunki bu til dastlab asosan Java dasturchilari auditoriyasiga yoqish uchun mo'ljallangan edi va chunki "script" so'zi o'sha paytda yengil dasturlarni nazarda tutish uchun mashhur edi. Bu yengil "scriptlar" veb deb ataladigan bu yangi narsadagi sahifalarga joylashtirilgan birinchi dasturlar bo'lardi!

Boshqacha qilib aytganda, JavaScript bu tilni o'sha davrdagi og'irroq va taniqli Java'ni yozishga maqbul muqobil sifatida joylashtirish urinishi bo'lgan marketing hiylasi edi. Bu oson "WebJava" deb ham atilishi mumkin edi.

JavaScript kodi va Java kodi o'rtasida ba'zi yuzaki o'xshashliklar mavjud. Bu o'xshashliklar ayniqsa umumiy ishlab chiqishdan emas, balki ikkala til ham C'dan (va ma'lum darajada C++ dan) kutilgan sintaksis kutishlariga ega dasturchilarga qaratilganidan kelib chiqadi.

Masalan, biz kod blokini boshlash uchun `{` va kod blokini tugatish uchun `}` dan foydalanamiz, xuddi C/C++ va Java kabi. Shuningdek, biz statement oxirini belgilash uchun `;` dan foydalanamiz.

Ba'zi jihatlardan, huquqiy munosabatlar sintaksisdan ham chuqurroqdir. Oracle (Sun orqali), hali ham Java'ga egalik qiladigan va boshqaradigan kompaniya, shuningdek "JavaScript" nomi uchun rasmiy savdo belgisiga ega (Netscape orqali). Bu savdo belgisi deyarli hech qachon amalga oshirilmaydi va ehtimol bu nuqtada amalga oshirilishi mumkin emas.

Shu sabablarga ko'ra, ba'zilar JavaScript o'rniga JS dan foydalanishni taklif qilishdi. Bu juda keng tarqalgan qisqartma, agar rasmiy til brendingi uchun yaxshi nomzod bo'lmasa ham. Haqiqatan ham, bu kitoblar tilga murojaat qilish uchun deyarli faqat JS dan foydalanadi.

Tilni Oracle'ga tegishli savdo belgisidan yanada uzoqlashtirib, TC39 tomonidan belgilangan va ECMA standartlari organi tomonidan rasmiylashtirilgan tilning rasmiy nomi **ECMAScript** dir. Va haqiqatan ham, 2016 yildan boshlab, rasmiy til nomi ham qayta ko'rib chiqish yili bilan qo'shimcha qo'shilgan; bu yozish paytida bu ECMAScript 2019 yoki boshqacha qisqartma ES2019.

Boshqacha qilib aytganda, sizning brauzeringizda yoki Node.js'da ishlaydigan JavaScript/JS ES2019 standartining *bir* implementatsiyasidir.

| ESLATMA: |
| :--- |
| Tilga murojaat qilish uchun "JS6" yoki "ES8" kabi atamalardan foydalanmang. Ba'zilar foydalanadi, lekin bu atamalar faqat chalkashlikni davom ettirishga xizmat qiladi. "ES20xx" yoki shunchaki "JS" - siz ushbu amal qilishingiz kerak. |

Siz uni JavaScript, JS, ECMAScript yoki ES2019 deb atasangiz ham, bu aniqki Java tilining varianti emas!

> "Java, JavaScript uchun ham, hamster uchun ham." --Jeremy Keith, 2009

## Til Spetsifikatsiyasi

Men TC39, JS ni boshqaradigan texnik boshqaruv qo'mitasini eslatib o'tdim. Ularning asosiy vazifasi til uchun rasmiy spetsifikatsiyani boshqarishdir. Ular kelishilgan har qanday o'zgarishlarni ovoz berish uchun muntazam ravishda yig'ilishadi va keyin ularni standartlar tashkiloti ECMA ga taqdim etishadi.

JS ning sintaksisi va xatti-harakati ES spetsifikatsiyasida aniqlanadi.

ES2019 1995 yilda JS paydo bo'lganidan beri 10-chi asosiy raqamlangan spetsifikatsiya/qayta ko'rib chiqish hisoblanadi, shuning uchun ECMA tomonidan joylashtirilgan spetsifikatsiyaning rasmiy URL manzilida siz "10.0" ni topasiz:

https://www.ecma-international.org/ecma-262/10.0/

TC39 qo'mitasi vebga sarmoya kiritilgan kompaniyalarning keng qismidan 50 dan 100 gacha turli xil odamlardan iborat, masalan brauzer ishlab chiqaruvchilari (Mozilla, Google, Apple) va qurilma ishlab chiqaruvchilari (Samsung va boshqalar). Qo'mita a'zolarining barchasi ko'ngillilar, garchi ularning ko'pchiligi bu kompaniyalarning xodimlari bo'lsa ham va shuning uchun qo'mitadagi vazifalari uchun qisman kompensatsiya olishlari mumkin.

TC39 odatda har ikkinchi oyda, odatda uch kun davomida yig'iladi, oxirgi yig'ilishdan beri a'zolar tomonidan bajarilgan ishlarni ko'rib chiqish, muammolarni muhokama qilish va takliflar bo'yicha ovoz berish uchun. Yig'ilish joylari mezbon bo'lishga tayyor a'zo kompaniyalar o'rtasida almashinadi.

Barcha TC39 takliflari besh bosqichli jarayondan o'tadi—albatta, biz dasturchilarmiz, shuning uchun u 0-asosli!—0-bosqichdan 4-bosqichgacha. Bosqich jarayoni haqida ko'proq bu yerda o'qishingiz mumkin: https://tc39.es/process-document/

0-bosqich taxminan, TC39 da kimdir bu munosib g'oya deb hisoblab, uni qo'llab-quvvatlash va ustida ishlashni rejalashtiradi degani. Bu degani, TC39 a'zosi bo'lmagan kishilar ijtimoiy tarmoqlar yoki blog postlari kabi norasmiy vositalar orqali "taklif qilgan" ko'plab g'oyalar aslida "0-bosqichdan oldingi". Taklifni rasmiy ravishda "0-bosqich" deb hisoblash uchun TC39 a'zosini uni qo'llab-quvvatlashga jalb qilishingiz kerak.

Taklif "4-bosqich" statusiga erishgach, u tilning keyingi yillik qayta ko'rib chiqishiga kiritilishi mumkin. Taklifning bu bosqichlardan o'tishi bir necha oydan bir necha yilgacha vaqt olishi mumkin.

Barcha takliflar TC39 ning Github repozitoriyasida ochiq boshqariladi: https://github.com/tc39/proposals

Har kim, TC39 da bo'lsin yoki yo'q bo'lsin, bu ommaviy muhokamalar va takliflar ustida ishlash jarayonlarida qatnashishi mumkin. Biroq, faqat TC39 a'zolari yig'ilishlarda qatnashishi va takliflar va o'zgarishlar bo'yicha ovoz berishi mumkin. Shunday qilib, amalda TC39 a'zosining ovozi JS qayerga borishida katta ahamiyatga ega.

Ba'zi o'rnatilgan va tinimsiz davom ettirilgan afsonaga zid ravishda, yovvoyi tabiatda JavaScript ning bir nechta versiyasi *yo'q*. Faqat **bitta JS** bor, TC39 va ECMA tomonidan qo'llab-quvvatlanadigan rasmiy standart.

2000-yillarning boshlarida, Microsoft "JScript" deb ataladigan fork qilingan va teskari muhandislik qilingan (va to'liq mos kelmaydigan) JS versiyasini qo'llab-quvvatlaganda, qonuniy ravishda JS ning "bir nechta versiyasi" mavjud edi. Lekin o'sha kunlar o'tib ketdi. Bugungi kunda JS haqida bunday da'volarni ilgari surish eskirgan va noto'g'ri.

Barcha asosiy brauzerlar va qurilma ishlab chiqaruvchilari o'zlarining JS implementatsiyalarini ushbu yagona markaziy spetsifikatsiyaga mos holda saqlash majburiyatini oldilar. Albatta, engine'lar xususiyatlarni turli vaqtlarda amalga oshiradi. Lekin hech qachon v8 engine'i (Chrome'ning JS engine'i) belgilangan xususiyatni SpiderMonkey engine'iga (Mozilla'ning JS engine'iga) nisbatan boshqacha yoki mos kelmaydigan tarzda amalga oshirmasligi kerak.

Bu sizning **bitta JS** ni o'rganishingiz va hamma joyda o'sha JS'ga ishonishingiz mumkinligini anglatadi.

### Veb Hamma Narsani (JS Haqida) Boshqaradi

JS ishlaydigan muhitlar massivi doimiy ravishda kengayib borayotgan bo'lsa-da (brauzerlardan, serverlar (Node.js), robotlar, lampochkalar va h.k.), JS ni boshqaradigan yagona muhit veb hisoblanadi. Boshqacha qilib aytganda, JS veb brauzerlar uchun qanday amalga oshirilishi, amalda, ahamiyatga ega bo'lgan yagona haqiqatdir.

Asosan, spetsifikatsiyada aniqlangan JS va brauzer asosidagi JS engine'larida ishlaydigan JS bir xil. Lekin hisobga olinishi kerak bo'lgan ba'zi farqlar mavjud.

Ba'zan JS spetsifikatsiyasi ba'zi yangi yoki yaxshilangan xatti-harakatni buyuradi, lekin bu brauzer asosidagi JS engine'larida qanday ishlashi bilan aniq mos kelmaydi. Bunday nomuvofiqlik tarixiy: JS engine'lari veb kontent tomonidan ishonilgan xususiyatlarning burchak holatlarida 20+ yillik kuzatish mumkin bo'lgan xatti-harakatlarga ega bo'lgan. Shu sababli, ba'zan JS engine'lari spetsifikatsiya buyurgan o'zgarishga mos kelishdan bosh tortadilar, chunki bu veb kontentni buzadi.

Bunday hollarda, ko'pincha TC39 orqaga qaytadi va shunchaki spetsifikatsiyani veb haqiqatiga mos keltirishni tanlaydi. Masalan, TC39 Array'lar uchun `contains(..)` method'ini qo'shishni rejalashtirgan, lekin bu nom ba'zi saytlarda hali ham foydalanilayotgan eski JS framework'lari bilan to'qnashuvga kelganligi aniqlandi, shuning uchun ular nomni to'qnashuvsiz `includes(..)` ga o'zgartirishdi. Xuddi shu narsa "smooshgate" deb nomlangan komedik/fojiali JS *hamjamiyat inqirozi* bilan sodir bo'ldi, bu erda rejalashtirilgan `flatten(..)` method'i oxir-oqibat `flat(..)` ga o'zgartirildi.

Lekin vaqti-vaqti bilan, TC39 brauzer asosidagi JS engine'lari hech qachon mos kelishi ehtimoli kam bo'lsa ham, spetsifikatsiya ba'zi nuqtada mustahkam turishi kerak deb qaror qiladi.

Yechim? B ilovasi, "Veb Brauzerlar uchun Qo'shimcha ECMAScript Xususiyatlari".[^specApB] JS spetsifikatsiyasi rasmiy JS spetsifikatsiyasi va vebdagi JS haqiqati o'rtasidagi har qanday ma'lum nomuvofiqliklarni batafsil bayon qilish uchun ushbu ilovani o'z ichiga oladi. Boshqacha qilib aytganda, bular *faqat* veb JS uchun ruxsat etilgan istisnolar; boshqa JS muhitlari qonun harfiga amal qilishi kerak.

B.1 va B.2 bo'limlari veb JS'ga kiritilgan JS ga *qo'shimchalar* (sintaksis va API'lar) ni qamrab oladi, yana tarixiy sabablarga ko'ra, lekin TC39 JS'ning asosida rasmiy ravishda aniqlashni rejalashtirmaydi. Misollar `0`-prefiks oktal literallar, global `escape(..)` / `unescape(..)` utility'lari, `anchor(..)` va `blink()` kabi String "helper"lari va RegExp `compile(..)` method'ini o'z ichiga oladi.

B.3 bo'limi kod ham veb, ham veb bo'lmagan JS engine'larida ishlashi mumkin bo'lgan ba'zi to'qnashuvlarni o'z ichiga oladi, lekin xatti-harakat *kuzatish mumkin* bo'lgan tarzda farq qilishi mumkin, bu esa turli natijalarga olib keladi. Ro'yxatdagi o'zgarishlarning aksariyati kod strict rejimda ishlaganda erta xatolar sifatida belgilangan vaziyatlarni o'z ichiga oladi.

B ilovasi *tuzoqlar* ga juda tez-tez duch kelmasligiga qaramay, kelajakda xavfsiz bo'lish uchun bu konstruktsiyalardan qochish hali ham yaxshi fikr. Iloji boricha, JS spetsifikatsiyasiga amal qiling va faqat ma'lum JS engine muhitlarida qo'llaniladi xatti-harakatga ishonmang.

### Hamma (Veb) JS Emas...

Bu kod JS dasturimi?

```js
alert("Hello, JS!");
```

Narsalarga qanday qarashingizga bog'liq. Bu yerda ko'rsatilgan `alert(..)` function'i JS spetsifikatsiyasiga kiritilmagan, lekin u barcha veb JS muhitlarida *mavjud*. Shunga qaramay, siz uni B ilovasida topa olmaysiz, nima gap?

Turli xil JS muhitlari (brauzer JS engine'lari, Node.js va h.k.) sizning JS dasturlaringizning global scope'iga sizga muhit-spetsifik imkoniyatlarni beradigan API'larni qo'shadi, masalan foydalanuvchining brauzerida alert-uslubidagi qutini ko'rsatish qobiliyati.

Aslida, `fetch(..)`, `getCurrentLocation(..)` va `getUserMedia(..)` kabi JS ko'rinishidagi API'larning keng doirasi barchasi JS'ga o'xshagan veb API'lardir. Node.js'da biz turli o'rnatilgan module'lardan yuzlab API method'lariga kirishimiz mumkin, masalan `fs.write(..)`.

Yana bir keng tarqalgan misol `console.log(..)` (va barcha boshqa `console.*` method'lari!). Bular JS'da ko'rsatilmagan, lekin ularning universal foydaliligi tufayli deyarli har bir JS muhiti tomonidan taxminan kelishilgan konsensusga ko'ra aniqlanadi.

Shunday qilib, `alert(..)` va `console.log(..)` JS tomonidan aniqlanmagan. Lekin ular JS'ga *o'xshaydi*. Ular function'lar va object method'lari va ular JS sintaksis qoidalariga bo'ysunadi. Ularning orqasidagi xatti-harakatlar JS engine'ini ishga tushiruvchi muhit tomonidan boshqariladi, lekin yuzasida ular JS maydonida o'ynash uchun aniq JS'ga bo'ysunishi kerak.

Odamlar "JS juda nomuvofiq!" da'volari bilan shikoyat qiladigan ko'plab cross-browser farqlari aslida JS'ning o'zi qanday ishlashida emas, balki o'sha muhit xatti-harakatlari qanday ishlashidagi farqlarga bog'liq.

Shunday qilib, `alert(..)` chaqiruvi JS *hisoblanadi*, lekin `alert` ning o'zi aslida faqat mehmon, rasmiy JS spetsifikatsiyasining bir qismi emas.

### Bu Har Doim JS Emas

Brauzeringizning Developer Tools (yoki Node) da console/REPL (Read-Evaluate-Print-Loop) dan foydalanish birinchi qarashda juda oddiy JS muhiti kabi tuyuladi. Lekin aslida unday emas.

Developer Tools bu... dasturchlar uchun vositalar. Ularning asosiy maqsadi dasturchilarga hayotni osonlashtirish. Ular DX (Developer Experience) ni birinchi o'ringa qo'yadi. Bunday vositalarning maqsadi qat'iy-spec JS xatti-harakatining barcha nozik tomonlarini aniq va toza aks ettirishdir *emas*. Shunday qilib, agar siz console'ni *toza* JS muhiti sifatida ko'rib chiqsangiz, "tuzoq" sifatida harakat qilishi mumkin bo'lgan ko'plab g'alati xususiyatlar mavjud.

Aytgancha, bu qulaylik yaxshi narsa! Men Developer Tools dasturchilarga hayotni osonlashtirishidan xursandman! Bizda o'zgaruvchilar/property'larni avtomatik to'ldirish kabi yaxshi UX jozibasi borligidan xursandman. Men shunchaki ta'kidlab o'tyapmanki, biz bunday vositalardan JS dasturlari boshqariladigan usulga *har doim* qat'iy rioya qilishini kutolmaymiz va kutmasligimiz kerak, chunki bu vositalarning maqsadi shu emas.

Bunday vositalar brauzerdan brauzerga xatti-harakatda farq qilganligi va ular o'zgarganligi sababli (ba'zan juda tez-tez), men bu matnda aniq tafsilotlarning hech birini "hardcode" qilmayman, bu esa bu kitob matnining tezda eskirishini ta'minlaydi.

Lekin men ulardan foydalanish paytida native JS xatti-harakatini taxmin qilmaslik haqidagi fikrimni mustahkamlash uchun turli JS console muhitlarida turli nuqtalarda to'g'ri bo'lgan g'alati xususiyatlarning ba'zi misollariga ishora qilaman:

* Console'ning yuqori darajadagi "global scope" da `var` yoki `function` e'loni haqiqatan ham real global o'zgaruvchi (va oynali `window` property'si va aksincha!) yaratadimi.

* Yuqori darajadagi "global scope" da bir nechta `let` va `const` e'lonlari bilan nima sodir bo'ladi.

* Bir satr kiritishda (keyin `<enter>` ni bosganda) `"use strict";` .js faylining birinchi satrida bo'lgani kabi, o'sha console sessiyasining qolgan qismi uchun strict rejimni yoqadimi, shuningdek siz "birinchi satr" dan tashqarida `"use strict";` dan foydalanishingiz va o'sha sessiya uchun strict rejimni yoqishingiz mumkinmi.

* Non-strict rejimida `this` default-binding function chaqiruvlari uchun qanday ishlaydi va ishlatilgan "global object" kutilgan global o'zgaruvchilarni o'z ichiga oladimi.

* Hoisting (2-kitobga qarang, *Scope & Closures*) bir nechta satr kiritishlar bo'ylab qanday ishlaydi.

* ...va yana bir nechtalari

Developer console kiritgan kodingizni JS engine .js faylni boshqargani bilan bir xil tarzda boshqaradigan JS compiler bo'lib ko'rsatishga urinmaydi. U sizga bir nechta satr kodni tezda kiritish va natijalarni darhol ko'rishni osonlashtirishga urinmoqda. Bular butunlay boshqa foydalanish holatlari va shuning uchun, bitta vositadan ikkalasini ham teng darajada boshqarishini kutish asossiz.

Developer console'da ko'rgan xatti-harakatni JS semantikasining *aniq* harfma-harf ifodalashi sifatida ishonmang; buning uchun spetsifikatsiyani o'qing. Buning o'rniga, console'ni "JS-do'st" muhit sifatida tasavvur qiling. Bu o'z-o'zidan foydali.

## Ko'p Yuzlar

Dasturlash tili kontekstida "paradigma" atamasi kodni strukturalashga keng (deyarli universal) fikrlash va yondashuvni anglatadi. Paradigma ichida dasturlarni ajratib turadigan uslub va shaklning son-sanoqsiz o'zgarishlari mavjud, shu jumladan har qanday berilgan kodda o'zining noyob imzosini qoldiradigan son-sanoqsiz turli xil kutubxonalar va framework'lar.

Lekin dasturning individual uslubi qanday bo'lishidan qat'i nazar, paradigmalar atrofidagi katta manzara bo'linmalari deyarli har doim har qanday dasturga birinchi qarashda aniq bo'ladi.

Odatiy paradigma darajasidagi kod toifalari protsedural, object-oriented (OO/class'lar) va funktsional (FP) ni o'z ichiga oladi:

* Protsedural uslub kodni yuqoridan pastga, oldindan belgilangan operatsiyalar to'plami orqali chiziqli taraqqiyot bilan tartibga soladi, odatda proceduralar deb ataladigan bog'liq birliklar birga yig'iladi.

* OO uslubi mantiq va ma'lumotlarni class'lar deb ataladigan birliklarga birga yig'ish orqali kodni tartibga soladi.

* FP uslubi kodni function'larga (proceduralardan farqli o'laroq toza hisob-kitoblar) va o'sha function'larning qiymatlar sifatida moslashuvlariga tartibga soladi.

Paradigmalar na to'g'ri, na noto'g'ri. Ular dasturchilarga muammolar va yechimlar, kodlarini qanday strukturalash va qo'llab-quvvatlashga yaqinlashishda yo'l-yo'riq beradigan va shakllantiradig an yo'nalishlardir.

Ba'zi tillar bitta paradigmaga kuchli moyil—C protsedural, Java/C++ deyarli butunlay class yo'naltirilgan va Haskell to'liq FP.

Lekin ko'plab tillar turli paradigmalardan kelishi va hatto ulardan aralashtirilishi mumkin bo'lgan kod namunalarini ham qo'llab-quvvatlaydi. "Ko'p-paradigmali tillar" deb ataladigan tillar yakuniy moslashuvchanlikni taklif etadi. Ba'zi hollarda, bitta dasturda hatto bu paradigmalarning ikki yoki undan ortiq ifodalari yonma-yon o'tirishi mumkin.

JavaScript mutlaqo ko'p-paradigmali til hisoblanadi. Siz protsedural, class-orientatsiyalangan yoki FP-uslubidagi kodni yozishingiz mumkin va bu qarorlarni qator-qator asosida qabul qilishingiz mumkin, barchasi yoki hech narsa tanloviga majbur bo'lmasdan.

## Orqaga va Oldinga

JavaScript'ni boshqaradigan eng asosiy printsiplardan biri *orqaga mos kelish* (backwards compatibility) ni saqlashdir. Ko'pchilik ushbu atamaning ta'siridan chalkashadi va ko'pincha uni tegishli, lekin boshqa atama bilan - *oldinga mos kelish* (forwards compatibility) bilan aralashtirib yuboradi.

Keling, haqiqatni aniqlab olaylik.

Orqaga mos kelish degani, biror narsa to'g'ri JS sifatida qabul qilingandan so'ng, tilning kelajakdagi o'zgarishi ushbu kodni yaroqsiz JS'ga aylantirmaydi degan ma'noni anglatadi. 1995-yilda yozilgan kod - qanchalik oddiy yoki cheklangan bo'lmasin! - bugungi kunda ham ishlashi kerak. TC39 a'zolari ko'pincha e'lon qilganidek, "biz vebni buzmaymiz!"

Fikr shundan iboratki, JS dasturchilari o'z kodlari brauzer yangilanishi chiqarilgani uchun kutilmaganda ishdan chiqmasligiga ishonch bilan kod yozishlari mumkin. Bu dastur uchun JS'ni tanlash qarorini kelajakda ko'p yillar davomida yanada oqilona va xavfsiz investitsiyaga aylantiradi.

Bu "kafolat" kichik narsa emas. Orqaga mos kelishni saqlash, tilning deyarli 25 yillik tarixida cho'zilgan holda, ulkan yuk va bir qator noyob muammolarni yaratadi. Hisoblash sohasida orqaga mos kelishga bunday sodiqlikka doir ko'plab boshqa misollarni topish qiyin.

Ushbu printsipga yopishib olishning xarajatlari e'tiborsiz qoldirilmasligi kerak. Bu tilni o'zgartirish yoki kengaytirishni kiritish uchun juda yuqori chegara yaratadi; har qanday qaror amalda doimiy, xatolar va hamma narsa bilan birgalikda bo'ladi. U JS'da bo'lgandan so'ng, uni olib tashlash mumkin emas, chunki u dasturlarni buzishi mumkin, hatto biz uni haqiqatan ham olib tashlamoqchi bo'lsak ham!

Ushbu qoidadan ba'zi kichik istisnolar mavjud. JS'da ba'zi orqaga mos kelmaydigan o'zgarishlar bo'lgan, lekin TC39 buni amalga oshirishda juda ehtiyotkor. Ular bunday buzilishning ta'sirini baholash uchun vebdagi mavjud kodni (brauzer ma'lumotlarini yig'ish orqali) o'rganadilar va brauzerlar oxir-oqibat juda kichik miqyosdagi buzilish uchun foydalanuvchilardan kelgan issiqlikni qabul qilishga tayyor yoki yo'qligiga qaror qiladilar va ovoz berishadi, bu ko'plab saytlar (va foydalanuvchilar) uchun tilning ba'zi jihatlarini tuzatish yoki yaxshilashning afzalliklari bilan taqqoslanadi.

Bunday o'zgarishlar kamdan-kam uchraydi va deyarli har doim ko'plab saytlarda kuzatilishi dargumon bo'lgan foydalanish burchak holatlarida bo'ladi.

*Orqaga mos kelish* ni uning hamkori - *oldinga mos kelish* bilan solishtiring. Oldinga mos kelish dasturda tilning yangi qo'shimchasini kiritish, agar u eski JS dvigatelida ishlatilsa, dasturning buzilishiga olib kelmasligini anglatadi. **JS oldinga mos kelmaydi**, ko'pchilik buni xohlashiga qaramay va hatto u shunday deb noto'g'ri afsonaga ishonishiga qaramay.

Aksincha, HTML va CSS oldinga mos keladi, lekin orqaga mos kelmaydi. Agar siz 1995-yilda yozilgan HTML yoki CSS'ni topib qazib olsangiz, bugungi kunda u ishlamasligi (yoki bir xil ishlamasligi) mutlaqo mumkin. Lekin, agar siz 2010-yildagi brauzerda 2019-yildan yangi funksiyani ishlatsangiz, sahifa "buzilmagan" - tan olinmagan CSS/HTML o'tkazib yuboriladi, CSS/HTML'ning qolgan qismi esa tegishli ravishda qayta ishlanadi.

Oldinga mos kelishning dasturlash tili dizayniga kiritilishi maqsadga muvofiq bo'lib tuyulishi mumkin, lekin buni amalga oshirish odatda amaliy emas. Markup (HTML) yoki styling (CSS) tabiatan deklarativ, shuning uchun tan olinmagan deklaratsiyalarni "o'tkazib yuborish" boshqa tan olingan deklaratsiyalarga minimal ta'sir bilan ancha oson.

Lekin agar dasturlash tili dvigateli o'zi tushunmaydigan statement'larni (yoki hatto expression'larni!) tanlab o'tkazib yuborsa, tartibsizlik va noaniqlik yuzaga keladi, chunki dasturning keyingi qismi o'tkazib yuborilgan qism qayta ishlanishini kutmaganligiga ishonch hosil qilish mumkin emas.

JS oldinga mos kelmasa ham va bo'lishi ham mumkin emas, JS'ning orqaga mos kelishini tan olish muhimdir, shu jumladan vebga doimiy foyda va natijada JS'ga qo'yadigan cheklovlar va qiyinchiliklarni ham.

### Bo'shliqlarni Sakrash

JS oldinga mos kelmasligi, siz yozishingiz mumkin bo'lgan to'g'ri JS kodi va saytingiz yoki ilovangiz qo'llab-quvvatlashi kerak bo'lgan eng eski dvigatel o'rtasida har doim bo'shliq potentsiali mavjudligini anglatadi. Agar siz 2016-yildagi dvigatelda ES2019 funksiyasidan foydalanadigan dasturni ishga tushirsangiz, dasturning buzilishi va ishdan chiqishini ko'rishingiz ehtimoli juda yuqori.

Agar funksiya yangi sintaksis bo'lsa, dastur umuman to'liq kompilyatsiya qilinmaydi va ishlamaydi, odatda sintaksis xatosini chiqaradi. Agar funksiya API bo'lsa (masalan, ES6'ning `Object.is(..)`), dastur ma'lum nuqtagacha ishlashi mumkin, lekin keyin runtime exception'ni chiqaradi va noma'lum API'ga havolaga duch kelganda to'xtaydi.

Bu JS dasturchilari har doim taraqqiyot sur'atidan orqada qolishlari kerakligini, faqat qo'llab-quvvatlashlari kerak bo'lgan eng eski JS dvigatel muhitlarining orqada qolgan qismidagi koddan foydalanishlari kerakligini anglatadimi? Yo'q!

Lekin bu JS dasturchilari ushbu bo'shliqni bartaraf etish uchun maxsus ehtiyot bo'lishlari kerakligini anglatadi.

Yangi va mos kelmaydigan sintaksis uchun yechim transpiling hisoblanadi. Transpiling - bu dasturning manba kodini bir shakldan boshqasiga o'zgartirish uchun vositadan foydalanishni tasvirlash uchun sun'iy va hamjamiyat tomonidan ixtiro qilingan atama (lekin hali ham matnli manba kod sifatida). Odatda, sintaksisga tegishli oldinga mos kelish muammolari transpiler (eng keng tarqalgani Babel (https://babeljs.io)) yordamida yangi JS sintaksis versiyasidan ekvivalent eski sintaksisga o'tkazish orqali hal qilinadi.

Masalan, dasturchi quyidagicha kod parchasi yozishi mumkin:

```js
if (something) {
    let x = 3;
    console.log(x);
}
else {
    let x = 4;
    console.log(x);
}
```

Bu kod ushbu ilova uchun manba kod daraxtida qanday ko'rinishga ega bo'ladi. Lekin ommaviy veb-saytga joylashtirish uchun fayl(lar)ni ishlab chiqarishda, Babel transpiler ushbu kodni quyidagicha ko'rinishga o'zgartirishi mumkin:

```js
var x$0, x$1;
if (something) {
    x$0 = 3;
    console.log(x$0);
}
else {
    x$1 = 4;
    console.log(x$1);
}
```

Asl parchasida `if` va `else` clauselarining ikkalasida ham bir-biriga xalaqit bermaydigan block-scoped `x` variable'larni yaratish uchun `let` dan foydalanilgan. Babel ishlab chiqarishi mumkin bo'lgan ekvivalent dastur (minimal qayta ishlash bilan) shunchaki ikkita turli variable'ni noyob nomlar bilan nomlashni tanlaydi va bir xil xalaqit bermaydigan natijani hosil qiladi.

| ESLATMA: |
| :--- |
| `let` kalit so'zi ES6'da (2015-yilda) qo'shilgan. Transpiling'ning oldingi misoli faqat ilova pre-ES6 qo'llab-quvvatlovchi JS muhitda ishlashi kerak bo'lgan taqdirdagina qo'llanilishi kerak edi. Bu yerdagi misol faqat tasvirni soddalashtirish uchun. ES6 yangi bo'lganida, bunday transpilation'ga ehtiyoj juda keng tarqalgan edi, lekin 2020-yilda pre-ES6 muhitlarini qo'llab-quvvatlashga ehtiyoj ancha kamroq uchraydi. Transpilation uchun ishlatiladigan "target" shuning uchun sayt/ilova uchun ba'zi eski brauzer/dvigatelni qo'llab-quvvatlashni to'xtatish qarorlari qabul qilingandagina yuqoriga siljiydigon sirg'aluvchan oyna hisoblanadi. |

Siz hayron bo'lishingiz mumkin: yangi sintaksis versiyasidan eskisiga o'zgartirish uchun vositadan foydalanishning qiyinchiligiga nima uchun boramiz? Biz shunchaki ikkita variable'ni yozib, `let` kalit so'zidan foydalanishni o'tkazib yubora olmaymizmi? Sababi, dasturchilarga JS'ning eng so'nggi versiyasidan foydalanishlari qat'iy tavsiya etiladi, shunda ularning kodi toza bo'ladi va o'z g'oyalarini eng samarali tarzda etkazadi.

Dasturchilar toza, yangi sintaksis shakllarini yozishga e'tibor qaratishlari kerak va vositalar ushbu kodning oldinga mos keladigan versiyasini ishlab chiqarish g'amini olsin, bu eng eski qo'llab-quvvatlanadigan JS dvigatel muhitlarida joylashtirish va ishga tushirishga mos keladi.

### Bo'shliqlarni To'ldirish

Agar oldinga mos kelish muammosi yangi sintaksisga emas, balki yaqinda qo'shilgan etishmayotgan API methodiga tegishli bo'lsa, eng keng tarqalgan yechim ushbu etishmayotgan API method uchun ta'rif berish bo'lib, u eski muhit uni native tarzda aniqlagan kabi o'rnida turadi va harakat qiladi. Bu pattern polyfill (aka "shim") deb ataladi.

Ushbu kodni ko'rib chiqing:

```js
// getSomeRecords() returns us a promise for some
// data it will fetch
var pr = getSomeRecords();

// show the UI spinner while we get the data
startSpinner();

pr
.then(renderRecords)   // render if successful
.catch(showError)      // show an error if not
.finally(hideSpinner)  // always hide the spinner
```

Bu kod ES2019 funksiyasidan, promise prototype'dagi `finally(..)` methodidan foydalanadi. Agar bu kod pre-ES2019 muhitida ishlatilsa, `finally(..)` methodi mavjud bo'lmaydi va xato yuzaga keladi.

Pre-ES2019 muhitlarida `finally(..)` uchun polyfill quyidagicha ko'rinishga ega bo'lishi mumkin:

```js
if (!Promise.prototype.finally) {
    Promise.prototype.finally = function f(fn){
        return this.then(
            function t(v){
                return Promise.resolve( fn() )
                    .then(function t(){
                        return v;
                    });
            },
            function c(e){
                return Promise.resolve( fn() )
                    .then(function t(){
                        throw e;
                    });
            }
        );
    };
}
```

| OGOHLANTIRISH: |
| :--- |
| Bu faqat `finally(..)` uchun asosiy (to'liq spec'ga mos kelmaydigan) polyfill'ning oddiy tasviridir. Ushbu polyfill'ni kodingizda ishlatmang; iloji boricha har doim ishonchli, rasmiy polyfill'dan foydalaning, masalan ES-Shim'dagi polyfill'lar/shim'lar to'plami. |

`if` statement'i polyfill ta'rifini himoya qiladi va uni JS dvigateli allaqachon ushbu methodini aniqlagan har qanday muhitda ishga tushishiga yo'l qo'ymaydi. Eski muhitlarda polyfill aniqlanadi, lekin yangi muhitlarda `if` statement'i jimgina o'tkazib yuboriladi.

Babel kabi transpilerlar odatda sizning kodingizga qaysi polyfill'lar kerakligini aniqlaydi va ularni avtomatik ravishda taqdim etadi. Lekin ba'zida siz ularni aniq ravishda kiritish/aniqlash kerak bo'lishi mumkin, bu biz hozirgina ko'rib chiqqan parchasiga o'xshash ishlaydi.

Har doim o'z g'oyalari va niyatlarini samarali etkazish uchun eng mos funksiyalardan foydalangan holda kod yozing. Umuman olganda, bu eng so'nggi barqaror JS versiyasidan foydalanishni anglatadi. Sintaksis/API bo'shliqlari uchun qo'lda sozlashga harakat qilib, kodning o'qilishiga salbiy ta'sir qilishdan saqlaning. Buning uchun vositalar mavjud!

Transpilation va polyfilling tilda eng so'nggi barqaror funksiyalardan foydalanadigan kod va sayt yoki ilova hali ham qo'llab-quvvatlashi kerak bo'lgan eski muhitlar o'rtasidagi ushbu bo'shliqni bartaraf etish uchun ikkita juda samarali texnika hisoblanadi. JS takomillashishni to'xtatmaydi, shuning uchun bo'shliq hech qachon yo'qolmaydi. Ikkala texnika ham har bir JS loyihasining kelajakdagi ishlab chiqarish zanjirining standart qismi sifatida qabul qilinishi kerak.

## Interpretatsiyada Nima Bor?

JS'da yozilgan kod uchun uzoq vaqtdan beri bahslashiladigan savol: u talqin qilingan skriptmi yoki kompilyatsiya qilingan dasturmi? Ko'pchilik fikri JS talqin qilinadigan (scripting) til ekanligiga o'xshaydi. Lekin haqiqat bundan murakkabroq.

Dasturlash tillari tarixining ko'p qismida "talqin qilinadigan" tillar va "scripting" tillar o'zlarining kompilyatsiya qilingan hamkasblari bilan solishtirganda pastroq darajali deb qaralgan. Buning sabablari ko'p, shu jumladan ishlash optimalligining etishmasligiga doir tasavvur, shuningdek ba'zi til xususiyatlariga yoqmaslik, masalan scripting tillar odatda "yanada etuk" statik tarzda yozilgan tillar o'rniga dinamik typingdan foydalanadi.

"Kompilyatsiya qilingan" deb hisoblangan tillar odatda dasturning keyinchalik bajarilishi uchun tarqatiladigan ko'chma (binary) ifodasini ishlab chiqaradi. Biz JS bilan bunday modelni haqiqatan ham kuzatmaganimiz sababli (biz binary shaklni emas, manba kodini tarqatamiz), ko'pchilik bu JS'ni ushbu kategoriyadan chiqarib tashlaydi deb da'vo qiladi. Aslida, dasturning "bajariladigan" shakli uchun tarqatish modeli oxirgi bir necha o'n yillikda keskin ravishda xilma-xilroq va kamroq ahamiyatli bo'lib qoldi; ko'rib turgan savolga nisbatan, dasturning qaysi shakli aylanib yurilishi endi unchalik muhim emas.

Noto'g'ri ma'lumotlangan bu da'volar va tanqidlar bir chetga surilib qo'yilishi kerak. JS talqin qilinadigan yoki kompilyatsiya qilinadigan bo'lishining aniq tasviriga ega bo'lish muhimligining haqiqiy sababi xatolarning qanday qayta ishlanishi tabiati bilan bog'liq.

Tarixan, skript yoki talqin qilinadigan tillar umuman yuqoridan pastga va qatorma-qator tarzda bajarilgan; odatda ijro boshlanishidan oldin dasturni qayta ishlash uchun dastlabki o'tish mavjud emas (1-rasmga qarang).

<figure>
    <img src="images/fig1.png" width="650" alt="Interpreting a script to execute it" align="center">
    <figcaption><em>Fig. 1: Interpreted/Scripted Execution</em></figcaption>
    <br><br>
</figure>

Skript yoki talqin qilinadigan tillarda dasturning 5-qatoridagi xato 1-4-qatorlar allaqachon bajarilgunga qadar topilmaydi. Shunisi e'tiborga loyiqki, 5-qatordagi xato runtime holatiga, masalan ba'zi variable yoki qiymat operatsiya uchun mos bo'lmagan qiymatga ega bo'lishiga yoki ushbu qatordagi noto'g'ri shakllangan statement/commandga bog'liq bo'lishi mumkin. Kontekstga qarab, xatolar bilan ishlashni xato yuz beradigan qatorga kechiktirish istiqbolli yoki istiqbolsiz ta'sir bo'lishi mumkin.

Buni har qanday ijro sodir bo'lishidan oldin qayta ishlash bosqichidan (odatda, parsing deb ataladi) o'tadigan tillar bilan solishtiring, 2-rasmda ko'rsatilganidek:

<figure>
    <img src="images/fig2.png" width="650" alt="Parsing, compiling, and executing a program" align="center">
    <figcaption><em>Fig. 2: Parsing + Compilation + Execution</em></figcaption>
    <br><br>
</figure>

Ushbu qayta ishlash modelida 5-qatordagi yaroqsiz command (masalan, buzilgan sintaksis) har qanday ijro boshlanishidan oldin parsing fazasida ushlanadi va dasturning hech bir qismi ishlamaydi. Sintaksis (yoki boshqacha "statik") xatolarni ushlash uchun, umuman olganda, har qanday halokatli qisman bajarilishdan oldin ular haqida bilish afzalroqdir.

Xo'sh, "parsing qilingan" tillarda "kompilyatsiya qilingan" tillar bilan umumiy nima bor? Birinchidan, barcha kompilyatsiya qilingan tillar parsing qilinadi. Shunday qilib, parsing qilingan til allaqachon kompilyatsiya qilinish yo'lida ancha oldinga ketgan. Klassik kompilyatsiya nazariyasida, parsing'dan keyingi oxirgi qolgan qadam kod generatsiyasidir: bajariladigan shaklni ishlab chiqarish.

Har qanday manba dastur to'liq parsing qilingandan so'ng, uning keyingi bajarilishi, qandaydir shaklda yoki uslubda, dasturning parsing qilingan shaklidan - odatda Abstract Syntax Tree (AST) deb ataladigan - ushbu bajariladigan shaklga tarjimani o'z ichiga olishi juda keng tarqalgan.

Boshqacha qilib aytganda, parsing qilingan tillar odatda bajarilishidan oldin kod generatsiyasini ham amalga oshiradi, shuning uchun ular ruh jihatidan kompilyatsiya qilingan tillar deyish unchalik katta kengayish emas.

JS manba kodi bajarilishidan oldin parsing qilinadi. Spetsifikatsiya buni talab qiladi, chunki u koddagi statik tarzda aniqlangan xatolar, masalan, takroriy parameter nomi kabi "erta xatolar"ni kod bajarilishni boshlashidan oldin xabar qilishni talab qiladi. Bu xatolar kod parsing qilinmasdan tanilishi mumkin emas.

Demak, **JS parsing qilingan tildir**, lekin u *kompilyatsiya qilinaganmi*?

Javob yo'qdan ko'ra ha'ga yaqinroq. Parsing qilingan JS optimallashtirilgan (binary) shaklga aylantiriladi va ushbu "kod" keyinchalik bajariladi (2-rasm); dvigatel parsing'ning barcha og'ir ishlarini tugatgandan so'ng odatda qatorma-qator bajarish (1-rasmdagi kabi) rejimiga qaytmaydi - ko'pchilik tillar/dvigatellar qaytmaydi, chunki bu juda samarasiz bo'ladi.

Aniq aytganda, bu "kompilyatsiya" binary bayt kodini (xilma-xil) ishlab chiqaradi, keyin u bajarish uchun "JS virtual machine"ga topshiriladi. Ba'zilar bu VM bayt kodini "talqin qiladi" deb aytishni yaxshi ko'radilar. Lekin keyin bu Java va o'nlab boshqa JVM-ga asoslangan tillar ham, shunday bo'lsa, kompilyatsiya qilingan emas, balki talqin qilingan degan ma'noni anglatadi. Albatta, bu Java/va hokazolar kompilyatsiya qilingan tillar degan odatiy da'voga ziddir.

Qiziq tomoni shundaki, Java va JavaScript juda boshqacha tillar bo'lsa-da, talqin qilingan/kompilyatsiya qilingan savoli ular o'rtasida juda yaqin bog'liq!

Yana bir g'ijim shundaki, JS dvigatellari yaratilgan kodda (post parsing) JIT (Just-In-Time) qayta ishlash/optimallashtirish uchun bir nechta o'tishlarni ishlatishi mumkin, bu yana istiqbolga qarab "kompilyatsiya" yoki "interpretatsiya" deb belgilanishi mumkin. Bu aslida JS dvigateli ostida fantastik darajada murakkab holat.

Xo'sh, bu mayda-chuydali tafsilotlar nimaga qarab keladi? Orqaga chekinib, JS manba dasturining butun oqimini ko'rib chiqing:

1. Dastur dasturchining muharriridan chiqqandan so'ng, u Babel tomonidan transpile qilinadi, keyin Webpack tomonidan qadoqlanadi (va ehtimol yarim o'nlab boshqa build jarayonlari), keyin u JS dvigateliga juda boshqacha shaklda etkaziladi.

2. JS dvigateli kodni AST'ga parsing qiladi.

3. Keyin dvigatel ushbu AST'ni qandaydir bayt kodiga, binary oraliq ifodaga (IR) aylantiradi, bu keyinchalik optimallashtiruvchi JIT kompilyatori tomonidan yanada takomillashtiriladi/aylantiriladi.

4. Nihoyat, JS VM dasturni bajaradi.

Ushbu qadamlarni yana vizualizatsiya qilish uchun:

<figure>
    <img src="images/fig3.png" width="650" alt="Steps of JS compilation and execution" align="center">
    <figcaption><em>Fig. 3: Parsing, Compiling, and Executing JS</em></figcaption>
    <br><br>
</figure>

JS 1-rasmdagi kabi talqin qilinadigan, qatorma-qator skript kabi ko'proq qayta ishlanadimi yoki bajarilishdan oldin bir yoki bir necha o'tishda qayta ishlanadigan kompilyatsiya qilingan til kabi ko'proq qayta ishlanadimi (2 va 3-rasmlardagi kabi)?

Menimcha, amaliyotda bo'lmasa ham, ruhda **JS kompilyatsiya qilingan tildir** ekanligi aniq.

Va yana, buning ahamiyati shundaki, JS kompilyatsiya qilinganligi sababli, biz kodimiz bajarilishidan oldin statik xatolar (masalan, noto'g'ri shakllangan sintaksis) haqida xabardor bo'lamiz. Bu an'anaviy "scripting" dasturlari bilan oladigan modelimizdan tubdan boshqacha o'zaro ta'sir modeli va shubhasiz ko'proq foydali!

### Web Assembly (WASM)

JS'ning evolyutsiyasining muhim qismini boshqargan ustunlik qiladigan tashvish ishlash (performance) hisoblanadi, ya'ni JS qanchalik tez parsing/kompilyatsiya qilinishi va ushbu kompilyatsiya qilingan kod qanchalik tez bajarilishi.

2013-yilda Mozilla Firefox muhandislari Unreal 3 o'yin dvigatelining C'dan JS'ga portini namoyish etdilar. Ushbu kodning brauzer JS dvigatelida to'liq 60fps ishlashda ishga tushish qobiliyati JS dvigateli maxsus bajara oladigan optimallashtirishlar to'plamiga asoslangan edi, chunki Unreal dvigatelining JS versiyasi kodi "ASM.js" deb nomlangan JS tilining kichik to'plamiga ustunlik beradigan kod uslubidan foydalangan.

Bu kichik to'plam oddiy kodlashda bir oz kam uchraydigan usullarda yozilgan to'g'ri JS hisoblanadi, lekin dvigateliga muhim typing ma'lumotlarini signal qiladi va unga asosiy optimallashtirish imkonini beradi. ASM.js JS'ning runtime ishlashiga bo'lgan bosimni bartaraf etish usullaridan biri sifatida taqdim etildi.

Lekin shuni ta'kidlash muhimki, ASM.js hech qachon dasturchilari tomonidan yozilgan kod bo'lishi uchun mo'ljallanmagan, balki boshqa tildan (masalan, C) transpile qilingan dasturning ifodasi bo'lib, bu yerda bu typing "annotatsiyalari" vositalar tomonidan avtomatik ravishda kiritilgan.

ASM.js JS dvigateli tomonidan yanada samarali qayta ishlanishi mumkin bo'lgan dasturlarning vositalar yaratgan versiyalarining to'g'riligini namoyish etgandan bir necha yil o'tib, boshqa muhandislar guruhi (dastlab, Mozilla'dan ham) Web Assembly (WASM) ni chiqardi.

WASM ASM.js ga o'xshash, uning asl niyati JS bo'lmagan dasturlar (C va boshqalar) ni JS dvigatelida ishlashi mumkin bo'lgan shaklga o'zgartirish yo'lini taqdim etish edi. ASM.js'dan farqli o'laroq, WASM dasturni to'liq JS'ga o'xshamaydigan shaklda ifodalash orqali dastur bajarilishidan oldin JS parsing/kompilyatsiyasida mavjud ba'zi xos kechikishlardan qochishni ham tanladi.

WASM Assembly'ga o'xshash ifoda formati (shuning uchun uning nomi) bo'lib, JS dvigateli odatda bajaradigan parsing/kompilyatsiyani o'tkazib yuborish orqali JS dvigateli tomonidan qayta ishlanishi mumkin. WASM'ga mo'ljallangan dasturning parsing/kompilyatsiyasi oldindan (AOT) sodir bo'ladi; tarqatiladigan narsa JS dvigateli uchun juda minimal qayta ishlash bilan bajarishga tayyor binary-qadoqlangan dastur hisoblanadi.

WASM uchun dastlabki motivatsiya shubhasiz potentsial ishlash yaxshilanishlari edi. Bu diqqat markazida bo'lishda davom etar ekan, WASM qo'shimcha ravishda JS bo'lmagan tillar uchun veb platformaga ko'proq paritetni olib kelish istagi bilan motivatsiya qilingan. Masalan, agar Go kabi til threaded programmingni qo'llab-quvvatlasa, lekin JS (til) qo'llab-quvvatlamasa, WASM bunday Go dasturini JS tilining o'zida threads funksiyasiga muhtoj bo'lmasdan JS dvigateli tushunishi mumkin bo'lgan shaklga o'zgartirish potentsialini taklif qiladi.

Boshqacha qilib aytganda, WASM boshqa tillardan transpile qilingan dasturlar tomonidan asosan/eksklyuziv ravishda foydalanish uchun mo'ljallangan funksiyalarni JS'ga qo'shish bosimini yumshatadi. Bu JS funksiya rivojlanishi (TC39 tomonidan) boshqa til ekotizimlaridagi manfaatlar/talablar tomonidan buzilmasdan baholanishini anglatadi, shu bilan birga ushbu tillarga vebga hayotiy yo'l beriladi.

WASM bo'yicha paydo bo'layotgan yana bir istiqbol, qiziqarlisi shundaki, hatto to'g'ridan-to'g'ri veb (W) bilan bog'liq emas. WASM dasturlar bir marta kompilyatsiya qilinishi va turli xil tizim muhitlarida ishlatilishi mumkin bo'lgan xilma-xil cross-platform virtual machine (VM) ga aylanib bormoqda.

Shunday qilib, WASM faqat veb uchun emas va WASM ham JS emas. Ajablanarlisi shundaki, WASM JS dvigatelida ishlasa ham, JS tili WASM dasturlarini manba sifatida ishlatish uchun eng kam mos keladigan tillardan biri hisoblanadi, chunki WASM statik typing ma'lumotlariga kuchli tayanadi. Hatto TypeScript (TS) - go'yoki, JS + statik typlar - (hozirgi holatida) WASM'ga transpile qilish uchun unchalik mos kelmaydi, garchi AssemblyScript kabi til variantlari JS/TS va WASM o'rtasidagi bo'shliqni to'ldirishga harakat qilmoqda.

Bu kitob WASM haqida emas, shuning uchun men uni muhokama qilish uchun ko'proq vaqt sarflamayman, faqat oxirgi bir fikrni aytish uchun. *Ba'zi* odamlar WASM JS vebdan chiqarib tashlanadigan yoki minimallashtiriladigan kelajakka ishora qilishini taklif qilishdi. Bu odamlar ko'pincha JS haqida yomon his-tuyg'ularni saqlaydirlar va boshqa til - har qanday boshqa til! - uni almashtirishi kerak deb istashadi. WASM boshqa tillarga JS dvigatelida ishga tushirishga imkon bergani uchun, yuzma-yuz bu to'liq xayoliy ertak emas.

Lekin shunchaki oddiy aytishimga ijozat bering: WASM JS'ni almashtirmaydi. WASM veb (shu jumladan JS) nimani amalga oshirishi mumkinligini sezilarli darajada kengaytiradi. Bu ajoyib narsa, ba'zi odamlar uni JS yozishdan qochish uchun qochish yo'li sifatida ishlatishlari yoki ishlatmasligiga mutlaqo ortogonal.

## *Qat'iy* Gapiradigan Bo'lsak

2009-yilda ES5 chiqishi bilan JS yaxshiroq JS dasturlarini rag'batlantirishning ixtiyoriy mexanizmi sifatida *strict mode* qo'shdi.

Strict mode'ning afzalliklari xarajatlardan ancha ustun, lekin eski odatlar qattiq o'ladi va mavjud (aka "legacy") kod bazalarining inertsiyasini siljitish haqiqatan ham qiyin. Shuning uchun afsuski, 10 yildan ko'proq vaqt o'tgandan so'ng, strict mode'ning *ixtiyoriyligi* uni JS dasturchilari uchun hali ham zarur ravishda default emasligi demakdir.

Nima uchun strict mode? Strict mode nima qila olmasligingizga cheklov sifatida emas, balki JS dvigateli kodni optimallashtirish va samarali ishga tushirish uchun eng yaxshi imkoniyatga ega bo'lishi uchun ishlarni qilishning eng yaxshi yo'li uchun qo'llanma sifatida o'ylanishi kerak. Ko'pgina JS kodi dasturchilari jamoalari tomonidan ishlangan, shuning uchun strict mode'ning *qat'iyligi* (linterlar kabi vositalar bilan birga!) ko'pincha non-strict mode'da o'tib ketadigan ba'zi muammoli xatolardan qochish orqali kod bo'yicha hamkorlikka yordam beradi.

Ko'pgina strict mode nazorati *erta xatolar* shaklida bo'ladi, ya'ni qat'iy ma'noda sintaksis xatolari emas, lekin kompilyatsiya vaqtida (kod ishga tushirilishidan oldin) hali ham chiqariladigan xatolar. Masalan, strict mode ikkita function parametrini bir xil nomlashga ruxsat bermaydi va erta xatoga olib keladi. Ba'zi boshqa strict mode nazorati faqat runtime'da kuzatilishi mumkin, masalan `this` global object o'rniga `undefined`ga default qanday bo'lishi.

Strict mode bilan kurashish va bahslashish o'rniga, ota-onalari nima qilmaslikni aytsa ham shunchaki qarshi chiqmoqchi bo'lgan bola kabi, eng yaxshi fikr tarzi strict mode linter kabi JS'ni eng yuqori sifat va ishlash uchun eng yaxshi imkoniyatga ega bo'lish uchun *qanday* yozilishi kerakligini eslatadi. Agar siz o'zingizni qo'l kishanlarida his qilsangiz, strict mode'dan o'tishga harakat qilsangiz, bu orqaga chekinib butun yondashuvni qayta o'ylashingiz kerakligini ko'rsatuvchi qattiq qizil ogohlantirish bayrog'i bo'lishi kerak.

Strict mode maxsus pragma bilan fayl bo'yicha yoqiladi (undan oldin sharh/bo'shliqdan boshqa hech narsa ruxsat berilmaydi):

```js
// only whitespace and comments are allowed
// before the use-strict pragma
"use strict";
// the rest of the file runs in strict mode
```

| OGOHLANTIRISH: |
| :--- |
| Bilishingiz kerak bo'lgan narsa shundaki, hatto strict mode pragmasidan oldin o'z-o'zidan paydo bo'lgan adashgan `;` ham pragmani foydasiz qiladi; hech qanday xato chiqarilmaydi, chunki statement pozitsiyasida string literal expression'ga ega bo'lish to'g'ri JS hisoblanadi, lekin u jimgina strict mode'ni *yoqmaydi*! |

Strict mode muqobil ravishda function scope bo'yicha yoqilishi mumkin, uning atrofi haqida aynan bir xil qoidalar bilan:

```js
function someOperations() {
    // whitespace and comments are fine here
    "use strict";

    // all this code will run in strict mode
}
```

Qiziq tomoni shundaki, agar faylda strict mode yoqilgan bo'lsa, function darajasidagi strict mode pragmalari ruxsat berilmaydi. Shunday qilib, siz birini yoki boshqasini tanlashingiz kerak.

Strict mode'ga function asosidagi yondashuvdan foydalanishning **yagona** to'g'ri sababi mavjud non-strict mode dastur faylini o'zgartirayotganingizda va vaqt o'tishi bilan asta-sekin o'zgarishlarni amalga oshirishingiz kerak bo'lganida. Aks holda, butun fayl/dastur uchun shunchaki strict mode'ni yoqish ancha yaxshiroqdir.

Ko'pchilik JS strict mode'ni default qilgan vaqt bo'ladimi deb hayron bo'lishgan? Javob, deyarli aniq yo'q. Biz oldinroq orqaga mos kelish haqida muhokama qilganimizdek, agar JS dvigateli yangilanishi kod shunday belgilanmagan bo'lsa ham strict mode deb taxmin qila boshlasa, strict mode'ning nazorati natijasida bu kod buzilishi mumkin.

Biroq, strict mode'ning ushbu non-default "noaniqlik"ning kelajakdagi ta'sirini kamaytiradigan bir nechta omillar mavjud.

Birinchidan, deyarli barcha transpile qilingan kod strict mode'da tugaydi, hatto asl manba kodi shunday yozilmagan bo'lsa ham. Ishlab chiqarishdagi ko'pgina JS kodi transpile qilingan, bu ko'pgina JS allaqachon strict mode'ga rioya qilayotganligini anglatadi. Bu taxminni bekor qilish mumkin, lekin buni amalga oshirish uchun haqiqatan ham o'z yo'lingizdan chiqishingiz kerak, shuning uchun bu juda dargumon.

Bundan tashqari, ko'proq/ko'pgina yangi JS kodi ES6 modul formatidan foydalanib yozilishiga keng o'zgarish sodir bo'lmoqda. ES6 modullari strict mode'ni taxmin qiladi, shuning uchun bunday fayllardagi barcha kod avtomatik ravishda strict mode'ga default qilinadi.

Birgalikda olib qaraganda, strict mode texnik jihatdan aslida default bo'lmasa ham, asosan de facto default hisoblanadi.

## Ta'riflangan

JS ECMAScript standartining (bu yozilgan paytda ES2019 versiyasi) tatbiqi bo'lib, u TC39 qo'mitasi tomonidan boshqariladi va ECMA tomonidan joylashtiriladi. U brauzerlarda va Node.js kabi boshqa JS muhitlarda ishlaydi.

JS ko'p-paradigmali tildir, ya'ni sintaksis va imkoniyatlar dasturchiga turli xil asosiy paradigmalardan tushunchalarni aralashtirishga va moslashtirishga (va egib, qayta shakllantirishga!) imkon beradi, masalan protsedural, object-oriented (OO/classlar) va functional (FP).

JS kompilyatsiya qilingan tildir, ya'ni vositalar (shu jumladan JS dvigateli) dastur bajarilishidan oldin uni qayta ishlaydi va tekshiradi (har qanday xatolar haqida xabar beradi!).

Tilimiz endi *ta'riflangan* bo'lsa, uning ichki va tashqi tomonlarini bilishni boshlaylik.

[^specApB]: ECMAScript 2019 Language Specification, Appendix B: Additional ECMAScript Features for Web Browsers, https://www.ecma-international.org/ecma-262/10.0/#sec-additional-ecmascript-features-for-web-browsers (latest as of time of this writing in January 2020)

# You Don't Know JS Yet: Get Started - 2nd Edition
# 4-Bob: Kattaroq Manzara

Bu kitob siz JS bilan *boshlash* paytida bilishingiz kerak bo'lgan narsalarni ko'rib chiqadi. Maqsad JS'ga yangi bo'lgan o'quvchilar til bilan birinchi uchrashuvlarida qoqilishi mumkin bo'lgan bo'shliqlarni to'ldirishdir. Shuningdek, men butun kitob davomida tilni chuqurroq o'rganishga qiziqishingizni oshirish uchun etarlicha chuqur tafsilotlarga ishora qilganimizga umid qilaman.

Ushbu seriyadagi qolgan kitoblar biz bu yerda bir nechta qisqa boblarda qila olmaganimizdan ancha batafsil ravishda tilning qolgan qismlarini ochib beramiz.

Biroq, vaqtingizni oling. Barcha kitoblarni tezda ko'rib chiqish urinishida keyingi kitobga shoshilish o'rniga, ushbu kitobdagi materialni qayta ko'rib chiqish uchun biroz vaqt ajrating. Joriy loyihalaringizdagi kodni ko'rib chiqish va ko'rgan narsangizni hozirgacha muhokama qilingan narsalar bilan solishtirish uchun ko'proq vaqt ajrating.

Tayyor bo'lganingizda, bu yakuniy bob JS tilining tashkilini uchta asosiy ustunga bo'ladi, so'ngra kitob seriyasining qolgan qismidan nimani kutish kerakligi va men sizga qanday davom etishni tavsiya qilaman haqida qisqacha yo'l xaritasini taklif qiladi. Shuningdek, ilovalarni, ayniqsa B ilovasini, "Mashq, Mashq, Mashq!" ni o'tkazib yubormang.

## 1-Ustun: Scope va Closure

O'zgaruvchilarni scope birliklari (function'lar, bloklar) ga tashkillashtiris har qanday tilning eng asosiy xususiyatlaridan biridir; ehtimol, dasturlar qanday harakat qilishiga boshqa hech bir xususiyat bunday katta ta'sir ko'rsatmaydi.

Scope'lar chelaklar kabi va o'zgaruvchilar siz o'sha chelaklarga soladigan sharlar kabidir. Tilning scope modeli sizga qaysi rangdagi sharlar qaysi mos keladigan rangdagi chelaklarga tushishini aniqlashga yordam beradigan qoidalar kabidir.

Scope'lar bir-birining ichiga joylashadi va har qanday berilgan ifoda yoki statement uchun faqat scope ichma-ichlik darajasidagi yoki yuqori/tashqi scope'lardagi o'zgaruvchilar kirish mumkin; pastki/ichki scope'lardagi o'zgaruvchilar yashirin va kirish imkonsiz.

Scope'lar ko'pgina tillarda shunday harakat qiladi, bu leksik scope deb ataladi. Scope birlik chegaralari va o'zgaruvchilar ularda qanday tashkil etilgani dastur tahlil qilingan (compile qilingan) vaqtda aniqlanadi. Boshqacha qilib aytganda, bu muallif vaqtidagi qarordir: dasturda function/scope'ni qayerga joylashtirishingiz dasturning o'sha qismining scope strukturasi qanday bo'lishini belgilaydi.

JS leksik scope'ga ega, garchi ko'pchilik bunday emasligini da'vo qilsa ham, chunki uning modelining boshqa leksik scope'li tillarda mavjud bo'lmagan ikkita maxsus xususiyati bor.

Birinchisi odatda *hoisting* deb ataladi: scope'da istalgan joyda e'lon qilingan barcha o'zgaruvchilar scope boshida e'lon qilingandek qaraladi. Ikkinchisi, `var` bilan e'lon qilingan o'zgaruvchilar blok ichida ko'rinsa ham, function scope'ga ega.

Na hoisting, na function-scope'li `var` JS leksik scope'ga ega emasligini tasdiqlovchi da'voni qo'llab-quvvatlamaydi. `let`/`const` e'lonlari "Temporal Dead Zone" (TDZ) deb ataladigan o'ziga xos xatolik xatti-harakatiga ega, bu kuzatish mumkin, lekin foydalanib bo'lmaydigan o'zgaruvchilarga olib keladi. Garchi TDZ uchrashish uchun g'alati bo'lsa ham, bu *ham* leksik scope'ni bekor qilish emas. Bularning barchasi barcha JS dasturchilar tomonidan o'rganilishi va tushunilishi kerak bo'lgan tilning noyob qismlaridir.

Closure leksik scope'ning tabiiy natijasi hisoblanadi, agar tilda function'lar birinchi darajali qiymatlar sifatida bo'lsa, JS'da bo'lgani kabi. Function tashqi scope'dan o'zgaruvchilarga referens qilganda va bu function qiymat sifatida uzatilganda va boshqa scope'larda bajarilganda, u asl scope o'zgaruvchilariga kirishni saqlab qoladi; bu closure.

Butun dasturlashda, lekin ayniqsa JS'da, closure ko'plab eng muhim dasturlash namunalarini, shu jumladan module'larni boshqaradi. Men ko'rib turganimdek, module'lar JS'da kod tashkilotiga kelganda, *don (grain) bilan* (tabiiy) bo'lish mumkin bo'lgan eng yaxshi yo'ldir.

Scope, closure'lar va module'lar qanday ishlashi haqida chuqurroq o'rganish uchun 2-kitobni, *Scope & Closures* ni o'qing.

## 2-Ustun: Prototype'lar

Tilning ikkinchi ustuni prototype tizimi hisoblanadi. Biz bu mavzuni 3-bobda ("Prototype'lar") chuqur ko'rib chiqdik, lekin men uning ahamiyati haqida yana bir necha izoh qilmoqchiman.

JS object'larni avval ularning strukturasini class'da aniqlashmasdan, to'g'ridan-to'g'ri va aniq yaratish imkoniyatiga ega bo'lgan juda kam tillardan biridir.

Ko'p yillar davomida odamlar prototype'lar ustiga class dizayn namunasini amalga oshirdilar—"prototypal inheritance" deb ataladigan (A ilovasiga qarang, "Prototypal 'Class'lar")—va keyin ES6'ning `class` kalit so'zi paydo bo'lgandan so'ng, til OO/class-uslubidagi dasturlashga moyilligini ikki baravar oshirdi.

Lekin menimcha, bu e'tibor prototype tizimining go'zalligi va kuchini yashirdi: ikki object'ning `this` kontekstini almashish orqali bir-biri bilan oddiy tarzda bog'lanish va dinamik hamkorlik qilish (function/method bajarilishi paytida) qobiliyati.

Class'lar bunday kuch ustiga qurish mumkin bo'lgan namunalardan faqat bittasidir. Lekin boshqa yondashuv, juda boshqa yo'nalishda, shunchaki object'larni object sifatida qabul qilish, class'larni umuman unutish va object'larga prototype zanjiri orqali hamkorlik qilishga imkon berishdir. Bu *xatti-harakat delegatsiyasi* (behavior delegation) deb ataladi. Menimcha, delegatsiya class meros olishdan ko'ra kuchliroq, dasturlarimizda xatti-harakat va ma'lumotlarni tashkil qilish vositasi sifatida.

Lekin class meros olish deyarli barcha e'tiborni oladi. Qolgani esa funktsional dasturlashga (FP) ketadi, dasturlarni loyihalashning "anti-class" usuli sifatida. Bu meni xafa qiladi, chunki bu delegatsiyani muqobil variant sifatida o'rganish imkoniyatini yo'q qiladi.

Men sizni 3-kitobda, *Objects & Classes* da ko'p vaqt o'tkazishga undayman, object delegatsiyasi biz ehtimol anglagan narsadan ancha ko'proq potentsialga ega ekanligini ko'rish uchun. Bu `class` ga qarshi xabar emas, lekin bu ataylab "class'lar object'lardan foydalanishning yagona yo'li emas" xabari bo'lib, men ko'proq JS dasturchilari buni ko'rib chiqishini xohlayman.

Object delegatsiyasi, men da'vo qilaman, class'larga qaraganda JS'ning *doni (grain) bilan* (tabiiy) ancha ko'proq (bir ozdan keyin *don'lar* haqida ko'proq).

## 3-Ustun: Type'lar va Coercion

JS'ning uchinchi ustuni JS tabiatining eng e'tibordan chetda qolgan qismidir.

Dasturchilaning katta aksariyati *type'lar* dasturlash tillarida qanday ishlashi, ayniqsa ular JS'da qanday ishlashi haqida kuchli noto'g'ri tushunchalarga ega. Kengroq JS hamjamiyatida qiziqishning to'lqini TypeScript yoki Flow kabi type-xabardor vositalardan foydalangan holda "statik typing" yondashuvlariga o'tishni boshladi.

Men JS dasturchilari type'lar haqida ko'proq o'rganishi va JS type konversiyalarini qanday boshqarishi haqida ko'proq o'rganishi kerakligiga qo'shilaman. Men, shuningdek, type-xabardor vositalari dasturchilarga yordam berishi mumkinligiga qo'shilaman, agar ular birinchi navbatda bu bilimni olgan va ishlatgan bo'lsalar!

Lekin men buning muqarrar xulosasi JS'ning type mexanizmi yomon va biz JS'ning type'larini tildan tashqaridagi yechimlar bilan yopishimiz kerak deb qaror qilish ekanligiga umuman qo'shilmayman. Dasturlarimizda type'lar bilan aqlli va mustahkam bo'lish uchun biz "statik typing" yo'liga ergashishimiz shart emas. Boshqa variantlar mavjud, agar siz shunchaki ommaning *doniga qarshi* va JS'ning *doni bilan* (yana, bu haqida ko'proq) borishga tayyor bo'lsangiz.

Bahsli ravishda, bu ustun boshqa ikkitasidan muhimroqdir, ma'noda, agar u JS'ning qiymat type'larini, shuningdek qiymatlarning type'lar orasidagi konversiyasini (coercion) to'g'ri ishlatmasa, hech bir JS dastur foydali hech narsa qilmaydi.

Agar siz TypeScript/Flow'ni yaxshi ko'rsangiz ham, agar siz tilning o'zi qiymat type'larini qanday boshqarishini chuqur bilmasangiz, siz o'sha vositalardan yoki kodlash yondashuvlaridan maksimal foyda ololmaysiz.

JS type'lari va coercion haqida ko'proq o'rganish uchun 4-kitobni, *Types & Grammar* ni ko'rib chiqing. Lekin iltimos, bu mavzuni faqat siz har doim `===` dan foydalanishimiz kerak va qolganini unutishimiz kerak deb eshitganingiz uchun o'tkazib yubormang.

Ushbu ustunni o'rganmasdan, sizning JS'dagi asoslaringiz eng yaxshi holatda chayqaluvchi va to'liqsizdir.

## Don Bilan

JS bilan o'rganish sayohatingizni davom ettirish va bu kitob seriyasining qolgan qismini o'tish bo'yicha baham ko'rishim kerak bo'lgan ba'zi maslahatlarim bor: *don* (grain) dan xabardor bo'ling (bu bobning boshida *don* ga turli havolalarni eslab qoling).

Birinchidan, ko'pchilik odamlar JS ga qanday yondashishi va undan foydalanishining *donini* (ya'ni, yog'och) ko'rib chiqing. Siz ehtimol bu kitoblar ko'p jihatdan o'sha *donga qarshi* kesilishini allaqachon payqagan bo'lishingiz mumkin. YDKJSY da, men sizni o'quvchi sifatida etarlicha hurmat qilaman, faqat ba'zi tanlangan mashhur qismlarni emas, balki JS ning barcha qismlarini tushuntiraman. Men sizning bu bilimga qodir va loyiq ekanligingizga ishonaman.

Lekin bu siz boshqa ko'plab materiallardan topadigan narsa emas. Bu shuningdek, siz bu kitoblardan ko'proq ko'rsatma va yo'l-yo'riq olsangiz - kodingizda nima eng yaxshi ekanligini diqqat bilan o'ylaysiz va o'zingiz uchun tahlil qilsangiz - shunchalik ko'proq ajralib turasiz demakdir. Bu yaxshi ham, yomon ham bo'lishi mumkin. Agar siz olomondan ajralib chiqmoqchi bo'lsangiz, olomonning qanday qilishidan ajralib chiqishingiz kerak bo'ladi!

Lekin shuningdek, ko'plab odamlar menga ish suhbati paytida bu kitoblardan biror mavzu/tushuntirishni keltirganliklarini va suhbat oluvchi nomzodga ularning noto'g'ri ekanligini aytganini aytishgan; haqiqatan ham, odamlar natijada ish takliflarini yo'qotgan deb xabar qilingan.

Iloji boricha, men bu kitoblarda JS haqida to'liq aniq ma'lumot berishga harakat qilaman, odatda spetsifikatsiyaning o'zidan ma'lumot olaman. Lekin men shuningdek, dasturlaringizda JS ni eng yaxshi foyda uchun qanday talqin qilishingiz va ishlatishingiz mumkinligi haqida o'zimning fikrlarimni ham berib boraman. Men fikrni haqiqat sifatida yoki aksincha taqdim etmayman. Siz bu kitoblarda har doim qaysi biri qaysi ekanligini bilasiz.

JS haqidagi faktlar haqiqatan ham munozara uchun emas. Spetsifikatsiya biror narsani aytadi, yoki aytmaydi. Agar spetsifikatsiya aytayotgan narsasi yoki mening uni yetkazishim yoqmasa, buni TC39 bilan hal qiling! Agar siz suhbatda bo'lsangiz va ular faktlarda noto'g'ri ekanligingizni da'vo qilsalar, o'sha paytda uni spetsifikatsiyada qidirib ko'rsangiz bo'ladimi deb so'rang. Agar suhbat oluvchi qayta ko'rib chiqmasa, unda siz baribir u yerda ishlashni xohlamasligingiz kerak.

Lekin agar siz mening fikrlarim bilan moslashishni tanlasangiz, siz o'sha tanlovlarni *nima uchun* shunday his qilishingiz bilan asoslashga tayyor bo'lishingiz kerak. Faqat men aytgan narsalarni takrorlamang. Fikrlaringizga egalik qiling. Ularni himoya qiling. Va agar siz bilan ishlashni umid qilgan kishi rozi bo'lmasa, boshingizni baland ko'tarib chiqing. Bu katta JS, va ko'plab turli yo'llar uchun juda ko'p joy bor.

Boshqacha qilib aytganda, men bu kitoblar va barcha o'qitishlarim bilan qilganimdek, *donga qarshi* borishdan qo'rqmang. Hech kim sizga JS dan qanday eng yaxshi foydalanishingizni ayta olmaydi; bu siz hal qilasiz. Men shunchaki sizni o'z xulosalaringizga kelishingizda, ular nima bo'lishidan qat'i nazar, kuchliroq qilishga harakat qilyapman.

Boshqa tomondan, haqiqatan ham e'tibor berishingiz va ergashishingiz kerak bo'lgan *don* mavjud: JS tilning o'zida qanday ishlashining *doni*. To'g'ri amaliyot va yondashuv bilan JS da yaxshi va tabiiy ishlaydigan narsalar bor, va tilda haqiqatan ham qilmasligingiz kerak bo'lgan narsalar ham bor.

JS dasturingizni Java, C# yoki Perl dasturiga o'xshatishingiz mumkinmi? Python yoki Ruby, hatto PHP-ga nima deysiz? Turli darajada, albatta qilishingiz mumkin. Lekin qilishingiz kerakmi?

Yo'q, menimcha qilmasligingiz kerak. Menimcha, siz JS usulini o'rganishingiz va qabul qilishingiz va JS dasturlaringizni iloji boricha JS'cha qilishingiz kerak. Ba'zilar bu beparvo va norasmiy dasturlash degani deb o'ylaydi, lekin men buni umuman nazarda tutmayapman. Men shunchaki JS da tanib olinadigan "JS" deb ataluvchi juda ko'p patternlar va idiomalar bor va bu *don* bilan borish eng yaxshi muvaffaqiyatga olib boradigan umumiy yo'l demoqchiman.

Nihoyat, ehtimol tan olishingiz kerak bo'lgan eng muhim *don* - bu siz ishlayotgan mavjud dastur(lar) va siz bilan ishlaydigan dasturchilarda narsalar qanday amalga oshirilayotganidir. Bu kitoblarni o'qib, keyin bir kechada mavjud loyihalaringizdagi *barcha bu donni* o'zgartirishga urinmang. Bu yondashuv doimo muvaffaqiyatsizlikka uchraydi.

Siz bu narsalarni asta-sekin, vaqt o'tishi bilan o'zgartirishingiz kerak bo'ladi. Hamkasblaringiz bilan nega yondashuvni qayta ko'rib chiqish va qayta o'ylash muhimligiga konsensus qurish ustida ishlang. Lekin buni bir vaqtning o'zida faqat bitta kichik mavzu bilan qiling va oldingi va keyingi kod solishtirishlariga gaplarning aksariyatini qilishiga ruxsat bering. Jamoaning barcha a'zolarini muhokama qilish uchun birga keltiring va "bizning katta dasturchilarda doimo shunday qilgan" inersiyasi o'rniga, kod tahlili va dalillariga asoslangan qarorlar uchun harakat qiling.

Bu sizga JS ni o'rganishga yordam berish uchun berishim mumkin bo'lgan eng muhim maslahat. JS bizga o'qilishi mumkin bo'lgan kodni yozish uchun nima berishidan foydalanishning yaxshiroq usullarini doim qidirib turing. Kodingizda ishlaydigan har bir kishi, shu jumladan kelajakdagi o'zingiz, sizga minnatdor bo'ladi!

## Tartibda

Endi sizda JS da o'rganish uchun qolgan narsalar haqida kengroq tushuncha va sayohatingizning qolgan qismiga yondashish uchun to'g'ri munosabat bor.

Lekin shu paytda men oladigan eng keng tarqalgan amaliy savollardan biri, "Kitoblarni qanday tartibda o'qishim kerak?" Bu sodda javob bor... lekin bu ham bog'liq.

Ko'pchilik o'quvchilar uchun mening taklifim ushbu seriyani quyidagi tartibda o'qish:

1. *Get Started* (1-Kitob)dan JS ning mustahkam asoslari bilan boshlang -- yaxshi xabar, siz allaqachon bu kitobni deyarli tugatdingiz!

2. *Scope & Closures* (2-Kitob)da JS ning birinchi ustuniga chuqurroq kiring: leksikal scope, u closure ni qanday qo'llab-quvvatlashi va module patterni kodni qanday tashkil qilishi.

3. *Objects & Classes* (3-Kitob)da JS ning ikkinchi ustuniga e'tibor bering: JS ning `this` i qanday ishlashi, object prototype'lar delegatsiyani qanday qo'llab-quvvatlashi va prototype'lar OO-uslubdagi kod tashkiloti uchun `class` mexanizmini qanday yoqishi.

4. *Types & Grammar* (4-Kitob)da JS ning uchinchi va oxirgi ustunini hal qiling: type'lar va type coercion, shuningdek JS ning sintaksisi va grammatikasi kodimizni qanday yozishimizni qanday belgilashi.

5. **Uchta ustun** mustahkam o'rnatilgandan so'ng, *Sync & Async* (5-Kitob) biz dasturlarimizda holat o'zgarishini modellashtirish uchun flow control ni qanday ishlatishimizni, ham sinxron ravishda (darhol) ham asinxron ravishda (vaqt o'tishi bilan) o'rganadi.

6. Seriya *ES.Next & Beyond* (6-Kitob) bilan yakunlanadi, bu JS ning yaqin va o'rta muddatli kelajagiga ilgari qarash, shu jumladan tez orada JS dasturlaringizga kelishi mumkin bo'lgan turli xususiyatlar.

Bu kitob seriyasini o'qish uchun mo'ljallangan tartib.

Biroq, 2, 3 va 4-Kitoblar odatda istalgan tartibda o'qilishi mumkin, qaysi mavzu haqida eng qiziqasiz va birinchi o'rganishda qulay his qilishingizga qarab. Lekin men bu uchta kitobning birortasini - hatto *Types & Grammar* ni ham, ba'zilaringiz buni qilishga vasvasaga tushsangiz ham! - o'tkazib yuborishni tavsiya etmayman, garchi siz allaqachon bu mavzuni bilaman deb o'ylasangiz ham.

5-Kitob (*Sync & Async*) JS ni chuqur tushunish uchun juda muhim, lekin agar siz o'rganishni boshlasangiz va bu juda qo'rqinchli deb topsangiz, bu kitobni til bilan ko'proq tajribaga ega bo'lguncha kechiktirishingiz mumkin. Qancha ko'p JS yozgan bo'lsangiz (va qiyinchilikka duch kelgan bo'lsangiz!), bu kitobni shunchalik ko'proq qadrlaysiz. Shuning uchun keyinroq unga qaytib kelishdan qo'rqmang.

Seriyadagi oxirgi kitob, *ES.Next & Beyond*, ba'zi jihatlarda mustaqil. U men taklif qilganimdek oxirida o'qilishi mumkin yoki agar siz JS ning nima ekanligini kengaytirish uchun yorliq izlayotgan bo'lsangiz *Getting Started* dan keyin darhol o'qilishi mumkin. Bu kitob kelajakda yangilanishlarni olish ehtimoli yuqoriroq, shuning uchun vaqti-vaqti bilan unga qayta tashrif buyurishni xohlaysiz.

YDKJSY bilan qanday davom etishni tanlasangiz ham, avval ushbu kitobning ilovalarini ko'rib chiqing, ayniqsa B-Ilovadagi kod parchalari bilan mashq qiling, "Mashq, Mashq, Mashq!" Men mashq qilishingiz kerakligini aytdimmi!? Kodni o'rganishning yozishdan yaxshiroq usuli yo'q.

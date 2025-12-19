# You Don't Know JS Yet: Objects & Classes - 2nd Edition
# 1-Bob: Object Asoslari

| ESLATMA: |
| :--- |
| Ish jarayonida |

> JavaScript'da hamma narsa object hisoblanadi.

Bu JS haqida doimiy ravishda tarqaladigan eng keng tarqalgan, ammo eng noto'g'ri "faktlardan" biridir. Keling, afsonalarni yo'q qilishni boshlaylik.

JS, albatta, object'larga ega, lekin bu barcha qiymatlar object ekanligini anglatmaydi. Shunga qaramay, object'lar tildagi eng muhim (va xilma-xil!) value type hisoblanadi, shuning uchun ularni o'zlashtirib olish sizning JS sayohatingiz uchun juda muhimdir.

Object mexanizmi, albatta, eng moslashuvchan va kuchli container type hisoblanadi -- siz uning ichiga boshqa qiymatlarni joylashtirasiz; siz yozadigan har bir JS dastur ularni u yoki bu yo'l bilan ishlatadi. Lekin object'lar ushbu kitob uchun birinchi o'rinda turishi kerak bo'lgan sabab bu emas. Object'lar JS'ning uchta ustunining ikkinchisi uchun asos hisoblanadi: prototype.

Nima uchun prototype'lar (keyinroq kitobda ko'rib chiqiladigan `this` kalit so'z bilan birga) JS'ning uchta ustunidan biri bo'ladigan darajada markaziy o'rinda turadi? Boshqa narsalar qatorida, prototype'lar JS'ning object tizimi class design pattern'ini ifodalashi mumkin bo'lgan usuldir, bu barcha dasturlashda eng keng ishlatilgan design pattern'laridan biridir.

Shunday qilib, bizning sayohatimiz object'lar bilan boshlanadi, prototype'larning to'liq tushunchasini quramiz, `this` kalit so'zni sirlardan xalos qilamiz va `class` tizimini o'rganamiz.

## Ushbu Kitob Haqida

*You Don't Know JS Yet* seriyasidagi 3-kitobga xush kelibsiz! Agar siz allaqachon *Get Started* (birinchi kitob) va *Scope & Closures* (ikkinchi kitob) ni tugatgan bo'lsangiz, to'g'ri joydasiz! Agar yo'q bo'lsa, davom etishdan oldin ushbu kitobga kirishdan oldin asos sifatida o'sha ikkitasini o'qishingizni tavsiya qilaman.

Ushbu kitobning birinchi nashrining nomi "this & Object Prototypes" deb atalgan. O'sha kitobda bizning e'tiborimiz `this` kalit so'zdan boshlangan, chunki u butun JS'dagi eng chalg'ituvchi mavzulardan biri hisoblanadi. Keyin kitob o'z vaqtining ko'p qismini prototype tizimini tushuntirishga va class dizaynlari o'rniga kamroq ma'lum bo'lgan "delegation" pattern'ini qabul qilishni qo'llab-quvvatlashga sarflagan. O'sha kitob yozilgan vaqtda (2014-yil), ES6 hali tugashiga deyarli 2 yil qolgani uchun, men `class` kalit so'zining dastlabki eskizlari faqat qisqa qo'shimcha yoritilishga munosib deb hisobladim.

O'sha kitobdan keyin deyarli 8 yil davomida JS manzarasida juda ko'p narsa o'zgargani haqida gapirishning o'zi past baholashdir. ES6 endi eski yangilik; *ushbu* kitob yozilgan vaqtda, JS **ES6'dan keyin** 7 ta yillik yangilanish ko'rgan (ES2016 dan ES2022 gacha).

Endi ham biz `this` qanday ishlashi va bu turli xil object'larga qarshi chaqirilgan method'lar bilan qanday bog'liqligini muhokama qilishimiz kerak. Va `class` aslida qopqoq ostida (asosan!) prototype zanjiri orqali ishlaydi. Lekin 2022-yildagi JS dasturchilari deyarli hech qachon prototype meros zanjirini aniq ravishda ulash uchun kod yozmaydi. Va men shaxsan qanchalik istasam ham, class design pattern'lari -- "behavior delegation" emas -- JS'da ma'lumotlar va xatti-harakatlarni tashkil etishning (data structure'lar) ko'pchilik usuli hisoblanadi.

Ushbu kitob JS'ning hozirgi haqiqatini aks ettiradi: shuning uchun yangi sub-title, mavzularning yangi tashkil qilinishi va diqqat markazlari hamda oldingi nashr matnining to'liq qayta yozilishi.

## Object'lar Container Sifatida

Bir nechta qiymatlarni bitta containerda yig'ishning keng tarqalgan usullaridan biri object hisoblanadi. Object'lar key/value juftliklarining to'plamidir. JS'da shuningdek, massivlar (sonli indekslangan) va hatto function'lar (chaqirish mumkin bo'lgan) kabi maxsus xatti-harakatlarga ega object'larning sub-type'lari ham mavjud; bu sub-type'lar haqida keyinroq to'xtalamiz.

| ESLATMA: |
| :--- |
| Key'lar ko'pincha "property name'lar" deb ataladi, property name va value juftligi esa ko'pincha "property" deb ataladi. Ushbu kitob bu atamalarni aniq shu tarzda ishlatadi. |

Oddiy JS object'lari odatda literal sintaksis bilan e'lon qilinadi, masalan:

```js
myObj = {
    // ..
};
```

**Eslatma:** Object yaratishning muqobil usuli mavjud (`myObj = new Object()` dan foydalanish), lekin bu keng tarqalgan yoki afzal qilingan usul emas va deyarli hech qachon to'g'ri usul emas. Object literal sintaksisiga yopishib oling.

`{ .. }` juftliklari nimani anglatishini chalg'itish oson, chunki JS jingalak qavslarni kontekstga qarab quyidagilarning istalgan birini anglatishi uchun overload qiladi:

* qiymatlarni ajratadi, masalan object literal'lar
* object destructuring pattern'larni belgilaydi (bu haqda keyinroq)
* interpolatsiya qilingan string expression'larni ajratadi, masalan `` `some ${ getNumber() } thing` ``
* bloklarni belgilaydi, masalan `if` va `for` loop'larda
* function body'larni belgilaydi

Kodni o'qiyotganingizda ba'zan qiyin bo'lishi mumkin bo'lsa-da, `{ .. }` jingalak qavs juftligi dasturda value/expression mavjud bo'lishi mumkin bo'lgan joyda ishlatilganligiga qarang; agar shunday bo'lsa, bu object literal, aks holda bu boshqa overload qilingan foydalanishlardan biri.

## Property'larni Aniqlash

Object literal jingalak qavslar ichida siz property'larni (name va value) `propertyName: propertyValue` juftliklari bilan belgilaysiz, masalan:

```js
myObj = {
    favoriteNumber: 42,
    isDeveloper: true,
    firstName: "Kyle"
};
```

Siz property'larga tayinlaydigan qiymatlar ko'rsatilganidek literal bo'lishi mumkin yoki expression orqali hisoblanishi mumkin:

```js
function twenty() { return 20; }

myObj = {
    favoriteNumber: (twenty() + 1) * 2,
};
```

`(twenty() + 1) * 2` expression'i darhol baholanadi va natija (`42`) property value sifatida tayinlanadi.

Dasturchilar ba'zan property value uchun expression'ni "lazy" qilish usuli bormi deb hayron bo'ladilar, ya'ni u tayinlash vaqtida hisoblanmasligini, balki keyinroq aniqlanishini anglatadi. JS lazy expression'larga ega emas, shuning uchun buni amalga oshirishning yagona usuli expression'ni function ichiga o'rashdir:

```js
function twenty() { return 20; }
function myNumber() { return (twenty() + 1) * 2; }

myObj = {
    favoriteNumber: myNumber   // diqqat qiling, function call sifatida `myNumber()` EMAS
};
```

Ushbu holatda, `favoriteNumber` sonli qiymatni emas, balki function reference'ni saqlaydi. Natijani hisoblash uchun o'sha function reference'ni aniq ravishda bajarish kerak.

### JSON'ga O'xshaydimi?

Siz hozirgacha ko'rgan ushbu object-literal sintaksisining tegishli sintaksisga o'xshashligini payqagan bo'lishingiz mumkin, "JSON" (JavaScript Object Notation):

```json
{
    "favoriteNumber": 42,
    "isDeveloper": true,
    "firstName": "Kyle"
}
```

JS'ning object literal'lari va JSON o'rtasidagi eng katta farqlar, JSON sifatida belgilangan object'lar uchun:

1. property name'lar `"` qo'sh qo'shtirnoq belgilari bilan qo'shtirnoqlanishi kerak

2. property value'lar literal (primitiv'lar, object'lar yoki array'lar) bo'lishi kerak, ixtiyoriy JS expression'lar emas

JS dasturlarida, object literal qo'shtirnoqlangan property name'larni talab qilmaydi -- siz ularni qo'shtirnoqlashingiz *mumkin* (`'` yoki `"` ruxsat etilgan), lekin bu odatda ixtiyoriy. Biroq, property name'da mavjud bo'lishi mumkin bo'lgan, lekin qo'shtirnoqlar bilan o'ralmasdan kiritilishi mumkin bo'lmagan belgilar mavjud; masalan, boshida raqamlar yoki bo'shliqlar:

```js
myObj = {
    favoriteNumber: 42,
    isDeveloper: true,
    firstName: "Kyle",
    "2 nicknames": [ "getify", "ydkjs" ]
};
```

Yana bir kichik farq shundaki, JSON sintaksisi -- ya'ni JSON sifatida *parse qilinadigan* matn, masalan `.json` faylidan -- umumiy JS'dan ko'ra qat'iyroqdir. Masalan, JS comment'larga (`// ..` va `/* .. */`) va object va array expression'larida oxirgi `,` vergullarga ruxsat beradi; JSON bularning hech biriga ruxsat bermaydi. Yaxshiyamki, JSON hali ham ixtiyoriy bo'shliqga ruxsat beradi.

### Property Name'lar

Object literal'lardagi property name'lar deyarli har doim string qiymatlar sifatida qayta ishlanadi/majburlanadi. Buning bir istisnosi butun son (yoki "butun songa o'xshash") property "name'lar"dir:

```js
anotherObj = {
    42:       "<-- bu property name butun son sifatida qayta ishlanadi",
    "41":     "<-- ...va bu ham shunday",

    true:     "<-- bu property name string sifatida qayta ishlanadi",
    [myObj]:  "<-- ...va bu ham shunday"
};
```

`42` property name butun son property name (aka, index) sifatida qayta ishlanadi; `"41"` string value ham shunday qayta ishlanadi, chunki u butun son *kabi ko'rinadi*. Aksincha, `true` value string property name `"true"`ga aylanadi va `myObj` identifier reference'i, o'rab turgan `[ .. ]` orqali *hisoblanadi*, object'ning qiymatini stringga majburlaydi (odatda default `"[object Object]"`).

| OGOHLANTIRISH: |
| :--- |
| Agar sizga object'ni key/property name sifatida ishlatish kerak bo'lsa, hech qachon ushbu hisoblangan string majburlanishiga ishonmang; uning xatti-harakati kutilmagan va deyarli aniq kutilgan narsa emas, shuning uchun dastur xatolari yuzaga kelishi mumkin. Buning o'rniga, `Map` (ES6'da qo'shilgan) deb ataladigan maxsus data structure'dan foydalaning, bu yerda property "name'lar" sifatida ishlatiladigan object'lar string qiymatiga majburlanish o'rniga shu holicha qoldiriladi. |

Yuqoridagi `[myObj]` kabi, siz object literal ta'rifida **property name'ni** (property value'ni hisoblashdan farqli o'laroq) *hisoblashingiz* mumkin:

```js
anotherObj = {
    ["x" + (21 * 2)]: true
};
```

`"x" + (21 * 2)` expression'i, `[ .. ]` qavslari ichida paydo bo'lishi kerak, darhol hisoblanadi va natija (`"x42"`) property name sifatida ishlatiladi.

### Symbol'lar Property Name Sifatida

ES6 `Symbol` nomli yangi primitive value type'ni qo'shdi, bu ko'pincha property value'larni saqlash va olish uchun maxsus property name sifatida ishlatiladi. Ular `Symbol(..)` function call'i orqali yaratiladi (**`new`** kalit so'zsiz), bu faqat do'stona debugging maqsadlari uchun ishlatiladigan ixtiyoriy description string'ini qabul qiladi; agar belgilangan bo'lsa, description JS dasturiga kirisholmaydi va shuning uchun debug chiqishidan boshqa maqsadlar uchun ishlatilmaydi.

```js
myPropSymbol = Symbol("optional, developer-friendly description");
```

| ESLATMA: |
| :--- |
| Symbol'lar sonlar yoki string'larga o'xshaydi, faqat ularning qiymati JS dasturi uchun *shaffof emas* va global noyobdir. Boshqacha qilib aytganda, siz symbol'lar yaratishingiz va ishlatishingiz mumkin, lekin JS sizga asosiy qiymat haqida hech narsa bilishga yoki u bilan hech narsa qilishga ruxsat bermaydi; bu JS engine tomonidan yashirin implementation detail sifatida saqlanadi. |

Ilgari tasvirlangan computed property name'lar object literal'da symbol property name'ni aniqlash usulidir:

```js
myPropSymbol = Symbol("optional, developer-friendly description");

anotherObj = {
    [myPropSymbol]: "Hello, symbol!"
};
```

`anotherObj`da property'ni aniqlash uchun ishlatiladigan computed property name haqiqiy primitive symbol value (bu nima bo'lmasin) bo'ladi, ixtiyoriy description string (`"optional, developer-friendly description"`) emas.

Symbol'lar dasturingizda global noyob bo'lgani uchun, dasturning bir qismi dasturning boshqa qismining aniqlagan/tayinlagan property name bilan tasodifan to'qnashuv imkoniyati **yo'q**.

Symbol'lar shuningdek object'larning maxsus default xatti-harakatlariga ulanish uchun ham foydalidir va biz buni keyingi bobdagi "Extending the MOP"da batafsil ko'rib chiqamiz.

### Qisqa Property'lar

Object literal'ni aniqlashda, tayinlamoqchi bo'lgan qiymatni saqlaydigan mavjud scope'dagi identifier bilan bir xil bo'lgan property name'dan foydalanish keng tarqalgan:

```js
coolFact = "the first person convicted of speeding was going 8 mph";

anotherObj = {
    coolFact: coolFact
};
```

| ESLATMA: |
| :--- |
| Bu qo'shtirnoqlangan property name ta'rifi `"coolFact": coolFact` bilan bir xil bo'lishi mumkin edi, lekin JS dasturchilari qat'iyan zarur bo'lmasa property name'larni qo'shtirnoqlashmaydi. Haqiqatan ham, zarur bo'lmasa qo'shtirnoqlardan qochish idiomatikdir, shuning uchun ularni keraksiz ravishda kiritish tavsiya etilmaydi. |

Ushbu vaziyatda, property name va value expression identifier bir xil bo'lsa, siz "concise property" ta'rifi deb ataladigan property-name qismini o'tkazib yuborishingiz mumkin:

```js
coolFact = "the first person convicted of speeding was going 8 mph";

anotherObj = {
    coolFact   // <-- qisqa property short-hand
};
```

Property name `"coolFact"` (string), va property'ga tayinlangan value o'sha paytda `coolFact` variable'ida nima bo'lsa: `"the first person convicted of speeding was going 8 mph"`.

Dastlab, bu shorthand qulayligi chalg'ituvchi ko'rinishi mumkin. Lekin ushbu juda keng tarqalgan va mashhur xususiyatdan foydalanishni ko'rishga ko'proq tanish bo'lganingizda, siz uni yozish (va o'qish!) kamroq uchun afzal ko'rishingiz mumkin.

### Qisqa Method'lar

Yana bir o'xshash shorthand object literal'da function'lar/method'larni yanada qisqa shaklda aniqlashdir:

```js
anotherObj = {
    // standart function property
    greet: function() { console.log("Hello!"); },

    // qisqa function/method property
    greet2() { console.log("Hello, friend!"); }
};
```

Qisqa method property'lar mavzusida ekanmiz, biz generator function'larni ham aniqlashimiz mumkin (yana bir ES6 xususiyati):

```js
anotherObj = {
    // buning o'rniga:
    //   greet3: function*() { yield "Hello, everyone!"; }

    // qisqa generator method
    *greet3() { yield "Hello, everyone!"; }
};
```

Va bu unchalik keng tarqalgan bo'lmasa ham, qisqa method'lar/generator'lar hatto qo'shtirnoqlangan yoki hisoblangan name'larga ega bo'lishi mumkin:

```js
anotherObj = {
    "greet-4"() { console.log("Hello, audience!"); },

    // qisqa computed name
    [ "gr" + "eet 5" ]() { console.log("Hello, audience!"); },

    // qisqa computed generator name
    *[ "ok, greet 6".toUpperCase() ]() { yield "Hello, audience!"; }
};
```

### Object Spread

Object literal yaratish vaqtida property'larni aniqlashning yana bir usuli `...` sintaksisining shakli bilan -- bu texnik jihatdan operator emas, lekin shunday ko'rinadi -- ko'pincha "object spread" deb ataladi.

Object literal ichida ishlatiladigan `...` boshqa object value'ning tarkibini (property'lar, aka key/value juftliklari) aniqlanayotgan object ichiga "tarqatadi":

```js
anotherObj = {
    favoriteNumber: 12,

    ...myObj,   // object spread, `myObj` ni shallow copy qiladi

    greeting: "Hello!"
}
```

`myObj`ning property'larini tarqatish shallow hisoblanadi, chunki u faqat `myObj`dan yuqori darajadagi property'larni nusxalaydi; bu property'lar saqlaydigan har qanday qiymatlar shunchaki tayinlanadi. Agar bu qiymatlardan biri boshqa object'larga reference bo'lsa, reference'larning o'zlari (nusxa orqali) tayinlanadi, lekin asosiy object value'lar *nusxalanmaydi* -- shuning uchun siz bir xil object'larga bir nechta umumiy reference'lar bilan tugaysiz.

Siz object spread'ni source object (`myObj`) dan target object (`anotherObj`) ga `=` uslubidagi tayinlashni amalga oshiradigan property'lar orqali ishlaydigan `for` loop sifatida tasavvur qilishingiz mumkin.

Shuningdek, ushbu property ta'rif operatsiyalarini object literal'ning yuqoridan pastga "tartibda" sodir bo'lishini ko'rib chiqing. Yuqoridagi parchada, `myObj` `favoriteNumber` property'ga ega bo'lgani uchun, object spread oxir-oqibat oldingi qatordagi `favoriteNumber: 12` property tayinlashni qayta yozadi. Bundan tashqari, agar `myObj` `greeting` property'ni o'z ichiga olgan bo'lsa va u ko'chirilgan bo'lsa, keyingi qator (`greeting: "Hello!"`) bu property ta'rifini override qiladi.

| ESLATMA: |
| :--- |
| Object spread shuningdek faqat *enumerable* (sanash/ro'yxatlashga ruxsat berilgan) *owned* property'larni (object'da bevosita mavjud bo'lganlar) nusxalaydi. U property'ni nusxalamaydi -- ya'ni, property'ning aniq xususiyatlarini taqlid qilmaydi -- balki oddiy tayinlash uslubidagi nusxalash amalga oshiradi. Biz bunday tafsilotlarni keyingi bobning "Property Descriptor'lar" bo'limida ko'rib chiqamiz. |

`...` object spread'ning keng tarqalgan ishlatilishi *shallow* object nusxalash uchun:

```js
myObjShallowCopy = { ...myObj };
```

Yodda tutingki, siz mavjud object value ichiga `...` spread qila olmaysiz; `...` object spread sintaksisi faqat yangi object value yaratadigan `{ .. }` object literal ichida paydo bo'lishi mumkin. Shunga o'xshash shallow object nusxalashni sintaksis o'rniga API'lar bilan amalga oshirish uchun ushbu bobning keyinroqda "Object Entry'lar" bo'limiga qarang (`Object.entries(..)` va `Object.fromEntries(..)` qamrovi bilan).

Lekin agar siz object property'larni (shallow) *mavjud* object ichiga nusxalashni istasangiz, ushbu bobning keyinroqda "Property'larni Tayinlash" bo'limiga qarang (`Object.assign(..)` qamrovi bilan).

### Chuqur Object Nusxalash

Shuningdek, `...` to'liq, chuqur object nusxalashni amalga oshirmagani uchun, object spread odatda faqat boshqa object'larga reference'lar emas, faqat oddiy, primitive qiymatlarni saqlaydigan object'larni nusxalash uchun mos keladi.

Chuqur object nusxalash nihoyatda murakkab va nozik operatsiya hisoblanadi. `42` kabi qiymatni nusxalash aniq va to'g'ridan-to'g'ri, lekin function'ni (bu maxsus object turi, shuningdek reference orqali saqlanadi) yoki tashqi (to'liq JS'da emas) object reference'ni, masalan DOM element'ni nusxalash nimani anglatadi? Va agar object'da circular reference'lar bo'lsa (masalan, ichki descendant object tashqi ancestor object'ga reference saqlasa) nima bo'ladi? Bu burchak holatlarning barchasi qanday hal qilinishi kerakligi haqida turlicha fikrlar mavjud va shuning uchun chuqur object nusxalash uchun bitta standart mavjud emas.

Chuqur object nusxalash uchun standart yondashuvlar quyidagilar:

1. Nusxalash xatti-harakatlari/nozikliklari qanday hal qilinishi kerakligi haqida aniq fikrni e'lon qiladigan kutubxona utility'sidan foydalaning.

2. `JSON.parse(JSON.stringify(..))` round-trip hiyla-nayrangidan foydalaning -- bu faqat circular reference'lar bo'lmasa va object'da JSON bilan to'g'ri serialize qilinishi mumkin bo'lmagan qiymatlar (masalan, function'lar) bo'lmasa "ishlaydi".

Yaqinda, uchinchi variant paydo bo'ldi. Bu JS xususiyati emas, balki veb platforma kabi muhitlar tomonidan JS ga taqdim etilgan hamroh API. Object'lar endi `structuredClone(..)` yordamida chuqur nusxalanishi mumkin[^structuredClone].

```js
myObjCopy = structuredClone(myObj);
```

Ushbu o'rnatilgan utility ortidagi asosiy algoritm circular reference'larni nusxalashni qo'llab-quvvatlaydi, shuningdek `JSON` round-trip hiyla-nayrangidan **ancha ko'proq** value type'larini qo'llab-quvvatlaydi. Biroq, bu algoritm hali ham o'z cheklovlariga ega, jumladan function'lar yoki DOM element'larni klonlashni qo'llab-quvvatlamaydi.

## Property'larga Kirish

Mavjud object'ning property access'i afzal ravishda `.` operator bilan amalga oshiriladi:

```js
myObj.favoriteNumber;    // 42
myObj.isDeveloper;       // true
```

Agar property'ga shu yo'l bilan kirish mumkin bo'lsa, buni amalga oshirish qat'iyan tavsiya etiladi.

Agar property name identifier'larda paydo bo'lishi mumkin bo'lmagan belgilarni o'z ichiga olsa, masalan boshida raqamlar yoki bo'shliqlar, `.` o'rniga `[ .. ]` qavs'lardan foydalanish mumkin:

```js
myObj["2 nicknames"];    // [ "getify", "ydkjs" ]
```

```js
anotherObj[42];          // "<-- this property name will..."
anotherObj["41"];        // "<-- this property name will..."
```

Sonli property "name'lar" raqam sifatida qolsa ham, `[ .. ]` qavs'lar orqali property access string ifodani raqamga majburlaydi (masalan, `"42"` ni `42` sonli ekvivalentiga) va keyin tegishli sonli property'ga mos ravishda kiradi.

Object literal'ga o'xshab, `[ .. ]` qavs'lar orqali kirishga mo'ljallangan property name hisoblanishi mumkin. Expression oddiy identifier bo'lishi mumkin:

```js
propName = "41";
anotherObj[propName];
```

Aslida, siz `[ .. ]` qavs'lar orasiga ixtiyoriy JS expression'ni qo'yishingiz mumkin, faqat identifier'lar yoki `42` yoki `"isDeveloper"` kabi literal qiymatlar emas. JS avval expression'ni baholaydi va natijada paydo bo'lgan qiymat object'da qidirish uchun property name sifatida ishlatiladi:

```js
function howMany(x) {
    return x + 1;
}

myObj[`${ howMany(1) } nicknames`];   // [ "getify", "ydkjs" ]
```

Ushbu parchada, expression bu `` `template string literal` `` bo'lib, interpolatsiya qilingan `howMany(1)` function call expression'i bilan birga back-tick bilan ajratilgan. Bu expression'ning umumiy natijasi string value `"2 nicknames"` bo'ladi va keyin u kirish uchun property name sifatida ishlatiladi.

### Object Entry'lar

Siz object'dagi property'larning ro'yxatini array of tuple'lar (ikki elementli sub-array'lar) sifatida olishingiz mumkin, bu property name va value'ni saqlaydi:

```js
myObj = {
    favoriteNumber: 42,
    isDeveloper: true,
    firstName: "Kyle"
};

Object.entries(myObj);
// [ ["favoriteNumber",42], ["isDeveloper",true], ["firstName","Kyle"] ]
```

ES6'da qo'shilgan `Object.entries(..)` bu entry'lar ro'yxatini -- faqat owned va enumerable property'larni o'z ichiga oladi; keyingi bobdagi "Property Descriptor'lar" bo'limiga qarang -- source object'dan oladi.

Bunday ro'yxat loop/iterate qilinishi mumkin, potentsial ravishda boshqa mavjud object'ga property'lar tayinlanishi mumkin. Biroq, entry'lar ro'yxatidan yangi object yaratish ham mumkin, `Object.fromEntries(..)` (ES2019'da qo'shilgan) dan foydalanib:

```js
myObjShallowCopy = Object.fromEntries( Object.entries(myObj) );

// ilgari muhokama qilingan muqobil yondashuv:
// myObjShallowCopy = { ...myObj };
```

### Destructuring

Property'larga kirishning yana bir yondashuvi object destructuring (ES6'da qo'shilgan) orqali. Destructuring'ni object value qanday "ko'rinishi kerak" (struktural jihatdan) ni tavsiflovchi "pattern" ni aniqlash va keyin JS'dan object value tarkibiga tizimli ravishda kirish uchun o'sha "pattern"ga amal qilishni so'rash sifatida tasavvur qiling.

Object destructuring'ning oxirgi natijasi boshqa object emas, balki source object'dan qiymatlarning boshqa target'larga (variable'lar va boshqalar) bir yoki bir nechta tayinlashlardir.

Quyidagi pre-ES6 kodni tasavvur qiling:

```js
myObj = {
    favoriteNumber: 42,
    isDeveloper: true,
    firstName: "Kyle"
};

const favoriteNumber = (
    myObj.favoriteNumber !== undefined ? myObj.favoriteNumber : 42
);
const isDev = myObj.isDeveloper;
const firstName = myObj.firstName;
const lname = (
    myObj.lastName !== undefined ? myObj.lastName : "--missing--"
);
```

Property value'lariga kirish va boshqa identifier'larga tayinlash odatda "manual destructuring" deb ataladi. Deklarativ object destructuring sintaksisidan foydalanish uchun, bu quyidagicha ko'rinishi mumkin:

```js
myObj = {
    favoriteNumber: 42,
    isDeveloper: true,
    firstName: "Kyle"
};

const { favoriteNumber = 12 } = myObj;
const {
    isDeveloper: isDev,
    firstName: firstName,
    lastName: lname = "--missing--"
} = myObj;

favoriteNumber;   // 42
isDev;            // true
firstName;        // "Kyle"
lname;            // "--missing--"
```

Ko'rsatilganidek, `{ .. }` object destructuring object literal value ta'rifiga o'xshaydi, lekin u object value expression'i paydo bo'ladigan o'ng tomonda emas, balki `=` operator'ining chap tomonida paydo bo'ladi. Bu chap tomondagi `{ .. }` ni boshqa object ta'rifi o'rniga destructuring pattern qiladi.

`{ favoriteNumber } = myObj` destructuring JS'ga object'da `favoriteNumber` nomli property'ni topishni va uning value'sini bir xil nomdagi identifier'ga tayinlashni aytadi. Pattern'dagi `favoriteNumber` identifier'ining yagona nusxasi ushbu bobda ilgari muhokama qilingan "concise property'lar"ga o'xshaydi: agar source (property name) va target (identifier) bir xil bo'lsa, siz ulardan birini o'tkazib yuborishingiz va uni faqat bir marta ro'yxatlashingiz mumkin.

`= 12` qismi JS'ga agar source object `favoriteNumber` property'ga ega bo'lmasa yoki property `undefined` value'ni saqlasa, `favoriteNumber`ga tayinlash uchun default value sifatida `12` ni taqdim etishni aytadi.

Ikkinchi destructuring pattern'da, `isDeveloper: isDev` pattern'i JS'ga source object'da `isDeveloper` nomli property'ni topishni va uning value'sini `isDev` nomli identifier'ga tayinlashni buyuradi. Bu source'dan target'ga bir xil "rename" qilish. Aksincha, `firstName: firstName` tayinlash uchun source va target'ni taqdim etadi, lekin ular bir xil bo'lgani uchun ortiqcha; yagona `firstName` bu yerda yetarli bo'lardi va odatda ko'proq afzal qilinadi.

`lastName: lname = "--missing--"` ham source-target rename'ni ham default value'ni (`lastName` source property'si yo'q yoki `undefined` bo'lsa) birlashtiradi.

Yuqoridagi parchadagi object destructuring variable declaration'lar bilan birlashtirilgan -- bu misolda, `const` ishlatilgan, lekin `var` va `let` ham ishlaydi -- lekin u tabiiy ravishda declaration mexanizmi emas. Destructuring access va tayinlash (source'dan target'ga) haqida, shuning uchun u yangilarini e'lon qilish o'rniga mavjud target'larga qarshi ishlashi mumkin:

```js
let fave;

// o'rab turgan ( ) bu yerda zarur sintaksis,
// declarator ishlatilmaganda
({ favoriteNumber: fave } = myObj);

fave;  // 42
```

Object destructuring sintaksisi odatda pre-ES6 ekvivalentlari ustidan o'zining deklarativ va yanada o'qilishi oson uslubi uchun afzal qilinadi. Lekin destructuring bilan haddan tashqari ketmang. Ba'zan shunchaki `x = someObj.x` ni bajarish juda yaxshi!

### Shartli Property Access

Yaqinda (ES2020'da), "optional chaining" deb nomlanuvchi xususiyat JS'ga qo'shildi, bu property access imkoniyatlarini (ayniqsa ichki property access'ni) kengaytiradi. Asosiy shakl ikki belgili compound operator `?.`, masalan `A?.B`.

Bu operator chap tomondagi reference'ni (`A`) null'ish (`null` yoki `undefined`) ekanligini tekshiradi. Agar shunday bo'lsa, property access expression'ning qolgan qismi short-circuit (o'tkazib yuboriladi) va natija sifatida `undefined` qaytariladi (hatto aslida `null` ga duch kelgan bo'lsa ham!). Aks holda, `?.` xuddi oddiy `.` operator kabi property'ga kiradi.

Masalan:

```js
myObj?.favoriteNumber
```

Bu yerda, null'ish tekshiruv `myObj` ga qarshi amalga oshiriladi, ya'ni `favoriteNumber` property access faqat `myObj` dagi qiymat non-null'ish bo'lsa amalga oshiriladi. Bu `myObj` aslida haqiqiy object saqlayotganini tekshirmasligini, faqat non-null'ish ekanligini tekshirishini unutmang. Biroq, barcha non-null'ish qiymatlar `.` operator orqali "xavfsiz" (JS exception yo'q) ravishda "access" qilinishi mumkin, hatto olish uchun mos property mavjud bo'lmasa ham.

Null'ish tekshiruv `favoriteNumber` property'ga qarshi deb o'ylashga chalg'itish oson. Lekin buni to'g'ri tushunishning bir usuli shundan iboratki, `?` xavfsizlik tekshiruvi amalga oshiriladigan tomonda, `.` esa faqat non-null'ish tekshiruv o'tsa shartli ravishda baholanadigan tomonda ekanligini eslab qolish.

Odatda, `?.` operator 3 yoki undan ortiq darajadagi ichki property access'larda ishlatiladi, masalan:

```js
myObj?.address?.city
```

`?.` operator'siz ekvivalent operatsiya quyidagicha ko'rinadi:

```js
(myObj != null && myObj.address != null) ? myObj.address.city : undefined
```

Yana, eng o'ngdagi property (`city`) ga qarshi hech qanday tekshiruv amalga oshirilmaganini eslab qoling.

Shuningdek, `?.` dasturlaringizdagi har bir `.` operator o'rniga universal ravishda ishlatilmasligi kerak. Siz `.` property access muvaffaqiyatli bo'lishini yoki bo'lmasligini iloji boricha oldindan bilishga harakat qilishingiz kerak. `?.` ni faqat kirilayotgan qiymatlarning tabiati bashorat qilinishi/nazorat qilinishi mumkin bo'lmagan shartlarga bog'liq bo'lganda ishlating.

Masalan, oldingi parchada, `myObj?.` ishlatilishi ehtimol noto'g'ri yo'lga oldinadi, chunki siz haqiqatan ham yuqori darajadagi object (uning tarkibi ba'zi shartlarda ba'zi property'larni o'tkazib yuborishi mumkin bo'lgan bo'lsa ham) saqlamaydigan variable'ga qarshi property access zanjirini boshlashingiz kerak emas.

Buning o'rniga, men foydalanishni quyidagicha tavsiya qilaman:

```js
myObj.address?.city
```

Va bu expression faqat dasturingizning `myObj` kamida haqiqiy object saqlashiga ishonchingiz komil bo'lgan qismida ishlatilishi kerak (u `address` property'si bilan sub-object'ga ega bo'lsin yoki bo'lmasin).

"Optional chaining" operator'ining yana bir shakli `?.[` bo'lib, siz amalga oshirmoqchi bo'lgan shartli/xavfsiz property access `[ .. ]` qavs'ini talab qilganda ishlatiladi.

```js
myObj["2 nicknames"]?.[0];   // "getify"
```

`?.` qanday harakat qilishi haqida tasdiqlangan hamma narsa `?.[` uchun ham bir xil.

| OGOHLANTIRISH: |
| :--- |
| Bu xususiyatning uchinchi shakli "optional call" deb nomlanadi va `?.(` operator'ini ishlatadi. U property'dagi function value'ni bajarishdan oldin non-null'ish tekshiruv qilish uchun ishlatiladi. Masalan, `myObj.someFunc(42)` o'rniga, siz `myObj.someFunc?.(42)` qilishingiz mumkin. `?.(` `myObj.someFunc` ni uni chaqirishdan oldin (`(42)` qism bilan) non-null'ish ekanligini tekshiradi. Bu foydali xususiyat kabi tuyulishi mumkin bo'lsa-da, men buni ushbu shakl/konstruktsiyani butunlay qochish uchun yetarlicha xavfli deb hisoblayman.<br><br>Mening tashvishim shundaki, `?.(` biz function'ni "callable" ekanligini chaqirishdan oldin ta'minlayotganimizdek tuyuladi, ammo aslida biz faqat non-null'ish ekanligini tekshiramiz. `?.` non-null'ish value'ga qarshi "xavfsiz" `.` access'ga ruxsat berishi mumkin bo'lgan object bo'lmagan qiymatdan farqli o'laroq, `?.(` non-null'ish tekshiruvi shunga o'xshash "xavfsiz" emas. Agar ko'rib chiqilayotgan property'da `true` yoki `"Hello"` kabi har qanday non-null'ish, non-function value bo'lsa, `(42)` call qismi chaqiriladi va JS exception'ni chiqaradi. Shunday qilib, boshqacha qilib aytganda, bu shakl afsuski aslida bo'lganidan ko'ra ko'proq "xavfsiz" kabi ko'rinmoqda va shuning uchun deyarli barcha holatlarda qochilishi kerak. Agar property value hech qachon function bo'lmasligi *mumkin* bo'lsa, uni chaqirishga urinishdan oldin uning function'ligini to'liqroq tekshiring. `?.(` buni siz uchun qilayotganini o'ylamang, aks holda kodingizning kelajakdagi o'quvchilari/maintainer'lari (shu jumladan kelajakdagi o'zingiz!) ehtimol pushaymon bo'lishadi. |

### Object Bo'lmagan'larga Property Access

Bu qarama-qarshi tuyulishi mumkin, lekin siz odatda o'zlari object bo'lmagan value'lardan property'lar/method'larga kirishingiz mumkin:

```js
fave = 42;

fave;              // 42
fave.toString();   // "42"
```

Bu yerda, `fave` primitive `42` number value'ni saqlaydi. Xo'sh, biz undan property'ga kirish uchun `.toString` ni va keyin property'da saqlanadigan function'ni chaqirish uchun `()` ni qanday qilishimiz mumkin?

Bu ushbu kitobda ko'rib chiqilganidan ancha chuqurroq mavzudir; ushbu seriyaning 4-kitobi, "Types & Grammar"ga qarang. Biroq, tez ko'rinish sifatida: agar siz non-object, non-null'ish value'ga qarshi property access (`.` yoki `[ .. ]`) amalga oshirsangiz, JS default ravishda (vaqtinchalik!) value'ni object-wrapped ifodaga majburlaydi va ushbu implisit ravishda instantsiya qilingan object'ga qarshi property access'ga ruxsat beradi.

Bu jarayon odatda "boxing" deb ataladi, ya'ni value'ni "box" (object container) ichiga qo'yish.

Shunday qilib, yuqoridagi parchada, `.toString` `42` value'dan kirilayotgan daqiqada, JS bu value'ni `Number` object ichiga box qiladi va keyin property access'ni amalga oshiradi.

`null` va `undefined` `Object(null)` / `Object(undefined)` chaqirish orqali object'lanishi mumkinligini unutmang. Biroq, JS bu null'ish value'larni avtomatik ravishda box qilmaydi, shuning uchun ularga qarshi property access muvaffaqiyatsiz bo'ladi (ilgari "Shartli Property Access" bo'limida muhokama qilinganidek).

| ESLATMA: |
| :--- |
| Boxing'ning hamkori bor: unboxing. Masalan, JS engine object wrapper'ni -- masalan, `Number(42)` yoki `Object(42)` bilan yaratilgan `42` atrofidagi `Number` object -- oladi va asosiy primitive `42` ni qayta oladi, matematik operatsiya (`*` yoki `-` kabi) bunday object'ga duch kelganda. Unboxing xatti-harakati bizning muhokamamiz doirasidan ancha tashqarida, lekin yuqorida eslatilgan "Types & Grammar" kitobida to'liq yoritilgan. |

## Property'larni Tayinlash

Property object literal ta'rifida aniqlanganmi yoki keyinroq qo'shilganmi, property value'ning tayinlanishi `=` operator bilan amalga oshiriladi, xuddi har qanday boshqa oddiy tayinlash kabi:

```js
myObj.favoriteNumber = 123;
```

Agar `favoriteNumber` property allaqachon mavjud bo'lmasa, bu statement o'sha nomdagi yangi property yaratadi va uning value'sini tayinlaydi. Lekin agar u allaqachon mavjud bo'lsa, bu statement uning value'sini qayta tayinlaydi.

| OGOHLANTIRISH: |
| :--- |
| Property'ga `=` tayinlash muvaffaqiyatsiz bo'lishi mumkin (jimgina yoki exception chiqarish), yoki u to'g'ridan-to'g'ri value'ni tayinlamay, balki ba'zi operatsiya(lar)ni amalga oshiradigan *setter* function'ni chaqirishi mumkin. Bu xatti-harakatlar haqida batafsil ma'lumotni keyingi bobda ko'ring. |

Bir vaqtning o'zida bir yoki bir nechta property'ni tayinlash ham mumkin -- source property'lar (name va value juftliklari) boshqa object'da bo'lsa -- `Object.assign(..)` (ES6'da qo'shilgan) method'idan foydalanib:

```js
// barcha (owned va enumerable) property'larni
// `myObj` dan `anotherObj` ga shallow copy qilish
Object.assign(anotherObj,myObj);

Object.assign(
    /*target=*/anotherObj,
    /*source1=*/{
        someProp: "some value",
        anotherProp: 1001,
    },
    /*source2=*/{
        yetAnotherProp: false
    }
);
```

`Object.assign(..)` birinchi object'ni target sifatida, ikkinchi (va ixtiyoriy ravishda keyingi) object(lar)ni source(lar) sifatida oladi. Nusxalash ilgari "Object Spread" bo'limida tavsiflangan usulda amalga oshiriladi.

## Property'larni O'chirish

Property object'da aniqlangandan so'ng, uni olib tashlashning yagona usuli `delete` operator'idir:

```js
anotherObj = {
    counter: 123
};

anotherObj.counter;   // 123

delete anotherObj.counter;

anotherObj.counter;   // undefined
```

Keng tarqalgan noto'g'ri tushunchaga zid ravishda, JS `delete` operator garbage collection (GC) orqali xotiraning deallokatsiyas'ini/bo'shatishini bevosita amalga oshirmaydi. U qiladigan yagona narsa object'dan property'ni olib tashlashdir. Agar property'dagi value reference bo'lsa (boshqa object/va boshqalar), va property olib tashlangandan so'ng bu value'ga boshqa saqlanib qolgan reference'lar bo'lmasa, bu value GC'ning kelajakdagi sweep'ida olib tashlashga munosib bo'lishi mumkin.

Object property'dan boshqa har qanday narsada `delete` ni chaqirish `delete` operator'ining noto'g'ri ishlatilishidir va jimgina muvaffaqiyatsiz bo'ladi (non-strict rejimda) yoki exception chiqaradi (strict rejimda).

Object'dan property'ni o'chirish uni `undefined` yoki `null` kabi value tayinlashdan farq qiladi. `undefined` tayinlangan property, dastlab yoki keyinroq, hali ham object'da mavjud va tarkibni sanashda hali ham ochilishi mumkin

## Container Tarkibini Aniqlash

Siz object'ning tarkibini turli usullar bilan aniqlashingiz mumkin. Object'dan u aniq property'ga ega ekanligini so'rash uchun:

```js
myObj = {
    favoriteNumber: 42,
    coolFact: "the first person convicted of speeding was going 8 mph",
    beardLength: undefined,
    nicknames: [ "getify", "ydkjs" ]
};

"favoriteNumber" in myObj;            // true

myObj.hasOwnProperty("coolFact");     // true
myObj.hasOwnProperty("beardLength");  // true

myObj.nicknames = undefined;
myObj.hasOwnProperty("nicknames");    // true

delete myObj.nicknames;
myObj.hasOwnProperty("nicknames");    // false
```

`in` operator va `hasOwnProperty(..)` method qanday harakat qilishi o'rtasida muhim farq *mavjud*. `in` operator faqat ko'rsatilgan target object'ni tekshirmaydi, balki agar u yerda topilmasa, object'ning `[[Prototype]]` zanjirini ham tekshiradi (keyingi bobda ko'rib chiqiladi). Aksincha, `hasOwnProperty(..)` faqat target object'ni tekshiradi.

Agar siz e'tibor bilan kuzatayotgan bo'lsangiz, `myObj` da `hasOwnProperty(..)` deb nomlangan method property mavjudligini payqagan bo'lishingiz mumkin, garchi biz buni aniqlamaganimiz. Buning sababi shundaki, `hasOwnProperty(..)` `Object.prototype` da o'rnatilgan sifatida aniqlangan, bu default ravishda barcha oddiy object'lar tomonidan "meros olingan". Bunday "meros olingan" method'ga kirish uchun o'ziga xos xavf mavjud. Yana, keyingi bobda prototype'lar haqida ko'proq.

### Yaxshiroq Mavjudlik Tekshiruvi

ES2022 (yozish vaqtida deyarli rasmiy) allaqachon yangi xususiyat, `Object.hasOwn(..)`ni hal qildi. U `hasOwnProperty(..)` bilan bir xil ishni qiladi, lekin u object'ning `[[Prototype]]` orqali emas, balki object value'dan tashqaridagi statik helper sifatida chaqiriladi, bu esa uni xavfsizroq va foydalanishda yanada izchil qiladi:

```js
// buning o'rniga:
myObj.hasOwnProperty("favoriteNumber")

// biz endi buni afzal qilishimiz kerak:
Object.hasOwn(myObj,"favoriteNumber")
```

Garchi (yozish vaqtida) bu xususiyat JS'da endigina paydo bo'layotgan bo'lsa ham, dasturlaringizdagi ushbu API'ni hali bu xususiyat aniqlangan JS muhitida ishlamayotganda ham mavjud qiladigan polyfill'lar mavjud. Masalan, tezkor stand-in polyfill eskizi:

```js
// `Object.hasOwn(..)` uchun oddiy polyfill eskizi
if (!Object.hasOwn) {
    Object.hasOwn = function hasOwn(obj,propName) {
        return Object.prototype.hasOwnProperty.call(obj,propName);
    };
}
```

Dasturingizga bunday polyfill patch'ini kiritish sizga JS muhiti `Object.hasOwn(..)`ni allaqachon o'rnatilgan bo'lsin yoki bo'lmasin, property mavjudligi tekshiruvi uchun `Object.hasOwn(..)`dan xavfsiz ravishda foydalanishni boshlashga imkon beradi.

### Barcha Container Tarkibini Ro'yxatlash

Biz allaqachon `Object.entries(..)` API'sini muhokama qildik, bu bizga object qaysi property'larga ega ekanligini aytadi (ular enumerable bo'lishi sharti bilan -- keyingi bobda ko'proq).

Shuningdek, turli xil boshqa mexanizmlar ham mavjud. `Object.keys(..)` bizga object'dagi enumerable property name'larning (aka, key'lar) ro'yxatini beradi -- faqat name'lar, value'lar yo'q; `Object.values(..)` buning o'rniga bizga enumerable property'larda saqlanadigan barcha value'larning ro'yxatini beradi.

Lekin agar biz object'dagi *barcha* key'larni (enumerable bo'lsin yoki bo'lmasin) olishni istasak-chi? `Object.getOwnPropertyNames(..)` biz xohlagan ishni qilayotgandek tuyuladi, chunki u `Object.keys(..)` ga o'xshaydi, lekin non-enumerable property name'larni ham qaytaradi. Biroq, bu ro'yxat **hech qanday** Symbol property name'larni **o'z ichiga olmaydi**, chunki ular object'da maxsus joylar sifatida qaraladi. `Object.getOwnPropertySymbols(..)` object'ning barcha Symbol property'larini qaytaradi. Shunday qilib, agar siz bu ikkala ro'yxatni birlashtrsangiz, object'ning barcha to'g'ridan-to'g'ri (*owned*) tarkibiga ega bo'lasiz.

Shunga qaramay, biz allaqachon bir necha marta nazarda tutganimizdek va keyingi bobda to'liq batafsil ko'rib chiqamiz, object shuningdek o'zining `[[Prototype]]` zanjiridan tarkibni "meros olishi" mumkin. Bular *owned* tarkib hisoblanmaydi, shuning uchun ular bu ro'yxatlarning hech birida paydo bo'lmaydi.

`in` operator potentsial ravishda property mavjudligini qidirish uchun butun zanjirni bosib o'tishini eslab qoling. Shunga o'xshash, `for..in` loop zanjirni bosib o'tadi va har qanday enumerable (owned yoki inherited) property'larni ro'yxatlaydi. Lekin butun zanjirni bosib o'tib, ham *owned* ham *inherited* tarkiblarning birlashtirilgan to'plamining ro'yxatini qaytaradigan o'rnatilgan API yo'q.

## Vaqtinchalik Container'lar

Container'ni bir nechta qiymatlarni saqlash uchun ishlatish ba'zan shunchaki vaqtinchalik transport mexanizmi, masalan siz bitta argument orqali function'ga bir nechta qiymatlarni o'tkazishni xohlasangiz yoki function bir nechta qiymatlarni qaytarishni xohlasangiz:

```js
function formatValues({ one, two, three }) {
    // argument sifatida o'tkazilgan haqiqiy object
    // kirisholmaydi, chunki
    // biz uni uchta
    // alohida variable'ga destructure qildik

    one = one.toUpperCase();
    two = `--${two}--`;
    three = three.substring(0,5);

    // bu object faqat uchta qiymatni
    // bitta return statement'da
    // tashish uchun
    return { one, two, three };
}

// function'dan qaytish value'sini destructure qilish,
// chunki qaytarilgan
// object bizga bir nechta qiymatlarni
// tashiydigan vaqtinchalik container'dir
const { one, two, three } =

    // bu object argument bir nechta
    // input value'lar uchun vaqtinchalik
    // transport'dir
    formatValues({
       one: "Kyle",
       two: "Simpson",
       three: "getify"
    });

one;     // "KYLE"
two;     // "--Simpson--"
three;   // "getif"
```

`formatValues(..)` ga o'tkazilgan object literal darhol parameter destructure qilinadi, shuning uchun function ichida biz faqat uchta alohida variable (`one`, `two` va `three`) bilan ishlaymiz. Function'dan `return` qilingan object literal shuningdek darhol destructure qilinadi, shuning uchun biz yana faqat uchta alohida variable (`one`, `two`, `three`) bilan ishlaymiz.

Bu parchadagi idiom/pattern object ba'zan o'z-o'zida ma'noli value o'rniga shunchaki vaqtinchalik transport container ekanligini ko'rsatadi.

## Container'lar Property'lar To'plamidir

Object'larning eng keng tarqalgan ishlatilishi bir nechta qiymatlar uchun container sifatida. Biz property container object'larni quyidagicha yaratamiz va boshqaramiz:

* property'larni (nomlangan joylar) aniqlash, object yaratish vaqtida yoki keyinroq
* value'larni tayinlash, object yaratish vaqtida yoki keyinroq
* keyinroq value'larga kirish, joylash name'laridan (property name'lar) foydalanib
* property'larni `delete` orqali o'chirish
* container tarkibini `in`, `hasOwnProperty(..)` / `hasOwn(..)`, `Object.entries(..)` / `Object.keys(..)` va boshqalar bilan aniqlash

Lekin object'larda faqat property name'lari va value'larining statik to'plamlaridan ko'ra ko'proq narsa bor. Keyingi bobda, biz ular aslida qanday ishlashini ko'rish uchun qopqoq ostiga kiramiz.

[^structuredClone]: "Structured Clone Algorithm", HTML Specification; https://html.spec.whatwg.org/multipage/structured-data.html#structured-cloning ; Kirish 2022-yil iyul

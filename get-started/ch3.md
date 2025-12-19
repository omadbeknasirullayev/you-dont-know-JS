# You Don't Know JS Yet: Get Started - 2nd Edition
# 3-Bob: JS ning Ildizlariga Qazish

Agar siz 1 va 2-boblarni o'qigan bo'lsangiz va hazm qilish va singdirish uchun vaqt ajratgan bo'lsangiz, umid qilamanki, siz JS ni biroz ko'proq *tushuna* boshlayapsiz. Agar ularni o'tkazib yuborgan/ko'rib chiqqan bo'lsangiz (ayniqsa 2-bobni), men o'sha material bilan ko'proq vaqt o'tkazish uchun qaytishni tavsiya qilaman.

2-bobda biz sintaksis, patternlar va xatti-harakatlarni yuqori darajada ko'rib chiqdik. Ushbu bobda, bizning e'tiborimiz biz yozgan deyarli har bir kod qatorini qo'llab-quvvatlovchi JS ning ba'zi pastki darajadagi ildiz xususiyatlariga o'tadi.

Xabardor bo'ling: bu bob dasturlash tili haqida o'ylashga odatlanganingizdan ancha chuqurroq qaziydi. Mening maqsadim sizga JS ning asosi qanday ishlashini, uni nima harakatga keltirshini qadrlashga yordam berishdir. Ushbu bob siz JS ni o'rganayotganingizda paydo bo'layotgan ba'zi "Nega?" savollariga javob berishni boshlashi kerak. Biroq, bu material hali ham tilning to'liq bayoni emas; kitob seriyasining qolgan qismi buning uchun! Bizning maqsadimiz hali ham shunchaki *boshlash*, va JS ning *his qilishi* bilan, u qanday o'sishi va kamayishi bilan ko'proq qulay bo'lish.

Ushbu material orqali shu qadar tez yugurish kerakki, siz o'tlar ichida yo'qotib qo'ymang. Men allaqachon o'nlab marta aytganman, **vaqtingizni oling**. Shunga qaramay, siz bu bobni qolgan savollar bilan tugatishingiz mumkin. Hammasi joyida, chunki oldingizda o'rganishni davom ettirishingiz uchun butun kitob seriyasi bor!

## Iteratsiya

Dasturlar asosan ma'lumotlarni qayta ishlash (va bu ma'lumotlar bo'yicha qarorlar qabul qilish) uchun qurilganligi sababli, ma'lumotlar orqali qadam tashlash uchun ishlatiladigan patternlar dasturning o'qilishiga katta ta'sir ko'rsatadi.

Iterator pattern o'nlab yillar davomida mavjud bo'lib, manbadan ma'lumotlarni bir vaqtning o'zida bir *bo'lak* sifatida iste'mol qilishning "standartlashtirilgan" yondashuvini taklif qiladi. G'oya shundan iboratki, butun to'plamni bir vaqtning o'zida qayta ishlashdan ko'ra, ma'lumotlar manbaini iteratsiya qilish - birinchi qismni qayta ishlash orqali ma'lumotlar to'plamini bosqichma-bosqich boshqarish, keyin keyingisi va h.k. - ko'proq tarqalgan va foydaliroqdir.

Relyatsion bazadagi `SELECT` so'rovini ifodalovchi ma'lumotlar strukturasini tasavvur qiling, u odatda natijalarni qatorlar sifatida tashkil qiladi. Agar bu so'rovda faqat bitta yoki bir nechta qator bo'lsa, siz butun natija to'plamini bir vaqtning o'zida boshqarishingiz, har bir qatorni local variablega tayinlashingiz va bu ma'lumotlar ustida tegishli operatsiyalarni bajarishingiz mumkin edi.

Lekin agar so'rovda 100 yoki 1000 (yoki undan ko'p!) qatorlar bo'lsa, bu ma'lumotlar bilan shug'ullanish uchun iterativ qayta ishlash kerak bo'ladi (odatda, loop).

Iterator pattern "iterator" deb nomlangan ma'lumotlar strukturasini belgilaydi, u asosiy ma'lumotlar manbasiga (so'rov natijasi qatorlari kabi) referensga ega bo'lib, `next()` kabi methodga ega. `next()` ni chaqirish ma'lumotlarning keyingi qismini qaytaradi (ya'ni, ma'lumotlar bazasi so'rovidan "record" yoki "row").

Siz har doim nechta ma'lumot qismlarini iteratsiya qilishingiz kerakligini bilmaysiz, shuning uchun pattern odatda butun to'plam orqali iteratsiya qilib, *oxirdan o'tganingizdan* keyin biron maxsus qiymat yoki exception orqali tugashni ko'rsatadi.

Iterator patternning ahamiyati ma'lumotlarni iterativ ravishda qayta ishlashning *standart* yo'liga rioya qilishda, bu esa har bir ma'lumotlar strukturasi/manbasi o'z ma'lumotlarini boshqarishning o'ziga xos usulini belgilashdan farqli o'laroq, toza va tushunishga osonroq kod yaratadi.

Ko'p yillik turli JS hamjamiyati sa'y-harakatlari natijasida o'zaro kelishilgan iteratsiya texnikasi atrofida, ES6 iterator pattern uchun maxsus protokolni to'g'ridan-to'g'ri tilda standartlashtirdi. Protokol `next()` methodini belgilaydi, uning qaytishi *iterator result* deb ataladigan objectdir; objectda `value` va `done` propertylar bor, bu yerda `done` boolean bo'lib, asosiy ma'lumotlar manbasi ustidan iteratsiya tugaguncha `false` bo'ladi.

### Iteratorlarni Iste'mol Qilish

ES6 iteratsiya protokoli mavjud bo'lganda, ma'lumotlar manbasini bir vaqtning o'zida bitta qiymat bo'yicha iste'mol qilish mumkin, har bir `next()` chaqiruvidan keyin `done` ning `true` ekanligini tekshirib, iteratsiyani to'xtatish uchun. Lekin bu yondashuv juda qo'lda amalga oshiriladi, shuning uchun ES6 ushbu iteratorlarni standartlashtirilgan iste'mol qilish uchun bir nechta mexanizmlarni (sintaksis va API'lar) ham o'z ichiga oladi.

Bunday mexanizmlardan biri `for..of` loopdir:

```js
// given an iterator of some data source:
var it = /* .. */;

// loop over its results one at a time
for (let val of it) {
    console.log(`Iterator value: ${ val }`);
}
// Iterator value: ..
// Iterator value: ..
// ..
```

| ESLATMA: |
| :--- |
| Biz bu yerda qo'lda loop ekvivalentini o'tkazib yuboramiz, lekin u aniq `for..of` loopdan kamroq o'qiladi! |

Iteratorlarni iste'mol qilish uchun tez-tez ishlatiladigan boshqa mexanizm `...` operatoridir. Bu operator aslida ikkita simmetrik shaklga ega: *spread* va *rest* (yoki men afzal ko'rgan *gather*). *Spread* shakli iterator-iste'molchi hisoblanadi.

Iteratorni *spread* qilish uchun, uni ichiga *spread* qilish uchun *biror narsa*ga ega bo'lishingiz kerak. JS'da ikkita imkoniyat mavjud: array yoki function chaqiruvi uchun argument ro'yxati.

Array spread:

```js
// spread an iterator into an array,
// with each iterated value occupying
// an array element position.
var vals = [ ...it ];
```

Function chaqiruvi spread:

```js
// spread an iterator into a function,
// call with each iterated value
// occupying an argument position.
doSomethingUseful( ...it );
```

Ikkala holatda ham, `...` ning iterator-spread shakli iteratordan barcha mavjud qiymatlarni olish va ularni qabul qiluvchi kontekstga (array, argument ro'yxati) joylashtirish (aka, spread) uchun iterator-iste'mol protokoliga (`for..of` loop bilan bir xil) amal qiladi.

### Iterable'lar

Iterator-iste'mol protokoli texnik jihatdan *iterable'lar*ni iste'mol qilish uchun aniqlangan; iterable bu ustida iteratsiya qilish mumkin bo'lgan qiymatdir.

Protokol avtomatik ravishda iterable'dan iterator instanceni yaratadi va *faqat o'sha iterator instance*ni tugallanishiga qadar iste'mol qiladi. Bu shuni anglatadiki, bitta iterable bir necha marta iste'mol qilinishi mumkin; har safar yangi iterator instance yaratiladi va ishlatiladi.

Xo'sh, biz iterable'larni qayerdan topamiz?

ES6 JS'dagi asosiy ma'lumotlar strukturasi/to'plam turlarini iterable sifatida aniqladi. Bunga stringlar, arraylar, maplar, setlar va boshqalar kiradi.

Ko'rib chiqing:

```js
// an array is an iterable
var arr = [ 10, 20, 30 ];

for (let val of arr) {
    console.log(`Array value: ${ val }`);
}
// Array value: 10
// Array value: 20
// Array value: 30
```

Arraylar iterable bo'lgani uchun, biz `...` spread operatori orqali iterator iste'molidan foydalanib, arrayni shallow-copy qilishimiz mumkin:

```js
var arrCopy = [ ...arr ];
```

Shuningdek, biz stringdagi belgilarni bir vaqtning o'zida bittadan iteratsiya qilishimiz mumkin:

```js
var greeting = "Hello world!";
var chars = [ ...greeting ];

chars;
// [ "H", "e", "l", "l", "o", " ",
//   "w", "o", "r", "l", "d", "!" ]
```

`Map` ma'lumotlar strukturasi objectlarni kalitlar sifatida ishlatadi, o'sha object bilan (har qanday turdagi) qiymatni bog'laydi. Maplar bu yerda ko'rilganidan farqli default iteratsiyaga ega, ya'ni iteratsiya faqat map qiymatlari ustida emas, balki uning *entry*lari ustida. *Entry* bu ham kalitni, ham qiymatni o'z ichiga olgan tuple (2-elementli array) dir.

Ko'rib chiqing:

```js
// given two DOM elements, `btn1` and `btn2`

var buttonNames = new Map();
buttonNames.set(btn1,"Button 1");
buttonNames.set(btn2,"Button 2");

for (let [btn,btnName] of buttonNames) {
    btn.addEventListener("click",function onClick(){
        console.log(`Clicked ${ btnName }`);
    });
}
```

Default map iteratsiyasi ustidagi `for..of` loopda, biz har bir iste'mol qilingan tuple'ni tegishli kalit/qiymat juftliklariga (`btn1` / `"Button 1"` va `btn2` / `"Button 2"`) ajratish uchun `[btn,btnName]` sintaksisidan ("array destructuring" deb ataladi) foydalanamiz.

JS'dagi o'rnatilgan iterable'larning har biri default iteratsiyani ochib beradi, bu sizning intuitsiyangizga mos kelishi mumkin. Lekin siz kerak bo'lsa, aniqroq iteratsiyani ham tanlashingiz mumkin. Masalan, agar biz yuqoridagi `buttonNames` map'ining faqat qiymatlarini iste'mol qilmoqchi bo'lsak, faqat qiymatli iteratorni olish uchun `values()` ni chaqirishimiz mumkin:

```js
for (let btnName of buttonNames.values()) {
    console.log(btnName);
}
// Button 1
// Button 2
```

Yoki agar biz array iteratsiyasida indeks *va* qiymatni xohlasak, `entries()` methodi bilan entries iteratorni yaratishimiz mumkin:

```js
var arr = [ 10, 20, 30 ];

for (let [idx,val] of arr.entries()) {
    console.log(`[${ idx }]: ${ val }`);
}
// [0]: 10
// [1]: 20
// [2]: 30
```

Ko'p jihatdan, JS'dagi barcha o'rnatilgan iterable'lar uchta iterator shakliga ega: faqat kalitlar (`keys()`), faqat qiymatlar (`values()`) va entry'lar (`entries()`).

O'rnatilgan iterable'lardan foydalanishdan tashqari, siz o'z ma'lumotlar strukturalaringiz iteratsiya protokoliga rioya qilishini ta'minlashingiz mumkin; buni qilish sizning ma'lumotlaringizni `for..of` looplar va `...` operatori bilan iste'mol qilish qobiliyatiga ega bo'lishingizni anglatadi. Ushbu protokolda "Standartlashtirish" umumiy jihatdan ko'proq tanib olinadigan va o'qiladigan kodni anglatadi.

| ESLATMA: |
| :--- |
| Siz ushbu muhokamada yuz bergan nozik o'zgarishni payqagan bo'lishingiz mumkin. Biz **iteratorlar**ni iste'mol qilish haqida gaplashishni boshladik, lekin keyin **iterable'lar** ustida iteratsiya qilish haqida gaplashishga o'tdik. Iteratsiya-iste'mol protokoli *iterable* ni kutadi, lekin biz to'g'ridan-to'g'ri *iterator* ni taqdim eta olishimizning sababi shundaki, iterator o'zining o'zi iterable hisoblanadi! Mavjud iteratordan iterator instanceni yaratishda, iteratorning o'zi qaytariladi. |

## Closure

Ehtimol uni anglamasdan, deyarli har bir JS dasturchisi closure'dan foydalangan. Aslida, closure ko'pchilik tillarda eng keng tarqalgan dasturlash funktsiyalaridan biridir. U hatto variablelar yoki looplar kabi tushunish uchun muhim bo'lishi mumkin; u shunchalik asosiydir.

Shunga qaramay, u qandaydir yashirin, deyarli sehrli his etiladi. Va u ko'pincha juda mavhum yoki juda norasmiy atamalarda muhokama qilinadi, bu bizga u nima ekanligini aniq belgilashga juda kam yordam beradi.

Biz dasturlarda closure qayerda ishlatilishini taniy olishimiz kerak, chunki closure mavjudligi yoki yo'qligi ba'zan xatolarning sababi (yoki hatto samaradorlik muammolarining sababi) bo'ladi.

Shunday qilib, keling, closure'ni pragmatik va konkret tarzda ta'riflaymiz:

> Closure bu function o'z scope'idan tashqaridagi variablelarni eslab qolishi va ularga kirishda davom etishidir, hatto function boshqa scope'da bajarilganda ham.

Bu yerda biz ikkita ta'riflovchi xususiyatni ko'ramiz. Birinchidan, closure functionning tabiati qismidir. Objectlar closure olmaydi, functionlar oladi. Ikkinchidan, closure'ni kuzatish uchun, siz functionni u dastlab aniqlangan joydan boshqa scope'da bajarishingiz kerak.

Ko'rib chiqing:

```js
function greeting(msg) {
    return function who(name) {
        console.log(`${ msg }, ${ name }!`);
    };
}

var hello = greeting("Hello");
var howdy = greeting("Howdy");

hello("Kyle");
// Hello, Kyle!

hello("Sarah");
// Hello, Sarah!

howdy("Grant");
// Howdy, Grant!
```

Birinchidan, `greeting(..)` tashqi functioni bajariladi, ichki function `who(..)` ning instanceni yaratadi; bu function `msg` variable ustida closurelanadi, bu `greeting(..)` ning tashqi scope'idan parametrdir. Bu ichki function qaytarilganda, uning referensi tashqi scope'dagi `hello` variablega tayinlanadi. Keyin biz `greeting(..)` ni ikkinchi marta chaqiramiz, yangi ichki function instanceni yaratamiz, yangi `msg` ustida yangi closure bilan, va bu referensni `howdy` ga tayinlash uchun qaytaramiz.

`greeting(..)` function ishlashni tugatganda, odatda biz uning barcha variablelari garbage collection qilinishini (xotiradan olib tashlanishini) kutgan bo'lar edik. Biz har bir `msg` ning yo'qolishini kutgan bo'lar edik, lekin ular yo'qolmaydi. Sababi closure. Ichki function instancelari hali ham tirik bo'lganligi sababli (mos ravishda `hello` va `howdy` ga tayinlangan), ularning closurelari hali ham `msg` variablelarini saqlab turishmoqda.

Ushbu closurelar `msg` variable qiymatining snapshot'i emas; ular variable'ning o'zining to'g'ridan-to'g'ri bog'lanishi va saqlanishidir. Bu closure aslida vaqt o'tishi bilan bu variablelarga yangilanishlarni kuzatishi (yoki yaratishi!) mumkinligini anglatadi.

```js
function counter(step = 1) {
    var count = 0;
    return function increaseCount(){
        count = count + step;
        return count;
    };
}

var incBy1 = counter(1);
var incBy3 = counter(3);

incBy1();       // 1
incBy1();       // 2

incBy3();       // 3
incBy3();       // 6
incBy3();       // 9
```

Ichki `increaseCount()` functionning har bir instancesi o'zining tashqi `counter(..)` functionning scope'idan `count` ham `step` variablelari ustida closure qilingan. `step` vaqt o'tishi bilan bir xil qoladi, lekin `count` o'sha ichki functionning har bir chaqiruvida yangilanadi. Closure variablelar ustida, qiymatlarning faqat snapshot'lari ustida emas, shuning uchun bu yangilanishlar saqlanib qoladi.

Closure asinxron kod bilan, masalan callbacklar bilan ishlashda eng keng tarqalgan. Ko'rib chiqing:

```js
function getSomeData(url) {
    ajax(url,function onResponse(resp){
        console.log(
            `Response (from ${ url }): ${ resp }`
        );
    });
}

getSomeData("https://some.url/wherever");
// Response (from https://some.url/wherever): ...
```

Ichki function `onResponse(..)` `url` ustida closure qilingan va shuning uchun Ajax chaqiruvi qaytguncha va `onResponse(..)` ni bajarguncha uni saqlab qoladi va eslab qoladi. Garchi `getSomeData(..)` darhol tugasa ham, `url` parametr variablesi kerak bo'lgan vaqt davomida closure'da tirik saqlanadi.

Tashqi scope function bo'lishi shart emas - u odatda shunday, lekin har doim ham emas - faqat ichki functiondan kirilgan tashqi scope'da kamida bitta variable bo'lishi kerak:

```js
for (let [idx,btn] of buttons.entries()) {
    btn.addEventListener("click",function onClick(){
       console.log(`Clicked on button (${ idx })!`);
    });
}
```

Bu loop `let` e'lonlaridan foydalanayotganligi sababli, har bir iteratsiya yangi block-scoped (aka, local) `idx` va `btn` variablelarni oladi; loop shuningdek, har safar yangi ichki `onClick(..)` functionni yaratadi. Bu ichki function `idx` ustida closure qilinadi, click handler `btn` ga o'rnatilgan vaqt davomida uni saqlab qoladi. Shunday qilib, har bir tugma bosilganda, uning handleri o'zining bog'langan indeks qiymatini chop etishi mumkin, chunki handler o'zining tegishli `idx` variableini eslab qoladi.

Esda tuting: bu closure qiymat ustida emas (`1` yoki `3` kabi), balki `idx` variable'ning o'zi ustida.

Closure har qanday tilda eng keng tarqalgan va muhim dasturlash patternlaridan biridir. Lekin bu ayniqsa JS uchun to'g'ri; closure'dan u yoki bu tarzda foydalanmasdan foydali biror narsa qilishni tasavvur qilish qiyin.

Agar siz hali ham closure haqida noaniq yoki qaltirab his qilayotgan bo'lsangiz, 2-kitobning aksariyati, *Scope & Closures*, shu mavzuga qaratilgan.

## `this` Kalit So'zi

JS ning eng kuchli mexanizmlaridan biri ayni paytda eng noto'g'ri tushunilganlaridan biridir: `this` kalit so'zi. Umumiy noto'g'ri tushuncha shundaki, functionning `this` functionning o'ziga murojaat qiladi. `this` boshqa tillarda qanday ishlashi tufayli, boshqa noto'g'ri tushuncha shundaki, `this` method tegishli bo'lgan instancega ishora qiladi. Ikkalasi ham noto'g'ri.

Ilgari muhokama qilinganidek, function aniqlanganda, u closure orqali o'zining o'rab oluvchi scope'iga *biriktirilgan*. Scope variablelarga referenslar qanday hal qilinishini nazorat qiladigan qoidalar to'plamidir.

Lekin functionlar o'zlarining scope'laridan tashqari, ular nimaga kira olishiga ta'sir qiladigan boshqa xususiyatga ham ega. Bu xususiyat eng yaxshi *bajarilish konteksti* sifatida tavsiflanadi va u `this` kalit so'zi orqali functionga ochiladi.

Scope statikdir va siz functionni aniqlagan payt va joyda mavjud bo'lgan o'zgarmas variablelar to'plamini o'z ichiga oladi, lekin functionning bajarilish *konteksti* dinamikdir, butunlay **u qanday chaqirilganiga** bog'liq (u qaerda aniqlangan yoki hatto qaerdan chaqirilganidan qat'i nazar).

`this` functionning ta'rifiga asoslangan functionning o'zgarmas xususiyati emas, balki function har safar chaqirilganda aniqlanadigan dinamik xususiyatdir.

*Bajarilish konteksti* haqida o'ylashning bir yo'li shundaki, u functionga bajarilayotgan paytda property'lari mavjud qilinadigan ko'rinadigan objectdir. Buni scope bilan solishtiring, uni ham *object* sifatida tasavvur qilish mumkin; faqatgina, *scope object*i JS engine ichida yashirin, u o'sha function uchun har doim bir xil va uning *property*lari function ichida mavjud bo'lgan identifier variablelar shaklini oladi.

```js
function classroom(teacher) {
    return function study() {
        console.log(
            `${ teacher } says to study ${ this.topic }`
        );
    };
}
var assignment = classroom("Kyle");
```

Tashqi `classroom(..)` function `this` kalit so'ziga hech qanday referens qilmaydi, shuning uchun u hozirgacha ko'rgan boshqa functionlar kabi. Lekin ichki `study()` function `this` ga referens qiladi, bu uni `this`-xabardor functionga aylantiradi. Boshqacha qilib aytganda, bu o'zining *bajarilish konteksti*ga bog'liq function.

| ESLATMA: |
| :--- |
| `study()` shuningdek o'zining tashqi scope'idan `teacher` variable ustida closure qilingan. |

`classroom("Kyle")` tomonidan qaytarilgan ichki `study()` function `assignment` deb nomlangan variablega tayinlangan. Xo'sh, `assignment()` (aka `study()`) qanday chaqirilishi mumkin?

```js
assignment();
// Kyle says to study undefined  -- Oops :(
```

Ushbu parchada, biz `assignment()` ni oddiy, normal function sifatida chaqiramiz, unga hech qanday *bajarilish konteksti* taqdim etmasdan.

Ushbu dastur qat'iy rejimda emasligi sababli (1-bobga qarang, "Qat'iy Gapiradigan Bo'lsak"), **hech qanday kontekst ko'rsatilmagan holda** chaqirilgan kontekst-xabardor functionlar kontekstni global objectga (`window` brauzerda) default qiladi. `topic` nomli global variable yo'qligi sababli (va shuning uchun global objectda bunday property yo'q), `this.topic` `undefined` ga hal qilinadi.

Endi ko'rib chiqing:

```js
var homework = {
    topic: "JS",
    assignment: assignment
};

homework.assignment();
// Kyle says to study JS
```

`assignment` function referensining nusxasi `homework` objectida property sifatida o'rnatiladi va keyin u `homework.assignment()` sifatida chaqiriladi. Bu shuni anglatadiki, o'sha function chaqiruvi uchun `this` `homework` object bo'ladi. Shuning uchun, `this.topic` `"JS"` ga hal qilinadi.

Nihoyat:

```js
var otherHomework = {
    topic: "Math"
};

assignment.call(otherHomework);
// Kyle says to study Math
```

Functionni chaqirishning uchinchi yo'li `call(..)` methodi bilan, u function chaqiruvi uchun `this` referensni o'rnatish uchun foydalaniladigan objectni (`otherHomework` bu yerda) oladi. Property referens `this.topic` `"Math"` ga hal qilinadi.

Uchta turli yo'l bilan chaqirilgan bir xil kontekst-xabardor function, har safar `this` qaysi objectga referens qilishi uchun turli javoblarni beradi.

`this`-xabardor functionlarning - va ularning dinamik kontekstining - afzalligi bu turli objectlardan ma'lumotlar bilan bitta functionni ko'proq moslashuvchan qayta ishlatish qobiliyatidir. Scope ustida closure qilingan function hech qachon boshqa scope yoki variablelar to'plamiga referens qila olmaydi. Lekin dinamik `this` kontekst xabardorligiga ega bo'lgan function ma'lum vazifalar uchun juda foydali bo'lishi mumkin.

## Prototype'lar

`this` function bajarilishining xususiyati bo'lsa, prototype objectning xususiyati va aniqrog'i property kirishining hal qilinishi hisoblanadi.

Prototype haqida ikki object o'rtasidagi bog'lanish sifatida o'ylang; bog'lanish sahna ortida yashirin, garchi uni ochish va kuzatish usullari mavjud. Bu prototype bog'lanish object yaratilganda sodir bo'ladi; u allaqachon mavjud bo'lgan boshqa objectga bog'lanadi.

Prototype'lar orqali birgalikda bog'langan objectlar seriyasi "prototype zanjiri" deb ataladi.

Ushbu prototype bog'lanishining maqsadi (ya'ni, B objectdan boshqa A objectga) B'da mavjud bo'lmagan property/methodlar uchun B ga kirish A ga boshqarish uchun *delegat qilinadi*. Property/method kirishini delegat qilish ikkita (yoki undan ko'p!) objectga vazifani bajarish uchun bir-biri bilan hamkorlik qilish imkonini beradi.

Objectni oddiy literal sifatida aniqlashni ko'rib chiqing:

```js
var homework = {
    topic: "JS"
};
```

`homework` objecti faqat bitta propertyga ega: `topic`. Biroq, uning default prototype bog'lanishi `Object.prototype` objectga ulanadi, unda `toString()` va `valueOf()` kabi umumiy o'rnatilgan methodlar mavjud.

Biz `homework` dan `Object.prototype` ga ushbu prototype bog'lanish *delegatsiyasini* kuzatishimiz mumkin:

```js
homework.toString();    // [object Object]
```

`homework.toString()` ishlaydi, garchi `homework` da `toString()` methodi aniqlanmagan bo'lsa ham; delegatsiya o'rniga `Object.prototype.toString()` ni chaqiradi.

### Object Bog'lanish

Object prototype bog'lanishini aniqlash uchun, siz `Object.create(..)` utility yordamida objectni yaratishingiz mumkin:

```js
var homework = {
    topic: "JS"
};

var otherHomework = Object.create(homework);

otherHomework.topic;   // "JS"
```

`Object.create(..)` ning birinchi argumenti yangi yaratilgan objectni bog'lash uchun objectni belgilaydi va keyin yangi yaratilgan (va bog'langan!) objectni qaytaradi.

4-rasm uchta object (`otherHomework`, `homework` va `Object.prototype`) ning prototype zanjirida qanday bog'langanligini ko'rsatadi:

<figure>
    <img src="images/fig4.png" width="200" alt="Prototype chain with 3 objects" align="center">
    <figcaption><em>4-rasm: Prototype zanjirida objectlar</em></figcaption>
    <br><br>
</figure>

Prototype zanjiri orqali delegatsiya faqat propertyda qiymatni qidirish uchun kirishlar uchun qo'llaniladi. Agar siz objectning propertyiga assign qilsangiz, bu to'g'ridan-to'g'ri objectga qo'llaniladi, object qayerga prototype bog'langanidan qat'i nazar.

| MASLAHAT: |
| :--- |
| `Object.create(null)` hech qaerga prototype bog'lanmagan objectni yaratadi, shuning uchun u faqat mustaqil objectdir; ba'zi hollarda, bu afzalroq bo'lishi mumkin. |

Ko'rib chiqing:

```js
homework.topic;
// "JS"

otherHomework.topic;
// "JS"

otherHomework.topic = "Math";
otherHomework.topic;
// "Math"

homework.topic;
// "JS" -- not "Math"
```

`topic` ga assign qilish to'g'ridan-to'g'ri `otherHomework` da o'sha nomdagi propertyni yaratadi; `homework` dagi `topic` propertyga ta'siri yo'q. Keyingi statement keyin `otherHomework.topic` ga kiradi va biz o'sha yangi propertydan delegatsiya qilinmagan javobni ko'ramiz: `"Math"`.

5-rasm `otherHomework.topic` propertyini yaratuvchi assignmentdan keyin objectlar/propertylarni ko'rsatadi:

<figure>
    <img src="images/fig5.png" width="200" alt="3 objects linked, with shadowed property" align="center">
    <figcaption><em>5-rasm: Soyali 'topic' property</em></figcaption>
    <br><br>
</figure>

`otherHomework` dagi `topic` zanjiridagi `homework` objectida bir xil nomdagi propertyni "soyalashtiryapti".

| ESLATMA: |
| :--- |
| Prototype bog'lanish bilan object yaratishning boshqa ochiq aytganda murakkabroq, lekin ehtimol hali ham ko'proq tarqalgan usuli ES6'da `class` (2-bobga qarang, "Classlar") qo'shilishidan oldin "prototypal class" patternidan foydalanishdir. Biz bu mavzuni A ilovasida, "Prototypal 'Class'lar" da batafsil ko'rib chiqamiz. |

### `this` Qayta Ko'rib Chiqildi

Biz `this` kalit so'zini avvalroq ko'rib chiqdik, lekin uning haqiqiy ahamiyati u prototype-delegat qilingan function chaqiruvlarini qanday kuchaytirshini hisobga olganda yorqinroq namoyon bo'ladi. Haqiqatan ham, `this` function qanday chaqirilganiga asoslangan dinamik kontekstni qo'llab-quvvatlashining asosiy sabablaridan biri shundaki, prototype zanjiri orqali delegatsiya qiladigan objectlardagi method chaqiruvlari hali ham kutilgan `this` ni saqlab qoladi.

Ko'rib chiqing:

```js
var homework = {
    study() {
        console.log(`Please study ${ this.topic }`);
    }
};

var jsHomework = Object.create(homework);
jsHomework.topic = "JS";
jsHomework.study();
// Please study JS

var mathHomework = Object.create(homework);
mathHomework.topic = "Math";
mathHomework.study();
// Please study Math
```

Ikkala object `jsHomework` va `mathHomework` har biri yagona `homework` objectiga prototype bog'lanadi, unda `study()` function mavjud. `jsHomework` va `mathHomework` ning har biriga o'zlarining `topic` property beriladi (6-rasmga qarang).

<figure>
    <img src="images/fig6.png" width="495" alt="4 objects prototype linked" align="center">
    <figcaption><em>6-rasm: Umumiy parent'ga bog'langan ikkita object</em></figcaption>
    <br><br>
</figure>

`jsHomework.study()` `homework.study()` ga delegat qiladi, lekin o'sha bajarilish uchun uning `this` (`this.topic`) function qanday chaqirilganligiga ko'ra `jsHomework` ga hal qilinadi, shuning uchun `this.topic` `"JS"` bo'ladi. Xuddi shunday `mathHomework.study()` `homework.study()` ga delegat qiladi, lekin hali ham `this` ni `mathHomework` ga hal qiladi va shuning uchun `this.topic` `"Math"` bo'ladi.

Agar `this` `homework` ga hal qilingan bo'lsa, oldingi kod parchasi ancha kamroq foydali bo'lar edi. Shunga qaramay, ko'plab boshqa tillarda, `this` `homework` bo'lishi kerakdek tuyuladi, chunki `study()` method haqiqatan ham `homework` da aniqlangan.

Ko'pgina boshqa tillardan farqli o'laroq, JS ning `this` ning dinamik bo'lishi prototype delegatsiyasining va aslida `class` ning kutilganidek ishlashiga ruxsat berishning muhim komponentidir!

## "Nega?" Deb So'rash

Ushbu bobdan olish kerak bo'lgan asosiy narsa shundaki, JS ning yuzasiga qarab ko'rinishdan ko'ra, kapotning ostida ancha ko'proq narsa bor.

Siz JS ni *boshlash* va yaqinroq bilish paytida, mashq qilishingiz va mustahkamlashingizingiz mumkin bo'lgan eng muhim ko'nikmalardan biri qiziquvchanlik va tilda biror narsaga duch kelganingizda "Nega?" deb so'rash san'atidir.

Garchi bu bob ba'zi mavzularda juda chuqur kirgan bo'lsa ham, ko'plab tafsilotlar hali ham butunlay o'tkazib yuborilgan. Bu yerda o'rganish uchun ko'proq narsa bor va bu yo'l sizning kodingizga *to'g'ri* savollarni berishdan boshlanadi. To'g'ri savollarni berish yaxshiroq dasturchiga aylanishning muhim ko'nikmasidir.

Ushbu kitobning yakuniy bobida, biz *You Don't Know JS Yet* kitob seriyasining qolgan qismida yoritilgandek, JS qanday bo'linganligini qisqacha ko'rib chiqamiz. Shuningdek, ushbu kitobning B ilovasini o'tkazib yubormang, unda ushbu kitobda yoritilgan ba'zi asosiy mavzularni ko'rib chiqish uchun mashq kodi mavjud.

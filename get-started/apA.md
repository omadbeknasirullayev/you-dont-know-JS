# You Don't Know JS Yet: Get Started - 2nd Edition
# Ilova A: Chuqurroq O'rganish

Ushbu ilovada biz asosiy boblarning ayrim mavzularini biroz batafsil ko'rib chiqamiz. Bu kontentni kitob seriyasining qolgan qismlarida yoritiladigan nozik tafsilotlarning ixtiyoriy oldindan ko'rib chiqishi sifatida tasavvur qiling.

## Qiymatlar va Referenslar (References)

2-bobda biz qiymatlarning ikki asosiy turini ko'rib chiqdik: primitive'lar va object'lar. Ammo biz hali ularning orasidagi asosiy farqni muhokama qilmadik: bu qiymatlar qanday tayinlanadi va uzatiladi.

Ko'pgina tillarda dasturchi qiymatni o'zi sifatida yoki qiymatga referens sifatida tayinlash/uzatishni tanlashi mumkin. Biroq JS'da bu qaror butunlay qiymat turiga bog'liq. Bu ko'plab boshqa tillardan kelgan dasturchilarga JS'dan foydalanishni boshlaganlarida ajablantiradigan narsa.

Agar siz qiymatning o'zini tayinlasangiz/uzatsangiz, qiymat nusxalanadi. Masalan:

```js
var myName = "Kyle";

var yourName = myName;
```

Bu yerda `yourName` o'zgaruvchisi `myName` da saqlangan qiymatdan alohida `"Kyle"` string nusxasiga ega. Buning sababi, qiymat primitive hisoblanadi va primitive qiymatlar har doim **qiymat nusxalari** sifatida tayinlanadi/uzatiladi.

Mana ikki alohida qiymat ishtirokini qanday isbotlash mumkin:

```js
var myName = "Kyle";

var yourName = myName;

myName = "Frank";

console.log(myName);
// Frank

console.log(yourName);
// Kyle
```

Ko'rdingizmi, `yourName` o'zgaruvchisi `myName` ni `"Frank"` ga qayta tayinlashdan ta'sirlanmadi? Buning sababi, har bir o'zgaruvchi o'zining qiymat nusxasiga ega.

Aksincha, referenslar bu ikki yoki undan ortiq o'zgaruvchilar bir xil qiymatga ishora qiladi degan g'oya bo'lib, bu umumiy qiymatni o'zgartirish har qanday referens orqali kirishda aks etadi. JS'da faqat object qiymatlari (array'lar, object'lar, function'lar va h.k.) referens sifatida qaraladi.

Quyidagini ko'rib chiqing:

```js
var myAddress = {
    street: "123 JS Blvd",
    city: "Austin",
    state: "TX"
};

var yourAddress = myAddress;

// I've got to move to a new house!
myAddress.street = "456 TS Ave";

console.log(yourAddress.street);
// 456 TS Ave
```

Chunki `myAddress` ga tayinlangan qiymat object bo'lgani uchun, u referens orqali saqlanadi/tayinlanadi va shuning uchun `yourAddress` o'zgaruvchisiga tayinlash referensning nusxasi bo'ladi, object qiymatining o'zi emas. Shuning uchun `myAddress.street` ga tayinlangan yangilangan qiymat `yourAddress.street` ga kirganimizda aks etadi. `myAddress` va `yourAddress` yagona umumiy object'ga referensning nusxalariga ega, shuning uchun birini yangilash ikkalasini yangilashdir.

Yana takrorlaymiz, JS qiymat turi asosida qiymat-nusxasi va referens-nusxasi xatti-harakatini tanlaydi. Primitive'lar qiymat orqali saqlanadi, object'lar referens orqali saqlanadi. JS'da buni har qanday yo'nalishda bekor qilishning yo'li yo'q.

## Juda Ko'p Function Shakllari

2-bobning "Function'lar" bo'limidan ushbu parchani esga oling:

```js
var awesomeFunction = function(coolThings) {
    // ..
    return amazingStuff;
};
```

Bu yerdagi function expression *anonymous function expression* (nomsiz function ifoda) deb ataladi, chunki `function` kalit so'zi va `(..)` parametr ro'yxati orasida nom identifikatori yo'q. Bu nuqta ko'plab JS dasturchilarda chalkashlik tug'diradi, chunki ES6'dan boshlab JS anonymous function'da "nom xulosa qilish" (name inference) ni amalga oshiradi:

```js
awesomeFunction.name;
// "awesomeFunction"
```

Function'ning `name` property'si uning bevosita berilgan nomini (declaration holatida) yoki anonymous function expression holatida xulosa qilingan nomini ko'rsatadi. Bu qiymat odatda dasturchi vositalari tomonidan function qiymatini tekshirishda yoki xatolik stack trace'ini xabar qilishda ishlatiladi.

Shunday qilib, hatto anonymous function expression ham nom *olishi mumkin*. Biroq, nom xulosa qilish faqat cheklangan holatlarda sodir bo'ladi, masalan, function expression tayinlanganda (`=` bilan). Agar siz function expression'ni function chaqiruviga argument sifatida uzatsangiz, masalan, nom xulosa qilish sodir bo'lmaydi; `name` property'si bo'sh string bo'ladi va dasturchi konsoli odatda "(anonymous function)" deb xabar beradi.

Agar nom xulosa qilingan bo'lsa ham, **bu hali ham anonymous function.** Nima uchun? Chunki xulosa qilingan nom metadata string qiymati, function'ga murojaat qilish uchun mavjud identifikator emas. Anonymous function o'z ichidan o'ziga murojaat qilish uchun foydalaniladigan identifikatorga ega emas—rekursiya, event unbinding va h.k. uchun.

Anonymous function expression shaklini quyidagi bilan solishtiring:

```js
// let awesomeFunction = ..
// const awesomeFunction = ..
var awesomeFunction = function someName(coolThings) {
    // ..
    return amazingStuff;
};

awesomeFunction.name;
// "someName"
```

Bu function expression *named function expression* (nomli function ifoda) hisoblanadi, chunki `someName` identifikatori to'g'ridan-to'g'ri compile vaqtida function expression bilan bog'langan; `awesomeFunction` identifikatori bilan bog'lanish hali ham o'sha statementning runtime vaqtida sodir bo'ladi. Bu ikki identifikator bir xil bo'lishi shart emas; ba'zida ularni turlicha qilish mantiqiy, boshqa hollarda ularni bir xil qilish yaxshiroqdir.

Shuni ham ta'kidlash kerakki, aniq function nomi, ya'ni `someName` identifikatori `name` property'si uchun *nom* tayinlashda ustuvorlikka ega.

Function expression'lar nomli yoki anonymous bo'lishi kerakmi? Fikrlar bu borada keng farq qiladi. Aksariyat dasturchlar anonymous function'lardan foydalanishdan tashvishlanmaydilar. Ular qisqaroq va JS kodining keng doirasida shubhasiz ko'proq uchraydi.

Mening fikrimcha, agar function dasturingizda mavjud bo'lsa, uning maqsadi bor; aks holda, uni olib tashlang! Va agar uning maqsadi bo'lsa, u maqsadni tavsiflovchi tabiiy nomga ega.

Agar function nomga ega bo'lsa, siz kod muallifi sifatida bu nomni kodga kiritishingiz kerak, shunda o'quvchi bu nomni o'qish va o'sha function'ning manba kodini aqliy ravishda bajarish orqali xulosa qilishga majbur bo'lmasligingiz kerak. Hatto `x * 2` kabi oddiy function tanasi ham "double" yoki "multBy2" kabi nomni xulosa qilish uchun o'qilishi kerak; bu qisqa qo'shimcha aqliy ish kerak emas, chunki siz bir marta function'ni "double" yoki "multBy2" deb nomlash uchun bir soniya ajratishingiz mumkin, bu esa o'quvchini kelajakda har safar o'qilganda takroriy aqliy ishdan xalos qiladi.

Afsuski, ba'zi jihatlarda, 2020 yil boshidan boshlab JS'da ko'plab boshqa function ta'rif shakllari mavjud (kelajakda yana ko'proq bo'lishi mumkin!).

Mana yana ba'zi declaration shakllari:

```js
// generator function declaration
function *two() { .. }

// async function declaration
async function three() { .. }

// async generator function declaration
async function *four() { .. }

// named function export declaration (ES6 modules)
export function five() { .. }
```

Va mana (ko'plab!) function expression shakllaridan yana ba'zilari:

```js
// IIFE
(function(){ .. })();
(function namedIIFE(){ .. })();

// asynchronous IIFE
(async function(){ .. })();
(async function namedAIIFE(){ .. })();

// arrow function expressions
var f;
f = () => 42;
f = x => x * 2;
f = (x) => x * 2;
f = (x,y) => x * y;
f = x => ({ x: x * 2 });
f = x => { return x * 2; };
f = async x => {
    var y = await doSomethingAsync(x);
    return y * 2;
};
someOperation( x => x * 2 );
// ..
```

Shuni yodda tutingki, arrow function expression'lar **sintaktik jihatdan anonymous**, ya'ni sintaksis function uchun to'g'ridan-to'g'ri nom identifikatorini berish usulini taqdim etmaydi. Function expression xulosa qilingan nomni olishi mumkin, lekin faqat agar u tayinlash shakllaridan biri bo'lsa, function chaqiruvi argumenti sifatida uzatiladigan (ko'proq uchraydigan!) shaklda emas (parchaning oxirgi satrida bo'lgani kabi).

Men anonymous function'larni dasturlaringizda tez-tez ishlatish yaxshi fikr deb o'ylamaganim uchun, men `=>` arrow function shaklidan foydalanish tarafdori emasman. Bu turdagi function aslida ma'lum bir maqsadga ega (ya'ni, `this` kalit so'zini leksik jihatdan boshqarish), lekin bu biz yozgan har bir function uchun undan foydalanishimiz kerak degani emas. Har bir ish uchun eng mos vositadan foydalaning.

Function'lar shuningdek, class ta'riflarida va object literal ta'riflarida ham ko'rsatilishi mumkin. Ular odatda bu shakllarda "method'lar" deb ataladi, garchi JS'da bu termin "function" ustidan ko'p kuzatiladigan farqga ega emas:

```js
class SomethingKindaGreat {
    // class methods
    coolMethod() { .. }   // no commas!
    boringMethod() { .. }
}

var EntirelyDifferent = {
    // object methods
    coolMethod() { .. },   // commas!
    boringMethod() { .. },

    // (anonymous) function expression property
    oldSchool: function() { .. }
};
```

Voy! Bu function'larni aniqlashning juda ko'p turli usullari.

Bu yerda oddiy qisqa yo'l yo'q; siz shunchaki barcha function shakllari bilan tanishishingiz kerak, shunda siz ularni mavjud kodda taniy olasiz va yozgan kodingizda ularni to'g'ri ishlatishingiz mumkin. Ularni yaqindan o'rganing va mashq qiling!

## Majburiy Shartli Taqqoslash (Coercive Conditional Comparison)

Ha, bu bo'lim nomi ancha murakkab. Lekin biz nima haqida gapiryapmiz? Biz shartli ifodalar qarorlarni qabul qilish uchun coercion-yo'naltirilgan taqqoslashlarni bajarishi kerakligi haqida gapiryapmiz.

`if` va `? :`-ternary statement'lar, shuningdek `while` va `for` sikllaridagi test shartlari, barchasi yashirin qiymat taqqoslashini amalga oshiradi. Lekin qanday turdagi? Bu "qat'iy" (strict) yoki "majburiy" (coercive)? Aslida ikkalasi ham.

Quyidagini ko'rib chiqing:

```js
var x = 1;

if (x) {
    // will run!
}

while (x) {
    // will run, once!
    x = false;
}
```

Siz bu `(x)` shartli ifodalarini quyidagicha tasavvur qilishingiz mumkin:

```js
var x = 1;

if (x == true) {
    // will run!
}

while (x == true) {
    // will run, once!
    x = false;
}
```

Ushbu aniq holatda -- `x` ning qiymati `1` bo'lganda -- bu aqliy model ishlaydi, lekin u kengroq ma'noda aniq emas. Quyidagini ko'rib chiqing:

```js
var x = "hello";

if (x) {
    // will run!
}

if (x == true) {
    // won't run :(
}
```

Voy. Xo'sh, `if` statement aslida nima qilyapti? Bu aniqroq aqliy model:

```js
var x = "hello";

if (Boolean(x) == true) {
    // will run
}

// which is the same as:

if (Boolean(x) === true) {
    // will run
}
```

Chunki `Boolean(..)` function'i har doim boolean turida qiymat qaytaradi, bu parchadagi `==` va `===` ahamiyatsiz; ikkalasi ham bir xil ishni bajaradi. Lekin muhim qism shundaki, taqqoslashdan oldin coercion sodir bo'ladi, `x` hozir qanday turdagi bo'lsa ham, boolean'ga.

Siz JS taqqoslashlarida coercion'lardan qochib qutula olmaysiz. Tayyorlaning va ularni o'rganing.

## Prototypal "Class"lar

3-bobda biz prototype'larni tanishtirib, object'larni prototype zanjiri orqali qanday bog'lashimiz mumkinligini ko'rsatdik.

Bunday prototype bog'lanishlarini o'rnatishning boshqa usuli ES6 `class` tizimining nafosatining (2-bobga qarang, "Class'lar") (rostini aytsam, xunuk) o'tmishdoshi sifatida xizmat qilgan va prototypal class'lar deb ataladi.

| MASLAHAT: |
| :--- |
| Bu kod uslubi hozirgi paytda JS'da juda kam uchrayotgan bo'lsa-da, ish suhbatlarida bu haqida so'rash hali ham hayratlanarli darajada keng tarqalgan! |

Avval `Object.create(..)` kodlash uslubini esga olaylik:

```js
var Classroom = {
    welcome() {
        console.log("Welcome, students!");
    }
};

var mathClass = Object.create(Classroom);

mathClass.welcome();
// Welcome, students!
```

Bu yerda `mathClass` object'i o'zining prototype'i orqali `Classroom` object'iga bog'langan. Bu bog'lanish orqali `mathClass.welcome()` function chaqiruvi `Classroom` da aniqlangan method'ga delegat qilinadi.

Prototypal class namunasi bu delegatsiya xatti-harakatini "meros" (inheritance) deb belgilagan bo'lar edi va muqobil ravishda uni (bir xil xatti-harakat bilan) quyidagicha aniqlagan bo'lar edi:

```js
function Classroom() {
    // ..
}

Classroom.prototype.welcome = function hello() {
    console.log("Welcome, students!");
};

var mathClass = new Classroom();

mathClass.welcome();
// Welcome, students!
```

Barcha function'lar sukut bo'yicha `prototype` nomli property'da bo'sh object'ga referens qiladi. Chalkash nomlanishiga qaramay, bu function'ning *prototype*'i **emas** (function qayerga prototype bog'langan), balki `new` bilan function'ni chaqirib boshqa object'lar yaratilganda *bog'lanadigan* prototype object'dir.

Biz o'sha bo'sh object'ga (`Classroom.prototype` deb ataladi) `welcome` property'sini qo'shamiz, `hello()` function'iga ishora qiladi.

Keyin `new Classroom()` yangi object yaratadi (`mathClass` ga tayinlanadi) va uni mavjud `Classroom.prototype` object'iga prototype bog'laydi.

Garchi `mathClass` da `welcome()` property/function'i bo'lmasa ham, u muvaffaqiyatli ravishda `Classroom.prototype.welcome()` function'iga delegat qiladi.

Bu "prototypal class" namunasi endi qat'iy tavsiya etilmaydi, ES6'ning `class` mexanizmidan foydalanish tarafdor:

```js
class Classroom {
    constructor() {
        // ..
    }

    welcome() {
        console.log("Welcome, students!");
    }
}

var mathClass = new Classroom();

mathClass.welcome();
// Welcome, students!
```

Ichki mexanizmda bir xil prototype bog'lanish o'rnatilgan, lekin bu `class` sintaksisi class-yo'naltirilgan dizayn namunasiga "prototypal class"larga qaraganda ancha toza mos keladi.

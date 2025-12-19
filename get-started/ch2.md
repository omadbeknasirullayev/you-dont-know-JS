# You Don't Know JS Yet: Get Started - 2nd Edition
# 2-Bob: JS'ni Tekshirish

JS'ni o'rganishning eng yaxshi yo'li JS yozishni boshlashdir.

Buning uchun siz tilning qanday ishlashini bilishingiz kerak va biz mana shu yerda aynan shunga e'tibor qaratamiz. Hatto siz ilgari boshqa tillarda dasturlash tajribasiga ega bo'lsangiz ham, JS bilan qulay bo'lishingiz uchun vaqt ajrating va har bir qismni mashq qiling.

Ushbu bob JS tilining sintaksisining har bir qismiga to'liq havola emas. U shuningdek to'liq "JS'ga kirish" asosi bo'lish uchun ham mo'ljallanmagan.

Buning o'rniga, biz shunchaki tilning ba'zi asosiy mavzu sohalarini ko'rib chiqamiz. Maqsadimiz bunga yaxshiroq *his* olishdir, shunda biz ko'proq ishonch bilan o'z dasturlarimizni yozishga o'tishimiz mumkin. Biz ushbu mavzularning ko'pini ushbu kitobning qolgan qismida va seriyaning qolgan qismida ketma-ket batafsil ko'rib chiqamiz.

Iltimos, ushbu bobni tez o'qish kutmang. U uzun va chaynash uchun juda ko'p tafsilotlar mavjud. Vaqtingizni oling.

| MASLAHAT: |
| :--- |
| Agar siz hali ham JS bilan tanishayotgan bo'lsangiz, men sizga ushbu bob ustida ishlash uchun ko'p qo'shimcha vaqt ajratishni tavsiya qilaman. Har bir bo'limni oling va mavzuni bir muddat o'ylab ko'ring va o'rganing. Mavjud JS dasturlarini ko'rib chiqing va ularda ko'rgan narsangizni bu yerda taqdim etilgan kod va tushuntirishlar (va fikrlar!) bilan solishtiring. Kitobning qolgan qismidan va seriyasidan JS'ning *tabiati*ning mustahkam asosi bilan ancha ko'proq narsani olasiz. |

## Har Bir Fayl Dasturdir

Siz foydalanadigan deyarli har bir veb-sayt (veb-ilova) ko'plab turli xil JS fayllaridan (odatda .js fayl kengaytmasi bilan) tashkil topgan. Butun narsani (ilovani) bitta dastur sifatida o'ylash jozibali. Lekin JS buni boshqacha ko'radi.

JS'da har bir mustaqil fayl o'zining alohida dasturi hisoblanadi.

Bu ahamiyatli bo'lishining sababi asosan xatolar bilan ishlash atrofida. JS fayllarni dasturlar sifatida ko'rgani uchun, bitta fayl (parsing/kompilyatsiya yoki bajarish paytida) muvaffaqiyatsiz bo'lishi mumkin va bu keyingi faylning qayta ishlanishiga to'sqinlik qilmasligi shart emas. Shubhasiz, agar sizning ilovangiz beshta .js fayliga bog'liq bo'lsa va ulardan biri muvaffaqiyatsiz bo'lsa, umumiy ilova, eng yaxshi holatda, faqat qisman ishlashi mumkin. Har bir faylning to'g'ri ishlashini ta'minlash va iloji boricha, boshqa fayllardagi muvaffaqiyatsizlikni iloji boricha yaxshi boshqarishni ta'minlash muhimdir.

Alohida .js fayllarni alohida JS dasturlari sifatida ko'rib chiqish sizni hayratda qoldirishi mumkin. Ilovadan foydalanish istiqbolidan, bu albatta bitta katta dastur kabi tuyuladi. Buning sababi, ilovaning bajarilishi bu alohida *dasturlar*ning hamkorlik qilishiga va bitta dastur sifatida harakat qilishiga imkon beradi.

| ESLATMA: |
| :--- |
| Ko'pgina loyihalar build jarayoni vositalaridan foydalanadi va oxir-oqibat loyihadagi alohida fayllarni bitta faylga birlashtiradilar va uni veb-sahifaga etkazadilar. Bu sodir bo'lganda, JS ushbu yagona birlashtirilgan faylni butun dastur sifatida ko'radi. |

Ko'plab mustaqil .js fayllarning bitta dastur sifatida harakat qilishining yagona yo'li ularning holatini (va ularning umumiy funksionalligiga kirishni) "global scope" orqali almashishdir. Ular ushbu global scope namespace'da aralashadilar, shuning uchun runtime'da ular butun sifatida harakat qiladilar.

ES6'dan boshlab, JS odatiy mustaqil JS dastur formatiga qo'shimcha ravishda modul formatini ham qo'llab-quvvatlaydi. Modullar ham faylga asoslangan. Agar fayl `import` statement yoki `<script type=module>` tegi kabi modul yuklash mexanizmi orqali yuklansa, uning barcha kodi yagona modul sifatida qaraladi.

Garchi siz odatda modulni - holat to'plami va ushbu holatda ishlash uchun ommaviy ochiq methodlar - mustaqil dastur sifatida o'ylamasangiz ham, JS aslida hali ham har bir modulni alohida ko'radi. "Global scope" mustaqil fayllarni runtime'da aralashtirishga imkon berishiga o'xshab, modulni boshqasiga import qilish ular o'rtasida runtime o'zaro ishlashga imkon beradi.

Fayl uchun qaysi kod tashkilotlash namunasi (va yuklash mexanizmi) ishlatilishidan qat'iy nazar (mustaqil yoki modul), siz hali ham har bir faylni o'zining (mini) dasturi sifatida o'ylashingiz kerak, keyin u umumiy ilovangizning funksiyalarini bajarish uchun boshqa (mini) dasturlar bilan hamkorlik qilishi mumkin.

## Qiymatlar

Dasturda ma'lumotning eng asosiy birligi qiymat hisoblanadi. Qiymatlar ma'lumotlardir. Ular dasturning holatni qanday saqlashidir. Qiymatlar JS'da ikki shaklda keladi: **primitive** va **object**.

Qiymatlar dasturlarda *literal*lar yordamida joylashtiriladi:

```js
greeting("My name is Kyle.");
```

Ushbu dasturda `"My name is Kyle."` qiymati primitive string literal'dir; stringlar belgilarning tartiblangan to'plamlari bo'lib, odatda so'zlar va jumlalarni ifodalash uchun ishlatiladi.

Men string qiymatini *chegaralash* (o'rab olish, ajratish, aniqlash) uchun qo'sh tirnoq `"` belgisidan foydalandim. Lekin men bitta tirnoq `'` belgisidan ham foydalanishim mumkin edi. Qaysi tirnoq belgisini tanlash butunlay stilistikdir. Muhim narsa, kod o'qilishi va saqlanishi uchun, bittasini tanlash va uni butun dastur davomida izchil ishlatishdir.

String literal'ni chegaralashning yana bir varianti orqa tirnoq `` ` `` belgisidan foydalanishdir. Biroq, bu tanlov faqat stilistik emas; xatti-harakatdagi farq ham mavjud. Quyidagini ko'rib chiqing:

```js
console.log("My name is ${ firstName }.");
// My name is ${ firstName }.

console.log('My name is ${ firstName }.');
// My name is ${ firstName }.

console.log(`My name is ${ firstName }.`);
// My name is Kyle.
```

Ushbu dastur allaqachon `firstName` variable'ini `"Kyle"` string qiymati bilan aniqlagan deb faraz qilsak, `` ` `` bilan chegaralangan string keyin variable expression'ni (`${ .. }` bilan ko'rsatilgan) uning joriy qiymatiga hal qiladi. Bu **interpolation** deb ataladi.

Orqa tirnoq `` ` `` bilan chegaralangan string interpolatsiya qilingan expression'larni kiritmasdan ishlatilishi mumkin, lekin bu muqobil string literal sintaksisining butun maqsadini yo'qotadi:

```js
console.log(
    `Am I confusing you by omitting interpolation?`
);
// Am I confusing you by omitting interpolation?
```

Yaxshiroq yondashuv stringlar uchun `"` yoki `'` dan (yana, bittasini tanlab, unga yopishib oling!) foydalanish, *interpolatsiyaga ehtiyojingiz bo'lmasa*; `` ` `` ni faqat interpolatsiya qilingan expression'larni o'z ichiga oluvchi stringlar uchun saqlang.

Stringlardan tashqari, JS dasturlari ko'pincha boshqa primitive literal qiymatlarni, masalan booleanlar va raqamlarni o'z ichiga oladi:

```js
while (false) {
    console.log(3.141592);
}
```

`while` sikl turini ifodalaydi, operatsiyalarni *shart* true bo'lsa takrorlash usuli.

Bu holatda, sikl hech qachon ishlamaydi (va hech narsa chop etilmaydi), chunki biz `false` boolean qiymatini sikl sharti sifatida ishlatdik. `true` abadiy davom etadigan siklga olib kelgan bo'lardi, shuning uchun ehtiyot bo'ling!

`3.141592` raqami, bilganingizdek, matematik PI ning birinchi olti raqamga taqribiy qiymati. Biroq, bunday qiymatni joylashtirish o'rniga, siz odatda ushbu maqsad uchun oldindan belgilangan `Math.PI` qiymatidan foydalanasiz. Raqamlardagi yana bir o'zgarish `bigint` (big-integer) primitive turi bo'lib, u ixtiyoriy katta raqamlarni saqlash uchun ishlatiladi.

Raqamlar dasturlarda eng ko'p qadamlarni hisoblash uchun ishlatiladi, masalan sikl iteratsiyalari va raqamli pozitsiyalardagi ma'lumotlarga kirish (ya'ni, array indexi). Biz arraylar/objectlarni bir oz keyinroq ko'rib chiqamiz, lekin misol tariqasida, agar `names` deb nomlangan array bo'lsa, biz uning ikkinchi pozitsiyasidagi elementga quyidagicha kirishimiz mumkin:

```js
console.log(`My name is ${ names[1] }.`);
// My name is Kyle.
```

Biz ikkinchi pozitsiyadagi element uchun `2` o'rniga `1` dan foydalandik, chunki ko'pgina dasturlash tillarida bo'lgani kabi, JS array indekslari 0-ga asoslangan (`0` birinchi pozitsiya).

Stringlar, raqamlar va booleanlarga qo'shimcha ravishda, JS dasturlaridagi yana ikkita *primitive* qiymat `null` va `undefined` hisoblanadi. Ular orasida farqlar bo'lsa ham (ba'zilari tarixiy va ba'zilari zamonaviy), aksariyat hollarda ikkala qiymat ham qiymatning *bo'shligini* (yoki yo'qligini) ko'rsatish maqsadiga xizmat qiladi.

Ko'pgina dasturchilat ularni ushbu tarzda izchil ravishda ko'rishni afzal ko'radilar, ya'ni qiymatlar bir-biridan farqlanmaydigan deb taxmin qilinadi. Agar ehtiyot bo'linsa, bu ko'pincha mumkin. Biroq, faqat `undefined` ni yagona bo'sh qiymat sifatida ishlatish eng xavfsiz va eng yaxshisidir, garchi `null` qisqaroq yozilishi bilan jozibali ko'rinsa ham!

```js
while (value != undefined) {
    console.log("Still got something!");
}
```

Xabardor bo'lishingiz kerak bo'lgan yakuniy primitive qiymat symbol bo'lib, u yashirin taxmin qilib bo'lmaydigan qiymat sifatida harakat qiluvchi maxsus maqsadli qiymatdir. Symbollar deyarli eksklyuziv ravishda objectlarda maxsus kalitlar sifatida ishlatiladi:

```js
hitchhikersGuide[ Symbol("meaning of life") ];
// 42
```

Siz odatiy JS dasturlarida symbollarning to'g'ridan-to'g'ri ishlatilishiga juda kam duch kelasiz. Ular asosan kutubxonalar va frameworklardagi kabi past darajali kodda ishlatiladi.

### Arraylar va Objectlar

Primitive'lardan tashqari, JS'dagi boshqa qiymat turi object qiymatidir.

Oldinroq aytib o'tilganidek, arraylar tartiblangan va raqamli indekslangan ma'lumotlar ro'yxatidan tashkil topgan objectning maxsus turi hisoblanadi:

```js
var names = [ "Frank", "Kyle", "Peter", "Susan" ];

names.length;
// 4

names[0];
// Frank

names[1];
// Kyle
```

JS arraylari har qanday qiymat turini, primitive yoki object (boshqa arraylarni ham o'z ichiga olgan holda) saqlashi mumkin. 3-bobning oxiriga qarab ko'ramiz, hatto functionlar ham arraylar yoki objectlarda saqlanishi mumkin bo'lgan qiymatlardir.

| ESLATMA: |
| :--- |
| Functionlar, arraylar kabi, objectning maxsus turi (aka, sub-type) hisoblanadi. Biz functionlarni biroz batafsil ko'rib chiqamiz. |

Objectlar umumiyroq: har qanday turli qiymatlarning tartiblangan, kalitli to'plami. Boshqacha qilib aytganda, siz elementga uning raqamli pozitsiyasi (arraylar bilan) o'rniga string joylashuv nomi (aka "key" yoki "property") orqali kirasiz. Masalan:

```js
var me = {
    first: "Kyle",
    last: "Simpson",
    age: 39,
    specialties: [ "JS", "Table Tennis" ]
};

console.log(`My name is ${ me.first }.`);
```

Bu yerda `me` objectni ifodalaydi va `first` ushbu objectdagi (qiymat to'plamidagi) ma'lumot joylashuvining nomini ifodalaydi. Objectdagi ma'lumotga uning property/key orqali kiradigan boshqa sintaksis varianti kvadrat qavslardan `[ ]` foydalanadi, masalan `me["first"]`.

### Qiymat Turini Aniqlash

Qiymatlarni ajratish uchun, `typeof` operatori sizga uning o'rnatilgan turini, agar primitive bo'lsa yoki boshqa holda `"object"` ni aytadi:

```js
typeof 42;                  // "number"
typeof "abc";               // "string"
typeof true;                // "boolean"
typeof undefined;           // "undefined"
typeof null;                // "object" -- voy, bug!
typeof { "a": 1 };          // "object"
typeof [1,2,3];             // "object"
typeof function hello(){};  // "function"
```

| OGOHLANTIRISH: |
| :--- |
| `typeof null` afsuski kutilgan `"null"` o'rniga `"object"` qaytaradi. Shuningdek, `typeof` functionlar uchun maxsus `"function"` ni qaytaradi, lekin arraylar uchun kutilgan `"array"` ni emas. |

Bir qiymat turidan boshqasiga o'tkazish, masalan stringdan raqamga, JS'da "coercion" deb ataladi. Buni ushbu bobda keyinroq batafsil ko'rib chiqamiz.

Primitive qiymatlar va object qiymatlar ular tayinlanganda yoki uzatilganda boshqacha harakat qiladilar. Biz bu tafsilotlarni A ilovasida, "Qiymatlar va Referenslar" da ko'rib chiqamiz.

## Variable'larni E'lon Qilish va Ishlatish

Oldingi bo'limda aniq bo'lmasligi mumkin bo'lgan narsa haqida aniq bo'lish uchun: JS dasturlarida qiymatlar literal qiymatlar sifatida paydo bo'lishi mumkin (ko'plab oldingi misollar buni ko'rsatganidek) yoki ular variable'larda saqlanishi mumkin; variable'larni shunchaki qiymatlar uchun konteynerlar sifatida tasavvur qiling.

Variable'lar ishlatilishi uchun e'lon qilinishi (yaratilishi) kerak. Variable'larni e'lon qiladigan turli sintaksis shakllari mavjud (aka, "identifikatorlar") va har bir shakl turli xil nazarda tutilgan xatti-harakatlarga ega.

Masalan, `var` statement'ini ko'rib chiqing:

```js
var myName = "Kyle";
var age;
```

`var` kalit so'zi dasturning o'sha qismida ishlatilishi uchun variable'ni e'lon qiladi va ixtiyoriy ravishda qiymatning dastlabki tayinlanishiga imkon beradi.

Yana bir o'xshash kalit so'z `let`:

```js
let myName = "Kyle";
let age;
```

`let` kalit so'zi `var` dan ba'zi farqlarga ega, eng aniq farq shundaki, `let` variable'ga `var`ga qaraganda ancha cheklangan kirishga imkon beradi. Bu oddiy yoki function scoping'ga qarshi "block scoping" deb ataladi.

Quyidagini ko'rib chiqing:

```js
var adult = true;

if (adult) {
    var myName = "Kyle";
    let age = 39;
    console.log("Shhh, this is a secret!");
}

console.log(myName);
// Kyle

console.log(age);
// Error!
```

`if` statement'idan tashqarida `age` ga kirish urinishi xatoga olib keladi, chunki `age` `if` ga block-scoped edi, `myName` esa emas edi.

Block-scoping dasturlarimizda variable e'lonlari qanchalik keng tarqalganligini cheklash uchun juda foydali bo'lib, ularning nomlarining tasodifiy bir-biriga to'qnash kelishining oldini olishga yordam beradi.

Lekin `var` hali ham foydali, chunki u "bu variable kengroq scope (butun function) tomonidan ko'riladi" deb etkazadi. Ikkala e'lon shakli ham dasturning har qanday qismida, holatlarga qarab mos bo'lishi mumkin.

| ESLATMA: |
| :--- |
| `var` dan `let` (yoki `const`!) foydasiga qochish kerak degan taklif juda keng tarqalgan, odatda JS'ning boshidan beri `var` ning scoping xatti-harakati qanday ishlashi haqida sezilgan chalkashlik tufayli. Menimcha, bu haddan tashqari cheklovchi maslahat va oxir-oqibat foydali emas. Bu siz funksiyani boshqa funksiyalar bilan birgalikda to'g'ri o'rganish va ishlatishga qodir emasligingizni taxmin qiladi. Menimcha, siz mavjud har qanday funksiyalarni o'rganishingiz *mumkin* va *kerak* va ularni mos joyda ishlatishingiz kerak! |

Uchinchi e'lon shakli `const` hisoblanadi. U `let` ga o'xshaydi, lekin qo'shimcha cheklovi bor, u e'lon qilingan paytda qiymat berilishi kerak va keyinchalik boshqa qiymatga qayta tayinlanishi mumkin emas.

Quyidagini ko'rib chiqing:

```js
const myBirthday = true;
let age = 39;

if (myBirthday) {
    age = age + 1;    // OK!
    myBirthday = false;  // Error!
}
```

`myBirthday` konstantaga qayta tayinlanishiga ruxsat berilmaydi.

`const` bilan e'lon qilingan variable'lar "o'zgarmas" emas, ular shunchaki qayta tayinlanishi mumkin emas. `const` ni object qiymatlari bilan ishlatish yomon maslahat hisoblanadi, chunki bu qiymatlar variable qayta tayinlanmasa ham hali ham o'zgartirilishi mumkin. Bu keyinchalik potentsial chalkashlikka olib keladi, shuning uchun men bunday vaziyatlardan qochish aqlli deb o'ylayman:

```js
const actors = [
    "Morgan Freeman", "Jennifer Aniston"
];

actors[2] = "Tom Cruise";   // OK :(
actors = [];                // Error!
```

`const` ning eng yaxshi semantik ishlatilishi oddiy primitive qiymatga foydali nom bermoqchi bo'lganingizda, masalan `true` o'rniga `myBirthday` dan foydalanish kabi. Bu dasturlarni o'qishni osonlashtiradi.

| MASLAHAT: |
| :--- |
| Agar siz `const` ni faqat primitive qiymatlar bilan ishlatishga yopishib olsangiz, qayta tayinlash (ruxsat berilmagan) va mutatsiya (ruxsat berilgan) o'rtasidagi har qanday chalkashlikdan qochasiz! Bu `const` dan foydalanishning eng xavfsiz va eng yaxshi usuli. |

`var` / `let` / `const`dan tashqari, turli scope'larda identifikatorlarni (variable'larni) e'lon qiladigan boshqa sintaktik shakllar ham mavjud. Masalan:

```js
function hello(myName) {
    console.log(`Hello, ${ myName }.`);
}

hello("Kyle");
// Hello, Kyle.
```

`hello` identifikatori tashqi scope'da yaratiladi va u avtomatik ravishda function'ga referens qilish uchun bog'lanadi. Lekin nomlangan parametr `myName` faqat function ichida yaratiladi va shuning uchun faqat o'sha function'ning scope'i ichida kirish mumkin. `hello` va `myName` umuman `var`-e'lon qilingan kabi harakat qiladi.

Variable'ni e'lon qiladigan yana bir sintaksis `catch` clausedir:

```js
try {
    someError();
}
catch (err) {
    console.log(err);
}
```

`err` faqat `catch` clause ichida mavjud bo'lgan block-scoped variable bo'lib, u `let` bilan e'lon qilingandek.

## Functionlar

"Function" so'zi dasturlashda turli xil ma'nolarga ega. Masalan, Functional Programming dunyosida "function" aniq matematik ta'rifga ega va rioya qilinadigan qat'iy qoidalar to'plamini nazarda tutadi.

JS'da biz "function"ni boshqa tegishli atamaning kengroq ma'nosini olishi kerak deb hisoblaymiz: "protsedura". Protsedura bir yoki bir necha marta chaqirilishi mumkin bo'lgan, ba'zi kirishlar bilan ta'minlanishi mumkin va bir yoki bir necha chiqish berishi mumkin bo'lgan statement'lar to'plamidir.

JS'ning dastlabki kunlaridan boshlab, function ta'rifi quyidagicha ko'rinishga ega edi:

```js
function awesomeFunction(coolThings) {
    // ..
    return amazingStuff;
}
```

Bu function declaration deb ataladi, chunki u boshqa statement'dagi expression sifatida emas, balki o'z-o'zidan statement sifatida ko'rinadi. `awesomeFunction` identifikatori va function qiymati o'rtasidagi bog'lanish kodning kompilyatsiya fazasida, bu kod bajarilishidan oldin sodir bo'ladi.

Function declaration statement'ga qarama-qarshi, function expression quyidagicha aniqlanishi va tayinlanishi mumkin:

```js
// let awesomeFunction = ..
// const awesomeFunction = ..
var awesomeFunction = function(coolThings) {
    // ..
    return amazingStuff;
};
```

Bu function `awesomeFunction` variable'iga tayinlangan expression hisoblanadi. Function declaration shaklidan farqli o'laroq, function expression runtime'da o'sha statement paytida o'z identifikatori bilan bog'lanmaydi.

JS'da functionlar tayinlanishi (ushbu parchada ko'rsatilganidek) va atrofga uzatilishi mumkin bo'lgan qiymatlar ekanligini ta'kidlash juda muhim. Aslida, JS functionlari object qiymat turining maxsus turi hisoblanadi. Barcha tillar functionlarni qiymatlar sifatida ko'rinmaydi, lekin til uchun JS'da bo'lgani kabi functional programming namunasini qo'llab-quvvatlash muhimdir.

JS functionlari parameter kirishini qabul qilishi mumkin:

```js
function greeting(myName) {
    console.log(`Hello, ${ myName }!`);
}

greeting("Kyle");   // Hello, Kyle!
```

Ushbu parchada `myName` parametr deb ataladi, u function ichida lokal variable sifatida harakat qiladi. Functionlar istalgan miqdordagi parametrlarni qabul qilish uchun aniqlanishi mumkin, hech biri yo'qdan yuqoriga, siz mos deb hisoblasangiz. Har bir parametrga siz chaqiruvning o'sha pozitsiyasida (bu yerda `"Kyle"`) uzatadigan argument qiymati tayinlanadi.

Functionlar shuningdek, `return` kalit so'zidan foydalanib qiymatlarni qaytarishi mumkin:

```js
function greeting(myName) {
    return `Hello, ${ myName }!`;
}

var msg = greeting("Kyle");

console.log(msg);   // Hello, Kyle!
```

Siz faqat bitta qiymatni `return` qilishingiz mumkin, lekin agar siz qaytarish uchun ko'proq qiymatlarga ega bo'lsangiz, ularni bitta object/arrayga o'rashingiz mumkin.

Functionlar qiymatlar bo'lgani uchun, ular objectlarda propertylar sifatida tayinlanishi mumkin:

```js
var whatToSay = {
    greeting() {
        console.log("Hello!");
    },
    question() {
        console.log("What's your name?");
    },
    answer() {
        console.log("My name is Kyle.");
    }
};

whatToSay.greeting();
// Hello!
```

Ushbu parchada uchta functionga (`greeting()`, `question()` va `answer()`) referenslar `whatToSay` tomonidan ushlab turilgan objectga kiritilgan. Har bir function function referens qiymatini olish uchun propertyga kirish orqali chaqirilishi mumkin. Objectda functionlarni aniqlashning ushbu to'g'ridan-to'g'ri uslubini ushbu bobda keyinroq muhokama qilingan yanada murakkab `class` sintaksisi bilan solishtiring.

JS'da `function`lar oladigan ko'plab turli shakllar mavjud. Biz bu o'zgarishlarga A ilovasida, "Juda Ko'p Function Shakllari" da chuqurroq kirib chiqamiz.

## Taqqoslashlar

Dasturlarda qaror qabul qilish uchun qiymatlarni bir-biriga taqqoslab, ularning identifikatsiyasi va o'zaro munosabatlarini aniqlash kerak. JS'da qiymatlarni taqqoslash uchun bir nechta mexanizmlar mavjud, keling ularga yaqinroq ko'z tashlaymiz.

### Teng...roq

JS dasturlaridagi eng keng tarqalgan taqqoslash quyidagi savolni beradi: "Bu X qiymat o'sha Y qiymatga *bir xilmi*?" Lekin "bir xil" deb nimani tushunamiz, bu JS uchun aniq nima degani?

Ergonomik va tarixiy sabablarga ko'ra, ma'no oddiy *aniq identifikatsiya* turidagi moslikdan murakkabroqdir. Ba'zan tenglik taqqoslashida *aniq* moslik nazarda tutiladi, lekin boshqa hollarda kerakli taqqoslash biroz kengroqdir, *yaqindan o'xshash* yoki *almashtiriladigan* moslikka ruxsat beradi. Boshqacha qilib aytganda, biz **tenglik** (equality) va **ekvivalentlik** (equivalence) taqqoslashlari o'rtasidagi nozik farqlardan xabardor bo'lishimiz kerak.

Agar siz JS bilan ishlashga va u haqida o'qishga biroz vaqt sarflagan bo'lsangiz, albatta "uch-teng" deb ataladigan `===` operatorini ko'rgansiz, u "qat'iy tenglik" operatori sifatida ham ta'riflanadi. Bu juda to'g'ri ko'rinadi, to'g'rimi? Shubhasiz, "qat'iy" degani qat'iy, ya'ni tor va *aniq*.

*Aniq* emas.

Ha, `===` tenglik taqqoslashida ishtirok etadigan ko'pchilik qiymatlar o'sha *aniq bir xil* intuitsiyaga mos keladi. Ba'zi misollarni ko'rib chiqing:

```js
3 === 3.0;              // true
"yes" === "yes";        // true
null === null;          // true
false === false;        // true

42 === "42";            // false
"hello" === "Hello";    // false
true === 1;             // false
0 === null;             // false
"" === null;            // false
null === undefined;     // false
```

| ESLATMA: |
| :--- |
| `===` ning tenglik taqqoslashi ko'pincha boshqacha tarzda ta'riflanadi: "ham qiymat, ham type'ni tekshirish". Biz hozirgacha ko'rib chiqqan bir qancha misollarda, masalan `42 === "42"`, ikkala qiymatning *type*'i (number, string va h.k.) farqlovchi omil bo'lib ko'rinadi. Lekin bu bundan ham ko'proq narsani o'z ichiga oladi. JS'da **barcha** qiymat taqqoslashlari taqqoslanayotgan qiymatlarning type'ini hisobga oladi, *faqat* `===` operatori emas. Aniq aytganda, `===` o'z taqqoslashida har qanday turdagi type konvertatsiyasiga (aka, "coercion") ruxsat bermaydi, boshqa JS taqqoslashlari esa coercion'ga *ruxsat* beradi. |

Lekin `===` operatori ba'zi nozik xususiyatlarga ega, ko'plab JS dasturchilari buni e'tiborsiz qoldirishadi, bu esa ularga zarar keltiradi. `===` operatori maxsus qiymaHtlarning ikki holatida *yolg'on gapirish* uchun mo'ljallangan: `NaN` va `-0`. Ko'rib chiqing:

```js
NaN === NaN;            // false
0 === -0;               // true
```

`NaN` holida, `===` operatori *yolg'on gapiradi* va `NaN` ning bir marta paydo bo'lishi boshqa `NaN` ga teng emasligini aytadi. `-0` holida (ha, bu sizning dasturlaringizda ataylab ishlatishingiz mumkin bo'lgan haqiqiy, alohida qiymat!), `===` operatori *yolg'on gapiradi* va u oddiy `0` qiymatiga tengligini aytadi.

Bunday taqqoslashlar haqida *yolg'on gapirish* bezovta qilishi mumkinligi sababli, ular uchun `===` dan foydalanmaslik yaxshiroqdir. `NaN` taqqoslashlari uchun *yolg'on gapirmaydigan* `Number.isNaN(..)` utility'dan foydalaning. `-0` taqqoslashi uchun, shuningdek *yolg'on gapirmaydigan* `Object.is(..)` utility'dan foydalaning. `Object.is(..)` agar xohlasangiz, *yolg'on gapirmaydigan* `NaN` tekshiruvlari uchun ham ishlatilishi mumkin. Hazil bilan aytganda, `Object.is(..)` ni "to'rt-teng" `====`, haqiqatan-haqiqatan-qat'iy taqqoslash sifatida tasavvur qilishingiz mumkin!

Ushbu *yolg'onlar* uchun chuqurroq tarixiy va texnik sabablar mavjud, lekin bu `===` aslida *eng qat'iy* ma'noda *qat'iy aniq teng* taqqoslash emasligini o'zgartirmaydi.

Object qiymatlari (primitive bo'lmaganlar) taqqoslashini ko'rib chiqsak, hikoya yanada murakkablashadi. Ko'rib chiqing:

```js
[ 1, 2, 3 ] === [ 1, 2, 3 ];    // false
{ a: 42 } === { a: 42 }         // false
(x => x * 2) === (x => x * 2)   // false
```

Bu yerda nima bo'lyapti?

Tenglik tekshiruvi qiymatning *tabiati* yoki *tarkibi*ni ko'rib chiqadi deb taxmin qilish mantiqiy ko'rinishi mumkin; axir, `42 === 42` haqiqiy `42` qiymatini ko'rib chiqadi va uni taqqoslaydi. Lekin objectlarga kelganda, tarkibni hisobga oladigan taqqoslash odatda "strukturaviy tenglik" deb ataladi.

JS object qiymatlari uchun `===` ni *strukturaviy tenglik* sifatida aniqlamaydi. Buning o'rniga, `===` object qiymatlari uchun *identifikatsiya tengligi*dan foydalanadi.

JS'da barcha object qiymatlari referens orqali ushlab turiladi (A ilovasida "Qiymatlar va Referenslar" ga qarang), referens-nusxasi orqali assign va pass qilinadi, **va** bizning hozirgi muhokamamizga ko'ra, referens (identifikatsiya) tengligi orqali taqqoslanadi. Ko'rib chiqing:

```js
var x = [ 1, 2, 3 ];

// assignment is by reference-copy, so
// y references the *same* array as x,
// not another copy of it.
var y = x;

y === x;              // true
y === [ 1, 2, 3 ];    // false
x === [ 1, 2, 3 ];    // false
```

Ushbu parchada, `y === x` true, chunki ikkala variable ham bir xil boshlang'ich arrayga referensni ushlab turadi. Lekin `=== [1,2,3]` taqqoslashlarining ikkalasi ham muvaffaqiyatsiz tugadi, chunki `y` va `x`, mos ravishda, yangi *boshqa* `[1,2,3]` arraylari bilan taqqoslanmoqda. Array strukturasi va tarkibi bu taqqoslashda ahamiyatga ega emas, faqat **referens identifikatsiyasi** muhim.

JS object qiymatlari uchun strukturaviy tenglik taqqoslash mexanizmini ta'minlamaydi, faqat referens identifikatsiya taqqoslashni ta'minlaydi. Strukturaviy tenglik taqqoslashini amalga oshirish uchun, siz tekshiruvlarni o'zingiz amalga oshirishingiz kerak bo'ladi.

Lekin ehtiyot bo'ling, bu siz taxmin qilganingizdan murakkabroq. Masalan, ikkita function referensi "strukturaviy jihatdan ekvivalent" ekanligini qanday aniqlash mumkin? Hatto ularning manba kodi matnini taqqoslash uchun stringga o'tkazish ham closure kabi narsalarni hisobga olmaydi. JS strukturaviy tenglik taqqoslashini ta'minlamaydi, chunki barcha maxsus holatlarni boshqarish deyarli hal qilib bo'lmaydi!

### Coercive Taqqoslashlar

Coercion bir type'dagi qiymatning boshqa type'dagi mos keladigan ko'rinishiga konvertatsiya qilinishi demakdir (imkon qadar). Biz 4-bobda muhokama qilganmizday, coercion JS tilining asosiy ustuni, oqilona ravishda qochish mumkin bo'lgan ba'zi ixtiyoriy xususiyat emas.

Lekin coercion taqqoslash operatorlari bilan (tenglik kabi) uchrashganda, chalkashlik va umidsizlik, afsuski, ko'pincha paydo bo'ladi.

Kam sonli JS xususiyatlari kengroq JS hamjamiyatida `==` operatoridan ko'ra ko'proq g'azabni keltirib chiqaradi, u odatda "bo'sh tenglik" operatori deb ataladi. JS haqidagi barcha yozuvlar va ommaviy muhokamalarning aksariyati bu operatorni JS dasturlarida ishlatilganda yomon loyihalangan va xavfli/xatolarga to'la deb qoralaydi. Hatto tilning o'zi yaratuvchisi Brendan Eich ham uni katta xato sifatida loyihalaganidan afsusda.

Men aytishim mumkinki, bu umidsizlikning aksariyati chalkash maxsus holatlarning juda qisqa ro'yxatidan kelib chiqadi, lekin chuqurroq muammo shundaki, u o'z taqqoslashlarini taqqoslanayotgan qiymatlarning type'larini hisobga olmasdan bajaradi degan juda keng tarqalgan noto'g'ri tushuncha.

`==` operatori `===` qanday bajarsa, shunga o'xshash tarzda tenglik taqqoslashini bajaradi. Aslida, ikkala operator ham taqqoslanayotgan qiymatlarning type'ini hisobga oladi. Va agar taqqoslash bir xil qiymat type'lari o'rtasida bo'lsa, `==` va `===` **aynan bir xil narsani qiladi, hech qanday farq yo'q.**

Agar taqqoslanayotgan qiymat type'lari har xil bo'lsa, `==` `===` dan farq qiladi, chunki u taqqoslashdan oldin coercion'ga ruxsat beradi. Boshqacha qilib aytganda, ularning ikkalasi ham o'xshash type'larning qiymatlarini taqqoslashni xohlaydi, lekin `==` *avval* type konvertatsiyalariga ruxsat beradi, va type'lar ikkala tomonda bir xil bo'lishga konvertatsiya qilingandan so'ng, `==` `===` bilan bir xil narsani qiladi. "Bo'sh tenglik" o'rniga, `==` operatori "coercive tenglik" sifatida ta'riflanishi kerak.

Ko'rib chiqing:

```js
42 == "42";             // true
1 == true;              // true
```

Ikkala taqqoslashda ham, qiymat type'lari har xil, shuning uchun `==` taqqoslashlar amalga oshirilishidan oldin number bo'lmagan qiymatlarni (`"42"` va `true`) numberlarga (`42` va `1`, mos ravishda) konvertatsiya qilishga sabab bo'ladi.

`==` ning ushbu tabiati haqida - ya'ni u primitive raqamli taqqoslashlarni afzal ko'radi - xabardor bo'lish ko'pchilik muammoli maxsus holatlardan qochishga yordam beradi, masalan `"" == 0` yoki `0 == false` kabi tuzoqlardan uzoqlashish.

Siz o'ylayotgan bo'lishingiz mumkin: "Xo'sh, men bu maxsus holatlardan qochish uchun har doim har qanday coercive tenglik taqqoslashidan (`===` dan foydalanib) qochaman"! Eh, kechirasiz, bu siz umid qilganingizcha bo'lishi ehtimoli kam.

Siz `<`, `>` (va hatto `<=` va `>=`) kabi relyatsion taqqoslash operatorlaridan foydalanish ehtimoli juda yuqori.

Xuddi `==` kabi, bu operatorlar ham agar relyatsion taqqoslanayotgan type'lar allaqachon mos kelsa "qat'iy" bo'lib ishlaydi, lekin agar type'lar har xil bo'lsa, avval coercion'ga (odatda, numberlarga) ruxsat beradi.

Ko'rib chiqing:

```js
var arr = [ "1", "10", "100", "1000" ];
for (let i = 0; i < arr.length && arr[i] < 500; i++) {
    // will run 3 times
}
```

`i < arr.length` taqqoslashi coercion'dan "xavfsiz", chunki `i` va `arr.length` har doim numberlardir. `arr[i] < 500` esa coercion'ni chaqiradi, chunki `arr[i]` qiymatlari hammasi stringlardir. Shunday qilib, bu taqqoslashlar `1 < 500`, `10 < 500`, `100 < 500` va `1000 < 500` ga aylanadi. To'rtinchisi false bo'lgani uchun, loop uchinchi iteratsiyadan keyin to'xtaydi.

Bu relyatsion operatorlar odatda raqamli taqqoslashlardan foydalanadi, faqat taqqoslanayotgan **ikkala** qiymat ham allaqachon stringlar bo'lgan holat bundan mustasno; bu holda, ular stringlarning alifbo (lug'atga o'xshash) taqqoslashidan foydalanadi:

```js
var x = "10";
var y = "9";

x < y;      // true, watch out!
```

Bu relyatsion operatorlarni coercion'dan qochish uchun hech qanday yo'l yo'q, faqat taqqoslashlarda hech qachon mos kelmagan type'lardan foydalanmaslik. Bu maqsad sifatida maqtovga loyiq bo'lishi mumkin, lekin baribir type'lar *farq qilishi* mumkin bo'lgan holatga duch kelish ehtimoli juda yuqori.

Donoroq yondashuv coercive taqqoslashlardan qochish emas, balki ularni qabul qilish va ularning ichki va tashqi tomonlarini o'rganishdir.

Coercive taqqoslashlar JS'da boshqa joylarda ham paydo bo'ladi, masalan shartlarda (`if`, va h.k.), biz bularni A ilovasida, "Coercive Shartli Taqqoslash" da qayta ko'rib chiqamiz.

## JS'da Qanday Tashkil Qilamiz

Kodni (ma'lumotlar va xatti-harakatlar) tashkil qilish uchun ikki asosiy pattern JS ekotizimida keng qo'llaniladi: classlar va modulelar. Bu patternlar bir-birini istisno qilmaydi; ko'plab dasturlar ikkalasini ham ishlatadi va ishlatishi mumkin. Boshqa dasturlar faqat bitta pattern bilan yoki hatto hech biri bilan ishlamaydi!

Ba'zi jihatlarda, bu patternlar juda farq qiladi. Lekin qiziqarlisi shundaki, boshqa yo'llar bilan ular bir xil tanganing turli tomonlaridir. JS'da mohir bo'lish ikkala patternni ham va ular qayerda mos (va mos emas!) ekanligini tushunishni talab qiladi.

### Classlar

"Object-oriented", "class-oriented" va "classlar" atamalari barchasi juda ko'p tafsilot va nozikliklarga to'lgan; ular ta'rifda universal emas.

Biz bu yerda keng tarqalgan va biroz an'anaviy ta'rifdan foydalanamiz, bu C++ va Java kabi "object-oriented" tillar bilan tajribaga ega bo'lganlarga eng ko'p tanish bo'lishi mumkin.

Dasturda class bu ma'lumotlar va shu ma'lumotlar ustida ishlaydigan xatti-harakatlarni o'z ichiga olgan maxsus ma'lumotlar strukturasining "type"ining ta'rifidir. Classlar bunday ma'lumotlar strukturasi qanday ishlashini belgilaydi, lekin classlar o'zlari konkret qiymatlar emas. Dasturda foydalanishingiz mumkin bo'lgan konkret qiymatni olish uchun, class bir yoki bir necha marta *instantiated* (ya'ni namuna olinishi, `new` kalit so'zi bilan) qilinishi kerak.

Ko'rib chiqing:

```js
class Page {
    constructor(text) {
        this.text = text;
    }

    print() {
        console.log(this.text);
    }
}

class Notebook {
    constructor() {
        this.pages = [];
    }

    addPage(text) {
        var page = new Page(text);
        this.pages.push(page);
    }

    print() {
        for (let page of this.pages) {
            page.print();
        }
    }
}

var mathNotes = new Notebook();
mathNotes.addPage("Arithmetic: + - * / ...");
mathNotes.addPage("Trigonometry: sin cos tan ...");

mathNotes.print();
// ..
```

`Page` classida, ma'lumot `this.text` member property'da saqlanadigan matn stringidir. Xatti-harakat esa `print()`, matnni consolega chiqaradigan methoddir.

`Notebook` classi uchun, ma'lumot `Page` instancelarining arrayidir. Xatti-harakat esa `addPage(..)`, yangi `Page` sahifalarini instantiated qiladigan va ularni ro'yxatga qo'shadigan method, shuningdek `print()` (notebookdagi barcha sahifalarni chop qiladi).

`mathNotes = new Notebook()` statementi `Notebook` classining instancesini yaratadi, va `page = new Page(text)` `Page` classining instancelari yaratilgan joydir.

Xatti-harakatlar (methodlar) faqat instancelarda (classlarning o'zida emas) chaqirilishi mumkin, masalan `mathNotes.addPage(..)` va `page.print()`.

`class` mexanizmi ma'lumotlarni (`text` va `pages`) ularning xatti-harakatlari bilan (masalan, `addPage(..)` va `print()`) birgalikda tashkil qilish imkonini beradi. Xuddi shu dastur hech qanday `class` ta'riflari bo'lmagan holda qurilishi mumkin edi, lekin u ehtimol kamroq tartibli, o'qish va tushunish qiyinroq va xatolarga va yomon texnik xizmatga ko'proq moyil bo'lardi.

#### Class Inheritance

An'anaviy "class-oriented" dizaynga xos bo'lgan boshqa jihati, garchi JS'da biroz kamroq ishlatilsa ham, "inheritance" (va "polymorphism") dir. Ko'rib chiqing:

```js
class Publication {
    constructor(title,author,pubDate) {
        this.title = title;
        this.author = author;
        this.pubDate = pubDate;
    }

    print() {
        console.log(`
            Title: ${ this.title }
            By: ${ this.author }
            ${ this.pubDate }
        `);
    }
}
```

Ushbu `Publication` classi har qanday nashrga kerak bo'lishi mumkin bo'lgan umumiy xatti-harakatlar to'plamini belgilaydi.

Endi keling, `Book` va `BlogPost` kabi nashrning aniqroq turlarini ko'rib chiqamiz:

```js
class Book extends Publication {
    constructor(bookDetails) {
        super(
            bookDetails.title,
            bookDetails.author,
            bookDetails.pubDate
        );
        this.publisher = bookDetails.publisher;
        this.ISBN = bookDetails.ISBN;
    }

    print() {
        super.print();
        console.log(`
            Publisher: ${ this.publisher }
            ISBN: ${ this.ISBN }
        `);
    }
}

class BlogPost extends Publication {
    constructor(title,author,pubDate,URL) {
        super(title,author,pubDate);
        this.URL = URL;
    }

    print() {
        super.print();
        console.log(this.URL);
    }
}
```

`Book` ham `BlogPost` ham qo'shimcha xatti-harakatlarni o'z ichiga olish uchun `Publication` ning umumiy ta'rifini *kengaytirish* uchun `extends` clausedan foydalanadi. Har bir constructordagi `super(..)` chaqiruvi o'zining initsializatsiya ishi uchun parent `Publication` classining constructoriga delegat qiladi, keyin esa ular o'zlarining tegishli nashr type'lariga (aka, "sub-class" yoki "child class") muvofiq aniqroq ishlarni bajaradi.

Endi bu child classlardan foydalanishni ko'rib chiqing:

```js
var YDKJS = new Book({
    title: "You Don't Know JS",
    author: "Kyle Simpson",
    pubDate: "June 2014",
    publisher: "O'Reilly",
    ISBN: "123456-789"
});

YDKJS.print();
// Title: You Don't Know JS
// By: Kyle Simpson
// June 2014
// Publisher: O'Reilly
// ISBN: 123456-789

var forAgainstLet = new BlogPost(
    "For and against let",
    "Kyle Simpson",
    "October 27, 2014",
    "https://davidwalsh.name/for-and-against-let"
);

forAgainstLet.print();
// Title: For and against let
// By: Kyle Simpson
// October 27, 2014
// https://davidwalsh.name/for-and-against-let
```

E'tibor bering, ikkala child class instancelari ham `print()` methodiga ega, bu parent `Publication` classidan *meros qilingan* `print()` methodining override qilingan versiyasidir. O'sha override qilingan child class `print()` methodlarining har biri meros qilingan `print()` methodining versiyasini chaqirish uchun `super.print()` ni chaqiradi.

Meros qilingan ham override qilingan methodlar bir xil nomga ega bo'lishi va birgalikda mavjud bo'lishi *polymorphism* deb ataladi.

Inheritance ma'lumotlar/xatti-harakatlarni alohida mantiqiy birliklarda (classlarda) tashkil qilish uchun kuchli vosita, lekin child class o'z xatti-harakatiga va ma'lumotlariga kirish/ulardan foydalanish orqali parent bilan hamkorlik qilishga imkon beradi.

### Modulelar

Module pattern asosan class pattern bilan bir xil maqsadga ega, ya'ni ma'lumotlar va xatti-harakatlarni mantiqiy birliklarga birlashtirish. Shuningdek, classlar kabi, modulelar ham hamkorlik maqsadida boshqa modulelarning ma'lumotlari va xatti-harakatlarini "o'z ichiga olishi" yoki ularga "kirishi" mumkin.

Lekin modulelarda classlardan ba'zi muhim farqlar bor. Eng muhimi, sintaksis butunlay boshqacha.

#### Klassik Modulelar

ES6 native JS sintaksisiga module sintaksis shaklini qo'shdi, biz uni tez orada ko'rib chiqamiz. Lekin JS ning dastlabki kunlaridan boshlab, modulelar maxsus sintaksis bo'lmasa ham, son-sanoqsiz JS dasturlarida qo'llaniladigan muhim va keng tarqalgan pattern edi.

*Klassik module* ning asosiy belgilari tashqi function (kamida bir marta ishlaydigan), u moduleining "instance"ini qaytaradi, unda module instancesining ichki (yashirin) ma'lumotlari ustida ishlay oladigan bir yoki bir nechta functionlar ochiq qilingan.

Ushbu shakldagi module *faqat function* bo'lgani uchun va uni chaqirish moduleining "instance"ini yaratgani uchun, bu functionlar uchun boshqa ta'rif "module fabriclari" dir.

Avvalgi `Publication`, `Book` va `BlogPost` classlarining klassik module shaklini ko'rib chiqing:

```js
function Publication(title,author,pubDate) {
    var publicAPI = {
        print() {
            console.log(`
                Title: ${ title }
                By: ${ author }
                ${ pubDate }
            `);
        }
    };

    return publicAPI;
}

function Book(bookDetails) {
    var pub = Publication(
        bookDetails.title,
        bookDetails.author,
        bookDetails.publishedOn
    );

    var publicAPI = {
        print() {
            pub.print();
            console.log(`
                Publisher: ${ bookDetails.publisher }
                ISBN: ${ bookDetails.ISBN }
            `);
        }
    };

    return publicAPI;
}

function BlogPost(title,author,pubDate,URL) {
    var pub = Publication(title,author,pubDate);

    var publicAPI = {
        print() {
            pub.print();
            console.log(URL);
        }
    };

    return publicAPI;
}
```

Ushbu shakllarni `class` shakllari bilan solishtirganda, farqlardan ko'ra ko'proq o'xshashliklar mavjud.

`class` shakli methodlar va ma'lumotlarni object instanceda saqlaydi, ularga `this.` prefiksi bilan kirish kerak. Modulelar bilan, methodlar va ma'lumotlarga scope'dagi identifier variablelar sifatida kiriladi, hech qanday `this.` prefiksi yo'q.

`class` bilan, instancening "API"si class ta'rifida yashirin - shuningdek, barcha ma'lumotlar va methodlar publicdir. Module factory function bilan, siz har qanday ochiq qilingan methodlar bilan objectni aniq tarzda yaratasiz va qaytarasiz, va har qanday ma'lumot yoki boshqa havola qilinmagan methodlar factory function ichida private bo'lib qoladi.

Ushbu factory function shakliga boshqa o'zgarishlar mavjud bo'lib, ular JS bo'ylab juda keng tarqalgan, hatto 2020-yilda ham; siz bu shakllarni turli JS dasturlarida uchratishingiz mumkin: AMD (Asynchronous Module Definition), UMD (Universal Module Definition) va CommonJS (klassik Node.js-uslubidagi modulelar). O'zgarishlar kichik (unchalik mos emas). Biroq, bu shakllarning barchasi bir xil asosiy tamoyillarga tayanadi.

Ushbu module factory functionlarning ishlatilishi (aka, "instantiation") ni ham ko'rib chiqing:

```js
var YDKJS = Book({
    title: "You Don't Know JS",
    author: "Kyle Simpson",
    publishedOn: "June 2014",
    publisher: "O'Reilly",
    ISBN: "123456-789"
});

YDKJS.print();
// Title: You Don't Know JS
// By: Kyle Simpson
// June 2014
// Publisher: O'Reilly
// ISBN: 123456-789

var forAgainstLet = BlogPost(
    "For and against let",
    "Kyle Simpson",
    "October 27, 2014",
    "https://davidwalsh.name/for-and-against-let"
);

forAgainstLet.print();
// Title: For and against let
// By: Kyle Simpson
// October 27, 2014
// https://davidwalsh.name/for-and-against-let
```

Bu yerdagi yagona kuzatiladigan farq `new` dan foydalanmaslik, module fabriclarini oddiy functionlar sifatida chaqirish.

#### ES Modulelar

ES6'da JS tiliga kiritilgan ES modulelar (ESM), ayniqsa AMD, UMD va CommonJS'dan muhim o'zgarishlar va foydalanish holatlarini hisobga olgan holda, hozirgina tasvirlangan mavjud *klassik modulelar* bilan bir xil ruh va maqsadga xizmat qilish uchun mo'ljallangan.

Biroq, amalga oshirish yondashuvi sezilarli darajada farq qiladi.

Birinchidan, moduleni *aniqlash* uchun o'rash functioni yo'q. O'rash konteksti fayldir. ESMlar har doim fayl asosida; bitta fayl, bitta module.

Ikkinchidan, siz moduleining "API"si bilan aniq tarzda o'zaro ta'sir qilmaysiz, balki uning public API ta'rifiga variable yoki method qo'shish uchun `export` kalit so'zidan foydalanasiz. Agar biror narsa moduleda aniqlangan, lekin `export` qilinmagan bo'lsa, u yashirin qoladi (*klassik modulelar* singari).

Uchinchidan, va ehtimol ilgari muhokama qilingan patternlardan eng ko'zga tashlanadigan farqi shundaki, siz ES moduleni "instantiate" qilmaysiz, siz shunchaki uning yagona instancesidan foydalanish uchun uni `import` qilasiz. ESMlar, aslida, "singletonlar"dir, ya'ni dasturingizda birinchi `import` paytida faqat bitta instance yaratiladi, va boshqa barcha `import`lar o'sha bir xil yagona instancega referens oladi. Agar sizning modulingiz bir nechta instantiationlarni qo'llab-quvvatlashi kerak bo'lsa, shu maqsad uchun ESM ta'rifingizda *klassik module-uslubidagi* factory function taqdim etishingiz kerak.

Bizning ishlaydigan misolimizda, biz bir nechta instantiationni taxmin qilamiz, shuning uchun quyidagi parchalar ham ESM ham *klassik modulelarni* aralashtiradi.

`publication.js` faylini ko'rib chiqing:

```js
function printDetails(title,author,pubDate) {
    console.log(`
        Title: ${ title }
        By: ${ author }
        ${ pubDate }
    `);
}

export function create(title,author,pubDate) {
    var publicAPI = {
        print() {
            printDetails(title,author,pubDate);
        }
    };

    return publicAPI;
}
```

Ushbu moduleni import qilish va ishlatish uchun, `blogpost.js` kabi boshqa ES moduledan:

```js
import { create as createPub } from "publication.js";

function printDetails(pub,URL) {
    pub.print();
    console.log(URL);
}

export function create(title,author,pubDate,URL) {
    var pub = createPub(title,author,pubDate);

    var publicAPI = {
        print() {
            printDetails(pub,URL);
        }
    };

    return publicAPI;
}
```

Va nihoyat, bu moduleni ishlatish uchun, biz `main.js` kabi boshqa ES modulega import qilamiz:

```js
import { create as newBlogPost } from "blogpost.js";

var forAgainstLet = newBlogPost(
    "For and against let",
    "Kyle Simpson",
    "October 27, 2014",
    "https://davidwalsh.name/for-and-against-let"
);

forAgainstLet.print();
// Title: For and against let
// By: Kyle Simpson
// October 27, 2014
// https://davidwalsh.name/for-and-against-let
```

| ESLATMA: |
| :--- |
| `import` statementidagi `as newBlogPost` clause ixtiyoriy; agar o'tkazib yuborilsa, shunchaki `create(..)` deb nomlangan yuqori darajali function import qilinadi. Bu holda, men uni o'qish qulayligi uchun qayta nomlayapman; uning umumiyroq factory nomi `create(..)` dan `newBlogPost(..)` sifatida uning maqsadini semantik jihatdan ko'proq ta'riflovchi bo'ladi. |

Ko'rsatilganiday, ES modulelar agar bir nechta instantiationni qo'llab-quvvatlashlari kerak bo'lsa, ichki ravishda *klassik modulelardan* foydalanishi mumkin. Shu bilan bir qatorda, biz `create(..)` factory function o'rniga modulemizdan `class` ni ochiq qilishimiz mumkin edi, odatda bir xil natija bilan. Biroq, siz allaqachon o'sha nuqtada ESMdan foydalanayotgan bo'lganingiz uchun, men `class` o'rniga *klassik modulelarda* qolishni tavsiya qilardim.

Agar sizning modulingiz faqat bitta instanceni talab qilsa, siz qo'shimcha murakkablik qatlamlarini o'tkazib yuborishingiz mumkin: uning public methodlarini to'g'ridan-to'g'ri `export` qiling.

## Quyon Teshigi Chuquroq

Ushbu bobning boshida va'da qilinganidek, biz JS tilining asosiy qismlarining keng yuzasini shunchaki ko'rib chiqdik. Sizning boshingiz hali ham aylanayotgan bo'lishi mumkin, lekin bunday ma'lumotlar seli'dan keyin bu butunlay tabiiy!

Hatto JS ning ushbu "qisqa" tekshiruvi bilan ham, biz siz ehtiyotkorlik bilan ko'rib chiqishingiz va qulay his qilishingizni ta'minlashingiz kerak bo'lgan juda ko'p tafsilotlarni yoritdik yoki ishora qildik. Men taklif qilayotganimda jiddiyam: ushbu bobni qayta o'qing, ehtimol bir necha marta.

Keyingi bobda, biz JS ning asosida qanday ishlashining ba'zi muhim jihatlariga ancha chuqurroq kirib chiqamiz. Lekin o'sha quyon teshigini chuqurroq kuzatishdan oldin, biz bu yerda hozirgina yoritgan narsalarni to'liq hazm qilish uchun etarli vaqt ajratganingizga ishonch hosil qiling.

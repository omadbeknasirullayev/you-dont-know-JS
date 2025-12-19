# You Don't Know JS Yet: Get Started - 2nd Edition
# Ilova B: Mashq, Mashq, Mashq!

Ushbu ilovada biz ba'zi mashqlarni va ularning tavsiya etilgan yechimlarini ko'rib chiqamiz. Bular faqat kitobdagi tushunchalar ustidan mashq qilish *uchun sizni boshlash* uchun.

## Taqqoslashlarni Mashq Qilish

Keling, qiymat turlari va taqqoslashlar (4-bob, Ustun 3) bilan ishlashni mashq qilamiz, bu yerda coercion ishtirok etishi kerak bo'ladi.

`scheduleMeeting(..)` boshlanish vaqtini (24-soatlik formatda "hh:mm" string sifatida) va uchrashuv davomiyligini (daqiqalarda) olishi kerak. Agar uchrashuv to'liq ish kuni ichida bo'lsa (`dayStart` va `dayEnd` da ko'rsatilgan vaqtlarga ko'ra) `true` qaytarishi kerak; agar uchrashuv ish kuni chegaralarini buzsa `false` qaytarishi kerak.

```js
const dayStart = "07:30";
const dayEnd = "17:45";

function scheduleMeeting(startTime,durationMinutes) {
    // ..TODO..
}

scheduleMeeting("7:00",15);     // false
scheduleMeeting("07:15",30);    // false
scheduleMeeting("7:30",30);     // true
scheduleMeeting("11:30",60);    // true
scheduleMeeting("17:00",45);    // true
scheduleMeeting("17:30",30);    // false
scheduleMeeting("18:00",15);    // false
```

Avval buni o'zingiz hal qilishga harakat qiling. Tenglik va relyatsion taqqoslash operatorlaridan foydalanishni va coercion ushbu kodga qanday ta'sir qilishini ko'rib chiqing. Ishlaydigan kodingiz bo'lgach, yechim(lar)ingizni ushbu ilovaning oxiridagi "Tavsiya Etilgan Yechimlar" dagi kod bilan *solishtiring*.

## Closure'ni Mashq Qilish

Endi closure bilan mashq qilaylik (4-bob, Ustun 1).

`range(..)` function'i birinchi argumenti sifatida raqamni oladi, bu kerakli raqamlar oralig'idagi birinchi raqamni ifodalaydi. Ikkinchi argument ham kerakli oraliqning oxirini (inclusive) ifodalovchi raqam. Agar ikkinchi argument o'tkazilmasa, u holda o'sha argumentni kutuvchi boshqa function qaytarilishi kerak.

```js
function range(start,end) {
    // ..TODO..
}

range(3,3);    // [3]
range(3,8);    // [3,4,5,6,7,8]
range(3,0);    // []

var start3 = range(3);
var start4 = range(4);

start3(3);     // [3]
start3(8);     // [3,4,5,6,7,8]
start3(0);     // []

start4(6);     // [4,5,6]
```

Avval buni o'zingiz hal qilishga harakat qiling.

Ishlaydigan kodingiz bo'lgach, yechim(lar)ingizni ushbu ilovaning oxiridagi "Tavsiya Etilgan Yechimlar" dagi kod bilan *solishtiring*.

## Prototype'larni Mashq Qilish

Nihoyat, `this` va prototype orqali bog'langan object'lar ustida ishlaymiz (4-bob, Ustun 2).

Uchta g'ildirakka (reel) ega slot mashinasini aniqlang, ular alohida `spin()` qilishi va keyin barcha g'ildiraklarning joriy tarkibini `display()` qilishi mumkin.

Yagona g'ildirakning asosiy xatti-harakati quyidagi `reel` object'ida aniqlangan. Lekin slot mashinasiga alohida g'ildiraklar kerak—`reel` ga delegat qiluvchi object'lar va ularning har birida `position` property'si bor.

G'ildirak faqat o'zining joriy slot belgisini `display()` qilishni *biladi*, lekin slot mashinasi odatda har bir g'ildirak uchun uchta belgini ko'rsatadi: joriy slot (`position`), yuqorida bitta slot (`position - 1`) va pastda bitta slot (`position + 1`). Shunday qilib, slot mashinasini ko'rsatish 3 x 3 slot belgilari tarmog'ini ko'rsatishni yakunlashi kerak.

```js
function randMax(max) {
    return Math.trunc(1E9 * Math.random()) % max;
}

var reel = {
    symbols: [
        "♠", "♥", "♦", "♣", "☺", "★", "☾", "☀"
    ],
    spin() {
        if (this.position == null) {
            this.position = randMax(
                this.symbols.length - 1
            );
        }
        this.position = (
            this.position + 100 + randMax(100)
        ) % this.symbols.length;
    },
    display() {
        if (this.position == null) {
            this.position = randMax(
                this.symbols.length - 1
            );
        }
        return this.symbols[this.position];
    }
};

var slotMachine = {
    reels: [
        // this slot machine needs 3 separate reels
        // hint: Object.create(..)
    ],
    spin() {
        this.reels.forEach(function spinReel(reel){
            reel.spin();
        });
    },
    display() {
        // TODO
    }
};

slotMachine.spin();
slotMachine.display();
// ☾ | ☀ | ★
// ☀ | ♠ | ☾
// ♠ | ♥ | ☀

slotMachine.spin();
slotMachine.display();
// ♦ | ♠ | ♣
// ♣ | ♥ | ☺
// ☺ | ♦ | ★
```

Avval buni o'zingiz hal qilishga harakat qiling.

Maslahatlar:

* G'ildirak atrofida belgilarga aylanma kirishda `position` ni o'rash uchun `%` modulo operatoridan foydalaning.

* Object yaratish va uni boshqa object'ga prototype-bog'lash uchun `Object.create(..)` dan foydalaning. Bog'langach, delegatsiya object'larga method chaqiruvi paytida `this` kontekstini almashish imkonini beradi.

* Uchta pozitsiyaning har birini ko'rsatish uchun reel object'ini to'g'ridan-to'g'ri o'zgartirish o'rniga, o'z `position` i bilan boshqa vaqtinchalik object'dan (`Object.create(..)` yana) foydalanib, undan delegat qilishingiz mumkin.

Ishlaydigan kodingiz bo'lgach, yechim(lar)ingizni ushbu ilovaning oxiridagi "Tavsiya Etilgan Yechimlar" dagi kod bilan *solishtiring*.

## Tavsiya Etilgan Yechimlar

Shuni yodda tutingki, bu tavsiya etilgan yechimlar shunchaki: tavsiyalar. Bu mashq topshiriqlarini hal qilishning ko'plab turli usullari mavjud. Yondashuvingizni bu yerda ko'rgan narsangiz bilan solishtiring va har birining ijobiy va salbiy tomonlarini ko'rib chiqing.

"Taqqoslashlar" (Ustun 3) mashqi uchun tavsiya etilgan yechim:

```js
const dayStart = "07:30";
const dayEnd = "17:45";

function scheduleMeeting(startTime,durationMinutes) {
    var [ , meetingStartHour, meetingStartMinutes ] =
        startTime.match(/^(\d{1,2}):(\d{2})$/) || [];

    durationMinutes = Number(durationMinutes);

    if (
        typeof meetingStartHour == "string" &&
        typeof meetingStartMinutes == "string"
    ) {
        let durationHours =
            Math.floor(durationMinutes / 60);
        durationMinutes =
            durationMinutes - (durationHours * 60);
        let meetingEndHour =
            Number(meetingStartHour) + durationHours;
        let meetingEndMinutes =
            Number(meetingStartMinutes) +
            durationMinutes;

        if (meetingEndMinutes >= 60) {
            meetingEndHour = meetingEndHour + 1;
            meetingEndMinutes =
                meetingEndMinutes - 60;
        }

        // re-compose fully-qualified time strings
        // (to make comparison easier)
        let meetingStart = `${
            meetingStartHour.padStart(2,"0")
        }:${
            meetingStartMinutes.padStart(2,"0")
        }`;
        let meetingEnd = `${
            String(meetingEndHour).padStart(2,"0")
        }:${
            String(meetingEndMinutes).padStart(2,"0")
        }`;

        // NOTE: since expressions are all strings,
        // comparisons here are alphabetic, but it's
        // safe here since they're fully qualified
        // time strings (ie, "07:15" < "07:30")
        return (
            meetingStart >= dayStart &&
            meetingEnd <= dayEnd
        );
    }

    return false;
}

scheduleMeeting("7:00",15);     // false
scheduleMeeting("07:15",30);    // false
scheduleMeeting("7:30",30);     // true
scheduleMeeting("11:30",60);    // true
scheduleMeeting("17:00",45);    // true
scheduleMeeting("17:30",30);    // false
scheduleMeeting("18:00",15);    // false
```

----

"Closure" (Ustun 1) mashqi uchun tavsiya etilgan yechim:

```js
function range(start,end) {
    start = Number(start) || 0;

    if (end === undefined) {
        return function getEnd(end) {
            return getRange(start,end);
        };
    }
    else {
        end = Number(end) || 0;
        return getRange(start,end);
    }


    // **********************

    function getRange(start,end) {
        var ret = [];
        for (let i = start; i <= end; i++) {
            ret.push(i);
        }
        return ret;
    }
}

range(3,3);    // [3]
range(3,8);    // [3,4,5,6,7,8]
range(3,0);    // []

var start3 = range(3);
var start4 = range(4);

start3(3);     // [3]
start3(8);     // [3,4,5,6,7,8]
start3(0);     // []

start4(6);     // [4,5,6]
```

----

"Prototype'lar" (Ustun 2) mashqi uchun tavsiya etilgan yechim:

```js
function randMax(max) {
    return Math.trunc(1E9 * Math.random()) % max;
}

var reel = {
    symbols: [
        "♠", "♥", "♦", "♣", "☺", "★", "☾", "☀"
    ],
    spin() {
        if (this.position == null) {
            this.position = randMax(
                this.symbols.length - 1
            );
        }
        this.position = (
            this.position + 100 + randMax(100)
        ) % this.symbols.length;
    },
    display() {
        if (this.position == null) {
            this.position = randMax(
                this.symbols.length - 1
            );
        }
        return this.symbols[this.position];
    }
};

var slotMachine = {
    reels: [
        Object.create(reel),
        Object.create(reel),
        Object.create(reel)
    ],
    spin() {
        this.reels.forEach(function spinReel(reel){
            reel.spin();
        });
    },
    display() {
        var lines = [];

        // display all 3 lines on the slot machine
        for (
            let linePos = -1; linePos <= 1; linePos++
        ) {
            let line = this.reels.map(
                function getSlot(reel){
                    var slot = Object.create(reel);
                    slot.position = (
                        reel.symbols.length +
                        reel.position +
                        linePos
                    ) % reel.symbols.length;
                    return slot.display();
                }
            );
            lines.push(line.join(" | "));
        }

        return lines.join("\n");
    }
};

slotMachine.spin();
slotMachine.display();
// ☾ | ☀ | ★
// ☀ | ♠ | ☾
// ♠ | ♥ | ☀

slotMachine.spin();
slotMachine.display();
// ♦ | ♠ | ♣
// ♣ | ♥ | ☺
// ☺ | ♦ | ★
```

Bu kitob shu bilan yakunlandi. Lekin endi bu g'oyalarni mashq qilish uchun haqiqiy loyihalar izlash vaqti keldi. Shunchaki kod yozishni davom ettiring, chunki bu o'rganishning eng yaxshi yo'li!

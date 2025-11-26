# Python dasturlash tilida While tsikli mavzusi (While loop in Python)

---

## 1. KIRISH

### 1.1. While tsikli nima?

**While tsikli** — bu Pythonda takrorlanuvchi operatsiya (loop) turi bo'lib, u **ma'lum bir shart to'g'ri (True) bo'lgan vaqt davomida** kod blokini qayta-qayta bajaradi.

**Oddiy qilib aytganda:** While tsikli — "Toki shunday bo'lguncha, buni qilaverib tur" degani.

**Asosiy xususiyati:**
- While tsikli **shart asosida** ishlaydi
- Shart True bo'lsa — kod bajariladi
- Shart False bo'lsa — tsikl to'xtaydi
- Necha marta takrorlanishi **oldindan noma'lum** bo'lishi mumkin

---

### 1.2. For va While tsiklining farqi

Keling, bu ikki tsiklni solishtirish jadvalida ko'ramiz:

| **Xususiyat** | **For tsikli** | **While tsikli** |
|---------------|----------------|------------------|
| **Asosiy maqsad** | Ma'lum hajmdagi ketma-ketlikni aylanib chiqish | Shart bajarilguncha takrorlash |
| **Takrorlanish soni** | Oldindan ma'lum | Oldindan noma'lum |
| **Sintaksis** | `for i in range(10):` | `while shart:` |
| **Xavfsizlik** | Xavfsizroq (o'zi to'xtaydi) | Ehtiyot bo'lish kerak (infinite loop xavfi) |
| **Qachon ishlatiladi** | Ro'yxat, string, diapazonni kezish | Login, parol tekshirish, foydalanuvchi kiritishi |
| **Misol** | Massivdagi har bir elementni ko'rish | Foydalanuvchi to'g'ri parol kiritguncha kutish |

**Oddiy misol:**

```python
# FOR tsikli — takrorlanish oldindan ma'lum
for i in range(5):
    print(i)
# Natija: 0, 1, 2, 3, 4 (aniq 5 marta)

# WHILE tsikli — takrorlanish shartga bog'liq
i = 0
while i < 5:
    print(i)
    i += 1
# Natija: 0, 1, 2, 3, 4 (lekin necha marta takrorlanishi i ga bog'liq)
```

---

### 1.3. While qachon ishlatiladi, qachon ishlatilmaydi?

#### While tsiklini ISHLATISH kerak bo'lgan holatlar:

1. **Foydalanuvchi to'g'ri ma'lumot kiritmaguncha kutish:**
   - Parol noto'g'ri kiritilsa qayta so'rash
   - Menyu tanlash (1-5 oralig'ida raqam so'rash)

2. **Noma'lum hajmdagi ma'lumotlar bilan ishlash:**
   - Fayl tugaguncha o'qish
   - Server javob bergunga qadar kutish

3. **Shartga asoslangan jarayonlar:**
   - O'yin davom etayotganda
   - Balans musbat bo'lguncha

4. **Foydalanuvchi boshqaradigan tsikllar:**
   - "exit" yozmaguncha dastur ishlashi
   - Kalkulyator rejimi

#### While tsiklini ISHLATMASLIK kerak bo'lgan holatlar:

1. **Aniq hajmdagi ketma-ketliklar:**
   ```python
   # NOTO'G'RI:
   i = 0
   while i < len(massiv):
       print(massiv[i])
       i += 1
   
   # TO'G'RI (for ishlatish kerak):
   for element in massiv:
       print(element)
   ```

2. **Oddiy hisoblagichlar:**
   ```python
   # NOTO'G'RI:
   count = 0
   while count < 10:
       print(count)
       count += 1
   
   # TO'G'RI (for ishlatish kerak):
   for count in range(10):
       print(count)
   ```

---

### 1.4. Real hayotdagi analogiyalar

#### Analogiya 1: Suv quyish

Tasavvur qiling, siz chelakka suv quymoqchisiz:

```python
# Chelak to'lmagan bo'lsa, suv quy
while chelak_tolmagan:
    suv_quy()
    tekshir()
```

Real hayotda: Siz chelakni to'liq bo'lguncha suv quyaverasiz. Qachon to'lishi oldindan noma'lum (suv bosimi har xil bo'lishi mumkin).

#### Analogiya 2: O'yin o'ynash

```python
# O'yinchi yutmagan yoki yutqazmagan bo'lsa, o'ynash davom etsin
while oyinchi_yengmagan and oyinchi_yutqazmagan:
    keyingi_harakat()
```

Real hayotda: O'yin tugaguncha o'ynaysiz. Qancha vaqt davom etishi noma'lum.

#### Analogiya 3: Eshikni ochish

```python
# Parol to'g'ri kiritilmasa, qayta so'ra
while parol_notogri:
    parol = input("Parolni kiriting: ")
    tekshir(parol)
```

Real hayotda: Siz to'g'ri parolni kiritguncha urinaverasiz.

#### Analogiya 4: Alarm soati

```python
# Tong bo'lmaguncha uxla
while tong_bolmagan:
    uxlash()
```

---

### 1.5. Infinite loop nima? Qanday paydo bo'ladi?

**Infinite loop (cheksiz tsikl)** — bu hech qachon to'xtamaydigan, abadiy davom etadigan tsikl.

#### Qanday paydo bo'ladi?

**Sabab 1: O'zgaruvchi o'zgartirilmaydi**

```python
# NOTO'G'RI — INFINITE LOOP!
i = 0
while i < 5:
    print(i)
    # i += 1 ni unutdik!
```

Bu kod abadiy `0` ni chiqaradi, chunki `i` hech qachon o'zgarmaydi.

**Sabab 2: Shart hech qachon False bo'lmaydi**

```python
# NOTO'G'RI — INFINITE LOOP!
while True:
    print("Bu abadiy davom etadi")
    # break yo'q
```

**Sabab 3: Noto'g'ri mantiqiy operator**

```python
# NOTO'G'RI — INFINITE LOOP!
i = 0
while i != 5:  # Agar i 6 bo'lib ketsa?
    print(i)
    i += 2  # 0, 2, 4, 6... (5 ni o'tkazib yuboramiz!)
```

#### Infinite loopdan qanday chiqish mumkin?

1. **Ctrl + C** tugmalarini bosish (dasturni to'xtatish)
2. **break** operatoridan foydalanish
3. **Kodni to'g'ri yozish** (eng yaxshi yo'l)

---

## 2. WHILE TSIKLINING TO'LIQ SINTAKSISI

### 2.1. Asosiy sintaksis

```python
while shart:
    bajariladigan_kod
```

### 2.2. Har bir element to'liq tushuntirish

#### `while` kalit so'zi

- Bu Python dasturlash tilining **o'rnatilgan kalit so'zi**
- U Pythonga "Tsikl boshlanishini" bildiradi
- O'zgarmas, boshqa so'z bilan almashtirib bo'lmaydi

#### `shart` (condition)

- Bu **mantiqiy ifoda** (Boolean expression)
- Natijasi **True** yoki **False** bo'lishi kerak
- Har safar tsikl boshida tekshiriladi

**Shart turlari:**

```python
# 1. Solishtirish operatorlari
while x < 10:        # x 10 dan kichikmi?
while y >= 5:        # y 5 ga teng yoki kattami?
while z != 0:        # z nolga teng emasmi?

# 2. Mantiqiy o'zgaruvchilar
davom_etsin = True
while davom_etsin:   # davom_etsin True mi?

# 3. Murakkab shartlar
while x < 10 and y > 0:     # Ikkalasi ham True bo'lishi kerak
while name == "" or age < 0: # Bittasi True bo'lsa yetadi

# 4. Funksiya qiymati
while len(massiv) > 0:       # Massiv bo'sh emasmi?
```

#### `:` (ikki nuqta)

- Bu **majburiy sintaksis elementi**
- While shartidan keyin **doim** qo'yiladi
- Python interpretatoriga "Kod bloki boshlanadi" deb bildiradi
- Agar `:` ni unutsangiz — **SyntaxError** xatosi

```python
# NOTO'G'RI — xato beradi
while i < 5
    print(i)

# TO'G'RI
while i < 5:
    print(i)
```

#### Kod blokining indentatsiyasi (chekinish)

**Indentatsiya** — bu qator boshidagi bo'sh joy (odatda 4 ta probel yoki 1 ta Tab).

```python
while shart:
    bu_qator_tsikl_ichida      # 4 ta probel
    bu_ham_tsikl_ichida        # 4 ta probel
bu_qator_tashqarida           # Probellar yo'q
```

**Nima uchun kerak?**
- Python kodni **indentatsiya orqali** guruhlaydi
- Boshqa tillardagi `{}` qavslar o'rnida
- Noto'g'ri indentatsiya — **IndentationError**

**Misol:**

```python
# TO'G'RI
i = 0
while i < 3:
    print("Tsikl ichida")  # 4 probel
    i += 1                  # 4 probel
print("Tsikl tashqarida")  # Probel yo'q

# NOTO'G'RI — xato
i = 0
while i < 3:
print("Bu xato")  # Indentatsiya yo'q!
```

---

### 2.3. Shart bajarilmasa nima bo'ladi?

Agar while shartи **dastlab False** bo'lsa, tsikl **bir marta ham** bajarilmaydi:

```python
# Misol 1: Shart darhol False
x = 10
while x < 5:  # 10 < 5 → False
    print("Bu hech qachon chiqmaydi")

print("Dastur davom etadi")
```

**Natija:**
```
Dastur davom etadi
```

**Tushuntirish:**
1. Python `x < 5` ni tekshiradi
2. `10 < 5` → **False**
3. Tsikl ichidagi kod **umuman bajarilmaydi**
4. Dastur keyingi qatorga o'tadi

```python
# Misol 2: Bo'sh ro'yxat
massiv = []
i = 0
while i < len(massiv):  # 0 < 0 → False
    print(massiv[i])

print("Tsikl bo'sh ro'yxat uchun ishlamadi")
```

---

## 3. WHILE TSIKLI QANDAY ISHLAYDI — QADAMMA-QADAM

### 3.1. While tsiklining 4 bosqichi

While tsikli quyidagi **4 bosqichni** takrorlab bajaradi:

```
1. SHART TEKSHIRISH → 2. TRUE/FALSE QAROR → 3. KOD BAJARISH → 4. O'ZGARUVCHI O'ZGARTIRISH
     ↑                                                                     ↓
     ←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←
```

Keling, har bir bosqichni batafsil ko'rib chiqamiz:

---

### 3.2. Animatsiya tarzida tushuntirish

Quyidagi oddiy kodni qadamma-qadam kuzatamiz:

```python
i = 1
while i <= 3:
    print(i)
    i += 1
print("Tugadi")
```

#### **Kadr 1: Boshlash**

```
i = 1                    ← O'zgaruvchi yaratildi va qiymat berildi
Xotira: i = 1
```

#### **Kadr 2: Birinchi iteratsiya boshlanadi**

```
while i <= 3:            ← Shart tekshiriladi
      1 <= 3             ← True (to'g'ri)
      ✅ Tsikl davom etadi
```

#### **Kadr 3: Kod bajariladi**

```
    print(i)             ← Ekranga chiqarish
    Ekran: 1             ← 1 chiqdi
```

#### **Kadr 4: O'zgaruvchi o'zgaradi**

```
    i += 1               ← i ga 1 qo'shildi
Xotira: i = 2            ← Yangi qiymat
```

#### **Kadr 5: Ikkinchi iteratsiya**

```
while i <= 3:            ← Qaytadan shart tekshiriladi
      2 <= 3             ← True
      ✅ Tsikl davom etadi

    print(i)
    Ekran: 1, 2          ← 2 chiqdi
    
    i += 1
Xotira: i = 3
```

#### **Kadr 6: Uchinchi iteratsiya**

```
while i <= 3:
      3 <= 3             ← True (teng bo'lsa ham)
      ✅ Tsikl davom etadi

    print(i)
    Ekran: 1, 2, 3       ← 3 chiqdi
    
    i += 1
Xotira: i = 4
```

#### **Kadr 7: Tsikl tugaydi**

```
while i <= 3:
      4 <= 3             ← False (noto'g'ri)
      ❌ Tsikl to'xtaydi

print("Tugadi")
Ekran: 1, 2, 3, Tugadi
```

---

### 3.3. Jadval ko'rinishida

| **Iteratsiya** | **i qiymati** | **Shart (i <= 3)** | **Natija** | **Harakat** |
|----------------|---------------|---------------------|------------|-------------|
| Boshlash       | i = 1         | -                   | -          | O'zgaruvchi yaratildi |
| 1-iteratsiya   | i = 1         | 1 <= 3 → **True**   | Print: 1   | i = 2 bo'ldi |
| 2-iteratsiya   | i = 2         | 2 <= 3 → **True**   | Print: 2   | i = 3 bo'ldi |
| 3-iteratsiya   | i = 3         | 3 <= 3 → **True**   | Print: 3   | i = 4 bo'ldi |
| 4-tekshiruv    | i = 4         | 4 <= 3 → **False**  | -          | Tsikl tugadi |

---

## 4. ODDIY WHILE MISOLLARI

### 4.1. Misol 1: 1 dan 5 gacha sonlar chiqarish

```python
# O'zgaruvchi yaratamiz va boshlang'ich qiymat beramiz
i = 1  # i - bu hisoblagich (counter)

# Shart: i 5 dan kichik yoki teng bo'lguncha davom et
while i <= 5:
    # Joriy i qiymatini ekranga chiqarish
    print(i)
    
    # i ni 1 ga oshirish (bu juda muhim!)
    i += 1  # Bu i = i + 1 bilan bir xil

# Tsikl tugagandan keyin
print("Tsikl tugadi!")
```

**Qatorma-qator tushuntirish:**

1. **`i = 1`** — Hisoblagichni 1 ga tenglaymiz. Bu boshlanish nuqtasi.

2. **`while i <= 5:`** — "Toki i 5 dan kichik yoki teng bo'lguncha" degani.
   - `<=` — "kichik yoki teng" operatori
   - Agar `i` 5 dan katta bo'lsa, tsikl to'xtaydi

3. **`print(i)`** — Joriy `i` qiymatini ekranga chiqarish
   - Birinchi marta: 1 chiqadi
   - Ikkinchi marta: 2 chiqadi
   - Va hokazo...

4. **`i += 1`** — Bu **eng muhim qator**!
   - Bu `i` ni 1 ga oshiradi
   - Bu yo'qsa — **infinite loop** paydo bo'ladi
   - `+=` — qisqartirilgan yozuv: `i = i + 1`

5. **Tsikl qachon tugaydi?**
   - `i` 6 ga yetganda
   - Chunki `6 <= 5` → False

**Natija:**
```
1
2
3
4
5
Tsikl tugadi!
```

---

### 4.2. Misol 2: Teskari sanash (Countdown)

```python
# 5 dan boshlab 1 gacha sanash
sanash = 5

while sanash >= 1:  # >= belgisi "katta yoki teng" demak
    print(sanash)
    sanash -= 1  # Har safar 1 ga kamaytirish (sanash = sanash - 1)

print("Start!")
```

**Tushuntirish:**

1. **`sanash = 5`** — 5 dan boshlaymiz

2. **`while sanash >= 1:`** — "Toki sanash 1 dan katta yoki teng"
   - `>=` — katta yoki teng operatori
   - 0 ga yetganda to'xtaydi

3. **`sanash -= 1`** — Har safar 1 ga kamaytiradi
   - 5 → 4 → 3 → 2 → 1 → 0 (0 da to'xtaydi)

**Natija:**
```
5
4
3
2
1
Start!
```

---

### 4.3. Misol 3: Musbat sonlarni to'plash

```python
# Foydalanuvchi musbat sonlarni kiritadi, 0 kiritganda to'xtaydi
yigindi = 0  # Jami yig'indini saqlash uchun

print("Musbat sonlarni kiriting (0 = to'xtash):")

while True:  # Cheksiz tsikl (lekin break bilan to'xtatamiz)
    son = int(input("Son: "))  # Foydalanuvchidan son so'raymiz
    
    if son == 0:  # Agar 0 kiritilsa
        break  # Tsikldan chiqish
    
    if son < 0:  # Agar manfiy son kiritilsa
        print("Faqat musbat son kiriting!")
        continue  # Qaytadan boshiga qayt (yig'indiga qo'shma)
    
    yigindi += son  # Musbat sonni yig'indiga qo'shish

print(f"Jami yig'indi: {yigindi}")
```

**Tushuntirish:**

1. **`yigindi = 0`** — Yig'indini saqlaydigan o'zgaruvchi

2. **`while True:`** — Bu "abadiy" tsikl
   - Lekin biz `break` bilan to'xtatamiz
   - Bu usul foydalanuvchi boshqargan tsikllar uchun qulay

3. **`son = int(input("Son: "))`**
   - `input()` — foydalanuvchidan ma'lumot oladi (string)
   - `int()` — stringni butun songa aylantiradi

4. **`if son == 0: break`**
   - Agar foydalanuvchi 0 kiritsa
   - `break` — tsikldan darhol chiqish

5. **`if son < 0: continue`**
   - Manfiy sonlarni qabul qilmaymiz
   - `continue` — tsikl boshiga qaytish (keyingi qatorlarni o'tkazib yuborish)

6. **`yigindi += son`** — Musbat sonni yig'indiga qo'shamiz

**Misol natija:**
```
Musbat sonlarni kiriting (0 = to'xtash):
Son: 10
Son: 20
Son: -5
Faqat musbat son kiriting!
Son: 15
Son: 0
Jami yig'indi: 45
```

---

## 5. WHILE TSIKLI BILAN HISOBLASH AMALLARI

### 5.1. Sonlar yig'indisi (1 dan N gacha)

```python
# Foydalanuvchidan N sonini so'raymiz
N = int(input("N sonini kiriting: "))

# Yig'indini va hisoblagichni boshlash
yigindi = 0  # Bu yerda yig'indini saqlaymiz
i = 1        # 1 dan boshlaymiz

# 1 dan N gacha sonlarni qo'shish
while i <= N:
    yigindi += i  # yigindi = yigindi + i
    i += 1        # Keyingi songa o'tish

# Natijani chiqarish
print(f"1 dan {N} gacha sonlar yig'indisi: {yigindi}")
```

**Qadamma-qadam (misol: N = 5):**

| Iteratsiya | i | yigindi (oldin) | yigindi += i | yigindi (keyin) |
|------------|---|-----------------|--------------|-----------------|
| Boshlash   | 1 | 0               | -            | 0               |
| 1          | 1 | 0               | 0 + 1        | 1               |
| 2          | 2 | 1               | 1 + 2        | 3               |
| 3          | 3 | 3               | 3 + 3        | 6               |
| 4          | 4 | 6               | 6 + 4        | 10              |
| 5          | 5 | 10              | 10 + 5       | 15              |

**Natija:** `15`

---

### 5.2. Juft sonlar yig'indisi

```python
# 1 dan 20 gacha juft sonlar yig'indisini topish

yigindi = 0  # Juft sonlar yig'indisi
i = 2        # Birinchi juft son 2

while i <= 20:
    yigindi += i  # Juft sonni qo'shamiz
    i += 2        # Keyingi juft songa o'tish (2 tadan sakrash)

print(f"1 dan 20 gacha juft sonlar yig'indisi: {yigindi}")
```

**Tushuntirish:**

1. **`i = 2`** — Birinchi juft sondan boshlaymiz
2. **`i += 2`** — Har safar 2 tadan oshiramiz
   - 2 → 4 → 6 → 8 → 10 → ... → 20
3. Bu usulda faqat juft sonlar ustida ishlaymiz

**Alternativ usul (if bilan):**

```python
yigindi = 0
i = 1

while i <= 20:
    if i % 2 == 0:  # Agar i 2 ga qoldiqsiz bo'linsa (juft son)
        yigindi += i
    i += 1  # Barcha sonlarni tekshiramiz

print(f"Juft sonlar yig'indisi: {yigindi}")
```

---

### 5.3. Toq sonlar yig'indisi

```python
# 1 dan 15 gacha toq sonlar yig'indisini topish

yigindi = 0
i = 1  # Birinchi toq son

while i <= 15:
    yigindi += i  # Toq sonni qo'shamiz
    i += 2        # Keyingi toq songa o'tish

print(f"1 dan 15 gacha toq sonlar yig'indisi: {yigindi}")
```

**Jarayon:**
- i: 1 → 3 → 5 → 7 → 9 → 11 → 13 → 15
- Yig'indi: 1 + 3 + 5 + 7 + 9 + 11 + 13 + 15 = **64**

---

### 5.4. Faktorial hisoblash

**Faktorial nima?**
- Faktorial — 1 dan N gacha barcha sonlarni ko'paytirish
- Belgilanishi: `N!`
- Misol: `5! = 5 × 4 × 3 × 2 × 1 = 120`

```python
# N faktorialni topish

N = int(input("Faktorialni topish uchun son kiriting: "))

# Xato holatlarni tekshirish
if N < 0:
    print("Manfiy sonning faktoriali mavjud emas!")
elif N == 0 or N == 1:
    print(f"{N}! = 1")  # 0! va 1! = 1
else:
    faktorial = 1  # Ko'paytirish uchun 1 dan boshlaymiz
    i = 2          # 2 dan boshlaymiz (1 ga ko'paytirish o'zgartirmaydi)
    
    while i <= N:
        faktorial *= i  # faktorial = faktorial * i
        i += 1
    
    print(f"{N}! = {faktorial}")
```

**Qadamma-qadam (misol: N = 5):**

| i | faktorial (oldin) | faktorial *= i | faktorial (keyin) |
|---|-------------------|----------------|-------------------|
| 2 | 1                 | 1 × 2          | 2                 |
| 3 | 2                 | 2 × 3          | 6                 |
| 4 | 6                 | 6 × 4          | 24                |
| 5 | 24                | 24 × 5         | 120               |

**Natija:** `5! = 120`

**Tushuntirish:**

1. **`faktorial = 1`** — Ko'paytirish uchun **0 emas**, **1** dan boshlaymiz
   - Chunki: istalgan son × 1 = o'sha son

2. **`i = 2`** — 1 ga ko'paytirish kerak emas

3. **`faktorial *= i`** — Qisqartirilgan ko'paytirish
   - Bu `faktorial = faktorial * i` bilan bir xil

4. **Maxsus holatlar:**
   - `0! = 1` (matematika qoidasi)
   - `1! = 1`
   - Manfiy sonlarning faktoriali yo'q

---

## 6. WHILE TSIKLI + INPUT() FUNKSIYASI

### 6.1. To'g'ri qiymat kiritilguncha kutish

```python
# Foydalanuvchi 1 dan 10 oralig'idagi son kiritishi kerak

while True:  # Cheksiz tsikl (to'g'ri qiymat kiritilgunga qadar)
    son = int(input("1 dan 10 gacha son kiriting: "))
    
    # Shartni tekshirish
    if 1 <= son <= 10:  # Python'da oraliqni shunday yozish mumkin
        print(f"To'g'ri! Siz {son} ni tanladingiz.")
        break  # To'g'ri kiritildi, tsikldan chiqamiz
    else:
        print("Xato! Faqat 1-10 oralig'ida son kiriting.")
        # continue deb yozmasak ham, tsikl qaytadan boshlanadi
```

**Natija misoli:**
```
1 dan 10 gacha son kiriting: 15
Xato! Faqat 1-10 oralig'ida son kiriting.
1 dan 10 gacha son kiriting: -3
Xato! Faqat 1-10 oralig'ida son kiriting.
1 dan 10 gacha son kiriting: 7
To'g'ri! Siz 7 ni tanladingiz.
```

---

### 6.2. Login/Parol tizimi (3 ta urinish)

```python
# To'g'ri parol
togri_parol = "python123"

# Urinishlar hisoblagichi
urinishlar = 3

# Muvaffaqiyat bayrog'i
muvaffaqiyat = False

print("Tizimga kirish")
print("=" * 30)

while urinishlar > 0:
    # Foydalanuvchidan parol so'rash
    kiritilgan_parol = input(f"Parol kiriting ({urinishlar} urinish qoldi): ")
    
    # Parolni tekshirish
    if kiritilgan_parol == togri_parol:
        print("✅ Parol to'g'ri! Tizimga xush kelibsiz!")
        muvaffaqiyat = True
        break  # To'g'ri kiritildi, tsikldan chiqamiz
    else:
        urinishlar -= 1  # Urinishlarni kamaytirish
        
        if urinishlar > 0:
            print(f"❌ Parol noto'g'ri! Yana {urinishlar} urinish qoldi.")
        else:
            print("❌ Barcha urinishlar tugadi. Hisob bloklandi!")

# Agar parol to'g'ri kiritilmagan bo'lsa
if not muvaffaqiyat:
    print("Iltimos, keyinroq urinib ko'ring yoki adminstratorga murojaat qiling.")
```

**Qatorma-qator tushuntirish:**

1. **`togri_parol = "python123"`** — To'g'ri parolni saqlaymiz

2. **`urinishlar = 3`** — Foydalanuvchi 3 marta urinishi mumkin

3. **`muvaffaqiyat = False`** — Bayroq (flag) o'zgaruvchi
   - Parol to'g'ri kiritilsa `True` bo'ladi

4. **`while urinishlar > 0:`** — Urinishlar tugaguncha davom et

5. **`urinishlar -= 1`** — Har noto'g'ri kiritishda 1 kamaytirish

6. **`break`** — To'g'ri parol kiritilsa darhol to'xtash

**Misol natija:**
```
Tizimga kirish
==============================
Parol kiriting (3 urinish qoldi): 12345
❌ Parol noto'g'ri! Yana 2 urinish qoldi.
Parol kiriting (2 urinish qoldi): qwerty
❌ Parol noto'g'ri! Yana 1 urinish qoldi.
Parol kiriting (1 urinish qoldi): python123
✅ Parol to'g'ri! Tizimga xush kelibsiz!
```

---

### 6.3. Kal'kulyator (0 kiritganda to'xtaydi)

```python
print("Oddiy Kal'kulyator")
print("=" * 40)
print("Sonlarni kiriting, 0 kiritganda dastur to'xtaydi.")
print()

# Birinchi sonni so'rash
yigindi = float(input("Birinchi sonni kiriting: "))

while True:
    # Keyingi sonni so'rash
    son = float(input("Keyingi sonni kiriting (0 = to'xtash): "))
    
    # Agar 0 kiritilsa, natijani ko'rsatib chiqamiz
    if son == 0:
        print(f"\nYakuniy natija: {yigindi}")
        print("Kal'kulyator to'xtatildi.")
        break
    
    # Sonni yig'indiga qo'shamiz
    yigindi += son
    print(f"Joriy yig'indi: {yigindi}")
```

**Tushuntirish:**

1. **`float()`** — O'nli kasrli sonlarni ham qabul qilish uchun
   - `int()` faqat butun sonlar uchun

2. **`yigindi = float(input(...))`** — Birinchi sonni alohida olamiz

3. **Tsikl har safar:**
   - Yangi son so'raydi
   - Agar 0 bo'lsa — to'xtaydi
   - Aks holda — yig'indiga qo'shadi

**Misol ish jarayoni:**
```
Oddiy Kal'kulyator
========================================
Sonlarni kiriting, 0 kiritganda dastur to'xtaydi.

Birinchi sonni kiriting: 100
Keyingi sonni kiriting (0 = to'xtash): 25
Joriy yig'indi: 125.0
Keyingi sonni kiriting (0 = to'xtash): 50
Joriy yig'indi: 175.0
Keyingi sonni kiriting (0 = to'xtash): -30
Joriy yig'indi: 145.0
Keyingi sonni kiriting (0 = to'xtash): 0

Yakuniy natija: 145.0
Kal'kulyator to'xtatildi.
```

---

### 6.4. "stop" kiritilgunga qadar davom etish

```python
print("So'zlar ro'yxati")
print("'stop' deb yozing, dastur to'xtaydi")
print()

# So'zlarni saqlash uchun ro'yxat
sozlar = []

while True:
    # Foydalanuvchidan so'z so'rash
    soz = input("So'z kiriting: ").strip()  # .strip() — bo'sh joylarni olib tashlash
    
    # Agar "stop" yozilsa — to'xtash
    if soz.lower() == "stop":  # .lower() — kichik harflarga o'tkazish
        print("\nDastur to'xtatildi.")
        break
    
    # Agar bo'sh qator kiritilsa
    if soz == "":
        print("Bo'sh so'z kiritildi. Qaytadan urinib ko'ring.")
        continue
    
    # So'zni ro'yxatga qo'shish
    sozlar.append(soz)
    print(f"Qo'shildi! Jami so'zlar soni: {len(sozlar)}")

# Barcha so'zlarni ko'rsatish
print("\n" + "=" * 40)
print("Siz kiritgan so'zlar:")
for i, soz in enumerate(sozlar, 1):
    print(f"{i}. {soz}")
```

**Tushuntirish:**

1. **`.strip()`** — Qator boshi va oxiridagi bo'sh joylarni olib tashlaydi
   - `"  salom  ".strip()` → `"salom"`

2. **`.lower()`** — Barcha harflarni kichik qiladi
   - `"STOP".lower()` → `"stop"`
   - Bu foydalanuvchi "STOP", "Stop", "stop" deb yozsa ham ishlaydi

3. **`if soz == "": continue`** — Bo'sh qatorni qabul qilmaymiz

4. **`sozlar.append(soz)`** — Yangi so'zni ro'yxatga qo'shamiz

5. **`enumerate(sozlar, 1)`** — Ro'yxatni 1 dan boshlab raqamlaydi

**Misol:**
```
So'zlar ro'yxati
'stop' deb yozing, dastur to'xtaydi

So'z kiriting: python
Qo'shildi! Jami so'zlar soni: 1
So'z kiriting: dasturlash
Qo'shildi! Jami so'zlar soni: 2
So'z kiriting: 
Bo'sh so'z kiritildi. Qaytadan urinib ko'ring.
So'z kiriting: o'rganish
Qo'shildi! Jami so'zlar soni: 3
So'z kiriting: STOP

Dastur to'xtatildi.
========================================
Siz kiritgan so'zlar:
1. python
2. dasturlash
3. o'rganish
```

---

## 7. WHILE TSIKLI BILAN HISOBLASH AMALLARI

### 7.1. `break` — Tsiklni to'xtatish

**`break` nima qiladi?**
- Tsiklni **darhol to'xtatadi**
- Qolgan kodlarni o'tkazib yuboradi
- Tsikldan **tashqariga** chiqadi

#### **Misol 1: 999 kiritilganda to'xtash**

```python
print("Sonlarni kiriting (999 = to'xtash)")

while True:
    son = int(input("Son: "))
    
    # Agar 999 kiritilsa — to'xtash
    if son == 999:
        print("999 kiritildi. Dastur to'xtatildi.")
        break  # Tsikldan chiqish
    
    # Sonni kvadratga ko'tarish
    kvadrat = son ** 2
    print(f"{son} ning kvadrati: {kvadrat}")

print("Dastur tugadi.")
```

**Natija:**
```
Sonlarni kiriting (999 = to'xtash)
Son: 5
5 ning kvadrati: 25
Son: 10
10 ning kvadrati: 100
Son: 999
999 kiritildi. Dastur to'xtatildi.
Dastur tugadi.
```

---

#### **Misol 2: Musbat sonlar yig'indisi (manfiy son to'xtatadi)**

```python
yigindi = 0
soni = 0  # Nechta son kiritilganini sanash

print("Musbat sonlarni kiriting.")
print("Manfiy son kiritilsa, dastur to'xtaydi.")

while True:
    son = int(input("Son: "))
    
    # Manfiy sonni tekshirish
    if son < 0:
        print("Manfiy son kiritildi. To'xtash.")
        break
    
    # Musbat sonni qo'shish
    yigindi += son
    soni += 1
    print(f"Joriy yig'indi: {yigindi}")

# Yakuniy natija
print(f"\nJami {soni} ta musbat son kiritildi.")
print(f"Ularning yig'indisi: {yigindi}")
```

---

### 7.2. `continue` — Iteratsiyani o'tkazib yuborish

**`continue` nima qiladi?**
- Joriy iteratsiyani **to'xtatadi**
- Keyingi kodlarni **o'tkazib yuboradi**
- Tsikl **boshiga qaytadi** (yangi iteratsiya)

#### **Misol 1: Toq sonlarni o'tkazib yuborish**

```python
# 1 dan 10 gacha faqat juft sonlarni chiqarish

i = 0

while i < 10:
    i += 1  # Bu qatorni AVVAL yozish kerak!
    
    # Agar toq son bo'lsa — o'tkazib yubor
    if i % 2 != 0:  # Toq sonni tekshirish
        continue  # Keyingi kodlarni bajarmay, qaytadan input so'raymiz
    
    print(i)  # Faqat juft sonlar chiqadi
```

**Natija:**
```
2
4
6
8
10
```

**Tushuntirish:**
1. `i = 1` → Toq → `continue` → `print` bajarilmaydi
2. `i = 2` → Juft → `print(2)` bajariladi
3. `i = 3` → Toq → `continue`
4. `i = 4` → Juft → `print(4)`
5. ...

**⚠️ MUHIM:**
```python
# NOTO'G'RI — infinite loop
while i < 10:
    if i % 2 != 0:
        continue
    print(i)
    i += 1  # Bu qatorgacha yetib bormaydi!

# TO'G'RI
while i < 10:
    i += 1  # AVVAL o'zgaruvchini o'zgartiring
    if i % 2 != 0:
        continue
    print(i)
```

---

#### **Misol 2: Manfiy sonlarni o'tkazib yuborish**

```python
print("5 ta musbat son kiritring.")
print("Manfiy son kiritilsa, u hisoblanmaydi.")

soni = 0  # Qabul qilingan musbat sonlar
yigindi = 0

while soni < 5:
    son = int(input("Son: "))
    
    # Manfiy sonni tekshirish
    if son < 0:
        print("Manfiy son! U hisoblanmaydi. Qaytadan kiriting.")
        continue  # Bu sonni o'tkazib yuborish
    
    # Musbat son — qabul qilamiz
    soni += 1
    yigindi += son
    print(f"{soni}/5 qabul qilindi. Joriy yig'indi: {yigindi}")

print(f"\nJami yig'indi: {yigindi}")
```

---

### 7.3. Real hayot analogiyalari

#### break — To'xtash tugmasi

Tasavvur qiling, siz qatordan o'tyapsiz:
```python
# Qatorda turish
while True:
    odam = keyingi_odam()
    
    if odam == "Men":  # Sizning navbatingiz keldi
        break  # Qatordan chiqish
    
    kutish()
```

Yoki lift:
```python
# Liftda ko'tarilish
qavat = 1
while True:
    qavat += 1
    
    if qavat == kerakli_qavat:
        break  # Liftdan tushish
```

---

#### continue — O'tkazib yuborish

Tasavvur qiling, siz kitob o'qiyapsiz:
```python
# Kitob o'qish
sahifa = 0
while sahifa < 100:
    sahifa += 1
    
    if sahifa_boshqa_tilda(sahifa):
        continue  # Bu sahifani o'tkazib yuborish
    
    oqush(sahifa)
```

Yoki oziq-ovqat tanlash:
```python
# Ovqat tanlash
while oziq_ovqatlar_bor():
    ovqat = keyingi_ovqat()
    
    if allergiyam_bor(ovqat):
        continue  # Bu ovqatni o'tkazib yuborish
    
    yeyish(ovqat)
```

---

## 8. INFINITE LOOP — CHUQUR TUSHUNTIRISH

### 8.1. Infinite loop nima?

**Infinite loop (cheksiz tsikl)** — bu hech qachon to'xtamaydigan, abadiy davom etadigan tsikl.

```python
# Bu kod HECH QACHON to'xtamaydi
while True:
    print("Bu abadiy chiqaveradi...")
```

---

### 8.2. Qanday paydo bo'ladi?

#### Sabab 1: O'zgaruvchi o'zgartirilmaydi

```python
# ❌ NOTO'G'RI — Infinite loop
i = 1
while i <= 5:
    print(i)
    # i += 1 ni unutdik!
```

**Nima bo'ladi?**
- `i` doimo `1` bo'lib qoladi
- `1 <= 5` doimo `True`
- Tsikl abadiy davom etadi

**✅ TO'G'RI kod:**
```python
i = 1
while i <= 5:
    print(i)
    i += 1  # Bu qatorni unutmaslik kerak!
```

**Eslatma:**
- While tsiklida **har doim** hisoblagichni o'zgartiring
- Aks holda infinite loop paydo bo'ladi

---

#### Sabab 2: Shart hech qachon False bo'lmaydi

```python
# ❌ NOTO'G'RI — Infinite loop
x = 10
while x > 0:
    print(x)
    x += 1  # O'sib boradi, kamaymir!
```

**Nima bo'ladi?**
- `x` doimo o'sib boradi: 10 → 11 → 12 → ...
- `x > 0` doimo `True` bo'lib qoladi

---

#### Sabab 3: Noto'g'ri mantiqiy operator

```python
# ❌ NOTO'G'RI — Infinite loop
i = 0
while i != 10:  # != belgisi "teng emas" demak
    print(i)
    i += 3  # 0, 3, 6, 9, 12... Yo'q! 0, 3, 6, 9, 12...
```

**Nima bo'ladi?**
- `i`: 0 → 3 → 6 → 9 → **12** (10 ni sakrab o'tdik)
- `12 != 10` → True (davom etadi)
- Infinite loop

**✅ TO'G'RI kod:**
```python
i = 0
while i < 10:  # < operatori xavfsizroq
    print(i)
    i += 3  # 0, 3, 6, 9 (to'xtaydi)
```

**Tavsiya:**
- `!=` o'rniga `<`, `<=`, `>`, `>=` ishlatish xavfsizroq
- Chunki `!=` bir qiymatni o'tkazib yuborsa, infinite loop bo'ladi

---

#### Sabab 4: break yo'q `while True` da

```python
# ❌ NOTO'G'RI — Infinite loop
while True:
    print("Bu abadiy davom etadi")
    # break yo'q
```

**✅ TO'G'RI kod:**
```python
while True:
    javob = input("Davom ettirasizmi? (ha/yo'q): ")
    if javob.lower() == "yo'q":
        break  # Chiqish yo'li majburiy
    print("Davom etmoqda...")
```

**Qoida:**
- `while True` ishlatishingiz mumkin
- Lekin ichida **albatta** `break` bo'lishi kerak

---

### 8.3. Infinite loopning xavfli oqibatlari

1. **Dastur osmaydi (freezes)**
   - Boshqa kodlar bajarilmaydi
   - Foydalanuvchi hech narsa qila olmaydi

2. **Kompyuter resurslari tugaydi**
   - CPU 100% ga yetadi
   - Xotira to'lib ketadi

3. **Ma'lumotlar yo'qolishi**
   - Fayl ochiq qoladi
   - Saqlash amalga oshmaydi

4. **Server muammolari**
   - Web-sayt javob bermaydi
   - Boshqa foydalanuvchilar zararlanadi

---

### 8.4. Infinite loopni qanday to'xtatish?

#### Usul 1: Ctrl + C

Klaviaturada `Ctrl + C` tugmalarini bosing:
```
1
1
1
^C
KeyboardInterrupt
```

---

#### Usul 2: Dastur oynasini yopish

Terminal yoki IDLE ni yoping.

---

#### Usul 3: Task Manager (Windows)

1. `Ctrl + Shift + Esc` ni bosing
2. Python jarayonini toping
3. "End Task" tugmasini bosing

---

### 8.5. Infinite loopni tuzatish

#### Misol 1: O'zgarmaydigan o'zgaruvchi

**❌ XATO kod:**
```python
i = 1
while i <= 5:
    print(i)
    # i += 1 ni unutdik!
```

**✅ TO'G'RI kod:**
```python
i = 1
while i <= 5:
    print(i)
    i += 1  # Bu qatorni unutmaslik kerak!
```

---

#### Misol 2: Noto'g'ri operator

**❌ XATO kod:**
```python
i = 0
while i != 10:
    print(i)
    i += 2  # 0, 2, 4, 6, 8, 10... Yo'q! 0, 2, 4, 6, 8, 10, 12...
```

**✅ TO'G'RI kod:**
```python
i = 0
while i < 10:  # < operatori xavfsizroq
    print(i)
    i += 2
```

---

#### Misol 3: Mantiqiy xato

**❌ XATO kod:**
```python
x = 5
while x > 0:
    print(x)
    x += 1  # x kattalashtirmoqda!
```

**✅ TO'G'RI kod:**
```python
x = 5
while x > 0:
    print(x)
    x -= 1  # x kichiklashtirilsin
```

---

### 8.6. Infinite loopni debug qilish (xatolarni topish)

**Qadamlar:**

1. **Print yordamida tekshirish:**
```python
i = 1
while i <= 5:
    print(f"DEBUG: i = {i}")  # Qiymatni kuzatish
    print(i)
    i += 1
```

2. **Shart qiymatini tekshirish:**
```python
i = 1
while i <= 5:
    print(f"Shart: {i <= 5}")  # True/False ko'rish
    print(i)
    i += 1
```

3. **Hisoblagich qo'yish:**
```python
i = 1
hisoblagich = 0
while i < 100:
    hisoblagich += 1
    if hisoblagich > 1000:  # 1000 marta bajarilsa to'xtasin
        print("Juda ko'p iteratsiya! To'xtatish.")
        break
    # ...
```

---

## 9. ICHMA-ICH WHILE TSIKLI (NESTED WHILE)

### 9.1. Ichma-ich While tsikli nima?

**Nested while** — bu while tsiklining **ichida** yana while tsikli bo'lishi.

**Struktura:**
```python
while tashqi_shart:
    # Tashqi tsikl kodi
    
    while ichki_shart:
        # Ichki tsikl kodi
```

**Qanday ishlaydi?**
1. Tashqi tsikl bir marta bajariladi
2. Ichki tsikl **to'liq** bajariladi
3. Tashqi tsikl ikkinchi marta bajariladi
4. Ichki tsikl **yana to'liq** bajariladi
5. ...

---

### 9.2. Oddiy misol — Ko'paytirish jadvali

```python
# 1 dan 5 gacha sonlarning ko'paytirish jadvali

qator = 1  # Tashqi tsikl hisoblagichi

while qator <= 5:
    ustun = 1  # Ichki tsikl hisoblagichi
    
    while ustun <= 5:
        natija = qator * ustun
        print(f"{qator} x {ustun} = {natija:2}", end="  ")  # :2 — 2 ta joy
        ustun += 1
    
    print()  # Yangi qatorga o'tish
    qator += 1
```

**Natija:**
```
1 x 1 =  1  1 x 2 =  2  1 x 3 =  3  1 x 4 =  4  1 x 5 =  5  
2 x 1 =  2  2 x 2 =  4  2 x 3 =  6  2 x 4 =  8  2 x 5 = 10  
3 x 1 =  3  3 x 2 =  6  3 x 3 =  9  3 x 4 = 12  3 x 5 = 15  
4 x 1 =  4  4 x 2 =  8  4 x 3 = 12  4 x 4 = 16  4 x 5 = 20  
5 x 1 =  5  5 x 2 = 10  5 x 3 = 15  5 x 4 = 20  5 x 5 = 25  
```

---

### 9.3. Countdown simulyatori (2 darajali timer)

```python
# Daqiqa va soniyalardan iborat timer

daqiqa = 2  # 2 daqiqa
print("Timer: 2 daqiqa 0 soniya")
print("=" * 30)

while daqiqa >= 0:
    soniya = 59  # Har bir daqiqada 59 dan 0 gacha
    
    while soniya >= 0:
        # Vaqtni formatlash (00:00 ko'rinishida)
        print(f"{daqiqa:02d}:{soniya:02d}", end="\r")  # \r — bir joyda qolish
        
        # 1 soniya kutish (import time kerak)
        # import time
        # time.sleep(1)
        
        soniya -= 1
    
    daqiqa -= 1

print("\n⏰ Vaqt tugadi!")
```

**Tushuntirish:**

1. **`{daqiqa:02d}`** — 2 ta raqamli format
   - `1` → `01`
   - `9` → `09`

2. **`end="\r"`** — Kursorni qator boshiga qaytarish
   - Yangi qator yaratmaydi
   - Bir joyda qolib o'zgaradi

3. **`time.sleep(1)`** — 1 soniya kutish
   - Bu qatorni ishga tushirish uchun `import time` kerak

---

### 9.4. Murakkab misol — Menyu tizimi

```python
# Restaurant menyu tizimi

while True:
    print("\n" + "=" * 40)
    print("RESTAURANT MENYU TIZIMI")
    print("=" * 40)
    print("1. Taomlar")
    print("2. Ichimliklar")
    print("3. Chiqish")
    
    tanlov = input("\nTanlang (1-3): ")
    
    if tanlov == "1":
        # Taomlar menyusi
        while True:
            print("\n--- TAOMLAR ---")
            print("1. Osh")
            print("2. Lag'mon")
            print("3. Manti")
            print("4. Orqaga")
            
            taom = input("Tanlang: ")
            
            if taom == "4":
                break  # Ichki tsikldan chiqish
            elif taom in ["1", "2", "3"]:
                print(f"Taom #{taom} buyurtma qilindi!")
            else:
                print("Noto'g'ri tanlov!")
    
    elif tanlov == "2":
        # Ichimliklar menyusi
        while True:
            print("\n--- ICHIMLIKLAR ---")
            print("1. Choy")
            print("2. Kofe")
            print("3. Sharbat")
            print("4. Orqaga")
            
            ichimlik = input("Tanlang: ")
            
            if ichimlik == "4":
                break
            elif ichimlik in ["1", "2", "3"]:
                print(f"Ichimlik #{ichimlik} buyurtma qilindi!")
            else:
                print("Noto'g'ri tanlov!")
    
    elif tanlov == "3":
        print("\nXayr! Yana kuting!")
        break  # Tashqi tsikldan chiqish (dasturni tugatish)
    
    else:
        print("\nNoto'g'ri tanlov! 1-3 oralig'ida son kiriting.")
```

**Bu dastur qanday ishlaydi?**

1. **Tashqi tsikl** — Asosiy menyu (abadiy)
2. **Ichki tsikl 1** — Taomlar menyusi
3. **Ichki tsikl 2** — Ichimliklar menyusi
4. **`break`** — Ichki tsikldan tashqi tsiklga qaytish
5. **Tashqi `break`** — Dasturni to'liq tugatish

---

## 📌 10. WHILE VA FOR TAQQOSLANADI

### 10.1. Taqqoslash jadvali

| **Xususiyat** | **FOR tsikli** | **WHILE tsikli** |
|---------------|----------------|------------------|
| **Maqsad** | Ketma-ketlikni aylanib chiqish | Shart bajarilguncha takrorlash |
| **Takrorlanish** | Oldindan ma'lum | Oldindan noma'lum |
| **Sintaksis** | `for i in range(10):` | `while i < 10:` |
| **Hisoblagich** | Avtomatik boshqariladi | Qo'lda boshqarish kerak |
| **Xavfsizlik** | Xavfsizroq (infinite loop xavfi kam) | Ehtiyotlik kerak |
| **Tezlik** | Bir oz tezroq | Bir oz sekinroq |
| **Qachon ishlatiladi** | Massiv, string, range | Shartli jarayonlar, foydalanuvchi kiritishi |
| **Kod qisqaligi** | Qisqaroq | Uzunroq |
| **O'qish osonligi** | Osonroq | Murakkab |
| **Xato qilish** | Kamroq xato | Ko'proq xato (infinite loop) |

---

### 10.2. Bir xil vazifani ikkita usulda

#### **Vazifa: 1 dan 10 gacha sonlarni chiqarish**

**FOR bilan:**
```python
# FOR tsikli — oddiyroq
for i in range(1, 11):
    print(i)
```

**WHILE bilan:**
```python
# WHILE tsikli — qo'lda boshqarish
i = 1
while i <= 10:
    print(i)
    i += 1
```

**Qaysi biri yaxshi?**
- Bu vazifa uchun **FOR yaxshiroq**
- Takrorlanish soni oldindan ma'lum
- Kod qisqaroq va xavfsizroq

---

### 10.3. Qaysi vazifada FOR kerak?

✅ **For tsiklini ishlating:**

1. **Ro'yxatni kezish:**
```python
ismlar = ["Ali", "Vali", "Sami"]
for ism in ismlar:
    print(ism)
```

2. **Stringni kezish:**
```python
soz = "Python"
for harf in soz:
    print(harf)
```

3. **Aniq hajmdagi takrorlash:**
```python
# 10 marta "Hello" chiqarish
for i in range(10):
    print("Hello")
```

4. **Dictionary ni kezish:**
```python
talaba = {"ism": "Ali", "yosh": 20}
for kalit, qiymat in talaba.items():
    print(f"{kalit}: {qiymat}")
```

---

### 10.4. Qaysi vazifada WHILE kerak?

✅ **While tsiklini ishlating:**

1. **Foydalanuvchi to'g'ri qiymat kiritmaguncha:**
```python
while True:
    yosh = int(input("Yoshingiz (1-120): "))
    if 1 <= yosh <= 120:
        break
    print("Noto'g'ri yosh!")
```

2. **Fayl tugaguncha o'qish:**
```python
fayl = open("matn.txt")
while qator := fayl.readline():
    print(qator)
fayl.close()
```

3. **O'yin davom etayotganda:**
```python
oyun_davom_etadi = True
while oyun_davom_etadi:
    harakat = input("Harakat: ")
    if harakat == "chiqish":
        oyun_davom_etadi = False
```

4. **Shartga bog'liq jarayonlar:**
```python
balans = 100
while balans > 0:
    xarajat = int(input("Xarajat: "))
    balans -= xarajat
    print(f"Qolgan balans: {balans}")
```

---

### 10.5. Xavfsizlik jihatidan

**FOR xavfsizroq:**
```python
# FOR - o'zi to'xtaydi
for i in range(1000000):
    print(i)
# Bajariladi va tugaydi
```

**WHILE xavfliroq:**
```python
# WHILE - xato bo'lsa infinite loop
i = 1
while i <= 1000000:
    print(i)
    # i += 1 ni unutsak — infinite loop!
```

---

### 10.6. Qaysinida xato qilish oson?

**FOR da kam xato:**
```python
# FOR - hisoblagichni unutish mumkin emas
for i in range(10):
    print(i)
    # i += 1 kerak emas
```

**WHILE da ko'p xato:**
```python
# WHILE - unutsa infinite loop
i = 0
while i < 10:
    print(i)
    # i += 1 ni unutish oson!
```

---

### 10.7. Qachon qaysi birini tanlash?

```python
# ✅ TO'G'RI tanlov:

# Ro'yxatni kezish → FOR
for element in massiv:
    print(element)

# Foydalanuvchi boshqargan → WHILE
while True:
    javob = input("Davom ettirasizmi? ")
    if javob == "yo'q":
        break

# Range bo'yicha → FOR
for i in range(100):
    print(i)

# Noma'lum hajm → WHILE
while qator_bor():
    qator = oqush()
```

---

## 📌 11. WHILE VA FOR TAQQOSLANADI

### 11.1. Taqqoslash jadvali

| **Xususiyat** | **FOR tsikli** | **WHILE tsikli** |
|---------------|----------------|------------------|
| **Maqsad** | Ketma-ketlikni aylanib chiqish | Shart bajarilguncha takrorlash |
| **Takrorlanish** | Oldindan ma'lum | Oldindan noma'lum |
| **Sintaksis** | `for i in range(10):` | `while i < 10:` |
| **Hisoblagich** | Avtomatik boshqariladi | Qo'lda boshqarish kerak |
| **Xavfsizlik** | Xavfsizroq (infinite loop xavfi kam) | Ehtiyotlik kerak |
| **Tezlik** | Bir oz tezroq | Bir oz sekinroq |
| **Qachon ishlatiladi** | Massiv, string, range | Shartli jarayonlar, foydalanuvchi kiritishi |
| **Kod qisqaligi** | Qisqaroq | Uzunroq |
| **O'qish osonligi** | Osonroq | Murakkab |
| **Xato qilish** | Kamroq xato | Ko'proq xato (infinite loop) |

---

### 11.2. Bir xil vazifani ikkita usulda

#### **Vazifa: 1 dan 10 gacha sonlarni chiqarish**

**FOR bilan:**
```python
# FOR tsikli — oddiyroq
for i in range(1, 11):
    print(i)
```

**WHILE bilan:**
```python
# WHILE tsikli — qo'lda boshqarish
i = 1
while i <= 10:
    print(i)
    i += 1
```

**Qaysi biri yaxshi?**
- Bu vazifa uchun **FOR yaxshiroq**
- Takrorlanish soni oldindan ma'lum
- Kod qisqaroq va xavfsizroq

---

### 11.3. Qaysi vazifada FOR kerak?

✅ **For tsiklini ishlating:**

1. **Ro'yxatni kezish:**
```python
ismlar = ["Ali", "Vali", "Sami"]
for ism in ismlar:
    print(ism)
```

2. **Stringni kezish:**
```python
soz = "Python"
for harf in soz:
    print(harf)
```

3. **Aniq hajmdagi takrorlash:**
```python
# 10 marta "Hello" chiqarish
for i in range(10):
    print("Hello")
```

4. **Dictionary ni kezish:**
```python
talaba = {"ism": "Ali", "yosh": 20}
for kalit, qiymat in talaba.items():
    print(f"{kalit}: {qiymat}")
```

---

### 11.4. Qaysi vazifada WHILE kerak?

✅ **While tsiklini ishlating:**

1. **Foydalanuvchi to'g'ri qiymat kiritmaguncha:**
```python
while True:
    yosh = int(input("Yoshingiz (1-120): "))
    if 1 <= yosh <= 120:
        break
    print("Noto'g'ri yosh!")
```

2. **Fayl tugaguncha o'qish:**
```python
fayl = open("matn.txt")
while qator := fayl.readline():
    print(qator)
fayl.close()
```

3. **O'yin davom etayotganda:**
```python
oyun_davom_etadi = True
while oyun_davom_etadi:
    harakat = input("Harakat: ")
    if harakat == "chiqish":
        oyun_davom_etadi = False
```

4. **Shartga bog'liq jarayonlar:**
```python
balans = 100
while balans > 0:
    xarajat = int(input("Xarajat: "))
    balans -= xarajat
    print(f"Qolgan balans: {balans}")
```

---

### 11.5. Xavfsizlik jihatidan

**FOR xavfsizroq:**
```python
# FOR - o'zi to'xtaydi
for i in range(1000000):
    print(i)
# Bajariladi va tugaydi
```

**WHILE xavfliroq:**
```python
# WHILE - xato bo'lsa infinite loop
i = 1
while i <= 1000000:
    print(i)
    # i += 1 ni unutsak — infinite loop!
```

---

### 11.6. Qaysinida xato qilish oson?

**FOR da kam xato:**
```python
# FOR - hisoblagichni unutish mumkin emas
for i in range(10):
    print(i)
    # i += 1 kerak emas
```

**WHILE da ko'p xato:**
```python
# WHILE - unutsa infinite loop
i = 0
while i < 10:
    print(i)
    # i += 1 ni unutish oson!
```

---

### 11.7. Qachon qaysi birini tanlash?

```python
# ✅ TO'G'RI tanlov:

# Ro'yxatni kezish → FOR
for element in massiv:
    print(element)

# Foydalanuvchi boshqargan → WHILE
while True:
    javob = input("Davom ettirasizmi? ")
    if javob == "yo'q":
        break

# Range bo'yicha → FOR
for i in range(100):
    print(i)

# Noma'lum hajm → WHILE
while qator_bor():
    qator = oqush()
```

---

## 📌 12. WHILE TSIKLI BILAN KENG TARQALGAN XATOLAR

### 12.1. Xato 1: O'zgarmaydigan o'zgaruvchi (Infinite Loop)

**❌ NOTO'G'RI kod:**
```python
i = 1
while i <= 5:
    print(i)
    # i += 1 ni unutdik!
```

**Nima bo'ladi?**
- `i` doimo `1` bo'lib qoladi
- Ekranda cheksiz `1` chiqadi
- Dastur hech qachon to'xtamaydi

**✅ TO'G'RI kod:**
```python
i = 1
while i <= 5:
    print(i)
    i += 1  # Bu qatorni unutmaslik kerak!
```

**Eslatma:**
- While tsiklida **har doim** hisoblagichni o'zgartiring
- Aks holda infinite loop paydo bo'ladi

---

### 12.2. Xato 2: Shartni noto'g'ri yozish

**❌ NOTO'G'RI kod:**
```python
i = 0
while i != 10:  # Faqat 10 ga teng bo'lsa to'xtaydi
    print(i)
    i += 3  # 0, 3, 6, 9, 12... Yo'q! 0, 3, 6, 9, 12...
```

**Nima bo'ladi?**
- `i`: 0 → 3 → 6 → 9 → **12** (10 ni sakrab o'tdik)
- `12 != 10` → True (davom etadi)
- Infinite loop

**✅ TO'G'RI kod:**
```python
i = 0
while i < 10:  # < operatori xavfsizroq
    print(i)
    i += 3  # 0, 3, 6, 9 (to'xtaydi)
```

**Tavsiya:**
- `!=` o'rniga `<`, `<=`, `>`, `>=` ishlatish xavfsizroq
- Chunki `!=` bir qiymatni o'tkazib yuborsa, infinite loop bo'ladi

---

### 12.3. Xato 3: `i += 1` ni unutish

**❌ NOTO'G'RI kod:**
```python
son = 1
while son <= 100:
    if son % 2 == 0:
        print(son)
    # son += 1 ni unutdik!
```

**Natija:** Infinite loop (1 cheksiz tekshiriladi)

**✅ TO'G'RI kod:**
```python
son = 1
while son <= 100:
    if son % 2 == 0:
        print(son)
    son += 1  # Bu yerda!
```

---

### 12.4. Xato 4: continue da hisoblagichni unutish

**❌ NOTO'G'RI kod:**
```python
i = 0
while i < 10:
    if i % 2 != 0:
        continue  # Toq son — o'tkazib yuborish
    print(i)
    i += 1  # Bu qatorgacha yetib bormaydi!
```

**Nima bo'ladi?**
- `i = 0` → Juft → `print(0)` → `i = 1`
- `i = 1` → Toq → `continue` → **i += 1 bajarilmaydi!**
- `i` 1 bo'lib qoladi, infinite loop

**✅ TO'G'RI kod:**
```python
i = 0
while i < 10:
    i += 1  # AVVAL o'zgartiring
    if i % 2 != 0:
        continue
    print(i)
```

**Qoida:**
- `continue` dan oldin hisoblagichni o'zgartiring
- Yoki `continue` dan keyin yetib bormaydigan qatorlarni oldinga oling

---

### 12.5. Xato 5: String kiritilganda xato

**❌ NOTO'G'RI kod:**
```python
while True:
    son = int(input("Son kiriting: "))  # Bu yerda xato
    print(son * 2)
```

**Nima bo'ladi?**
- Foydalanuvchi "abc" deb yozsa → **ValueError**
- Dastur to'xtaydi

**✅ TO'G'RI kod (try-except bilan):**
```python
while True:
    try:
        son = int(input("Son kiriting (0 = chiqish): "))
        if son == 0:
            break
        print(f"Natija: {son * 2}")
    except ValueError:
        print("Xato! Faqat son kiriting.")
```

**Tushuntirish:**
- `try` — xato bo'lishi mumkin bo'lgan kod
- `except ValueError` — agar son bo'lmasa, bu qismni bajar
- Dastur davom etadi (to'xtamaydi)

---

### 12.6. Xato 6: `while True` ni noto'g'ri ishlatish

**❌ NOTO'G'RI kod:**
```python
while True:
    print("Bu abadiy davom etadi")
    # break yo'q
```

**✅ TO'G'RI kod:**
```python
while True:
    javob = input("Davom ettirasizmi? (ha/yo'q): ")
    if javob.lower() == "yo'q":
        break  # Chiqish yo'li majburiy
    print("Davom etmoqda...")
```

**Qoida:**
- `while True` ishlatishingiz mumkin
- Lekin ichida **albatta** `break` bo'lishi kerak

---

### 12.7. Xato 7: Shartda o'zgartirish

**❌ NOTO'G'RI kod:**
```python
i = 1
while i < 10:
    print(i)
    i = i + 1
    if i == 5:
        i = 1  # i ni qaytadan 1 ga o'zgartirdik!
```

**Nima bo'ladi?**
- i: 1 → 2 → 3 → 4 → (5 bo'lganda qaytadan 1 ga o'zgaradi)
- 1, 2, 3, 4, 1, 2, 3, 4, 1, 2, 3, 4... Infinite loop

**✅ TO'G'RI kod:**
```python
i = 1
while i < 10:
    print(i)
    i += 1
    # if ichida i ni o'zgartirmang
```

---

### 12.8. Xato 8: Float bilan tenglashtirilish

**❌ NOTO'G'RI kod:**
```python
x = 0.0
while x != 1.0:  # Float'da bu xavfli
    print(x)
    x += 0.1  # 0.1, 0.2, 0.3... 1.0 aniq bo'lmasligi mumkin
```

**Natija:** Infinite loop (x = 0.1, 0.2, 0.3, ...)

**✅ TO'G'RI kod:**
```python
x = 0.0
while x < 1.0:  # Tenglashtirishdan ko'ra kichiklik/kattаlik tekshiring
    print(f"{x:.1f}")  # Formatlash
    x += 0.1
```

**Yoki:**
```python
hisoblagich = 0
while hisoblagich < 10:
    x = hisoblagich * 0.1
    print(f"{x:.1f}")
    hisoblagich += 1
```

---

### 12.9. Umumiy maslahatlar

**1. Debug printlarini qo'ying:**
```python
i = 1
while i <= 5:
    print(f"DEBUG: i = {i}")  # Qiymatni kuzatish
    print(i)
    i += 1
```

**2. Hisoblagich chegarasini qo'ying:**
```python
i = 1
max_iteratsiya = 1000
iteratsiya = 0

while i < 100:
    iteratsiya += 1
    if iteratsiya > max_iteratsiya:
        print("Juda ko'p iteratsiya! To'xtatish.")
        break
    # ...
```

**3. While o'rniga For ishlatish mumkinmi?**
```python
# Agar range bilan qilish mumkin bo'lsa:
for i in range(1, 6):  # While i <= 5 o'rniga
    print(i)
```

---

## 13. YAKUNIY XULOSA

### 13.1. Bugun nimalar o'rgandik?

Ushbu darsda biz **Python While tsikli** haqida chuqur bilim oldik:

✅ **Nazariy bilimlar:**
1. While tsikli nima va qanday ishlashi
2. For va While orasidagi farqlar
3. While tsiklining to'liq sintaksisi
4. Shart (condition) va uning turlari
5. Indentatsiya ahamiyati
6. Infinite loop va uning xavflari

✅ **Amaliy ko'nikmalar:**
1. Oddiy tsikllarni yozish
2. Hisoblagichlar bilan ishlash
3. Input() bilan foydalanuvchi ma'lumotlarini olish
4. break va continue operatorlarini qo'llash
5. Ichma-ich (nested) tsikllarni tuzish
6. Xatolarni topish va tuzatish

✅ **Real loyihalar:**
- Parol himoya tizimi
- Oddiy kalkulyator
- Ko'paytirish jadvali
- Fibonachchi ketma-ketligi
- Va boshqalar

---

### 13.2. While tsiklining hayotiy qo'llanishi

While tsikli real hayotda quyidagi vazifalar uchun ishlatiladi:

**1. Web-dasturlash:**
```python
# Server so'rovlarini kutish
while request_bor():
    request = oqush()
    javob_berish(request)
```

**2. O'yinlar:**
```python
# O'yin davom etayotganda
while oyinchi_yashayapti and dushman_bor:
    harakat = foydalanuvchi_harakati()
    natija = hisoblash(harakat)
    ekranga_chiqarish(natija)
```

**3. Ma'lumotlar tahlili:**
```python
# Fayl oxirigacha o'qish
while qator_bor():
    qator = oqush()
    tahlil_qilish(qator)
```

**4. Avtomatlashtirish:**
```python
# Vazifa bajarilguncha kutish
while vazifa_tugallanmagan():
    holat = tekshirish()
    if xato_bor(holat):
        tuzatish()
```

**5. Foydalanuvchi interfeysi:**
```python
# Menyu tizimi
while True:
    tanlov = menyu_korsatish()
    if tanlov == "chiqish":
        break
    bajarish(tanlov)
```

---

### 13.3. Mustahkamlash uchun 5 ta savol

**Savol 1:** While va For tsiklining asosiy farqi nima?
<details>
<summary>Javob</summary>
For tsikli oldindan ma'lum hajmdagi ketma-ketlikni kezish uchun, While tsikli esa shart to'g'ri bo'lguncha takrorlash uchun ishlatiladi. While da takrorlanish soni oldindan noma'lum bo'lishi mumkin.
</details>

**Savol 2:** Infinite loop qanday paydo bo'ladi?
<details>
<summary>Javob</summary>
Infinite loop quyidagi hollarda paydo bo'ladi:
- O'zgaruvchi o'zgartirilmasa (i += 1 ni unutish)
- Shart hech qachon False bo'lmasa
- while True da break bo'lmasa
- Mantiqiy xato (masalan, i != 10 va i += 2)
</details>

**Savol 3:** break va continue orasidagi farq nima?
<details>
<summary>Javob</summary>
- break: Tsiklni to'liq to'xtatadi va tsikldan chiqadi
- continue: Joriy iteratsiyani to'xtatadi va tsikl boshiga qaytadi (keyingi iteratsiyaga o'tadi)
</details>

**Savol 4:** While tsiklida eng ko'p uchraydigan xato nima?
<details>
<summary>Javob</summary>
Eng ko'p uchraydigan xato - hisoblagichni o'zgartirmaslik (i += 1 ni unutish). Bu infinite loopga olib keladi.
</details>

**Savol 5:** Qachon While ishlatish kerak, qachon For?
<details>
<summary>Javob</summary>
- While: Shart bajarilguncha, foydalanuvchi kiritishi, noma'lum hajm
- For: Ro'yxat, string, range, oldindan ma'lum hajm
</details>

---

### 13.4. Uyga vazifa — 3 ta murakkab masala

#### **Vazifa 1: Raqamlar yig'indisi**
Foydalanuvchi kiritgan sonning barcha raqamlari yig'indisini toping.

**Misol:**
```
Kirish: 1234
Chiqish: 1 + 2 + 3 + 4 = 10
```

**Ko'rsatma:** `%` va `//` operatorlaridan foydalaning.

---

#### **Vazifa 2: Mukammal son tekshirish**
Foydalanuvchi kiritgan son mukammal son yoki yo'qligini tekshiring.
(Mukammal son - o'zidan boshqa barcha bo'luvchilari yig'indisi o'ziga teng son)

**Misol:**
```
Kirish: 6
Chiqish: 6 mukammal son (1 + 2 + 3 = 6)

Kirish: 28
Chiqish: 28 mukammal son (1 + 2 + 4 + 7 + 14 = 28)
```

---

#### **Vazifa 3: ATM simulyatori**
While tsikli bilan ATM dasturini yarating:
- Balans: 1000 so'm
- Amallar: 
  1. Balansni ko'rish
  2. Pul kiritish
  3. Pul yechish
  4. Chiqish
- Manfiy balansga yo'l qo'ymaslik
- Pin-kod (3 ta urinish)

---

### 13.5. Keyingi qadamlar

Ushbu darsni o'rgangandan keyin:

**1. Amaliyot qiling:**
- Barcha mashqlarni qayta yozing
- O'zingizning loyihalaringizni yarating
- Xatolardan qo'rqmang!

**2. Chuqurroq o'rganing:**
- List comprehension
- Generator expressions
- Iteratorlar va generatorlar
- While + else konstruksiyasi

**3. Loyihalar:**
- To-Do List dasturi
- Sodda o'yin (masalan, "Raqamni top")
- Parol generator
- Oddiy baza boshqaruvi

---

### 13.6. Yakuniy maslahat

> **"Dasturlashni o'rganishda eng muhim narsa - amaliyot. Har kuni kod yozing, xato qiling va tuzating. Faqat shu yo'l bilan real dasturchi bo'lasiz!"**

**Esda tuting:**
- ✅ While tsikli kuchli vosita
- ✅ Lekin infinite loop xavfidan ehtiyot bo'ling
- ✅ Hisoblagichni doimo o'zgartiring
- ✅ Murakkab masalalarni kichik qismlarga bo'ling

---
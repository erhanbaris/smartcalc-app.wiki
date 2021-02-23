# SmartCalc Documentation
It is new way to calculate somethings on-fly. Free to use, free to ask new features and free to share with someone else. Still it is under development but it is enough to use it on daily purpose. Supports money conversion, percentage calculation and basis time calculation but still not fully supported. For now, we support only in english language but if any want to help to translate, we can easily integrate new language.

### Money
For now, supports **USD**, **TRY**, **EUR**, **BGN** conversion. It is planned implement other currencies but can take time.


### Number
You can do normal mathematical calculation with SmartCalc

```
10 * 20        |  200
30 / 3         |   10
10 * 20 + 40   |  240
10 / 3         |    3.33333333
```

Also support percentage calculation.
```
10% of 200    |  20
10% off 200   | 180
10% on 200    | 220
120 + 10%     | 132
500 - 30%     | 350
```
Percentage calculation applied to currencies.
```
10% of 200 try    | ₺20,00
10% off 200 try   | ₺180,00
10% on 200 try    | ₺220,00
120 usd + 10%     | $132.00
500 euro - 30%    | 350,00 €
```

The system supports a little bit of complex calculation like
```
15.5 is what % of 1100   |   %14.09090909
180 is 10% of what       |   1800
```
# Gerilim Bölücü Devresi

## Nerede karşılaştım?
Elektrik Devreleri dersinde seri direnç ağlarını incelerken ve mikrodenetleyici (örneğin Arduino) girişlerine daha yüksek gerilimli sinyalleri güvenli şekilde okutmak için devre kurarken karşılaştım.

## Ne öğrendim?
Seri bağlı iki dirençten oluşan bir gerilim bölücü devresi, giriş gerilimini direnç değerleri oranında küçültür. Çıkış gerilimi (Vout), çıkış alınan direncin toplam dirence oranının giriş gerilimi (Vin) ile çarpılmasıyla bulunur. Ancak çıkışa düşük dirençli bir yük bağlanırsa yük etkisi nedeniyle gerilim oranı değişebilir.

## Örnek
Giriş gerilimi: Vin = 12 V
Dirençler: R1 = 10 kΩ, R2 = 4.7 kΩ

Formül: Vout = Vin * (R2 / (R1 + R2))
Hesap:  Vout = 12 * (4.7 / (10 + 4.7))
Vout = 12 * (4.7 / 14.7) ≈ 3.84 V

## Kaynak
[SparkFun - Voltage Dividers](https://learn.sparkfun.com/tutorials/voltage-dividers/all)

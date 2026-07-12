TEMEL PRENSIP

Cihaz SADECE calisma suresini takip eder.
Haftalik plandaki tikler = kullanicinin kendi not defteri. Cihaz onlari HIC umursamaz.
Butun odul/ceza dongusu sadece sureden hesaplanir.

KULLANICI GIRDISI


Her hafta basinda: haftalik plan (serbest not defteri, mekanik etkisi YOK)
Her hafta basinda: her gun icin ayri saat hedefi (bu mekanigin temeli)



GUNLUK KONTROL (her gece)

Soru: Bugunku saat hedefinin %60'i calisildi mi?


EVET → kopek beslendi, ihmal sayaci -1
HAYIR → kopek ac, ihmal sayaci +1


Sayac 0'in altina inmez.
Hedefi 0 saat olan gun otomatik basarili sayilir (tatil gunu).


IHMAL SAYACI → OLUM

SayacDurum0Guvenli1-2Korku basliyor3TEHLIKE + acik uyari4-5KRITIK (oluyor) — hala kurtarilabilir6OLUM

Kurtulus: iyi bir gun sayaci 1 dusurur (bir kademe geri).
Olum: sayac 6'ya ulasinca. Olurse → yeni kopek, Hafta 1'den bastan baslar.


KILITLER (ust uste seri ile acilir — haftalik ortalama YOK)


2 gun ust uste %80 → havuc oyuncagi acilir
3 gun ust uste %90 → top oynama acilir


Kilitler bir kez acildi mi KALICI — geri alinmaz, sonraki haftalarda da kullanilabilir.
Amac: kullanicinin kopekle bag kurmasi. Bu bag, Hafta 3'teki korkunun yakitidir.
Odul anlari kisa (10-20 sn) ve dokunmatik/etkilesimli olsun, pasif izlenen uzun animasyon degil.
Savunmasizlik gosteren anlar (karnini acma) en guclu bagi kurar.


HAFTA GECISI


Hafta sonunda kopek hayattaysa → bir sonraki evreye buyur + ihmal sayaci SIFIRLANIR
Buyume ani = taze baslangic. Sifirlama bu yuzden mantikli.



KOD MIMARISI — "tek hesap, uc cizim"

TEK YERDE (asla kopyalanmaz):


gunluk basari kontrolu (%60)
ihmal sayaci (+1 / -1)
kritik ve olum esikleri (4 / 6)
kilit serileri (2 gun %80, 3 gun %90)


UC AYRI YERDE (istedigin kadar farkli olabilir):


drawWeek1(sayac) — cizim + davranis
drawWeek2(sayac) — cizim + davranis
drawWeek3(sayac) — cizim + davranis


Uc cizim fonksiyonu birbirini tanimaz, ortak kod paylasmaz.
Ama hepsi AYNI sayaci okur.
Sebep: olum esigini bir gun degistirmek isteyeceksin. Tek yerde olursa tek satir degisir.
Uc yere kopyalarsan birini unutursun — ve unuttugun yer Hafta 3 olur.


HAFTA 1 (masum)


Korku ogesi YOK. Kullaniciya hic sezdirilmez.
Kopek yavru: yurumez, gozleri net degil, cogunlukla uyur
Besleme: biberonla (kullanici eliyle besler)
Battaniye = Hafta 1'e ozel. Kopek usudugunde ortulur. Hafta 2'de YOK.
Sabah gunes/bulut, aksam ay (korkusuz)
Pomodoro sirasinda yuvasinda durur, dikkat dagitmaz
Odaya tiklayinca urker ama goremedigi icin gitmez
Sayac 4+ → piksellesme, grilesme, mezar belirmeye baslar


HAFTA 2 (dis tehdit)


Kopek artik yuruyebilir, ziplayabilir, tek basina yer
Kuyruk sallar, dil cikarir, basina dokununca gozlerini kisar
Ic mekan HALA GUVENLI. Korku sadece pencerenin disinda.
Ay ihmal sayacina gore tirmanir:

0: normal ay
1-2: ay tuhaflasir, yaklasir
3: ay pencerede, kopek yuvasinda saklanir
4-5: dev ay, kopek gorunmez
6: olum



Iyi gun → ay bir kademe geri cekilir (aya kursun, patlar)
Agacta gozler belirebilir


HAFTA 3 (icerinin ihlali)


Piksel olmayan, aykiri duran ogeler odaya sizar (palyaco)
Pencerenin disi surreal
Palyaco tirmanisi: camdan bakar → odaya girer → karanlikta belli belirsiz
Onceki haftalarin odul animasyonlari BOZULMUS halde geri donebilir (cok guclu teknik)
Pikselsiz gorseller HAM birakilmaz — hafif grading/grain uygulanir ki
"bilerek kondu" densin, "asset yuklenmemis" gibi durmasin



RENK STRATEJISI

Tek bir ana palet, uc haftada kaydirilir (ayri paletler DEGIL):


Hafta 1: sicak, davetkar
Hafta 2: sogumaya/kararmaya baslar
Hafta 3: solgun, doygunlugu dusuk, yesile/mora kayar (hastalik/curume)


Ayni renkler, farkli ruh hali.
Kullanici "burasi farkli" demez, "buraya bir sey oldu" der.
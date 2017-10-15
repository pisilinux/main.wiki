source indir,
arşivi aç
bir yere xx adında bir klasor yap

xx i aç
içinde a ve b adında iki tane klasor oluştur

açtığın arşivi, a ve b ye copy/paste et

b deki CmakeList.txt yi aç

gereken satırlardaki değişiklikleri yap, kaydet: 



 set(QT_MIN_VERSION "5.7.0")   şöyle gibi gibi    set(QT_MIN_VERSION "5.6.2")


(qt 5.7... isteyen aleti, 5.6... ile çalışmaya zorluyoruz...)


şimdi xx i aç

f4 konsol aç dolphin ile


`diff -Nuar a b >qtfix.patch`


yama hazır...
gülee güle kullan :)
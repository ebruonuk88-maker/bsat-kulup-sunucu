# Bilişim Kulübü Sunucusu

Ebru Onuk — Port: 8058

## Adım 1 — Makineyi tanıma
İlk olarak makinemde neler var ona baktım. free ile belleğe, df ile diske, nproc ile çekirdek sayısına, ip ile de IP adresime baktım. Çıktıları kanitlar/1-makine.txt dosyasına kaydettim.

## Adım 2 — Kulüp klasörü
kulup diye bir grup açtım ve kendimi bu gruba ekledim. Sonra /srv/kulup klasörünü oluşturdum, sahibini kendim grubunu da kulup yaptım. İzni 775 verdim. Yani ben ve gruptakiler dosya ekleyip silebiliyor, diğerleri sadece okuyabiliyor. Nginx de diğerleri içinde olduğu için sayfayı okuyabiliyor.

## Adım 3 — Web sunucusu
Nginx'i kurdum. Ayar dosyasında portu 8058 yaptım, sayfanın klasörünü de /srv/kulup yaptım. nginx -t ile hata var mı diye kontrol ettim, sonra yeniden başlattım ve bilgisayar açılınca kendi başlayacak şekilde ayarladım.

## Adım 4 — Duyuru betiği ve cron
duyurular.txt dosyasına duyuruları yazdım. duyuru.sh betiği bu duyurulardan bir web sayfası yapıyor. Betiği cron'a ekledim, 5 dakikada bir kendi çalışıyor. Yeni bir duyuru ekleyince birkaç dakika sonra sayfada göründü.

## Adım 5 — Ağdan kontrol
ss komutuyla sunucunun 8058 portunu dinlediğini gördüm. curl ile sayfaya istek attım ve 200 OK cevabı geldi, yani sayfa çalışıyor. Tarayıcıdan localhost:8058 yazınca da sayfa açıldı.

## Adım 6 — Günlükler
journalctl ile Nginx'in ne zaman başladığını gösteren kayıtlara baktım. Sonra access.log dosyasının son satırlarına baktım. Burada sayfaya kim girmiş, ne zaman girmiş, hangi sayfayı istemiş ve cevap kodu ne olmuş hepsi yazıyor. Benim denemelerimde istekler kendi bilgisayarımdan gelmiş, kodlar da 200.

## Adım 7 — Yedek
Ev klasörümde yedek diye bir klasör açtım. tar ile /srv/kulup klasörünü sıkıştırıp yedekledim, dosyanın adında o günün tarihi var. Sonra arşivi açmadan içine baktım, index.html içinde duruyordu.

## Yapay zekâ kullanımı
Ödevi yaparken Claude'dan yardım aldım. WSL kurulurken çıkan hataları çözmek, komutların ne işe yaradığını ve çıktıların ne demek olduğunu anlamak, duyuru.sh'deki iki satırı tamamlamak ve bu README'yi yazmak için kullandım. Komutları kendim çalıştırdım, çıktılarına kendim baktım.

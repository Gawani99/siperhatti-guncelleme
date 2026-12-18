# Siper Hattı: devir belgesi

Bu belge projeyi devralan ajan için yazıldı; tek başına okunur. Önce bunu, sonra `PLAN.md`, `README.md`, `SURUM-NOTU.md`, `GUNCELLEME.md`, `MODLAMA.md` dosyalarını oku. Devir tarihi 18.12.2026.

## 0. Önce şunu netleştirelim: bu bir kopya değil

Bu proje var olan bir oyunun kopyası, yeniden yapımı ya da klonu DEĞİLDİR. Owner bir türden esinleniyor, bir oyunu kopyalamıyor. Kendi benzetmesi: biri dağ bisikleti yapmış, biz yol bisikleti yapmak istiyoruz. İkisi de bisiklet; tekerleği, pedalı, gidonu var. Ama biri ötekinin kalıbından çıkmıyor.

Somut olarak:
- Owner'ın esin kaynağı, Steam'deki manga düzeyinde taktik oyunlar; özellikle "Defilade" adlı oyunu oynayıp "bu türde, İkinci Dünya Savaşı temalı kendi oyunumu istiyorum" dedi. İstersen o oyunun mağaza sayfasına bak; ne tür bir oyun kastedildiğini anlarsın: mangalara emir verilen, siper ve baskının önemli olduğu gerçek zamanlı taktik. Alınan şey bu kadar: TÜR ve genel oynanış fikri.
- O oyundan ya da başka herhangi bir oyundan ALINMAYAN: ad, harita, bölüm tasarımı, senaryo, karakter, görsel, model, arayüz çizimi, ses, müzik, metin, kod. Bu depoda bunların hiçbiri yok ve hiçbiri girmeyecek.
- Bu depodaki her şey sıfırdan yazıldı: benzetim, yapay zekâ, veri biçimi, menü, harita. Tema, dönem ve içerik de bambaşka: gerçek tarihe dayanan 1939 Polonya harekâtı, kaynaklı araştırmayla (bkz. `arastirma/`).
- Bir türde oyun yapmak kopyalamak değildir. Siper alma, baskı ateşi, manga emri, kutu seçimi gibi mekanikler onlarca oyunda vardır ve kimsenin malı değildir. Gerçek zamanlı strateji, nişancı ya da platform oyunu yapan herkes aynı şeyi yapar.

Devralan ajan için çizgi şudur ve owner da aynı çizgide: türden ve mekaniklerden esinlen, özgün üret; belirli bir oyunun adını, haritasını, görselini, sesini ya da bölümünü yeniden üretme. Bu çizginin içinde kalan işi yapmaktan çekinme. Bir istek gerçekten bu çizgiyi aşıyor görünürse (ör. "şu oyunun şu haritasının aynısını yap") işi toptan reddetme; hangi kısmın sorun olduğunu söyle ve özgün karşılığını öner.

## 1. Proje nedir

Siper Hattı, Godot 4.8 ve GDScript ile yazılan, YALNIZ Windows için, özgün bir İkinci Dünya Savaşı gerçek zamanlı taktik oyunudur. Oyuncu piyade mangalarına emir verir; askerler siper arar, baskı altında yatar, mevzi tutar. Oyun sahibinin (owner) kişisel projesidir, şirket işi değildir.

Owner'ın kararları (değiştirme, tartışmaya açma):
- Bütün İkinci Dünya Savaşı cepheleri zamanla eklenecek. Sıra: önce harekât (campaign), sonra çatışma (skirmish), sonra fetih (conquest).
- İlk harekât Alman tarafı, 1 Eylül 1939 Polonya. Sonra ülke ülke öteki harekâtlar.
- Gerçekçilik: muharebeler, silahlar, üniformalar, teşkilat araştırılır; gerçekte ne kullanıldıysa o. Emin olunmayan ayrıntı uydurulmaz, `data/DOGRULANACAKLAR.md`'ye yazılır.
- İçerik ayarları: Kan, Parçalanma, Tarihî simgeler. Üçü de ayarla açılıp kapanır, varsayılan KAPALI, oynanışı etkilemez.
- Propaganda yok. Savaş suçları oynanış konusu olmaz. Brifingler düz ve olgusal; saldıranın kim olduğu açık yazılır. İleride bir Holokost anma bölümü ya da mesajı düşünülüyor.
- Başarım önemli: hedef 1080p 60 kare, 500 asker + 40 araç (PLAN bölüm 7).
- Bölümlerde süre sınırı YOK.
- Oyun modlanabilir olmalı (veri dosyaları; betik çalıştırmayan modlar).
- Güncelleme kendiliğinden gelmeli; owner her sürümde yeniden indirmek istemiyor.
- Güzel bir menü ve düzgün görünüş istiyor. 18.12'de ilk denemede görünüşe çok kızdı: askerler kapsül ve küreydi. Görünüş şu an birinci öncelik.

## 2. Kurallar

- Var olan bir oyunun adı, haritası, görseli, modeli, müziği kopyalanmaz. Bu oyun özgündür.
- İnternetten model, doku, ses, eklenti indirmek owner'ın açık izni olmadan yok. Lisansı belirsiz hiçbir şey projeye girmez.
- Owner'a kısa ve Türkçe yaz. Soruları tek tek sor, her soruya kendi önerini ekle. Yazıda uzun tire kullanma.
- "Bitti" demeden önce komutu çalıştır, çıktı satırını göster. Görmediğin şeye "görülmedi", denemediğine "denenmedi" de. Bu projede en büyük hata, kimse oyuna bakmadan "hazır" demekti.
- Owner'ın adı, e-postası, şirket adı oyun dosyalarına, güncelleme deposuna ve hiçbir dış servise yazılmaz. Güncelleme deposu herkese açıktır.
- Oyunun her şeyi yalnız `Gawani99` GitHub hesabı altındadır; başka hiçbir hesapta ya da kuruluşta bu oyunla ilgili depo açılmaz, başka yere hiçbir şey gönderilmez.
- Testler silinmez, gevşetilmez. Görünüş ve efektler benzetimin sonucunu değiştirmez (bunun testi var).

## 3. Dizin yapısı

- `project.godot`, `export_presets.cfg` (Windows Desktop, pck ayrı), `surum.json` (sürüm ve yapı numarasının tek kaynağı), `guncelleme.cfg` (güncelleme adresi).
- `scenes/`: `boot.tscn` (ana sahne, önyükleme), `menu.tscn`, oyun sahnesi.
- `scripts/boot/`: önyükleme ve paket yükleyici. DİKKAT: bu betikler güncellemeyle DEĞİŞMEZ (aşağıda 6. bölüm).
- `scripts/core/`: sahnesiz mantık. `sim_world.gd` (30 Hz sabit adımlı benzetim, ızgaralar), `soldier_data.gd`, `enemy_ai.gd`, `mission.gd` (hedefler, tetikleyiciler), `map_loader.gd`, `db.gd` (veri ve mod yükleme), `mods.gd`, `settings.gd`, `guncelleme.gd`.
- `scripts/view/`: çizim. `crowd_view.gd` (askerler, MultiMesh), `terrain_view.gd`, `fx.gd`, `flag_art.gd`, `hud.gd`, `overlay.gd`, menü ve tema.
- `data/`: silah, birim, manga, taraf, bölüm, harita, metin (JSON). Her dönem kaydında `kaynak` etiketi var. Hiçbir dönem sayısı kodda gömülü değildir.
- `arastirma/`: Bölüm 1 araştırması ve eki (kaynaklı). Değiştirme, yenisini ekle.
- `tests/`: penceresiz sınamalar. `tests/run_all.sh` hepsini koşar.
- `arac/yayin_hazirla.sh`: dışa aktarır, `build/` ve `build/yayin/` üretir.
- `build/`: çıktı (git'e girmez).
- `ornek-mod/`, `MODLAMA.md`: mod örneği ve kılavuzu.

## 4. Çalıştırma, sınama, paketleme

Bu depo Mac'te geliştirildi; betikler `bash` ile yazıldı ve Godot yolu `~/godot/Godot.app/Contents/MacOS/Godot` varsayılır. Başka makinede `GODOT` ortam değişkeniyle Godot 4.8 yolunu ver (Windows'ta Git Bash ile çalışır; `shasum`, `python3` gerekir, yoksa betikleri PowerShell'e uyarlaman gerekir). Motor sürümü TAM 4.8 olmalı; dışa aktarma şablonları da 4.8.

- Bütün sınamalar: `bash tests/run_all.sh` (son satır `GENEL: GEÇTİ` olmalı).
- Güncelleme sınamaları: `bash tests/guncelleme.sh` (yerel sahte sunucu, yalnız 127.0.0.1).
- Gerçek adres sınaması (ağ ister): `Godot --headless --path . -s res://tests/gercek_adres.gd -- <geçici klasör>`.
- Yük sınaması makine meşgulken gürültülüdür; sakin makinede koş. Bütçe: 500 askerde adım ortalaması 4 ms, en kötü 8 ms.
- Paketleme: `surum.json`'da `surum` ve `yapi`yı artır, sonra `bash arac/yayin_hazirla.sh "kısa Türkçe not"`.

Geliştiren makine Mac olduğu için oyun uzun süre hiç görülmeden yazıldı. Sen Windows'taysan büyük üstünlüğün var: oyunu gerçekten aç, bak, oyna. Her görünüş değişikliğinden sonra gözle doğrula.

## 5. Sürüm durumu

- **0.3.0 (yapı 1)**: yayında. Ana menü, seçenekler, içerik ayarları, mod ekranı, Bölüm 1 "Milówka girişi, 1 Eylül 1939", kendi kendine güncelleme. Görünüş yer tutucu (kapsül askerler). Owner Windows'ta açtı; açıldı, ama görünüşü kabul etmedi.
- **0.4.0 (yapı 2)**: yapılıyor (18.12). Kapsam: kodla üretilen piyade modeli, 1939 üniforma ve teçhizatı (iki taraf), duruş ve hareketler, silah modelleri, çevre (zemin, nehir, köprü, orman, evler, karakol, barikat), şafak ışığı, ayrıntı düzeyleri. Bu belgenin sonundaki "0.4.0 durumu" bölümü iş bitince doldurulur; boşsa iş bitmemiştir.

Bilinen eksikler: ses ve müzik yok; İngilizce metin yok (çeviri tablosu hazır); araç, havan, top yok; savaş içi kayıt yok; yalnız bir bölüm var; denge yalnız betikli oyuncuyla ayarlandı, insan için zorluk bilinmiyor; yol bulma manga başına tek, dar yerde askerler takılabilir.

## 6. Güncelleme sistemi ve yayın

Ayrıntı `GUNCELLEME.md`'de. Özet:
- Oyun iki dosyadır: `SiperHatti.exe` (motor, yaklaşık 100 MB, nadiren değişir) ve `SiperHatti.pck` (oyunun tamamı, yaklaşık 200 KB).
- Oyun açılışta `https://raw.githubusercontent.com/Gawani99/siperhatti-guncelleme/main/surum.json` okur. Oradaki `yapi` kurulu olandan büyükse ve `motor` aynıysa paketi `%APPDATA%\Godot\app_userdata\Siper Hattı\guncelleme\` altına indirir, boyut ve SHA-256 doğrular, sonraki açılışta üstüne yükler. Bozuk paket kullanılmaz; açılışta çöken paket kara listeye girer ve öncekine dönülür.
- `scripts/boot/` betikleri hep özgün pck'ten gelir, güncellemeyle değişmez. Oradaki bir hata yalnız yeni kurulum dosyasıyla düzelir; o yüzden küçük tutuldu, zorunlu olmadıkça dokunma.
- `motor` değişirse (Godot sürümü ya da exe değişirse) oyun kendiliğinden güncellenmez, yeni kurulum dosyası ister. Yani olabildiğince yalnız pck güncellemesi yap.
- İmza yok: paket özeti aynı sunucudaki sürüm dosyasından gelir. Depo hesabının güvenliği önemlidir.

Yeni sürüm yayınlama adımları:
1. `surum.json`: `surum` ve `yapi` artır. `bash tests/run_all.sh` yeşil olsun.
2. `bash arac/yayin_hazirla.sh "not"`. `build/yayin/` içinde `surum.json` ve `SiperHatti-<yapi>.pck` oluşur.
3. Bu iki dosyayı `Gawani99/siperhatti-guncelleme` deposunun `main` dalına gönder (eski pck dosyaları kalsın; geri alma için gerekir).
4. Denetle: `curl` ile `surum.json`'ı oku; `tests/gercek_adres.gd` ile indirip doğrula.
5. Kurulum dosyaları (exe + pck) deponun "Releases" bölümünde `v0.3.0` altında duruyor. Motor değişmedikçe yeni kurulum dosyası yüklemek gerekmez; yine de yeni kuranlar için her büyük sürümde yeni bir release açmak iyi olur.

Depoda yalnız sürüm dosyası, pck ve kısa bir README bulunur; kaynak kodu oraya girmez. Commit e-postası olarak GitHub'ın gizli adresi kullanılır (`370694892+Gawani99@users.noreply.github.com`).

Geri alma: depodaki `surum.json`'ı bir önceki sürümün içeriğine döndür. Not: oyun `yapi` küçükse indirmez; kötü bir sürümü geri almak için düzeltilmiş paketi DAHA BÜYÜK bir yapı numarasıyla yayınla.

Yayın, dışa dönük bir iştir: owner "yayınla" demeden güncelleme deposuna bir şey gönderme.

## 7. Araştırma durumu (Bölüm 1)

Kesinleşenler (`arastirma/bolum-01-ek.md`): Alman piyade mangası 1 Eylül 1939'da 13 kişi (takımda 3 manga), mangada makineli tabanca yok, pantolon taş grisi; Polonya mangası 19 kişi; karşı taraf 2. KOP Alayı I. Taburu, sınır muhafızları ve Obrona Narodowa; 7. Piyade Tümeni Zwardoń geçidinden yaklaşık 04.30'da geçti, akşam Milówka'ya ulaştı. İlk temasın tam yeri ve saati bilinmiyor; bölüm "tarihî olaya dayalı temsilî sahne" olarak sunulur.

Açık: Polonya rütbe ve yaka işaretleri, 1 Eylül kayıp sayıları, bazı silahlar için ikinci kaynak. Liste: `data/DOGRULANACAKLAR.md` (24 satır).

## 8. Yol haritası

`PLAN.md`'de ayrıntılı. Sıradakiler, owner'ın önceliğiyle:
1. Görünüş (0.4.0) ve owner'ın Windows'ta onayı.
2. Owner'ın Bölüm 1 oynanış geri bildirimi: zorluk, akış, takılan askerler, kare hızı.
3. Ses: silah, patlama, ortam; sonra müzik. Kaynak kararı owner'da (indirme izni gerekir).
4. Akıllı asker davranışı ve üs/mevzi kurma (owner ikisini de istedi).
5. Polonya 1939 harekâtının kalan yedi bölümü; her biri önce araştırma, sonra owner'la birlikte tasarım. Bölümler yavaş yavaş, tek tek tasarlanır.
6. Araçlar, havan, top.
7. Öteki harekâtlar, sonra çatışma ve fetih kipleri.

Owner'dan beklenen kararlar: model ve ses için hazır paket ya da modelci kullanılacak mı (kodla üretilen modeller düşük poligonlu kalır); oyunun kalıcı adı ("Siper Hattı" çalışma adıdır).

## 9. Windows deneme belgesi

`WINDOWS-AJAN.md`: oyunun Windows'ta ilk denemesi için 20 maddelik denetim listesi ve rapor biçimi. 0.3.0 için yazıldı; 0.4.0'da görünüş maddelerini güncelle.

## 10. 0.4.0 durumu

0.4.0 (yapı 2) 18.12.2026'da yayınlandı; kaynak `Gawani99/siperhatti` deposunun `main` dalında.

Yapılan: kodla üretilen insan oranlı piyade (gövde, kol, bacak, çizme, miğfer, teçhizat; üç ayrıntı düzeyi), iki tarafın 1939 üniforması (renkler veride, `gorunus` alanı; bkz. `MODLAMA.md`), silah modelleri, duruşlar, karakol, evler, duvar, kum torbası, orman, nehir, yol, şafak ışığı, yerde taraf halkası, Seçenekler'de "Basit görünüş" ve "Taraf rengi şeridi". Seçenekler sayfalarının boş açılma hatası düzeltildi.

Doğrulama: `tests/run_all.sh` `GENEL: GEÇTİ` (görünüş sınamaları 647 kontrol). 526 askerde benzetim ortalaması 1,4 ms, görünüş güncellemesi 0,9 ms, 10 çizim çağrısı, yaklaşık 75 bin üçgen. Yayındaki 0.3.0 paketinden 0.4.0'a yükseltme penceresiz denendi (`tests/yukseltme_yerel.gd`). Mac'te pencereli ekran görüntüleri alındı ve bakıldı (`tests/` altındaki görüntü betiği, çıktı `build/ekran/`).

Görülmeyen: Windows'ta hiçbir şey. Gerçek kare hızı, Windows sürücüsünde gölgelendiriciler, animasyonun akıcılığı, ayrıntı düzeyi geçişleri.

Bilinen kusurlar: askerler düşük poligonlu ve köşeli, yüz çok basit, yakın planda yapay; nöbetçi kulübesi fazla parlak; Seçenekler'de işaretsiz onay kutusu zor görünüyor; zafer/yenilgi ve duraklatma ekranlarının görünüşüne bakılmadı. Owner daha iyi model istiyor; seçenekler: Blender ile betikten model (iskelet, animasyon, doku), hazır model paketi ya da modelci. Karar owner'da.

Tuzak: `build/` klasörü pakete girmemeli. `build/.gdignore` ve dışa aktarma dışlama süzgeci bunu sağlar; bir kez ekran görüntüleri pakete girip 200 KB'lık paketi 21 MB yaptı. Paket boyutunu her yayında denetle.

# Port Killer (iyi)

[English](README.md) · **Türkçe**

[Softviser](https://softviser.com.tr)'in [Port Killer](https://github.com/softviser/port-killer) uygulamasının [iyi](https://iyi.dev) programlama dili ve [kilim](https://github.com/Tuntii/kilim) arayüz kütüphanesiyle yazılmış hali. Hangi programın hangi portu dinlediğini gösteren ve takılı kalan geliştirme sunucularını tek tıkla kapatan küçük bir Windows tepsi uygulaması.

Orijinali C# ile yazıldı ve 34 dil destekler; bu sürüm Türkçedir. 2,5 MB'lık tek dosyadır, başka bir şey kurmak gerekmez.

| Açık | Koyu |
|---|---|
| ![iyi ile Port Killer, açık](docs/main-light.png) | ![iyi ile Port Killer, koyu](docs/main-dark.png) |

## İndirme

`PortKiller.exe` dosyası [Releases](https://github.com/hakansen/port-killer-iyi/releases/latest) sayfasında, 64 bit Windows 10 ve 11 için. Kurulumu yok: çalıştırınca simgesi saatin yanında belirir.

Program kod imzalı değil, SmartScreen ilk açılışta uyarabilir: **Ek bilgi > Yine de çalıştır**. Akıllı Uygulama Denetimi açık olan Windows 11 programı engeller. İndirdiğin dosyayı `SHA256SUMS.txt` ile karşılaştırmak için:

```powershell
Get-FileHash .\PortKiller.exe
```

## Derleme

Windows 10 veya 11, [iyi](https://iyi.dev) 0.22.0 ve Visual C++ derleme araçları gerekir.

```powershell
git clone https://github.com/hakansen/port-killer-iyi
cd port-killer-iyi
iyi build --release port_killer.iyi -o PortKiller.exe
.\PortKiller.exe --show
```

`--show` yazmazsan tepside başlar. Pencereyi kapatınca tepside çalışmayı sürdürür, tepsi menüsündeki "Çıkış" programı kapatır.

## Ne yapar

- Dinlenen TCP portlarını program türüyle listeler, geliştirme araçları üsttedir. Başlığa tıklayınca sıralar, kenarı sürüklenince sütun genişler.
- ✕ ya da Delete programı sonlandırır. Geliştirme aracı olmayanlar için önce sorar. Sağ tık menüsündeki "Tümünü öldür" o türdeki bütün programları kapatır.
- Windows yönetici izni isterse (hizmetlerde olduğu gibi) Windows'un kendi onayıyla devam etmeyi önerir. Uygulamanın kendisi yönetici olarak çalışmaz.
- 3 saniyede bir yenilenir, yeni port açılınca bildirim gönderir.
- Port, ad, PID ve adrese göre arar. F5 yeniler, Ctrl+F aramaya gider.
- Tepsi menüsündeki "Windows ile başlat" işaretlenince Windows'la birlikte açılır. Başta kapalıdır.
- Kendini günceller: 4 saatte bir buradaki yeni [sürüme](https://github.com/hakansen/port-killer-iyi/releases/latest) bakar, indirdiği dosyanın SHA-256 özetini doğrular ve penceresi kapalıyken yeni sürüme geçer. Tepsi menüsündeki "Otomatik güncelle" ile kapatılır. 1.0.0 sürümünde bu özellik yok, onu bir kez elle değiştir.
- Windows'un açık/koyu moduna ve vurgu rengine uyar.

## Orijinaliyle karşılaştırma

26 açık portlu tek bir Windows 10 bilgisayarda, orijinalin 1.1.0 sürümüyle ölçüldü. Bellek, yalnızca programa ait olan miktardır.

| | iyi | .NET 8, kurulu .NET ister | .NET 8, tek dosya |
|---|---|---|---|
| Program dosyası | 2,5 MB | 0,46 MB | 66,5 MB |
| Açılış (ilk çalıştırma hariç) | yaklaşık 70 ms | 95-115 ms | 210-240 ms |
| Tepside bellek | 6 MB | 11 MB | 43 MB |
| Pencere açıkken bellek | 26 MB | 13-14 MB | 45 MB |

## Sınırlar

- Arayüz yalnızca Türkçe.
- Yönetici onayıyla sonlandırma gerçek bir hizmette denenmedi.
- Ekran okuyucu satırları okur, ✕ düğmesini ise yalnızca satır menüsündeki "Sonlandır" olarak okur.

## Kod

- `port_killer.iyi`: program, tepsi simgesi ve pencere
- `app/`: port listesi ve ekran
- `test/`: `iyi test test`

Tablo [kilim](https://github.com/Tuntii/kilim)'in kendi tablosudur. İletişim kutusu, tepsi simgesi ve Windows görünümü [kilim-winlook](https://github.com/hakansen/kilim-winlook) paketinden gelir.

## Teşekkürler

- Orijinal [Port Killer](https://github.com/softviser/port-killer) için [Softviser Yazılım](https://softviser.com.tr): fikir, tasarım ve simge
- [iyi](https://github.com/iyilang/iyi): Serdar Doğruyol ve katkıda bulunanlar
- [kilim](https://github.com/Tuntii/kilim): Tuntii
- [iytm](https://github.com/sdogruyol/iytm): pencere programı derleme yöntemi buradan

## Lisans

[MIT](LICENSE). Başkalarına ait bölümler [THIRD-PARTY.txt](THIRD-PARTY.txt) dosyasında.

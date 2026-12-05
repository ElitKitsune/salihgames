[README.md](https://github.com/user-attachments/files/35919617/README.md)
# SalihGames — İnteraktif Yayıncı Oyun Platformu

**SalihGames**, canlı yayıncıların Twitch ve YouTube sohbetlerindeki izleyicilerle birlikte interaktif oyunlar oynayabilmesi için geliştirilmiş, **modüler ve eklenti (plugin) tabanlı** masaüstü oyun platformudur.

İlk oyun olarak **SalihGames Büyük Derbi (At Yarışı)** ile gelir. Tüm oyun içi ekonomi **%100 sanal puan** ile çalışır; gerçek para veya kumar içermez.

---

## Öne Çıkan Özellikler

* **Tek `.exe` ile Kurulumsuz Çalıştırma**: `latest/SalihGames.exe` dosyasına çift tıklamanız yeterlidir; harici sunucu veya Node.js kurulumu gerektirmez.
* **Giriş Gerektirmeyen Tek Link Chat Bağlantısı**: Yayıncı hesabı veya OAuth şifresi bağlamadan herhangi bir Twitch veya YouTube canlı sohbet linkini yapıştırarak anında mesaj çekebilirsiniz.
* **Altın Sarısı & Kırmızı Varsayılan Tema + Tema Değiştirici**: Sol menüdeki **Temalar** sekmesinden uygulama renk paletini (Altın & Kırmızı, Siber Mavi & Mor, Zümrüt & Altın, Kraliyet Mor, Karbon Kırmızı) ve yarış pisti görünümünü tek tıkla değiştirebilirsiniz.
* **Tek Tıkla Her Şeyi Sıfırla**: Üst çubuktaki **Her Şeyi Sıfırla** butonuyla tüm izleyicileri, puanları, liderlik tablosunu, yarış geçmişini ve sohbeti temizleyip Yarış #1’den başlayabilirsiniz.
* **OBS Studio Desteği**: Canlı yarış pistini doğrudan OBS ekranınıza ekleyebilirsiniz.
* **Modüler Oyun Eklenti Mimarisi**: Çekirdek uygulamayı değiştirmeden ileride yeni oyunlar (`GamePlugin`) kolayca eklenebilir.

---

## Hızlı Başlangıç (Önerilen — Tek Dosya `.exe`)

Hiçbir kod veya program kurmadan çalıştırmak için:

1. Proje içindeki **`latest/SalihGames.exe`** dosyasını açın (isterseniz Masaüstü’ne kopyalayabilirsiniz).
2. Program açıldığında **Canlı Arena** ekranının üstündeki **Hızlı Chat Bağlantısı** kutusuna yayın veya sohbet linkinizi yapıştırın:
   * Twitch örnekleri: `https://www.twitch.tv/kanaladi`, `https://twitch.tv/popout/kanaladi/chat` veya sadece `kanaladi`
   * YouTube örnekleri: `https://www.youtube.com/watch?v=...`, `https://youtube.com/live/...` veya `https://www.youtube.com/@kanal/live`
3. **Chat’e Bağlan** butonuna basın — izleyicilerinizin sohbet komutları anında oyuna yansır.
4. Yayına çıkmadan denemek isterseniz sağdaki **Canlı Yayın Sohbeti** panelinden **Sim Botlar** anahtarını açabilir veya **10 İzleyici Bahsi Simüle Et** butonunu kullanabilirsiniz.

> **Not:** İzleyici puanları, liderlik tablosu ve ayarlar otomatik olarak `%APPDATA%\SalihGames\data\salihgames.db` konumundaki yerel SQLite veritabanında kalıcı olarak saklanır.

---

## Geliştiriciler İçin Kaynak Koddan Kurulum

Kaynak kodu düzenlemek, yeni oyun eklentisi geliştirmek veya kendi `SalihGames.exe` dosyanızı üretmek için aşağıdaki adımları izleyin:

### 1. Gereksinimler
* **Windows 10 / 11** (64-bit)
* **Node.js 20+** (önerilen: Node.js 22 veya üzeri) — [nodejs.org](https://nodejs.org)

### 2. Bağımlılıkları Yükleyin
Proje klasöründe bir terminal (PowerShell veya Komut İstemi) açın ve çalıştırın:
```powershell
npm.cmd install
```
*(PowerShell betik kısıtlaması yoksa doğrudan `npm install` da kullanabilirsiniz.)*

### 3. Geliştirme Modunda Çalıştırma (Canlı Yenileme + Electron)
```powershell
npm.cmd run dev:desktop
```
Sadece tarayıcıda geliştirmek isterseniz:
```powershell
npm.cmd run dev
```
Ardından tarayıcıda `http://127.0.0.1:5173` adresini açın.

### 4. Tüm Projeyi Derleme ve Masaüstü Uygulamasını Açma
```powershell
npm.cmd run start:desktop
```

### 5. Tek Dosyalık Taşınabilir `SalihGames.exe` Oluşturma
```powershell
npm.cmd run build:exe
```
Bu komut tüm paketleri derler, backend + frontend + gömülü SQLite motorunu paketler ve tek dosya halinde **`latest/SalihGames.exe`** çıktısını üretir.

---

## OBS Studio Yayın Katmanı (Browser Source) Ekleme

`SalihGames` açıkken OBS Studio’da:

1. **Kaynaklar** bölümünden `+` → **Tarayıcı (Browser)** ekleyin.
2. **URL** alanına aşağıdaki adresten birini yazın:
   * Koyu arka planlı yayın ekranı: `http://127.0.0.1:3847/overlay`
   * Şeffaf arka planlı yayın ekranı: `http://127.0.0.1:3847/overlay?transparent=1`
3. **Genişlik**: `1280`, **Yükseklik**: `520` olarak ayarlayın ve **Tamam**’a tıklayın.

---

## İzleyici Sohbet Komutları

Hem **Türkçe** hem **İngilizce** komutlar aynı anda desteklenir:

| Komut | Alternatifler | Açıklama |
| --- | --- | --- |
| `!bahis <1-6> <puan>` | `!bet`, `!join`, `!katil`, `!at` | Seçilen kulvardaki ata sanal puanla tahmin yapar (`hepsi` / `all` veya `yarisi` / `half` destekler). |
| `!destek <1-6>` | `!cheer`, `!tezahurat` | Canlı yarış sırasında seçilen ata tezahürat yaparak hız/moral desteği verir. |
| `!atlar` | `!horses`, `!oranlar`, `!odds` | Mevcut yarış atlarını ve sanal oranlarını gösterir. |
| `!puan` | `!points`, `!bakiye` | İzleyicinin güncel sanal puan bakiyesini ve galibiyet sayısını gösterir. |
| `!gunluk` | `!daily` | Günlük sanal puan bonusunu alır (Aboneler ekstra çarpan kazanır). |
| `!lider` | `!top`, `!siralama` | Liderlik tablosundaki ilk 3 izleyiciyi gösterir. |
| `!yardim` | `!help`, `!komutlar` | Tüm sohbet komutlarının özetini gösterir. |

---

## Proje Mimarisi

```text
salihgames/
├── latest/
│   └── SalihGames.exe      # Tek dosyalık taşınabilir Windows uygulaması
├── packages/
│   ├── shared/             # Ortak TypeScript tipleri, Socket.IO sözleşmeleri, GamePlugin arayüzleri
│   ├── game-engine/        # Modüler GameRegistry + EventBus + Büyük Derbi (At Yarışı) eklentisi
│   └── integrations/       # Birleşik ChatAdapter (Twitch IRC, YouTube Live, Link Ayrıştırıcı, Simülatör)
└── apps/
    ├── server/             # Node.js + Express + Socket.IO + SQLite (PostgreSQL’e hazır DatabaseAdapter)
    ├── web/                # React + TypeScript + Tailwind + shadcn/ui + Zustand + Framer Motion + HTML5 Canvas
    └── desktop/            # Electron masaüstü kabuğu ve tek-exe paketleme betikleri
```

### Yeni Oyun Eklentisi Ekleme
1. `packages/game-engine/src/plugins/` altında `GamePlugin<TState>` sınıfından türeyen yeni oyun sınıfınızı oluşturun.
2. `apps/server/src/services/GameOrchestrator.ts` içinde `this.registry.register(new YeniOyunPlugin())` satırıyla kaydedin.
3. Sohbet bağlantıları, sanal puan ekonomisi, abone bonusları ve liderlik tablosu yeni oyununuzla otomatik olarak çalışır.

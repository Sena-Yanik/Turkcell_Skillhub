<div align="center">

# 🌙 SkillHub

**Her ders bir yıldız. Öğrendikçe gökyüzün aydınlanır.**

Gece temalı, oyunlaştırılmış dijital beceri platformu

### 🏆 Turkcell Code Night 2025 Trabzon · 1.lik Ödülü

![Java](https://img.shields.io/badge/Java-25-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-7-3178C6?logo=typescript&logoColor=white)
![MUI](https://img.shields.io/badge/MUI-9-007FFF?logo=mui&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

<img src="docs/screenshots/gokyuzu.png" alt="SkillHub gökyüzü haritası: tamamlanan dersler parlayan yıldızlar olarak görünüyor" width="900" />

</div>

## Proje hakkında

SkillHub; yazılım, yapay zeka, siber güvenlik ve girişimcilik derslerini bir gökyüzü haritasına dönüştürür. Dersler yıldız, kategoriler takımyıldızdır. Bir dersin quiz'ini geçtiğinde yıldızı yanar, ona bağlı derslerin kilidi açılır ve XP kazanırsın.

Seviye sistemi yarışmanın kendisinden gelir: Code Night 17:00'de başlayıp 07:00'de bitti. SkillHub'daki **Gece Saati** de 17:00'de başlar ve kazandığın XP ile şafağa doğru ilerler.

> Proje, Turkcell Code Night 2025'in Trabzon etabında takım olarak geliştirildi ve birinci oldu. Bu depo, yarışma sürümünden sonra elden geçirilen **v2** sürümünü içerir.

## Hızlı başlangıç

Tek gereksinim [Docker](https://www.docker.com/products/docker-desktop/). Depoyu klonladıktan sonra proje klasöründe:

```bash
docker compose up --build
```

| Adres | İçerik |
| --- | --- |
| http://localhost:3000 | Web uygulaması |
| http://localhost:3000/api/docs | Swagger arayüzü |

Giriş ekranındaki **Demo hesabıyla keşfet** düğmesini kullanabilir ya da `demo@skillhub.dev` / `gece2025` ile giriş yapabilirsin. İlk açılışta boş veritabanına 30 kurgusal öğrenci ve geçmişleri eklenir.

## Özellikler

- **Gökyüzü haritası:** 4 takımyıldız, 17 ders ve 68 soru. Ön koşullar yıldızlar arasındaki çizgilerle gösterilir.
- **Quiz:** Geçme notu %70'tir. Sonuç ekranı doğru cevapları açıklamalarıyla gösterir.
- **Adil XP:** Quiz tekrarında yalnızca önceki en iyi skorun üzerine çıkan fark ödüllendirilir; aynı quiz'le puan kasılamaz.
- **Gece Saati:** Alacakaranlık'tan Şafak'a 8 seviye.
- **Rozetler ve seriler:** İkisi gizli 12 rozet ve günlük öğrenme serisi.
- **Şehir Işıkları:** 81 ilin yer aldığı Türkiye haritası. Şehirler, öğrencilerinin topladığı XP'ye göre parlar.
- **Gece Rehberi:** İlerlemene bakarak en fazla 3 kişisel öneri sunar.
- **Arayüz:** Koyu ve açık tema, mobil uyumlu düzen, klavyeyle çözülebilen quiz.

## Ekran görüntüleri

| Dersler | Quiz |
| :---: | :---: |
| ![Dersler sayfası](docs/screenshots/dersler.png) | ![Quiz ekranı](docs/screenshots/quiz.png) |
| **Şehir Işıkları** | **Gece Rehberi** |
| ![Şehir Işıkları haritası](docs/screenshots/sehir-isiklari.png) | ![Gece Rehberi önerileri](docs/screenshots/rehber.png) |
| **Rozetler** | **Profil** |
| ![Rozet koleksiyonu](docs/screenshots/rozetler.png) | ![Profil ve XP grafiği](docs/screenshots/profil.png) |

<details>
<summary>Giriş ekranı</summary>

![Giriş ekranı](docs/screenshots/login.png)

</details>

## Gece Rehberi nasıl çalışır?

Rehber, Claude ile çalışır ama ona bağımlı değildir:

1. `ANTHROPIC_API_KEY` tanımlıysa öneriler Claude'dan yapılandırılmış çıktı olarak alınır. Modele yalnızca öğrencinin ilk adı ve ilerleme verisi gider.
2. Sunucu her öneriyi doğrular. Var olmayan veya öğrenciye kilitli bir dersi gösteren öneri elenir.
3. Anahtar yoksa ya da istek başarısız olursa kural tabanlı motor devreye girer.

Yanıtlar 10 dakika önbellekte tutulur, yeni bir quiz çözülünce yenilenir. Elle yenileme saatte 6 kezle sınırlıdır.

## Mimari

```mermaid
flowchart LR
    B[Tarayıcı] -->|:3000| W["web<br/>nginx + React"]
    W -->|/api| A["api<br/>Spring Boot"]
    A --> D[("db<br/>PostgreSQL")]
    A -.->|isteğe bağlı| C[Claude API]
```

Backend, özelliklere göre ayrılmış modüllerden oluşur: `identity`, `catalog`, `quiz`, `progress`, `leaderboard`, `guide` ve `geo`. Modüllerde iş kuralları (`domain`), kullanım senaryoları (`application`), veri erişimi (`infrastructure`) ve HTTP katmanı (`web`) birbirinden ayrı tutulur.

Öne çıkan kararlar:

- **XP bir defterdir.** `xp_events` tablosuna yalnızca kayıt eklenir; toplamlar ve sıralamalar bu kayıtlardan hesaplanır.
- **Her rozet ayrı bir kuraldır.** Strategy deseni sayesinde yeni rozet eklemek mevcut kuralları değiştirmez.
- **Quiz sunucuda değerlendirilir.** Doğru cevaplar, quiz gönderilmeden istemciye ulaşmaz.
- **Çift gönderim iki kez ödüllendirilmez.** Bir öğrencinin denemeleri veritabanı kilidiyle sırayla işlenir.
- **Şema ve içerik Flyway ile yönetilir.** Dersler ve sorular da migration dosyalarındadır.

### Teknolojiler

| Katman | Kullanılanlar |
| --- | --- |
| Backend | Java 25 (virtual threads), Spring Boot 4.1, Spring Security (JWT), JdbcClient, Flyway, springdoc |
| Frontend | React 19, TypeScript, Vite, MUI 9, TanStack Query, React Router, Motion |
| Veritabanı | PostgreSQL 17 |
| Yapay zeka | Anthropic Java SDK |
| Altyapı | Docker Compose, nginx |

### Klasör yapısı

```text
├── backend/
│   └── src/main/
│       ├── java/com/skillhub/       # özellik modülleri, shared, demo
│       └── resources/db/migration/  # şema, iller, rozetler, dersler
├── frontend/
│   └── src/
│       ├── app/                     # yönlendirme ve tema
│       ├── features/                # özellik bazlı sayfalar
│       ├── shared/                  # ortak bileşenler, API istemcisi, oturum
│       └── demo/                    # backend'siz demo modu
├── docs/screenshots/
└── docker-compose.yml
```

## API

Tüm uçlar `/api/v1` altındadır. Kayıt, giriş ve şehir listesi dışındakiler `Authorization: Bearer <token>` başlığı ister.

| Metot | Uç | Açıklama |
| --- | --- | --- |
| `POST` | `/auth/register`, `/auth/login` | Kayıt ve giriş |
| `GET` | `/cities` | İl listesi |
| `GET` | `/sky` | Gökyüzü haritası |
| `GET` | `/lessons`, `/lessons/{slug}` | Ders listesi ve ayrıntısı |
| `GET` | `/lessons/{slug}/quiz` | Quiz soruları |
| `POST` | `/lessons/{slug}/attempts` | Quiz cevaplarını gönderme |
| `GET`, `PATCH` | `/me` | Profil |
| `GET` | `/me/xp-history`, `/me/attempts` | XP ve deneme geçmişi |
| `GET` | `/badges` | Rozet koleksiyonu |
| `GET` | `/leaderboard`, `/leaderboard/cities` | Öğrenci ve şehir sıralaması |
| `GET` | `/guide` | Kişisel öneriler |
| `POST` | `/guide/refresh` | Önerileri yenileme |

## Yapılandırma

Yerelde hiçbir ayar zorunlu değildir. Değiştirmek için `.env.example` dosyasını `.env` adıyla kopyala.

| Değişken | Varsayılan | Açıklama |
| --- | --- | --- |
| `DB_PASSWORD` | `skillhub` | PostgreSQL parolası |
| `JWT_SECRET` | yerel değer | Token imzalama anahtarı, en az 32 karakter |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5173,http://127.0.0.1:5173` | API'yi doğrudan çağırabilecek adresler |
| `DEMO_DATA_ENABLED` | `true` | Boş veritabanına demo verisi ekler |
| `ANTHROPIC_API_KEY` | boş | Claude destekli rehberi açar |
| `GUIDE_MODEL` | `claude-opus-5-5` | Rehberin kullandığı model |

> [!IMPORTANT]
> Yayına almadan önce `JWT_SECRET` ve `DB_PASSWORD` değerlerini değiştir, `DEMO_DATA_ENABLED` değerini `false` yap.

## Geliştirme

**Yalnızca frontend.** Varsayılan demo modunda backend gerekmez; veriler tarayıcıda tutulur.

```bash
cd frontend
npm ci
npm run dev    # http://localhost:5173
```

**Frontend + gerçek API.** Önce proje klasöründe veritabanını ve API'yi başlat:

```bash
docker compose up -d --build db api
```

Ardından `frontend/.env.local` dosyasına `VITE_DATA_MODE=api` yaz ve `npm run dev` komutunu çalıştır.

**Tip denetimi ve derleme:** `frontend` klasöründe `npm run build`.

**Vercel:** `frontend` klasörü, içindeki `vercel.json` ile demo modunda tek başına yayınlanabilir.

---

<div align="center">

🌃 Trabzon'da bir gecede doğdu.

</div>

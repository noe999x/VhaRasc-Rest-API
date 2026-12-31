
## 📌 Introduce
<div align="center">
  <img src="public/favicon.png" alt="vharasc">
  
![Python](https://img.shields.io/badge/Python-3.9%2B-blue?style=for-the-badge&logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-0.121.2-009688?style=for-the-badge&logo=fastapi)
![Vercel](https://img.shields.io/badge/Vercel-Deploy-black?style=for-the-badge&logo=vercel)
![Redis](https://img.shields.io/badge/Redis-Caching-red?style=for-the-badge&logo=redis)

**Rest-API**

Project ini adalah **Rest-like API / Wrapper API** yang melakukan scraping data dari berbagai situs sumber platform populer di Indonesia secara *real-time*. Dibangun dengan **FastAPI**, API ini cepat, *asynchronous*.

[![Live Demo](https://img.shields.io/badge/🚀%20Live%20Demo-Click%20Here-success?style=for-the-badge)](https://www.vharasc.my.id/)
[![Documentation](https://img.shields.io/badge/📘%20Documentation-API%20Docs-blue?style=for-the-badge)](https://api.vharasc.my.id/docs)

---

</div>

## 🌐 Supported Platforms

| Platform | Status | Route | Endpoint | Info |
| :--- | :---: | :--- | :--- | :--- |
| Oploverz | 🟢 | /oploverz | 24 | Anime |
| Samehadaku | 🟢 | /samehadaku | 16 | Anime |
| Kusonime | 🟢 | /kusonime | 11 | Anime |
| Anoboy | 🟢 | /anoboy | 27 | Anime |
| LayarAnime | 🔴 | - | - | - |
| NimeGami | 🟢 | /nimegami | 12 | Anime |
| Nekopoi | 🔴 | - | - | - |
| Komiku | 🔴 | /komiku | 11 | Manga, Manhua, Manhwa |
| Doujindesu | 🔴 | /doujindesu | 11 | Manga, Manhwa, Manhua, Eroge |
| Dojing | 🟢 | /adultcomic_v1 | 8 | Comic, Eroge, Manga |
| KomikDewasa | 🟢 | /adultcomic_v2 | 9 | Baca Kitab Suci |
| PixHentai | 🟢 | /adultcomic_v3 | 7 | Baca Kitab Suci |
| AnimeKompi | 🟢 | /animekompi | 28 | Anime |
| AniChin | 🔴 | /anichin | 26 | Donghua |
| MangaKita | 🔴 | /mangakita | 12 | Comic |
| CrotPedia | 🔴 | - | - | - |
| KomikIndo | 🟢 | /komikindo | 20 | Comic |
| ShiroDoujin | 🟢 | /shirodoujin | 18 | Manhwa, Manga, Doujinshi |
| KomikKita | 🟢 | /komikkita | 18 | Manhwa, Manga, Manhua |
| AnimeBagus | 🔴 | - | - | - |
| DonghuaFilm | 🔴 | /donghuafilm | 25 | Donghua |
| MiHentai | 🟢 | /mihentai | 13 | Baca Kitab Suci |
| Natsu | 🔴 | /natsu | 28 | Comic |
| Sasangeyou | 🟢 | /sasangeyou | 29 | Baca Kitab Suci |
| Mangaball | 🔴 | /mangaball | 28 | Comic |
| Donghive | 🟢 | /donghive | 12 | Donghua |

---

## 🔥 Features

*   **🛡️ Anti-Bot Bypass:** Menggunakan `Cloudscraper`, `httpx[2]` & `Curl_cffi` untuk menembus proteksi Cloudflare.
*   **🔑 Smart Tiered Rate Limiting:** Sistem manajemen kuota request berbasis API Key (Guest, Free, Admin, Dev, Owner).
*   **🚀 Fast Response:** Dibangun di atas FastAPI + Uvicorn.
*   **💾 Redis Caching:** Integrasi opsional dengan Redis untuk performa maksimal.
*   **📝 IP Logging & Stats:** Middleware canggih untuk mencatat trafik, mendeteksi abuse, dan memblokir IP nakal.
*   **📖 Auto Documentation:** Swagger UI (`/docs`) dan ReDoc interaktif.

---

## 🔑 API Key System

Opsional...

1.  **Guest (Tanpa Key):** Limit 30 request/menit. Cocok untuk testing.
2.  **Free Tier:** Limit 100 request/menit + 5000 request/bulan.
3.  **Admin/Dev/Owner:** Unlimited Power!

---

## 🤖 Usage

baseurl = `https://api.vharasc.dev`
```
curl {baseurl}/api/v1/{platform}/{endpoint}/{slug}
```

---

## ⚠️ Disclaimer

Project ini dibuat untuk **tujuan edukasi** dan pembelajaran tentang web scraping & API development.
*   Disini, setiap API tersedia secara <span class="highlight">gratis</span> untuk digunakan tanpa embel-embel <span class="highlight">apikey</span>, <span class="highlight">premium</span>, <span class="highlight">membership</span>, dan istilah lainnya, kamu nggak perlu spend money <span class="highlight">sepeser pun</span>. Namun, ada pula yang perlu kamu diketahui bahwa, semua API yang tersedia bersifat <span class="highlight">unofficial</span> dalam kata lain, ini adalah Rest-like API atau API Wrapper
*   Sehingga, suatu waktu API bisa mati kapapun jika <span class="highlight">struktur HTML</span> sumber berubah. Kami tidak selalu memantau perkembangan situs sumber yang ada, untuk itu, kami perlu kontribusi dari kamu jika menemukan <span class="highlight">bug</span> atau <span class="highlight">error</span> pada <span class="highlight">API</span> atau <span class="highlight">endpoint</span> yang tersedia.</p>
*   Kemudian, kami tidak menyarankan kamu mempergunakan layanan kami untuk tujuan <span class="highlight">KOMERSIL</span>, gunakan layanan kami hanya sebatas <span class="highlight">HOBI</span> ataupun <span class="highlight">PEMBELAJARAN</span> semata, kami tidak akan <span class="highlight">BERTANGGUNG JAWAB</span> atas apa yang akan terjadi dimasa mendatang jika kamu bersiteguh <span class="highlight">abai</span> dengan saran dari kami

---

## 📄 Changelog

```json
changelogs = [
    {
        "date": "2026-12-31",
        "changes": [
            "Fix: gambar chapter KomikIndo (/read) kembali tampil — host CDN bergilir (kode /cdn/v5-v9) membalas 403 untuk header Origin komikindo.to yang terbawa dari sesi parser, sehingga proxy melaporkan 404 untuk semua halaman chapter; proxy gambar kini mengirim Referer + Origin domain pembaca s1.komikindo.ceo secara eksplisit",
            "Fix: detail ShiroDoujin tidak lagi kosong — tema halaman detail situsnya didesain ulang (markup .series-titlex/.series-flexright hilang), selector parse_detail ditulis ulang ke struktur baru (hero .series-title/.series-subline, cover .series-cover-card, genre .series-tags, info dt/dd, daftar chapter #series-chapter-list); bentuk respons tidak berubah",
            "Update: enam platform 18+ dihidupkan kembali setelah audit sumber — Mihentai, Sasangeyou, ShiroDoujin, dan AdultComic V1/V2/V3 terbukti masih aktif (list/detail/read jalan dan terjangkau dari server ini), jadi handler 410-nya dibalik ke parser call asli dari sebelum deprecasi 1 Desember, proxy gambarnya sekalian diberi Cache-Control 7 hari seperti platform komik lain, dan explorer adult tidak lagi menandai keenamnya deprecated; Doujindesu tetap 410 karena domainnya sudah parked/dijual dan penerusnya belum terverifikasi",
            "Fix: Sasangeyou /list-genre, /list-anime, dan /list-character tidak lagi kosong — halaman indeks genre pindah dari /genres/ ke /genre/, sedangkan indeks anime/character dihapus di situsnya sehingga daftarnya kini dibaca dari WP REST (taksonomi manga_parody 169 judul dan manga_character 746 nama, lengkap dengan count); arsip /anime/{slug} sekalian diarahkan ke /manga_parody/{slug}/ karena template arsip /tag/ lama kini tampil kosong"
        ]
    },
    {
        "date": "2026-11-28",
        "changes": [
            "New: Platform Donghive (Donghua) — 13 endpoints: home, detail, watch, list-genre, genre, search, latest, schedule, recommendation, top-weekly/monthly/alltime",
            "Add: Donghua category back on homepage — Donghive card with Donghua badge & filter",
            "Add: Donghive in API Anime Preview explorer (config, browse groups, Donghua badge)"
        ]
    },
    {
        "date": "2026-11-24",
        "changes": [
            "Update: API Revival — all platforms re-audited & fixed after 9 months inactive",
            "Update: All 129 anime endpoints re-verified live (Oploverz, Anoboy, Samehadaku, Kusonime, NimeGami, AnimeKompi)",
            "Fix: Oploverz, Anoboy, Samehadaku parsers updated for site changes",
            "Update: NimeGami parser rewritten (site rebuilt as Next.js app); [/schedule, /bd] deprecated — endpoints return 410",
            "Update: AnimeKompi parser rewritten against the site's JSON API (Vue SPA)",
            "Fix: KomikKita [/detail] crash (unsupported CSS selector)",
            "Fix: Komiku [/home, /genre-list] updated for homepage structure changes (212 genres)",
            "Update: Komiku deprecated — source unreachable from hosting network, endpoints return 410",
            "Fix: KomikIndo re-verified — no changes needed",
            "Update: MangaBall parser rewritten (site moved to mangaball.com, API changed); [/person-search, /person/{id}, /keyword/{id}] deprecated — endpoints return 410",
            "Update: MangaBall deprecated — source unreachable from hosting network, endpoints return 410",
            "Remove: DonghuaFilm (site moved behind member login, no public API)",
            "Remove: AniChin (source unreachable from hosting network)",
            "Remove: MangaKita, Natsu (sites unavailable / blocked)",
            "Update: All adult platforms deprecated — Doujindesu, Mihentai, ShiroDoujin, AdultComic V1/V2/V3, Sasangeyou discontinued 1 Dec 2026, endpoints return 410",
            "Add: Deprecated-endpoint UI — explorers mark deprecated endpoints & show a notice instead of fetching",
            "Update: UI rebrand — black & crimson dark theme",
            "Remove: API v2 & vharanime streaming (project stays v1-only, API provider only)"
        ]
    },
    {
        "date": "2026-03-01",
        "changes": [
            "Adjust: Anoboy [/az-list + /az-list/advance] → [/list-az] (unified, show param optional)",
            "Adjust: Anoboy [/anime-list + /anime-list/advance] → [/filters] (unified advanced search)",
            "Adjust: Anoboy [/season-list] → [/list-season]",
            "Adjust: Anoboy [/studio-list] → [/list-studio]",
            "Adjust: Kusonime [/list-anime-batch-sub-indo] → [/subindo]",
            "Adjust: Kusonime [/anime-list-bd] → [/bd]",
            "Adjust: Kusonime [/daftar-live-action] → [/live-action]",
            "Adjust: Kusonime [/anime-movie-list] → [/movie]",
            "Adjust: Nimegami [/type/list] → [/list-type]",
            "Adjust: Nimegami [/season-list] → [/list-season]",
            "Adjust: Nimegami [/genre-list] → [/list-genre]",
            "New: Nimegami [/movie] Anime movie list (URL: nimegami.id/type/movie/)",
            "New: AnimeKompi [/ongoing, /upcoming, /hiatus] Publication status shortcut endpoints",
            "Adjust: AnimeKompi [/az-list/{query}] → [/list-az/{query}]",
            "Adjust: Doujindesu [/az-list] → [/list-az]",
            "Adjust: AdultComic V2 [/az-list/{letter}] → [/list-az/{letter}]",
            "Adjust: ShiroDoujin [/all-list] → [/list-all]",
            "Adjust: ShiroDoujin [/genre-list] → [/list-genre]",
            "Adjust: MiHentai [/az-list] → [/list-az]",
            "Adjust: Sasangeyou [/az-list] → [/list-az]",
            "Adjust: DonghuaFilm [/az-list] → [/list-az]",
            "Adjust: AniChin [/az-list] → [/list-az]"
        ]
    },
    {
        "date": "2026-02-28",
        "changes": [
            "New: Mangaball [/filters] Full advanced search endpoint (sort, page, limit, tags include/exclude, demographic, person, language, status, translated language)",
            "New: Mangaball [/person-search] Search persons/authors by name (id_person, name)",
            "New: Mangaball [/comics, /manhwa, /manhua, /manga] Language shortcut endpoints (en/kr/zh/jp)",
            "New: Mangaball [/ongoing, /completed, /on-hold, /cancelled, /hiatus] Publication status shortcut endpoints",
            "Add: Mangaball [/search, /latest, /added, /new-chap, /popular, /foryou, /recent, /recommendation] limit & page params",
            "Add: Mangaball Pagination metadata passthrough (total, current_page, last_page, from, to)",
            "Fix: Mangaball Image Proxy — preserve CDN hostname in proxy path for exact URL reconstruction",
            "Fix: Mangaball [/read] — all chapter images now proxied via image proxy endpoint"
        ]
    },
    {
        "date": "2026-02-27",
        "changes": [
            "New: Platform Mangaball [Complete Endpoint]",
            "Add: Mangaball Image Proxy (CDN)",
            "Fix: /tags-detail stats values (stats.title key)",
            "Fix: /detail/:slug genres field (id_chapter → id_tags)",
            "Fix: /detail/:slug chapters field normalization (lowercase keys, remove code/message)"
        ]
    },
    {
        "date": "2026-02-26",
        "changes": [
            "New: Platform Mihentai [Complete Endpoint]",
            "New: Platform Natsu [Complete Endpoint]",
            "New: Platform Sasangeyou [Complete Endpoint]",
            "Add: Reverse Proxy Image for Mihentai, Natsu, Sasangeyou"
        ]
    },
    {
        "date": "2026-02-22",
        "changes": [
            "Update: Anoboy",
            "Add: New Endpoint [/update, /latest, /popular, /rating, /ongoing, /completed, /upcoming, /movie, /recommendation, /season-list, /studio-list, /top-weekly, /top-monthly, /top-alltime, /director/{director}, /studio/{studio}, /producer/{producer}, /cast/{cast}, /season/{season}]"
        ]
    },
    {
        "date": "2026-02-19",
        "changes": [
            "Update: Oploverz",
            "Add: New Endpoint [/popular-today, /recommendation, /latest, /ongoing, /completed, /upcoming, /popular, /rating, /movie, /list-genre, /list-studio, /list-season, /genre/{genre}, /studio/{studio}, /season/{season}, /cast/{cast}, /director/{director}]",
            "Remove: [/home]"
        ]
    },
    {
        "date": "2026-02-18",
        "changes": [
            "Remove: AnimeBagus, CrotPedia, LayarAnime",
            "Update: UI/UX Enchanted!"
        ]
    },
    {
        "date": "2026-02-13",
        "changes": [
            "New: Platform DonghuaFilm [Complete Endpoint]",
            "Adjust: Global Proxy Rotate",
            "Add: Anichin [/latest, /popular, /rating, /movie] endpoints",
            "Update: Platforms Data for AniChin"
        ]
    },
    {
        "date": "2026-02-12",
        "changes": [
            "New: Platform KomikKita [Complete Endpoint]",
            "Add: KomikKita Image Proxy (BunnyCDN & WP)",
            "Fix: Global Image Proxy consistency",
            "Update: Platform Komiku [5 New Endpoints]",
            "Add: Komiku Random, Latest, New, Popular, and Genre Detail",
            "Fix: Komiku [/read]",
            "Fix: Komiku Parser item mapping (Title, Thumb, Info, Chapters, Type, Genre, Synopsis)",
            "New: Platform AnimeBagus [Complete Endpoint]",
            "Add: AnimeBagus Parallel Episode Fragment Fetching",
            "Add: AnimeBagus Path-based slug for Watch endpoint consistency",
            "Add: Samehadaku [/schedule]",
            "Fix: AnimeBagus [/watch]"
        ]
    },
    {
        "date": "2026-02-11",
        "changes": [
            "New: Platform ShiroDoujin [Complete Endpoint]",
            "New: Platform Samehadaku [Complete Endpoint] Robust Version!"
        ]
    },
    {
        "date": "2026-02-10",
        "changes": [
            "New: Platform KomikIndo [Complete Endpoint]",
            "Adjust: KomikIndo Parser Logic",
            "Fix: Komikindo [/project]",
            "Add: KomikIndo External Image Proxy",
            "Add: Margin News Letter"
        ]
    },
    {
        "date": "2026-02-09",
        "changes": [
            "New: Platform MangaKita [Complete Endpoint]",
            "New: Platform CrotPedia [Complete Endpoint]",
            "Fix: CrotPedia Parse Error",
            "Adjust: CrotPedia Parsing Method"
        ]
    },
    {
        "date": "2026-02-08",
        "changes": [
            "New: Platform AniChin [Complete Endpoint]"
        ]
    },
    {
        "date": "2026-02-07",
        "changes": [
            "New: Platform AnimeKompi [Complete Endpoint]",
            "New: Platform AdultComic V3 [Complete Endpoint]",
            "Adjust: Views layout for better mobile responsiveness",
            "Fix: Nekopoi search parsing error on page 2",
            "Add: Rate Limit headers (X-RateLimit-Limit, X-RateLimit-Remaining)"
        ]
    },
    {
        "date": "2026-02-06", 
        "changes": [
            "Fix: Anoboy search pagination loop",
            "Add: Endpoint /detail on Oploverz",
            "Adjust: Cloudscraper timeout increased to 15s",
            "Remove: Legacy Komiku parser logic"
        ]
    },
    {
        "date": "2026-02-05", 
        "changes": [
            "New: AdultComic V2 [Complete Endpoint]",
            "Fix: Anoboy search pagination loop",
            "Add: Endpoint /detail on Oploverz",
            "Adjust: Proxy Rotate Handlers",
            "Remove: Legacy Komiku parser logic",
            "Optimize: AdultComic V2 [Complete Endpoint]"
        ]
    },
    {
        "date": "2026-02-04", 
        "changes": [
            "Adjust: Proxy Rotate Handlers",
            "New: AdultComic V2 [adultcomic_v2/home]"
        ]
    },
    {
        "date": "2026-02-01", 
        "changes": [
            "Fix: Reverse Proxy Image > Oploverz & Komiku",
            "New: AdultComic V1 [Complete Endpoint]"
        ]
    },
]
```

---
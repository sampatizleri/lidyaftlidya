# Lidya Arşivi

Site: https://lidyaftlidya.netlify.app

## Fotoğraf ekleme

1. Aşağıdaki listeden kartın dosya adını bul. Fotoğrafına bu adı ver. Örneğin "Intro" kartının fotoğrafı `s5.jpg` olmalı.
2. Bu sayfada [photos](https://github.com/sampatizleri/lidyaftlidya/tree/main/photos) klasörünü aç.
3. Sağ üstte **Add file**, ardından **Upload files** seçeneğine tıkla.
4. Fotoğrafları sayfaya sürükle. Birden fazla fotoğrafı aynı anda ekleyebilirsin.
5. En alttaki yeşil **Commit changes** düğmesine bas. Fotoğraflar birkaç dakika içinde sitede görünür.

**Bilmen gerekenler**

- JPG, PNG ve WebP dosyaları çalışır. iPhone'un HEIC dosyalarını önce JPG'ye çevirmen gerekir.
- Fotoğraf çok büyükse site yavaş açılır. Dosyaların 1 MB'ın altında kalması iyi olur.
- Bir fotoğrafı değiştirmek için yenisini aynı adla yükle. Yeni dosyanın uzantısı farklıysa eskisini sil.
- Ayda en fazla 10 değişiklik yapabilirsin, çünkü ücretsiz hesap kullanıyoruz. Her **Commit changes** bir değişiklik sayılır. Bu yüzden fotoğrafları toplu yükleyip tek seferde kaydet. Supabase üzerinden not onaylamak bu sınıra dahil değildir.

## Yeni şarkı, konser veya bilgi ekleme

1. [index.html](https://github.com/sampatizleri/lidyaftlidya/edit/main/index.html) dosyasını düzenleme modunda aç. (Dosyayı açıp sağ üstteki kalem simgesine de basabilirsin.)
2. Kodun içine bir kez tıkla, **Cmd + F** (Windows'ta **Ctrl + F**) ile ara: şarkı için `yeni şarkı buraya`, konser için `yeni konser buraya`, diğer bilgiler için `yeni bilgi buraya`.
3. Aşağıdaki satırlardan uygun olanı kopyala ve bulduğun satırın **hemen üstüne** yapıştır.
4. Yalnızca tırnak içindeki bilgileri değiştir. Tırnakları, virgülleri ve süslü parantezleri silme.
5. Sağ üstteki yeşil **Commit changes...** düğmesine bas, açılan pencerede bir daha **Commit changes** de.

**Şarkı**

```
            { id: 's24', year: '2027', hasClip: true, date: '15 Ocak 2027', title: 'Şarkı Adı', type: 'Tekli' },
```

Klibi yoksa `true` yerine `false` yaz.

**Konser**

```
            { id: 'c24', year: '2027', abroad: false, date: '20 Şubat 2027', title: 'Konser Adı', venue: 'Mekân, Şehir' },
```

Yurt dışındaysa `false` yerine `true` yaz.

**Ekstra (ödül, program, röportaj, film)**

```
            { id: 'e_yeni1', sort: '2027-01-15', date: '15 Ocak 2027', type: 'Etkinlik', title: 'Başlık', venue: 'Kısa açıklama', url: 'https://...' },
```

`type` şunlardan biri olmalı: `Etkinlik`, `Konuk Kanal`, `Konuk Konser`, `Film`, `İşbirliği`. Bağlantı yoksa `, url: 'https://...'` bölümünü sil.

**Dikkat et**

- Her kaydın `id` değeri farklı olmalı. Sıradaki şarkı `s24`, ondan sonraki `s25` olur. Konserler de `c24`, `c25` diye devam eder.
- Fotoğrafın adı `id` ile aynı olmalı. `s24` şarkısının fotoğrafı `s24.jpg` olur.
- Başlıkta kesme işareti varsa düz olanı (') değil, kıvrık olanı (’) kullan. Düz olanı bütün listeyi bozar.
- Var olan bir bilgiyi düzeltmek için aynı dosyada adını ara ve tırnak içindeki yazıyı değiştir.

## Ziyaretçi defteri

Yeni notlar onaylanana kadar sitede görünmez.

1. [Supabase'de guestbook tablosunu](https://supabase.com/dashboard/project/bdbchgqunybaguefadza/editor) aç. Sol menüde **Table Editor**, ardından **guestbook** yazıyor.
2. **approved** sütununda `FALSE` yazan satırı bul.
3. Notu yayınlamak için o hücreye çift tıkla ve **TRUE** seç. Not hemen sitede görünür.
4. Notu silmek için satırın başındaki kutuyu işaretle ve **Delete** düğmesine bas. Silinen not geri gelmez.

## Konserler

| Dosya adı | Kart | Tarih | Fotoğraf (1 Ocak 2027) |
|---|---|---|---|
| `c1.jpg` | Manifest Lansman Konseri | 16–17 Şubat 2025 | var |
| `c2.jpg` | Manifestival | 28–29 Haziran 2025 | var |
| `c3.jpg` | Manifest Harbiye Konseri | 19 Temmuz 2025 | var |
| `c4.jpg` | İstanbul Festivali | 1 Ağustos 2025 | var |
| `c5.jpg` | Trakya Fest | 3 Ağustos 2025 | var |
| `c6.jpg` | Manifestival | 30–31 Ağustos 2025 | var |
| `c7.jpg` | Manifestival Deluxe Day | 6 Eylül 2025 | var |
| `c11.jpg` | Manifest Lefkoşa Konseri | 25 Nisan 2026 | var |
| `c12.jpg` | Manifest Adana Konseri | 7 Mayıs 2026 | var |
| `c13.jpg` | Manifest Mersin Konseri | 8 Mayıs 2026 | var |
| `c14.jpg` | Manifest Gaziantep Konseri | 9 Mayıs 2026 | var |
| `c15.jpg` | Ülker Arena Konserleri | 15–18 Mayıs 2026 | var |
| `c16.jpg` | Nyxa Beach Festival | 20 Mayıs 2026 | var |
| `c17.jpg` | Manifest Antalya Konseri | 29–30 Mayıs 2026 | var |
| `c18.jpg` | Manifest Bursa Konseri | 5 Haziran 2026 | var |
| `c19.jpg` | Manifestival Ankara | 6–7 Haziran 2026 | var |
| `c_rot13.jpg` | Manifest Rotterdam Konseri | 13 Haziran 2026 | var |
| `c20.jpg` | XFest | 27 Haziran 2026 | var |
| `c21.jpg` | Manifestival | 10–12 Temmuz 2026 | var |
| `c22.jpg` | Sunny Hill Festival | 31 Tem – 2 Ağu 2026 | var |
| `c_aug14.jpg` | Manifest Konseri | 14 Ağustos 2026 | var |
| `c23.jpg` | Manifestival İzmir | 28–30 Ağustos 2026 | var |
| `c_oct16.jpg` | Manifest Londra Konseri | 16 Ekim 2026 | var |
| `c_nov28.jpg` | Manifest Kıbrıs Konseri | 28–29 Kasım 2026 | var |
| `c_dec12.jpg` | Manifest - Düsseldorf 2026 | 12 Aralık 2026 | var |
| `c_dec24.jpg` | Manifest Münih Konseri | 24 Aralık 2026 | var |

## Şarkılar

| Dosya adı | Kart | Tarih | Fotoğraf (1 Ocak 2027) |
|---|---|---|---|
| `s1.jpg` | Zamansızdık | 7 Şubat 2025 | var |
| `s2.jpg` | Arıyo' | 11 Nisan 2025 | var |
| `s3.jpg` | KTS | 16 Mayıs 2025 | var |
| `s4.jpg` | SNAP | 30 Mayıs 2025 | var |
| `s5.jpg` | Intro | 13 Haziran 2025 | **yok** |
| `s6.jpg` | Manifest (ft. Arem & Arman) | 13 Haziran 2025 | var |
| `s7.jpg` | Zehir (ft. Pango) | 13 Haziran 2025 | **yok** |
| `s8.jpg` | Hayır | 13 Haziran 2025 | **yok** |
| `s9.jpg` | Yaşanacaksa | 13 Haziran 2025 | **yok** |
| `s10.jpg` | Durma | 13 Haziran 2025 | **yok** |
| `s11.jpg` | Outro | 13 Haziran 2025 | **yok** |
| `s12.jpg` | Rampapapam (Remix) | 5 Eylül 2025 | **yok** |
| `s13.jpg` | RÜYA (Winx Club Soundtrack) | 2 Ekim 2025 | var |
| `s14.jpg` | Amatör | 5 Aralık 2025 | var |
| `s15.jpg` | Amateur | 19 Aralık 2025 | var |
| `s16.jpg` | Başrol Sensin (1. Yıl Özel) | 13 Şubat 2026 | var |
| `s17.jpg` | Manifest (Arem & Arman Remix) | 27 Şubat 2026 | **yok** |
| `s18.jpg` | Zehir (Arem & Arman Remix) | 6 Mart 2026 | **yok** |
| `s19.jpg` | Daha İyi | 3 Nisan 2026 | var |
| `s20.jpg` | Hileli (ft. Ajda Pekkan) | 8 Mayıs 2026 | var |
| `s21.jpg` | Toz Pembe | 3 Temmuz 2026 | var |
| `s22.jpg` | pVg (Live Remix) (ft. Motive, Pango) | 24 Temmuz 2026 | **yok** |
| `s23.jpg` | TRALALA | 9 Ekim 2026 | var |

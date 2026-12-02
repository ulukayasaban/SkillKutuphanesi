# Program Denetimi

> `araclar/program-denetim.py` üretir · 2026-12-02 · salt okuma; güncelleme kullanıcı onayıyla `rehber/11-program-yonetimi.md` adımlarıyla yapılır.

| Program | Repo | Kütüphanedeki sürüm | GitHub son sürüm | Durum | Kaynak kopyası |
|---|---|---|---|---|---|
| etsyotomasyon | wj-sidiss/etsy-otomasyon-full-full-surum | 0.5.0 | v0.7.0 | YENİ SÜRÜM VAR | var |

## Yerinde izlenen programlar (kaynak kopyası yok)

| Program | Tür | Karttaki | Kurulu | Son | Durum | Yerel değişiklik | Sabit sürümler |
|---|---|---|---|---|---|---|---|
| claude-code-video-toolkit | git-checkout | 01e85f4b | - | ? | bu bilgisayarda kurulu değil | - | - |
| hyperframes | npm-global | 0.10.7 | 0.10.7 | 0.10.7 | güncel | - | - |
| nlm | uv-tool | 0.16.10 | 0.16.10 | 0.16.10 | güncel | - | - |
| openmontage | git-checkout | ba0f204e | ba0f204e | ba0f204e | güncel | 7 değişen, 5 izlenmeyen | 11/11 |

## Kart şeması

- UYARI: nlm: skill_koku: bu bilgisayarda yok (program kurulu mu?)
- UYARI: openmontage: tedarik_dogrulama.ozet.deger: kutuphane_commit ile aynı olmalı

## Ortam anahtarları

- hyperframes · HYPERFRAMES_SKIP_SKILLS · 3/3
- hyperframes · HYPERFRAMES_NO_AUTO_INSTALL · 3/3
- hyperframes · HYPERFRAMES_NO_UPDATE_CHECK · 3/3
- hyperframes · HYPERFRAMES_NO_TELEMETRY · 3/3
- openmontage · HYPERFRAMES_SKIP_SKILLS · 3/3

## Dikkat

- nlm · bağ kırık: IstatistikYoutube/nlm-skill (program kurulu değilse ya da güncelleme sonrasıysa: skill-ekle.py <proje> --yenile)

## Programla gelen skiller (bağlar)

| Program | Proje | Skill | Hedef var mı | Bağlandığı sürüm |
|---|---|---|---|---|
| hyperframes | Akil Disi Youtube Kanali | hyperframes | evet | 0.9.35 |
| hyperframes | Akil Disi Youtube Kanali | hyperframes-cli | evet | 0.9.35 |
| hyperframes | Akil Disi Youtube Kanali | media-use | evet | 0.9.35 |
| hyperframes | IstatistikYoutube | hyperframes | evet | 0.9.35 |
| hyperframes | IstatistikYoutube | hyperframes-cli | evet | 0.9.35 |
| nlm | IstatistikYoutube | nlm-skill | HAYIR | 0.15.8 |
| openmontage | Akil Disi Youtube Kanali | d3-viz | evet | fecb9a1e |
| openmontage | Akil Disi Youtube Kanali | manim-composer | evet | fecb9a1e |
| openmontage | Akil Disi Youtube Kanali | manimce-best-practices | evet | fecb9a1e |
| openmontage | Akil Disi Youtube Kanali | pose-library-design | evet | fecb9a1e |
| openmontage | Akil Disi Youtube Kanali | svg-character-animation | evet | fecb9a1e |
| openmontage | Akil Disi Youtube Kanali | visual-style | evet | fecb9a1e |

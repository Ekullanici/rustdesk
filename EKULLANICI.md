# Ekullanici RustDesk

Bu depo `rustdesk/rustdesk`'in Ekullanici fork'udur. Çalışma dalı `ekullanici`'dir.

## İki uygulama

| Sürüm | Derleme | Ne yapar | Kime |
| --- | --- | --- | --- |
| Müşteri | `variant: musteri` (`EKULLANICI_CONN_TYPE=incoming`) | Yalnız bağlantı kabul eder, ID ve şifre gösterir. Başka bilgisayara bağlanamaz. Ayarlar kilitli. | sonvor.com'dan müşterilere |
| Ekip | `variant: ekip` (`EKULLANICI_CONN_TYPE=outgoing`) | Müşterilere bağlanır. | Yalnız Ekullanici ekibi; dışarıda paylaşmayın |

Müşteri uygulaması kimseye bağlanamadığı için müşteriler bu uygulamayla birbirine destek veremez.

Her iki sürümde de sunucu (`ekullanici.com`) ve anahtar derleme sırasında gömülür. Kullanıcı arayüzden
değiştiremez. rustdesk.com hesabı, adres defteri ve güncelleme kontrolü kapalıdır.
Kod: `src/common.rs` içindeki `apply_ekullanici_config()`.

Ad: ekranda **Sonvor Destek** (`EKULLANICI_DISPLAY_NAME`). Windows'ta iç ad **SonvorDestek**: servis, kurulum
klasörü ve exe bu adla oluşur, böylece makinede resmi RustDesk varsa çakışmaz. macOS ve Linux'ta paket adı
hâlâ RustDesk'tir; oralarda yalnız pencere ve arayüz metinleri değişir.

## Sunucu

- Sunucu: `ekullanici.com`, kullanıcı `ekullanici`, klasör `~/rustdesk-server`
- `docker compose ps`, `docker compose logs -f`, `docker compose pull && docker compose up -d`
- `hbbs` ve `hbbr`, `-k _` ile çalışır: anahtarı taşımayan istemcileri reddeder.
- Anahtar: `~/rustdesk-server/data/id_ed25519` (gizli) ve `.pub`. **`data/` klasörünü yedekleyin.** Anahtar
  kaybolursa ya da değişirse dağıtılmış bütün uygulamalar bağlanamaz; yeniden derleyip dağıtmak gerekir.
- Güvenlik duvarı (ufw): 21115–21117/tcp, 21116/udp, 21118–21119/tcp.

## Derleme

1. GitHub > Ekullanici/rustdesk > Actions > **Ekullanici Build** > Run workflow > `musteri` ya da `ekip`.
2. Çıktılar `ekullanici-musteri` / `ekullanici-ekip` adlı Release'lere yüklenir.
3. Secret `EKULLANICI_KEY` = sunucudaki `data/id_ed25519.pub` içeriği.

Yerel derlemede de aynı ortam değişkenleri verilmelidir:

```sh
EKULLANICI_KEY="<sunucudaki data/id_ed25519.pub>" \
EKULLANICI_CONN_TYPE=incoming python3 build.py --flutter
```

## Upstream güncellemesi

```sh
git remote add upstream https://github.com/rustdesk/rustdesk.git
git fetch upstream master && git rebase upstream/master   # ekullanici dalında
```

Upstream'in gecelik ve push'ta çalışan workflow'ları bu fork'ta kapalıdır.

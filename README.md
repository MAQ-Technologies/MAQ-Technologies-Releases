# MAQ.Releases

**MAQ TEKNOLOJİ A.Ş. ürünlerinin resmî kurulum deposu**

*Manage. All. Quickly.* · [www.maq.net.tr](https://www.maq.net.tr) · [info@maq.net.tr](mailto:info@maq.net.tr)

MAQ ürünlerinin dijital imzalı kurulum dosyaları ve güncelleme bildirimleri bu depoda yayımlanır. Kaynak kod bu depoda yer almaz.

## Ürünler

| Ürün | Açıklama | Sistem gereksinimi | İndirme |
|---|---|---|---|
| **MAQ Drive** | FTP, FTPS, SFTP ve WebDAV sunucularındaki klasörleri Windows Gezgini'nde sürücü harfi olarak gösterir. Fidye yazılımı koruması ve sürüm arşivi içerir. | Windows 10 (1809) ve üzeri, 64 bit | [Sürümler](https://github.com/MAQ-Technologies/MAQ.Releases/releases?q=drive&expanded=true) |
| **MAQ FTPServer** | Windows için FTP, FTPS ve SFTP dosya sunucusu. Antivirüs taraması, fidye kalkanı, şifreli yedekleme, Active Directory girişi ve denetim kaydı sunar. | Windows 10 (1607) / Windows Server 2016 ve üzeri, 64 bit | [Sürümler](https://github.com/MAQ-Technologies/MAQ.Releases/releases?q=ftpserver&expanded=true) |
| **MAQ SIPhone** | Standart SIP santralleriyle çalışan masaüstü telefon uygulaması. Sesli görüşme, konferans ve görüşme kaydı sunar. | Windows 10 ve üzeri, 64 bit | [Sürümler](https://github.com/MAQ-Technologies/MAQ.Releases/releases?q=siphone&expanded=true) |

## Kurulum

1. Yukarıdaki tablodan ürünün sürümlerini açın. Listede başka ürünlerin sürümleri de görünebilir; ürün adını kontrol ederek en yüksek sürüm numaralı kurulum dosyasını indirin.
2. Dosyanın [dijital imzasını doğrulayın](#dosya-doğrulama).
3. Kurulumu çalıştırıp ekrandaki adımları izleyin.

MAQ Drive ve MAQ FTPServer kurulumu bir **kurulum anahtarı** ister. Anahtar için [info@maq.net.tr](mailto:info@maq.net.tr) adresine yazabilirsiniz.

MAQ Drive 1.13.0, MAQ FTPServer 1.6.2 ve sonraki sürümler, yeni sürüm yayımlandığında programın içinden güncellenebilir.

## Dosya doğrulama

Bu depodaki kurulumlar **MAQ TEKNOLOJİ ANONİM ŞİRKETİ** adına imzalıdır. İmzayı görmek için dosyaya sağ tıklayıp **Özellikler → Dijital İmzalar** sekmesini açın ya da PowerShell'de şu komutu çalıştırın:

```powershell
Get-AuthenticodeSignature .\MAQ-Drive-Setup-X.Y.Z.exe | Format-List Status, SignerCertificate
```

`Status` değeri `Valid`, imza sahibi `MAQ TEKNOLOJİ ANONİM ŞİRKETİ` olmalıdır. Farklı bir sonuç görürseniz dosyayı çalıştırmayın ve bize bildirin.

## Sürümler ve etiketler

| Ürün | Etiket biçimi |
|---|---|
| MAQ Drive | `drive-vX.Y.Z` |
| MAQ FTPServer | `ftpserver-vX.Y.Z` |
| MAQ SIPhone | `siphone-vX.Y.Z` |

- Bir ürünün güncel sürümü, en yüksek sürüm numarasına sahip olandır. GitHub'ın "Latest" işareti depo genelinde tek olduğu için dikkate alınmamalıdır.
- Sonunda tarih bulunan etiketler, aynı sürüm numarasıyla yeniden yapılmış derlemelerdir.
- `drive/latest.json` ve `ftpserver/latest.json`, uygulamaların okuduğu imzalı güncelleme bildirimleridir; elle değiştirilmemelidir.

## MAQ Teknoloji hakkında

MAQ TEKNOLOJİ A.Ş., İstanbul merkezli bir teknoloji şirketidir. Yazılım, donanım, akıllı sistem, telekomünikasyon ve elektronik altyapı çözümleri tasarlar, geliştirir ve entegre eder. Siber güvenlik, yapay zeka, bulut bilişim, veri merkezleri, finansal teknoloji ve ERP/CRM başlıca çalışma alanları arasındadır.

*Manage. All. Quickly.* sloganı müşterilerimize verdiğimiz sözdür: her şeyi, tek noktadan, hızla yönetmek. Verinin korunmasını sonradan eklenen bir özellik değil, tasarımın başlangıç noktası sayarız. Ürünlerimizin yanında danışmanlık, mühendislik, proje yönetimi, eğitim ve 7/24 teknik destek hizmetleri sunarız.

## Destek ve iletişim

| | |
|---|---|
| **7/24 teknik destek** | [0 850 848 0 724](tel:+908508480724) |
| **Kurumsal hat** | [0 850 848 0 627](tel:+908508480627) |
| **E-posta** | [info@maq.net.tr](mailto:info@maq.net.tr) |
| **Web** | [www.maq.net.tr](https://www.maq.net.tr) |
| **Adres** | Halil Rıfat Paşa Mah. Yüzer Havuz Sk. Perpa Ticaret Merkezi B Blok No: 1/1 İç Kapı No: 679, 34384 Şişli / İstanbul |

---

© 2026 MAQ TEKNOLOJİ A.Ş. Tüm hakları saklıdır.

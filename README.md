# Eğitim Asistanı

Bu proje, Google Classroom'da ders veren bir öğretmenin her hafta tekrar tekrar yaptığı işleri hafifletmek için geliştirildi. n8n üzerinde birlikte çalışan yedi akıştan oluşuyor ve DeepSeek dil modelini kullanıyor.

Projenin en önemli kuralı şu: **yapay zekâ not vermez, not önerir.** Yapay zekânın verdiği puan Classroom'a sadece taslak olarak yazılır. Öğrenci notunu, öğretmen kontrol edip iade ettikten sonra görür.

![Genel yapı](docs/images/genel_yapi.png)

## Ne işe yarıyor?

Öğrenci Classroom'dan bir ödev teslim ettiğinde sistem ödevi okuyor, bir rubriğe göre puanlıyor ve öğrenciye puansız bir geri bildirim gönderiyor. Puan öğretmenin onayını bekliyor.

Sistem bu sırada öğrencinin hangi kavramı ne kadar bildiğini de takip ediyor. Bunun için Bayesçi Bilgi İzleme yöntemini kullanıyor. Her sabah bu bilgilere ve ders takvimine bakan bir "koç" var. Örneğin bir öğrencinin önümüzdeki derste gerekecek bir kavramda zorlandığını görürse, ders gelmeden ona kısa bir hazırlık e-postası ve ek görev gönderiyor.

Her Pazar da iki ajan birlikte çalışarak öğretmene yaklaşan ders için bir hazırlık özeti yolluyor. Bu özette sınıfın durumu, konuyla ilgili güncel haberler, etkinlik önerileri ve hangi öğrencilerin birbirine yardım edebileceği yer alıyor.

## Akışlar

| Akış | Ne yapıyor? | Ne zaman çalışıyor? |
|---|---|---|
| Ödev Değerlendirme | Ödevi puanlıyor, taslak not yazıyor, geri bildirim gönderiyor | 15 dakikada bir |
| Proaktif Koç | Desteğe ihtiyacı olan öğrenciye e-posta ve ek görev gönderiyor | Her gün 09:00 |
| Classroom Eşitleme | Ödevleri açıyor, öğrencileri ekliyor, öğretmenin iade ettiği notları işliyor | 15 dakikada bir, 18:00 |
| Orkestratör | İki ajanı çağırıp ders hazırlık özetini hazırlatıyor | Her Pazar 09:00 |
| Veri Toplama Ajanı | Haberleri ve sınıfın durumunu topluyor | Orkestratör çağırınca |
| Analiz Ajanı | Hazırlık özetini yazıyor ya da ek veri istiyor | Orkestratör çağırınca |
| Hata Yöneticisi | Hataları kaydediyor ve öğretmene haber veriyor | Bir hata olunca |

## Bu depoda neler var?

- **workflows/**: Yedi akışın n8n'e aktarılabilir JSON dosyaları
- **sheets/**: Sistemin ortak hafıza olarak kullandığı Google Sheets dosyasının boş şablonu
- **docs/Proje_Raporu.pdf**: Projenin ayrıntılı raporu (mimari, kod ve prompt açıklamaları, hata yönetimi, testler, etik)
- **docs/Kurulum_ve_Kullanim_Kilavuzu.pdf**: Sistemi kendi hesabınızda kurmak için adım adım kılavuz
- **docs/images/**: Akışların şemaları

## Kurmak isterseniz

Kurulumun bütün adımları [Kurulum ve Kullanım Kılavuzu](docs/Kurulum_ve_Kullanim_Kilavuzu.pdf)'nda anlatılıyor. Kısaca:

1. Sheets şablonunu Google Drive'a yükleyip Google Sheets'e çevirin.
2. Google Cloud'da Classroom, Drive, Sheets ve Gmail API'lerini açıp bir OAuth istemcisi oluşturun.
3. n8n'de Google, Gmail, DeepSeek ve "Ajan Anahtarı" kimlik bilgilerini ekleyin.
4. Akışları n8n'e aktarın ve içlerindeki yer tutucuları (`BURAYA_SHEETS_DOSYA_KIMLIGI`, `ogretmen@ornek.com`, `https://KENDI-N8N-ADRESINIZ.app.n8n.cloud`) kendi bilgilerinizle değiştirin.
5. Hata Yöneticisi'ni diğer akışların hata akışı olarak seçin, bir kez deneyin ve akışları etkinleştirin.

## Bilmeniz gerekenler

- Sistem şimdilik yalnızca Google Doküman ve PDF olarak teslim edilen ödevleri okuyabiliyor.
- Tek öğretmen ve tek ders için kuruldu.
- Tek bir test öğrencisi hesabıyla denendi. Gerçek bir sınıfta ne kadar iyi çalıştığı henüz ölçülmedi.
- Öğrenci adları yapay zekâya gönderilmiyor, ama ödev metinleri gönderiliyor. Bu yüzden gerçek öğrencilerle kullanmadan önce okulun onayını almak gerekiyor.
- Bu depodaki dosyalardan kişisel bilgiler ve e-posta adresleri çıkarıldı. Şifre ve API anahtarları dosyalarda yok, n8n'de ayrı tutuluyor.

## Geliştiren

Fatma Ece Durmaz

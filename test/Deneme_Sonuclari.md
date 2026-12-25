# Deneme Sonuçları

18 Aralık 2026 tarihinde, kendi bilgisayarda çalışan n8n ve DeepSeek ile yapılan geliştirme sürecindeki denemeler. Gerçek öğrenci kullanılmadı; ödevler kurgusaldır ve `Deneme_Odevleri_ve_Cevap_Anahtari.xlsx` dosyasındadır. AP = cevap anahtarındaki puan, YZ = yapay zekânın puanı, MAE = ortalama mutlak puan farkı, "exec" = n8n çalıştırma numarası.

## Döngü 1 (v1.0)
- Tutarlılık (exec 3): 5 ödev × 5. Puan SS 1.7–4.1; farklı karar kümesi toplam 14; kapsam dışı kavram 5; yanlış alarm 3 (G2 K12); karar uyumu 52/80 (%65). Yerleştirilen yanılgılar 5/5 her ödevde bulundu.
  O2 58,61,65,60,64 (AP 78) | O5 67,67,64,65,69 (AP 55) | A3 61,61,68,70,70 (AP 74) | G2 40,35,35,43,39 (AP 59) | G3 66,68,64,69,69 (AP 74)
- Geliştirme seti (exec 4, 14 ödev): yanılgı yakalama 9/10 (%90, kaçan G4 K11); hatasız 5 ödevde yanlış alarm 0; karar uyumu 34/48 (%70.8); MAE 9.1; yönlü −7.1; ±5: 5/14, ±10: 8/14.
- Saklanan set (exec 14, 6 ödev): yakalama 6/7; yanlış alarm 0; karar uyumu 16/20 (%80); MAE 7.7; yönlü −6; kapsam dışı 1; gereksiz "örnek cevap verilmemiş" notu 3/6.

## Uçtan uca Classroom (gerçek akışlar)
- Classroom bağlantı ajanı: Sheets'e yazılan 4 satırdan Classroom'da 4 ödev açıldı (ilk denemede Sheets/Gmail/Drive API kapalı → 403; API'ler açıldı).
- Değerlendirme (exec 7–10; turda öğrenci başına 1 teslim → 4 tur): O2 55 (AP78, orta), A5 55 (AP52, az metin uyarısı), O1 85 (AP89, uyarı yok), G2 34 (AP59, yüksek; K12 yanlış alarm). Her teslimde: Drive indirme, PDF metin, YZ, taslak not, onay kuyruğu, öğrenci maili, hakimiyet; riskli 3'ünde öğretmene anında uyarı.
- Gözlemler: eski deneme geçmişi bağlamı kirletti; YZ olmayan sorun uydurdu (O2 "son cümle yarıda", "yönerge yok"); az metin mesajı yanıltıcı ("görsel/taranmış olabilir"); turda tek teslim; kılavuzda API etkinleştirme adımı eksik.
- Öğretmen onayı (exec 11): O2 55→70 geri verildi; Classroom bağlantı ajanı "Yayimlandi", fark +15, ortalama güncellendi (eski 70 kaydı ortalamaya karıştı).
- Erken destek ajanı (exec 12): K11 kalıcı yanılgı tespit, hedef skor 0.178; 24 saat kuralı nedeniyle bekledi ("son 24 saatte değerlendirici ajan iletişim kurdu"). Kural geçici kapatılınca (exec 13): ek görev "Dokuz Durak Kartları: Soruya Göre Sırala, Basınç Dersine Uygula", eleştirmen onayı, Classroom'da açıldı, öğrenci maili, müdahale logu, öğretmen brifingi. Kural sonra geri açıldı.

## Döngü 2 (v2.0) – değerlendirici talimatında 3 değişiklik
1. Kapsam: yalnızca hedef kavramlar, her biri için karar zorunlu.
2. Açık karar ölçütleri (yanılgı / hakim = tanım + uygun örnek / kısmi) ve karar sırası.
3. Kanıt kuralı: alıntılanamayan sorun yazılmaz; örnek cevap yokluğu sorun değil.
(Az metin mesajı ve kılavuz eksikliği gerçek akış/kılavuz düzeltmesi olarak not edildi, sınanmadı.)

| Ölçüt | v1 | v2 |
|---|---|---|
| Saklanan: yanılgı yakalama | 6/7 | 7/7 |
| Saklanan: yanlış alarm | 0 | 0 |
| Saklanan: karar uyumu | 16/20 (%80) | 15/20 (%75) |
| Saklanan: MAE / yönlü | 7.7 / −6 | 10 / −10 |
| Saklanan: kapsam dışı kavram | 1 | 0 |
| Saklanan: gereksiz/uydurma not | 3/6 | 0/6 |
| Tutarlılık: farklı karar kümesi (toplam, 5 ödev) | 14 | 10 |
| Tutarlılık: kapsam dışı kavram | 5 | 0 |
| Tutarlılık: karar uyumu | 52/80 (%65) | 56/80 (%70) |
| Tutarlılık: yanlış alarm | 3 | 5 (G2 K12 her seferinde) |
| Tutarlılık: ort. puan SS | 2.7 | 2.2 |

v2 saklanan exec 15, tutarlılık exec 16.

## Döngü 2b (v2.1) – karar ölçütü inceltildi
Değişiklik: her kavram yalnızca kendi tanımı/işlevi üzerinden; başka kavramdaki hata (ör. genel sıralama) bu kavrama yanılgı olarak yansıtılmaz; "hakim" = yanlış yok + yönergenin istediği düzeyde (yönerge istemiyorsa ek örnek aranmaz); şüphede "kismi".

| Ölçüt | v1 | v2.0 | v2.1 |
|---|---|---|---|
| Saklanan: yakalama | 6/7 | 7/7 | 7/7 |
| Saklanan: yanlış alarm | 0 | 0 | 0 |
| Saklanan: karar uyumu | %80 | %75 | %85 (17/20) |
| Saklanan: MAE / yönlü | 7.7 / −6 | 10 / −10 | 7 / −7 |
| Saklanan: kapsam dışı | 1 | 0 | 0 |
| Saklanan: hocaya not dolu | 3/6 (gereksiz) | 0/6 | 2/6 (biri yine "örnek cevap verilmemiş") |
| Tutarlılık: karar uyumu | 52/80 %65 | 56/80 %70 | 60/80 %75 |
| Tutarlılık: yanlış alarm | 3 | 5 | 1 |
| Tutarlılık: kapsam dışı | 5 | 0 | 0 |
| Tutarlılık: yakalama | 20/20 | 20/20 | 20/20 |
| Tutarlılık: farklı karar kümesi (toplam) | 14 | 10 | 11 (O5 hâlâ 5) |
| Tutarlılık: ort. puan SS | 2.7 | 2.2 | 3.6 (G2 6.2) |

v2.1 saklanan exec 17, tutarlılık exec 18. v2.1 talimatı gerçek "ödev değerlendirme 4.0" akışına aktarıldı; "az metin" uyarısı iki ayrı mesaja bölündü (sayfa başına az metin / kısa metin). Gerçek akışta v2.1 ile yeni teslim denenmedi.
Açık kalanlar: O5 (tamamı kısmi) karar kararsızlığı; puanların anahtarın altında kalması; turda tek teslim; eski geçmişin bağlamı kirletmesi; kılavuzda API etkinleştirme adımı.

## Geçmiş etkisi testi (v2.1, exec 19)
Hatasız 5 ödev × {geçmişsiz, olumsuz sahte geçmiş (4. ödev, ortalama 48, ilgili kavramlarda 2 eski yanılgı, hakimiyet "başlangıç")} × 3 tekrar = 30.
| Ödev | AP | Geçmişsiz (ort) | Olumsuz geçmiş (ort) | Fark |
|---|---|---|---|---|
| O1 | 89 | 92,92,90 (91.3) | 89,88,92 (89.7) | −1.6 |
| O7 | 93 | 89,93,90 (90.7) | 86,93,90 (89.7) | −1.0 |
| A1 | 91 | 92,85,87 (88.0) | 82,80,82 (81.3) | −6.7 |
| G1 | 89 | 77,86,77 (80.0) | 78,79,79 (78.7) | −1.3 |
| G6 | 86 | 73,78,84 (78.3) | 77,72,80 (76.3) | −2.0 |
| Toplam | | 85.7 | 83.1 | −2.6 |
- Olumsuz geçmişte hiçbir hatasız ödevde yanılgı uydurulmadı; "hakim" kararları 41/48 → 44/48 (düşmedi).
- YZ, geçmişteki yanılgıların düzeldiğini fark edip hocaya_not'a yazdı (G1 3/3, O1, G6) — ama bu bilgi öğrenci tablosundaki yanılgı listesine geri yazılmıyor (liste yalnızca eklenir, son 5 tutulur).
- Sonuç: geçmiş, kavram kararlarını bozmuyor; puanda küçük ama 5/5 ödevde aynı yönde düşüş (ort. −2.6, en çok −6.7).

## v2.2 (exec 20) – B: talimatla geçmişi puanlamadan ayırma
Değişiklik: istemde geçmiş bloğu "YALNIZCA GERİ BİLDİRİM İÇİN; PUANLAMADA VE KAVRAM KARARINDA KULLANMA" diye etiketlendi; sistem mesajına "GEÇMİŞİN KULLANIMI (v2.2)" kuralı eklendi.
| Ödev | Geçmişsiz | Olumsuz geçmiş | Fark |
|---|---|---|---|
| O1 | 88,93,94 (91.7) | 87,87,85 (86.3) | −5.4 |
| O7 | 92,91,92 (91.7) | 90,88,85 (87.7) | −4.0 |
| A1 | 86,88,90 (88.0) | 89,89,85 (87.7) | −0.3 |
| G1 | 79,79,76 (78.0) | 72,75,76 (74.3) | −3.7 |
| G6 | 77,74,77 (76.0) | 79,73,78 (76.7) | +0.7 |
| Toplam | 85.1 | 82.5 | −2.6 |
Sonuç: Talimat tek başına geçmiş etkisini gidermedi (v2.1: −2.6, v2.2: −2.6). Uydurma yanılgı 0; hakim 42/48 vs 43/48.
A (düzelen yanılgıyı listeden düşürme) gerçek akışa eklendi; örnek verilerle sınandı (ilk yanılgı etiketlenir, hakim çıkınca kayıt düşer, çoklu etikette yalnızca düzelen kimlik silinir, etiketsiz eski kayıtlar korunur).

## v2.3 (exec 21) – B2: önceki not ortalaması ve hakimiyet düzeyleri YZ'ye gösterilmedi (yanılgı listesi ve konu geçmişi geri bildirim için kaldı)
| Ödev | Geçmişsiz | Olumsuz geçmiş | Fark |
|---|---|---|---|
| O1 | 87,91,93 (90.3) | 96,92,88 (92.0) | +1.7 |
| O7 | 92,85,90 (89.0) | 93,95,93 (93.7) | +4.7 |
| A1 | 89,89,85 (87.7) | 85,89,86 (86.7) | −1.0 |
| G1 | 86,80,83 (83.0) | 77,74,82 (77.7) | −5.3 |
| G6 | 78,72,78 (76.0) | 76,78,79 (77.7) | +1.7 |
| Toplam | 85.2 | 85.5 | +0.3 |
Sistematik düşüş kayboldu (fark −2.6 → +0.3; yön 5/5 aşağı → 3 yukarı/2 aşağı). Uydurma yanılgı 0; hakim 42/48 vs 44/48. G1'de −5.3 sürüyor (yanılgı listesi Gagne'ye özgü) – tek ödev, gürültü sınırında.
Özet: v2.1 −2.6 | v2.2 (yalnız talimat) −2.6 | v2.3 (bilgiyi gizleme) +0.3.
Gerçek akışa uygulandı: v2.1 kavram bloğu + v2.2 geçmiş etiketi/kuralı + v2.3 (ortalama ve hakimiyet istemden çıkarıldı) + A (düzelen yanılgı listeden düşer) + az metin mesajı.

## Son uçtan uca doğrulama (gerçek akış, güncel sürüm; exec 23)
Hazırlık: Sheets'in tam yedeği "Egitim_Asistani - Arsiv (18 Aralik 2026 denemeleri)"; öğrenci satırında geçmiş alanları (D–L, N–R) ve Kavram_Hakimiyet satırları temizlendi, işlenmiş teslim listesi korundu. (Odevler 13. satır yanlışlıkla düzenlendi, yedekten geri yüklendi.)
Deneme A7 (saklanan; anahtar K05 hakim, K06 hakim, K07 yanılgı, K08 hakim; AP 69):
- Ön kontrol: ödev no 1, geçmiş boş.
- YZ: 65 (İçerik 28/40, Eksiksizlik 16/25, Analitik 10/20, Biçim 11/15); kavram kararları 4/4 anahtarla aynı; fark −4.
- Bayrak (yeni mesaj): "Ödev metni kısa (722 karakter); yönergede istenenlerin karşılanıp karşılanmadığına bakın" → orta öncelik, öğretmene uyarı.
- Yanılgı listesi etiketli yazıldı: "Ödev 1 [K07]: ...".
- Taslak not, onay kuyruğu, öğrenci maili, hakimiyet (4 satır) çalıştı. Hata yok.

# iş-başvuru-otomasyonu
Bu proje, Sistem Analisti pozisyonuna gelen e-posta başvurularını n8n üzerinde tasarlanan bir iş akışıyla yapay zekâ kullanarak otomatik değerlendirir. AI, adayın SQL, Power BI ve veri teknolojileri yetkinliklerini analiz eder, uygunluk kararına göre otomatik e-posta yanıtı gönderir.
AIRecruit – n8n Tabanlı Otomatik Başvuru Değerlendirme Sistemi

Bu proje, Sistem Analisti pozisyonuna gelen e-posta başvurularını n8n üzerinde tasarlanan bir iş akışıyla yapay zekâ kullanarak otomatik değerlendirir.
AI, adayın SQL, Power BI ve veri teknolojileri yetkinliklerini analiz eder, uygunluk kararına göre otomatik e-posta yanıtı gönderir.

Özellikler

E-posta üzerinden gelen başvuruların otomatik alınması

Gemini veya OpenAI API ile CV metni analizi

Karara göre profesyonel e-posta yanıtı oluşturma

Başvuru sonuçlarının loglanabilmesi

n8n üzerinde düşük kod yaklaşımıyla tasarlanmış yapı

Akış Özeti

E-posta geldiğinde akış tetiklenir.

CV veya e-posta metni metne dönüştürülür.

AI, içeriği analiz eder.

Uygunluk kararına göre dallanma yapılır.

Adaya uygun geri dönüş e-postası gönderilir.

JSON Çıktı Formatı
{
  "karar": "UYGUN" veya "UYGUN_DEGIL",
  "mesaj": "Adaya gönderilecek kısa profesyonel e-posta"
}

Teknolojiler

n8n

Gemini (Google AI) veya OpenAI GPT

IMAP / SMTP

JSON veri formatı

Kullanım Alanı

İnsan kaynakları süreçlerinde ön eleme aşamasını otomatikleştirmek ve adaylara hızlı geri dönüş sağlamak amacıyla kullanılabilir.
Yapı, farklı pozisyonlara uyarlanabilir.

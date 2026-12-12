

|Dosya Adı|Uzantı|Gerçek Format|İlk Baytlar (Hex)|Metin Karşılığı|Gözlenen/Beklenen Davranış|
|-|-|-|-|-|-|
|seoul.png|Yok/PNG|PNG|89 50 4E 47 0D 0A 1A 0A|.PNG....|İlk baytlarda PNG imzası görülür, uzantı görünmese de içerik resim formatındadır.|
|try.pdf|Yok/PDF|PDF|25 50 44 46 2D|%PDF-|Başlangıçta %PDF- imzası yer alır, dosya yapısı PDF belgesidir.|
|try.zip|.zip|ZIP Arşiv|50 4B 03 04|PK...|PK başlığı sıkıştırılmış arşiv formatını gösterir.|
|sahte.png|.png (sahte)|PDF (try kopyası)|25 50 44 46 2D|%PDF-|Uzantısı .png olsa da ilk baytlar PDF kalır, uzantı tek başına yanıltıcıdır.|
## Çıkarımlar
* Uzantı tek başına güvenilir değildir: sahte.png örneğinde görüldüğü gibi uzantı .png olsa da ilk baytlar dosyanın gerçekte PDF olduğunu gösterir.
* İlk baytlar (magic bytes) gerçek türü belirler: uzantı eksik veya değiştirilmiş olsa da başlangıçtaki hex imzaları (89 50 4E 47, 25 50 44 46, 50 4B 03 04) asıl dosya formatını doğrular.
## Ekran Görüntüleri
![seoul-hex](./seoul-hex.png)
![try-hex](./try-hex.png)
![try-zip-hex](./try-zip-hex.png)
![sahte-png-hex](./sahte-png-hex.png)




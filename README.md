

|Dosya Adı|Uzantı|Gerçek Format|İlk Baytlar (Hex)|Metin Karşılığı|Gözlenen/Beklenen Davranış|
|-|-|-|-|-|-|
|seoul.png|.png|PNG|89 50 4E 47 0D 0A 1A 0A|.PNG....|İlk baytlarda PNG imzası görülür, içerik PNG biçimindedir.|
|try.pdf|.pdf|PDF|25 50 44 46 2D|%PDF-|Başlangıçta %PDF- imzası yer alır, dosya yapısı PDF belgesidir.|
|try.zip|.zip|ZIP Arşiv|50 4B 03 04|PK...|PK başlığı (PKZIP), sıkıştırılmış arşiv formatını gösterir.|
|sahte.png|.png|PDF|25 50 44 46 2D|%PDF-|Uzantısı .png olsa da ilk baytlar PDF'tir; dosya uzantısı tek başına yanıltıcıdır.|
## Çıkarımlar
* Uzantı tek başına güvenilir değildir: sahte.png dosyasının uzantısı .png olsa da ilk baytları içeriğin aslında PDF olduğunu gösterir; bu nedenle yalnızca dosya uzantısına bakmak yanıltıcı olabilir.
* İlk baytlar (magic bytes) gerçek tür göstergesidir: Dosya uzantısı eksik veya yanıltıcı olsa da başlangıçtaki hex imzaları (89 50 4E 47, 25 50 44 46, 50 4B 03 04) asıl dosya formatını doğrular.
* Sınırlılıklar: * Bu analiz yalnızca başlangıçtaki imza baytlarına odaklanır ve seçili birkaç örnek dosya ile sınırlıdır; dosya gövdesindeki bozulmaları veya derin yapısal kontrolleri tek başına kapsamaz.

## Ekran Görüntüleri
![seoul-hex](./seoul-hex.png)
![try-hex](./try-hex.png)
![try-zip-hex](./try-zip-hex.png)
![sahte-png-hex](./sahte-png-hex.png)




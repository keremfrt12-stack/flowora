<img src="resimler/logo.png" width="112" alt="Flowora logosu">

# Flowora

Akış şemasını çiz, çalıştır, sonucunu gör. Lise bilişim dersi için Türkçe bir Windows programı.

**[Flowora.exe dosyasını indir](../../releases/latest/download/Flowora.exe)** (yaklaşık 1 MB, kurulum ve internet istemez)

![Flowora'da faktöriyel hesaplayan bir akış şeması ve sonucu](resimler/koyu.png)

## Yazarak çiz

Adımları sağdaki alana yaz, şema sen yazarken çizilsin:

```
başla
oku not
eğer not >= 50 ise
  yaz "Geçti"
değilse
  yaz "Kaldı"
bitir
```

İstersen soldaki şekillere tıklayarak ya da sürükleyerek de çizebilirsin. Dağılan şekilleri **Düzenle** sıraya dizer.

## Çalıştır ve izle

- **Çalıştır (F5):** Şema okları izler, gerekirse senden değer ister ve sonucu altta gösterir.
- **Adım adım (F10):** Her şekilde bekler. Değişkenlerin değerleri sağda görünür.
- **Durak (F9):** Seçtiğin şekle gelince durur.
- **Hız, Duraklat, Durdur:** Çalışırken de kullanılır.

Karar, döngü, dizi ve kendini çağıran fonksiyonlar desteklenir. Hatalı bir adımda program neyin yanlış olduğunu ve nasıl yazılacağını söyler.

## Python karşılığını gör

![Aydınlık modda bir şema ve Python kodu](resimler/acik.png)

## Kaydet

- PNG ya da SVG resim olarak kaydet, ya da kopyalayıp ödevine yapıştır.
- `.flowora` dosyası olarak kaydet, başka bilgisayarda aç.
- Şemaların program kapanınca da kaybolmaz.

## Gerekenler

- 64 bit Windows ve Microsoft Edge WebView2. WebView2, Windows 11'de hazır gelir. Program açılmazsa [Microsoft'un sayfasından](https://developer.microsoft.com/microsoft-edge/webview2/) kurabilirsin.
- Program imzalı olmadığı için Windows ilk açılışta uyarı gösterebilir.

## Lisans

[MIT](LICENSE). Kaynak kod bu depoda paylaşılmaz. Programın kullandığı hazır parçaların lisansları [burada](UCUNCU-TARAF-LISANSLARI.txt).

Flowora kişisel bilgi toplamaz: [gizlilik metni](GIZLILIK.md).

Hata ya da önerin varsa [Issues](../../issues) bölümüne yaz.

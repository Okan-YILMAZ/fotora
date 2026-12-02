# Fotora

Lightroom Classic kataloğunuzdaki fotoğrafları gündelik dille arayın: "sisli ormanda yürüyen biri", "kırmızı şemsiyeli kadın". Her şey Mac'inizde çalışır; fotoğraflarınız hiçbir yere gönderilmez. Ücretsiz ve açık kaynak (Apache 2.0).

[English below](#english)

## Ne işe yarar

- **Yazıyla arama:** aklınızdaki sahneyi Türkçe ya da İngilizce yazın, uyan kareler gelir.
- **Benzerlerini bulma:** seçtiğiniz kareye en çok benzeyenler (kopyalar, aynı yerin başka kareleri).
- **Benzer grupları bulma:** birbirine çok benzeyen kareleri (art arda çekilenler, kopyalar) gruplar.

Fotora kataloğa anahtar kelime, yıldız, bayrak ya da renk yazmaz; fotoğraf değiştirmez, silmez. Sonuçları yalnızca "Fotora" koleksiyon kümesine koleksiyon olarak ekler.

## Gereksinimler

- Apple çipli Mac (M1 ya da daha yeni), macOS 14 (Sonoma) ya da üstü
- Lightroom Classic (15.6 ile denendi)
- Model ve arama dizini için 4-5 GB boş yer (harici disk de olur)
- Kurulum sırasında internet: model bir kez iner (seçtiğiniz modele göre 2,1 GB ya da 0,7 GB)

## Kurulum

1. `Fotora-1.0.1.dmg` dosyasını [getfotora.com](https://getfotora.com) adresinden indirip açın; Fotora'yı Applications (Uygulamalar) klasörüne sürükleyin.
2. Fotora'yı açın. Uygulama Apple tarafından imzalanmadığı için macOS "doğrulanamadı" uyarısı verir. Uyarıyı kapatın, **System Settings › Privacy & Security** (Gizlilik ve Güvenlik) bölümüne gidin, aşağıdaki "Fotora" satırında **Open Anyway** (Yine de Aç) düğmesine basın ve parolanızı girin. Bu yalnızca bir kez yapılır.
3. Kurulum penceresini izleyin: dil, Mac kontrolü, gizlilik, Lightroom eklentisi (Fotora kendisi kurar; Lightroom açıksa kapatıp yeniden açın), model seçimi ve indirme, tarama.
4. İlk tarama arşivin büyüklüğüne ve diskin hızına göre sürer; büyük bir arşiv bir gecede taranır. Bu sırada Lightroom'u kullanabilirsiniz.

Eklenti Lightroom'da görünmüyorsa: **File › Plug-in Manager** › Fotora › **Enable**, sonra Lightroom'u yeniden açın.

## Kullanım

Lightroom'da Library modülündeyken **Library › Plug-in Extras**. Menü adları Fotora'nın diline uyar (Lightroom'u yeniden açınca değişir):

| Türkçe | English | Ne yapar |
|---|---|---|
| Gündelik Dille Ara… | Search in Everyday Language… | Yazıyla arama. "Nerede:" ile bütün katalog, seçili kareler ya da görünen kareler |
| Benzerlerini Bul | Find Similar | Seçili kareye benzeyenler |
| Benzer Grupları Bul… | Find Similar Groups… | Çok benzer kareleri gruplar; hiçbir şey silinmez |
| Sıralı Sonuçları Öne Getir | Bring Sorted Results to Front | Sıralı sonuç penceresini öne getirir |
| Fotoğraf Listesini Eşitle | Sync Photo List | Yeni ve silinen fotoğrafları elle eşitler (normalde gerekmez) |

İpuçları: kelime değil sahne tarif edin; Türkçe aramada bulamazsanız aynı cümleyi İngilizce deneyin (model en güçlü İngilizcede); önce Lightroom süzgeciyle daraltıp "Görünen karelerde" arayabilirsiniz.

## Bilinen sınırlar

- Yalnızca Apple çipli Mac ve macOS 14+; Windows ve Intel yok.
- Lightroom kapalıyken arama yok (tarama sürer). Arama Lightroom'da o an açık katalogda yapılır.
- Yüz tanıma yok; kişiyi değil sahneyi arar.
- Türkçede bazı kelimeleri yanlış anlayabilir; İngilizce deneyin.
- Benzerlik yüzdesi gösterilmez, yalnızca sıra.
- Model değişince bütün katalog yeniden taranır.
- Uygulama Apple imzalı değil (ilk açılışta Open Anyway gerekir).
- Lightroom Classic'in yalnızca 15.6 sürümüyle denendi.

## Destek

Fotora › Ayarlar (⌘,) › Bakım › Tanı raporu › Oluştur. Rapor Masaüstü'ne kaydedilir ve e-posta programınızda destek@getfotora.com'a hazır bir ileti açılır (fotoğraf adı, yol ya da katalog adı içermez); Gönder'e basmanız yeterli.

Yeni sürüm: Fotora › Ayarlar › Bakım › Güncellemeleri denetle (internete yalnız bu düğmeye basınca çıkılır).

Kaldırma: Fotora › Ayarlar › Bakım › Kaldır. Fotoğraflarınıza ve kataloğunuza dokunulmaz.

## Kaynaktan derleme

Xcode komut satırı araçları (Swift 5.9+) gerekir.

```bash
cd uygulama && swift build -c release
./paket/paketle.sh --dmg      # uygulama/paket/Fotora.app ve Fotora-<sürüm>.dmg
```

Klasörler: `uygulama/` Mac uygulaması (SwiftUI) ve çekirdek (`FotoraCore`: model, tarama, dizin, arama); `eklenti/Fotora.lrplugin` Lightroom Classic eklentisi (Lua); `kesif/` modelleri Core ML'e çeviren betikler. Model dosyaları depoda değil; kurulumda `indir.getfotora.com` adresinden iner.

## Lisans

Apache 2.0 ([LICENSE](LICENSE)). Kullanılan model ve kütüphanelerin atıfları [NOTICE](NOTICE) dosyasında. Modeller: Google SigLIP 2 (Apache 2.0). "Fotora" adı ve logosu lisansa dahil değildir.

---

<a id="english"></a>

# Fotora (English)

Search the photos in your Lightroom Classic catalog in everyday language: "someone walking in a misty forest", "woman with a red umbrella". Everything runs on your Mac; your photos are never uploaded. Free and open source (Apache 2.0).

## What it does

- **Text search:** describe the scene you have in mind, in English or Turkish.
- **Find similar:** photos most similar to the selected one (duplicates, other shots of the same place).
- **Find similar groups:** groups photos that are very similar (bursts, duplicates).

Fotora never writes keywords, ratings, flags or colors to your catalog, and never changes or deletes photos. It only adds collections to the "Fotora" collection set.

## Requirements

- Mac with Apple silicon (M1 or later), macOS 14 (Sonoma) or later
- Lightroom Classic (tested with 15.6)
- 4-5 GB free space for the model and the search index (an external disk is fine)
- Internet during setup: the model is downloaded once (2.1 GB or 0.7 GB, depending on the model)

## Installation

1. Download `Fotora-1.0.1.dmg` from [getfotora.com](https://getfotora.com), open it and drag Fotora to the Applications folder.
2. Open Fotora. The app is not signed by Apple, so macOS says it "could not be verified". Close the warning, go to **System Settings › Privacy & Security**, click **Open Anyway** next to "Fotora" and enter your password. You only do this once.
3. Follow the setup window: language, Mac check, privacy, Lightroom plug-in (Fotora installs it; if Lightroom is open, quit and reopen it), model choice and download, scan.
4. The first scan depends on the size of your archive and the speed of your disk; a large archive is scanned overnight. You can keep using Lightroom meanwhile.

If the plug-in doesn't show up in Lightroom: **File › Plug-in Manager** › Fotora › **Enable**, then reopen Lightroom.

## Use

In Lightroom's Library module: **Library › Plug-in Extras**. Menu names follow Fotora's language (see the table above):
**Search in Everyday Language…**, **Find Similar**, **Find Similar Groups…**, **Bring Sorted Results to Front**, **Sync Photo List**.

Tips: describe a scene rather than a single word; filter first with Lightroom's Library Filter, then search "In the photos shown".

## Known limits

- Apple silicon and macOS 14+ only; no Windows, no Intel.
- No search while Lightroom is closed (scanning continues). Search works in the catalog currently open in Lightroom.
- No face recognition; it searches scenes, not people.
- No similarity percentage, only rank.
- Changing the model rescans the whole catalog.
- Not signed by Apple (Open Anyway needed on first launch).
- Tested only with Lightroom Classic 15.6.

## Support

Fotora › Settings (⌘,) › Maintenance › Diagnostic report › Create. The report is saved to your Desktop and a ready email to destek@getfotora.com opens in your mail app (no photo names, paths or catalog names); just press Send.

New version: Fotora › Settings › Maintenance › Check for updates (goes online only when you press it).

Uninstall: Fotora › Settings › Maintenance › Remove. Your photos and catalog are not touched.

## Building from source

Requires the Xcode command line tools (Swift 5.9+): see the commands above.

## License

Apache 2.0 ([LICENSE](LICENSE)). Attributions for the models and libraries are in [NOTICE](NOTICE). Models: Google SigLIP 2 (Apache 2.0). The name "Fotora" and its logo are not covered by the license.

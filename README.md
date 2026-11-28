# Çok Kademeli Stok ve Kapasite

[![Verify](https://github.com/olcayto-akbudak/multi-echelon-inventory/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/olcayto-akbudak/multi-echelon-inventory/actions/workflows/ci.yml)

**Depo adı:** `multi-echelon-inventory` · Python 3.12+ · bağımsız çalışır · dış paket gerekmez.

Mağaza replenishment taleplerini sınırlı merkez kapasitesi ve yoldaki stokla birlikte değerlendirmek.

## Teknik kapsam

Merkez/depo, lead time, stok pozisyonu, adil tahsis. Bu depo çalıştırılabilir bir mühendislik laboratuvarıdır. Ağ erişimi, özel hesap veya gerçek müşteri verisi gerektirmez. Örneklerde kasıtlı hatalar da bulunur; BLOCK, REVIEW veya false sonucu bazı senaryolarda beklenen davranıştır.

## Hızlı başlangıç

Depo kökünde:

```bash
python -m unittest -v
python app.py demo
python app.py demo --input scenario.json --output custom-report.json
```

`sample-report.json` gerçekten çalıştırılmış örnek çıktıdır. Yeniden çalıştırma sonucu `report.json` olur. Zamanlama ölçümleri hariç sabit seed ve girdiyle tekrarlanabilir. Kurulum için `pip install` gerekmez.

## Mimari ve kararlar

İşlem hattı: Supply arrival → store demand → inventory position → unit round robin → pipeline.

Temel varsayım: Günlük deterministik zaman adımı ve seeded sentetik talep; satış kaybı backorder olmaz.

Alan motoru ve komut satırı `app.py`, kabul senaryosu `scenario.json`, sınır ve hata testleri `test_core.py` içindedir. Yapılandırma veri sözleşmesi [data-contract.md](data-contract.md), ayrıntılı akış [architecture.md](architecture.md), işletim adımları [runbook.md](runbook.md) içinde açıklanır.

## Doğrulama ve değerlendirme

Testler yalnız örneğin çalışmasını kontrol etmez; projenin davranışına özgü kabul ve ret koşullarını sınar. Örnek senaryoda gözlenen sonuçlar [results.md](results.md) içinde kayıtlıdır. CI Python 3.12/3.13, Ubuntu/Windows için tanımlıdır; yerel doğrulama Python 3.12 üzerinde yapılmıştır. GitHub'da ilk push sonrasında CI ayrıca çalışmalıdır.

## Sınırlar ve üretime geçiş

Talep korelasyonu, kapasite kesintileri ve optimizasyon dışarıdan eklenmelidir.

Bu sürümde otomatik canlı entegrasyon, kullanıcı kimlik doğrulama, izleme altyapısı ve gerçek veriyle performans garantisi yoktur. İş kuralları sentetik kabul senaryolarıyla görünür hale getirilmiştir. Üretime geçmeden örnek sözleşmeyi gerçek alanlarla eşleyin, aşağıdaki deneyleri uygulayın ve sonuçları sürümleyin.

## Zorlaştırma deneyleri

1. Merkez tedarik kesintisi ve rastgele lead time ekleyin.
2. Mağaza taleplerini korelasyonlu üreterek kapasite darboğazını ölçün.
3. Base-stock politikalarını ortak random stream ile kıyaslayın.
4. Tutma, kayıp satış ve taşıma maliyetlerini hedef fonksiyonuna ekleyin.

## GitHub'a taşıma

```bash
git init
git add .
git commit -m "Initial working analysis laboratory"
git branch -M main
git remote add origin https://github.com/olcayto-akbudak/multi-echelon-inventory.git
git push -u origin main
```

Kendi hesabınıza taşırken `olcayto-akbudak` alanını değiştirin. Hesap bilgisi veya erişim anahtarı kaynak koda koymayın. Çalışan kaynak kod, testler ve teknik belgeler bu depoda yayımlanmıştır.

## Depo yerleşimi

GitHub sürümü dosyaları depo kökünde tutar; `app.py` alan motorunu ve CLI girişini içerir. `test_core.py` doğrudan bu modülü test eder. Belgeler ve örnek veriler aynı kökte yer alır.

## İlgili çalışmalar

- [Satın alma–ödeme süreç madenciliği](https://github.com/olcayto-akbudak/p2p-surec-madenciligi)
- [Süreç uygunluk analizi](https://github.com/olcayto-akbudak/process-conformance-miner)

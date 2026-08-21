 apocalypse mode'a baksana, biz orda bi rag architecture kurduk. lfm 2.5 kullanarak. bunun yerine lfm 2.5 finetune etsem reliable olur mu sence?

Kodun ne yaptığına bakayım önce.

  Ran 19 shell commands

Bir şeyi daha doğrulayayım — benchmark'taki "poisening → hiçbir şey" sonucu ilginç:

  Ran 2 shell commands

Koda ve kendi benchmark'ına baktım. Kısa cevap: hayır, RAG'ı fine-tune ile değiştirme. Ama fine-tune bütçen varsa harcanacak doğru yerler var, sondaki bölümde.

Neden değiştirmemelisin

1. Senin hataların generation'da değil, retrieval'da.

scripts/benchmark-offline-relevance.mjs şu an 168 sorguda şunu ölçüyor (BM25 katmanı, E5 yok):

┌─────────────┬──────────┬──────────┬──────┐
│             │ recall@1 │ recall@5 │ MRR  │
├─────────────┼──────────┼──────────┼──────┤
│ genel       │ 0.55     │ 0.88     │ 0.69 │
├─────────────┼──────────┼──────────┼──────┤
│ typo        │ 0.36     │ 0.82     │ 0.53 │
├─────────────┼──────────┼──────────┼──────┤
│ inflection  │ 0.39     │ 0.79     │ 0.54 │
├─────────────┼──────────┼──────────┼──────┤
│ non-english │ 0.75     │ 0.86     │ 0.80 │
└─────────────┴──────────┴──────────┴──────┘

Kaçırdıkları somut: "infected wound" → wound-infection gelmiyor, "blood spurting leg" → arterial-bleed gelmiyor, "poisening" → hiçbir şey gelmiyor. Doğru pasaj top-k'ya girmiyorsa fine-tune bunu düzeltmez — modeli sadece daha kendinden emin şekilde yanlış yapar. İlk yardım içeriğinde en kötü failure mode tam olarak budur. Şu anki mimaride model kanıt bulamayınca "bu kısmı kapsamıyor" diyebiliyor (offline-rag.js:852); ağırlıklara gömülü bilgide o fren yok.

2. Kapasite tutmuyor. ~304 MB kaynak metin, 251K pasaj, üstüne kullanıcının kurduğu GB'larca ZIM Wikipedia arşivi. 2.6B parametre bunu tutamaz. Fine-tune ezber değil davranış öğretir; tıbbi doz/teknik detayında ezber lazım.

3. Atıf zinciri ölür. Mimarinin asıl güvenlik özelliği bu: [WB-E-…] token → passage_sha256 → emergency-text.html / wikipedia-reader.html lokal reader. Kullanıcı cevabın geldiği paragrafı açıp okuyabiliyor, hiçbir citation canlı web'e gitmiyor. Fine-tuned modelin gösterecek pasajı yok. "Answer only from the supplied offline evidence" denetlenebilir bir invariant; ağırlıktaki bilgi denetlenemez.

4. Güncelleme maliyeti patlar. Corpus şu an transactional güncelleniyor (checeski corpus doğrulanana kadar aktif kalıyor). Fine-tune'da her corpusgüncellemesi = yeniden eğitim + GB'lık ağırlık dağıtımı. Üstelik kullanıcı hangi Wikipedia sürümünü/dilini kurduysa ona göre değişiyor; bu kullanıcı-başına durum ağırlığa gömülemez.

5. Aynı model başka yerlerde de çalışıyor. LiquidAI/LFM2.5-2.6B-ONNX planner/tool-calling tarafında da kullanılıyor (blog'daki benchmark'ların). Domain fine-tune genel yeteneğiçeker ve ikinci bir model indirmesi demek.
                                                                                                                                                                                Fine-tune bütçen varsa nereye harca
                                                                                                                                                                                a) Embedding tarafı — en yüksek getiri. E5 multilingual-e5-small, 384 boyut, ld zamanında hesaplayıp ZIP'te gönderiyorsun. Yani domain-adapted bir E5 = tekseferlik corpus rebuild, kullanıcı tarafında sıfır ek maliyet, sıfır ek indirme. Eğitim verisini de elinde hazır: 168 sorgu fixture'ı + corpus başlıkları + AGE_COHORT_SYNONYMS tablosundan sentetik çift üretilir. Zayıf noktalarına (inflection, typo) doğr

b) Küçük bir LoRA ile "cevap sözleşmesi" — generation değil, disiplin. Citatianıt yokken reddetmek, cevabı sorgunun dilinde vermek, <think> bütçesinitaşırmamak (şu an taşınca kısa evidence ile retry ediyorsun). 1-5k örnek yeter. Bu, bilgi öğretmek değil format ve abstention öğretmek — küçük modellerin fine-tune'dan gerçekten fayda gördüğü yer burası.

c) Ama önce, model'e hiç dokunmadan: typo recall@1 0.36'yı kaldıran şey fine- vakası aslında düpedüz bir bug:

// offline-rag-index.js:98
const stem = value.slice(0, Math.max(4, Math.ceil(value.length / 2)));

"poisening" (9 harf) → ceil(9/2) = 5 → poise*. Ama hedef kelime poisoning; ikisi 4. karakterde ayrılıyor, yani prefix pois olmalıydı. Bir karakter fazla kestiği için relaxed pass
hiçbir şey bulamıyor. FTS5 trigram tokenizer'lı ikincil indeks de bu sınıfı tleden sonralık iş ve ölçülebilir kazanç.

Özet: RAG mimarisi doğru karar, sorunu retrieval katmanında ara. Fine-tune'u n değil, retriever'ı keskinleştirmek ve cevap formatını sabitlemek için kullan.

✻ Baked for 3m 32s
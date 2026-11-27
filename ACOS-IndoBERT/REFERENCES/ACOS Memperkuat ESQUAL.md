# Ya, **ACOS dapat memperkuat pemetaan E-S-QUAL** bank digital Indonesia, tetapi bukti langsungnya masih terbatas.

## 1. Introduction

Analisis Aspect-Category-Opinion-Sentiment (ACOS) paling berdampak pada E-S-QUAL ketika ia mengubah ulasan aplikasi bank digital dari sentimen umum menjadi unit keluhan dan pujian yang bisa dipetakan langsung ke dimensi kualitas layanan seperti efisiensi, pemenuhan, ketersediaan sistem, privasi, reliabilitas, dan respons layanan. E-S-QUAL asli memang dibangun di atas empat dimensi inti—efficiency, fulfillment, system availability, dan privacy—dengan skala pemulihan terpisah untuk responsiveness, compensation, dan contact (Parasuraman et al., 2005). Namun literatur perbankan menunjukkan bahwa pengukuran digital banking jarang berhenti pada empat dimensi itu; studi validasi dan meta-analisis berulang kali menambahkan customer service, website design, reliability, usability, atau security/privacy sebagai struktur yang lebih operasional (Blut, 2016; Blut et al., 2015; Ladhari, 2010; Kaur et al., 2020). Dalam korpus Indonesia, text mining atas review pengguna secara konsisten menemukan bahwa masalah login, autentikasi, kegagalan transaksi, crash, dan lambatnya respons adalah sumber utama sentimen negatif, sedangkan kemudahan penggunaan dan kecepatan transaksi menjadi sumber utama sentimen positif (Tomasaputra & Siallagan, 2025; Ramadhani et al., 2026; Wicaksana & Andryana, 2026; Yekta & Yi, 2025). ACOS relevan tepat di titik ini karena tugasnya mengekstrak aspek, kategori, opini, dan polaritas sekaligus, termasuk aspek dan opini implisit yang sering muncul dalam review nyata (Cai et al., 2021; Zhang et al., 2024; Mao et al., 2024).


Bukti mendukung bahwa ACOS **berpotensi** memperbaiki pemetaan E-S-QUAL untuk bank digital Indonesia, tetapi sebagian besar bukti masih bersifat metodologis dan diagnostik, belum berupa validasi langsung terhadap outcome layanan atau perilaku nasabah. Studi Indonesia yang ada baru kuat pada ABSA dan text mining review, bukan pada implementasi ACOS penuh yang dihubungkan ke konstruk E-S-QUAL terukur (Pardamean et al., 2025; Tomasaputra & Siallagan, 2025; Natalia et al., 2026).
**Figure 1:** Konsensus manfaat ACOS untuk pemetaan E-S-QUAL

## 2. Methods

Sintesis ini menelaah bukti dari lebih dari 220 juta paper yang terindeks di Consensus dari Semantic Scholar, PubMed, dan sumber ilmiah lain, dengan fokus pada tiga gugus: fondasi E-S-QUAL/SERVQUAL, metode ACOS, dan studi ulasan pengguna bank digital Indonesia. Penekanan diberikan pada paper yang benar-benar menghubungkan kualitas layanan elektronik dengan kepuasan atau perilaku pengguna, serta pada paper NLP yang menjelaskan apa yang ditambahkan ACOS dibanding sentimen umum atau ABSA yang lebih sederhana.


**Figure 2:** Strategi pencarian dan penyaringan literatur

Pencarian menggabungkan kata kunci ACOS, ABSA, E-S-QUAL, review aplikasi, bank digital Indonesia, validitas ulasan, dan perilaku konsumen.

## 3. Results

### 3.1 Key Papers

Tiga jangkar korpus ini adalah paper E-S-QUAL asli, paper pengenalan ACOS, dan studi text mining bank digital Indonesia yang memetakan review ke dimensi layanan. Ketiganya memberi kerangka teoritis, struktur ekstraksi, dan konteks aplikasi Indonesia (Parasuraman et al., 2005; Cai et al., 2021; Tomasaputra & Siallagan, 2025).

| Paper | Summary |
|---|---|
| (Parasuraman et al., 2005) | Empat dimensi inti E-S-QUAL (Parasuraman et al., 2005) |
| (Cai et al., 2021) | Formulasi ACOS dengan unsur implisit (Cai et al., 2021) |
| (Tomasaputra & Siallagan, 2025) | Review bank Indonesia ke dimensi layanan (Tomasaputra & Siallagan, 2025) |

**Figure 3:** Paper jangkar E-S-QUAL, ACOS, dan Indonesia

### 3.2 Pemetaan Dimensi

ACOS memberi dampak paling langsung pada **ketepatan pemetaan dimensi**. E-S-QUAL dan turunannya dalam perbankan telah lama bergeser dari empat dimensi asli menuju struktur yang memasukkan reliability, responsiveness, customer service, usability, dan website design (Blut et al., 2015; Sindi, 2024; Zavareh et al., 2012; Raza et al., 2020). Karena itu, keluaran review yang hanya “positif/negatif” terlalu kasar untuk langsung dipakai sebagai skor kualitas layanan.

| Dimensi | Temuan Review Indonesia | Nilai Tambah ACOS | Citations |
|---|---|---|---|
| Efficiency | cepat, mudah, transfer gratis | pisahkan aspek transaksi dari opini emosional | (Tomasaputra & Siallagan, 2025; Zahratussyafitri et al., 2026) |
| Reliability | login gagal, crash, verifikasi error | tautkan gangguan ke kategori reliabilitas spesifik | (Tomasaputra & Siallagan, 2025; Ramadhani et al., 2026) |
| Privacy/Security | autentikasi ketat, rasa aman, isu akses | bedakan proteksi dari friksi akses | (Tomasaputra & Siallagan, 2025; Adiningtyas & Auliani, 2023) |
| Responsiveness | CS lambat, respons buruk | ekstrak opini layanan pasca-gagal | (Tomasaputra & Siallagan, 2025; Meilanda & Rizky, 2026) |
| Fulfillment | transaksi gagal atau selesai akurat | identifikasi keberhasilan janji layanan | (Tomasaputra & Siallagan, 2025; Cristian, 2026) |

Perbedaan utamanya adalah ACOS mengekstrak relasi lengkap, bukan hanya topik kasar. Itu penting karena keluhan seperti “verifikasi wajah gagal terus” atau “saldo terpotong padahal transfer gagal” tidak hanya negatif, tetapi juga menunjuk kategori reliability, privacy/security, atau fulfillment yang berbeda implikasi manajerialnya (Tomasaputra & Siallagan, 2025; Munandar et al., 2024).

### 3.3 Bukti Indonesia

Studi Indonesia yang tersedia masih didominasi oleh sentimen global, topic-based sentiment, atau ABSA tiga aspek. Pada blu, IndoBERT menunjukkan ABSA berbahasa Indonesia sudah feasible dengan akurasi klasifikasi aspek sangat tinggi (Pardamean et al., 2025). Pada BYOND by BSI, aspek fitur dan performa membawa proporsi sentimen negatif tertinggi, terutama terkait login, transaction failures, dan instability (Ramadhani et al., 2026). Pada SeaBank, Jago, dan BNC, efisiensi konsisten paling positif sementara reliability paling negatif, dengan 99,5% keluhan reliabilitas Bank Jago terkonsentrasi pada authentication failures (Tomasaputra & Siallagan, 2025).

Literatur ini menunjukkan **apa yang perlu dipetakan**, tetapi belum banyak yang memakai ACOS penuh. Beberapa studi masih melabeli aspek dari rating atau keyword manual, bukan dari ekstraksi kuadruplet end-to-end (Fachrozi & Tania, 2025; Ramadhani et al., 2026; Casanova et al., 2026). Bahkan studi lintas-aplikasi terbesar masih mengandalkan leksikon otomatis dengan validasi moderat, sehingga noise label tetap menjadi masalah (Wicaksana & Andryana, 2026).

### 3.4 Nilai Tambah Metodologis

ACOS unggul karena ia dirancang untuk menangani aspek dan opini implisit, sementara review nyata sering tidak menyebut target atau evaluasi secara eksplisit (Cai et al., 2021; Cai et al., 2025). Ini penting di banking reviews, karena kalimat seperti “ribet banget setelah update” atau “bagus sih, tapi susah masuk” sering memerlukan inferensi kategori sebelum bisa dipetakan ke E-S-QUAL.

| Fitur | ABSA Biasa | ACOS | Citations |
|---|---|---|---|
| Output | aspek + sentimen | aspek + kategori + opini + sentimen | (Zhang et al., 2024; Cai et al., 2021) |
| Unsur implisit | sering diabaikan | ditangani eksplisit | (Cai et al., 2021) |
| Kesesuaian ke E-S-QUAL | perlu interpretasi manual | lebih siap dipetakan | (Zhang et al., 2024; Mao et al., 2024) |
| Tantangan | lebih sederhana | akurasi masih moderat | (Cai et al., 2021; Zhang et al., 2024) |

Kemajuan model ACOS terus terjadi—dari Extract-Classify-ACOS ke model generatif dan grid tagging—tetapi tugas ini tetap sulit, terutama untuk implicit opinion dan domain shift (Cai et al., 2021; Peper & Wang, 2022; Zhu et al., 2023; Cai et al., 2025).

### Results Timeline

Perkembangan riset bergerak dari skala layanan ke ekstraksi opini terstruktur.
- **2005**
  - 1 paper: (Parasuraman et al., 2005)
- **2010**
  - 1 paper: (Ladhari, 2010)
- **2012**
  - 1 paper: (Zavareh et al., 2012)
- **2015**
  - 1 paper: (Blut et al., 2015)
- **2016**
  - 1 paper: (Blut, 2016)
- **2020**
  - 2 papers: (Kaur et al., 2020; Raza et al., 2020)
- **2021**
  - 1 paper: (Cai et al., 2021)
- **2023**
  - 1 paper: (Adiningtyas & Auliani, 2023)
- **2024**
  - 3 papers: (Zhang et al., 2024; Mao et al., 2024; Sindi, 2024)
- **2025**
  - 3 papers: (Tomasaputra & Siallagan, 2025; Yekta & Yi, 2025; Pardamean et al., 2025)
- **2026**
  - 5 papers: (Ramadhani et al., 2026; Wicaksana & Andryana, 2026; Natalia et al., 2026; Zahratussyafitri et al., 2026; Meilanda & Rizky, 2026)
Trennya jelas: SERVQUAL memberi dasar layanan umum, E-S-QUAL menyesuaikannya ke kanal digital, lalu ABSA/ACOS memindahkan pengukuran ke jejak teks pengguna. Pergeseran ini membuat evaluasi layanan lebih real-time, tetapi juga memperbesar masalah validitas label, bias platform, dan ketahanan lintas domain (Parasuraman et al., 1988; Parasuraman et al., 2005; Cai et al., 2025; Hua et al., 2024).
**Figure 4:** Lintasan riset; penanda besar berarti lebih banyak sitasi

### Top Contributors

Berdasarkan korpus ini, **A. Parasuraman**, **Rui Xia**, dan **Hongjie Cai** paling menonjol sebagai jangkar konsep layanan dan ekstraksi ACOS, sedangkan *Journal of Retailing*, *Journal of Service Research*, dan venue ACL paling sering muncul sebagai sumber fondasional (Parasuraman et al., 2005; Cai et al., 2021; Blut et al., 2015).

| Type | Name | Papers |
|------|------|--------|
| Author | A. Parasuraman | (Parasuraman et al., 2005; Parasuraman et al., 1988; Zeithaml et al., 2002) |
| Author | Rui Xia | (Cai et al., 2021; Cai et al., 2025) |
| Author | Hongjie Cai | (Cai et al., 2021; Cai et al., 2025) |
| Journal | *Journal of Retailing* | (Blut, 2016; Blut et al., 2015; Wolfinbarger & Gilly, 2003) |
| Journal | *Journal of Service Research* | (Parasuraman et al., 2005) |
| Journal | *Findings of ACL* | (Peper & Wang, 2022; Zhang et al., 2024) |

**Figure 5:** Penulis dan jurnal paling sering muncul

## 4. Discussion

Secara substantif, dampak utama ACOS pada E-S-QUAL di bank digital Indonesia adalah **diagnostik yang lebih tajam**, bukan bukti kausal bahwa ACOS sendiri meningkatkan kepuasan atau loyalitas. Bukti Indonesia sudah kuat bahwa kualitas layanan digital memengaruhi kepuasan dan penggunaan, dengan service quality, system quality, dan information quality menaikkan satisfaction, dan satisfaction menjadi prediktor terkuat actual usage (Wardani et al., 2026). Bukti juga kuat bahwa kualitas layanan elektronik dapat mendorong e-loyalty secara langsung atau melalui e-satisfaction, walau jalurnya tidak selalu seragam antarbank dan konteks (Rezeki et al., 2023; Cristian, 2026).

Di sisi metodologis, ACOS memberi bahasa perantara antara review mentah dan konstruk E-S-QUAL yang sebelumnya diukur lewat survei. Itu membuat bank bisa memantau fulfillment, reliability, privacy, atau responsiveness secara lebih granular dan hampir real-time daripada menunggu survei berkala (Sari et al., 2018; Oh & Kim, 2022; Divasaputra & Hidayat, 2026). Tetapi korpus ini juga menunjukkan keterbatasan penting: banyak studi Indonesia memakai data satu platform, label otomatis berbasis rating atau leksikon, dan belum punya dataset ACOS berbahasa Indonesia yang mapan (Mulyanto et al., 2025; Wicaksana & Andryana, 2026; Natalia et al., 2026). Bahkan pada literatur ACOS global, exact-match F1 masih relatif rendah dan implicit cases tetap menjadi bagian tersulit (Cai et al., 2021; Zhang et al., 2024).

| Claim | Evidence Strength | Reasoning | Papers |
|---|---|---|---|
| ACOS **memperkaya pemetaan E-S-QUAL** dari review pengguna | Evidence strength: Moderate (7/10) | Dasar konseptual kuat dan cocok dengan kebutuhan pemetaan dimensi digital | (Cai et al., 2021; Zhang et al., 2024; Tomasaputra & Siallagan, 2025) |
| **Reliability dan authentication** adalah titik nyeri utama bank digital Indonesia | Evidence strength: Strong (8/10) | Konsisten di banyak studi review lintas bank dan metode | (Tomasaputra & Siallagan, 2025; Mulyanto et al., 2025; Zahratussyafitri et al., 2026; Meilanda & Rizky, 2026) |
| E-S-QUAL **mempengaruhi kepuasan** dan sering berlanjut ke penggunaan atau loyalitas | Evidence strength: Strong (8/10) | Didukung survei Indonesia dan lintas negara | (Wardani et al., 2026; Rezeki et al., 2023; Gautam & Sah, 2023; Mwiya et al., 2022) |
| ACOS **sudah terbukti** meningkatkan outcome perilaku nasabah Indonesia | Evidence strength: Weak (2/10) | Belum ada validasi langsung dari kuadruplet ke loyalitas, churn, atau continuance | (Natalia et al., 2026; Ramadhani et al., 2026; Cristian, 2026) |
| Label review otomatis sering **membatasi validitas** inferensi layanan | Evidence strength: Moderate (5/10) | Masalah muncul lintas studi Indonesia | (Wicaksana & Andryana, 2026; Casanova et al., 2026) |

**Figure 6:** Klaim utama dan kekuatan evidensinya

## 5. Conclusion

ACOS memberi dampak paling nyata pada E-S-QUAL dengan membuat ulasan pengguna bank digital Indonesia lebih dapat diterjemahkan menjadi dimensi layanan yang bisa ditindaklanjuti. Dampaknya paling kuat pada identifikasi reliabilitas, autentikasi, fulfillment, dan responsiveness, karena justru di area inilah keluhan pengguna paling sering terkonsentrasi (Tomasaputra & Siallagan, 2025; Ramadhani et al., 2026; Meilanda & Rizky, 2026). Namun bukti langsung bahwa implementasi ACOS penuh memperbaiki loyalitas atau penggunaan bank digital Indonesia masih belum tersedia.

### Research Gaps

Cakupan bukti saat ini berat pada sentimen dan ABSA aplikasi, tetapi jauh lebih tipis pada pemetaan kuadruplet penuh ke konstruk kualitas layanan dan outcome perilaku. Kesenjangan paling besar ada pada integrasi tiga hal sekaligus: dataset Indonesia yang beranotasi ACOS, pemetaan eksplisit ke dimensi E-S-QUAL, dan validasi terhadap kepuasan atau continuance intention (Natalia et al., 2026; Cai et al., 2025; Wardani et al., 2026).

| | Indonesia | Banking | Implicit Cases | Behavior | Validation |
|---|---|---|---|---|---|
| E-S-QUAL |  |  |  |  |  |
| ABSA Reviews |  |  |  |  |  |
| ACOS Models |  |  |  |  |  |
| Satisfaction |  |  |  |  |  |
| Loyalty |  |  |  |  |  |
Studi Indonesia sudah cukup banyak pada review banking dan sentiment classification, tetapi hampir tidak ada yang menghubungkan implicit aspect/opinion extraction ke validasi konstruk layanan (Ramadhani et al., 2026; Natalia et al., 2026). Kesenjangan ini bertahan karena tradisi NLP mengejar akurasi ekstraksi, sedangkan tradisi pemasaran/perbankan mengejar validitas konstruk dan perilaku, sehingga keduanya jarang bertemu dalam desain studi yang sama (Cai et al., 2025; Blut, 2016; Rezeki et al., 2023).

### Open Research Questions

Pertanyaan berikut paling penting untuk membawa ACOS dari alat diagnosis ke alat manajemen kualitas layanan bank digital.

| Question | Why |
|---|---|
| **Dapatkah kuadruplet ACOS pada review bank digital Indonesia dipetakan secara andal ke dimensi E-S-QUAL yang dimodifikasi?** | Ini menentukan apakah keluaran NLP bisa dipakai sebagai ukuran layanan, bukan hanya ringkasan opini. |
| **Apakah lonjakan kuadruplet negatif pada autentikasi dan reliabilitas memprediksi kepuasan, usage, atau churn?** | Ini menguji nilai prediktif ACOS terhadap outcome perilaku yang benar-benar penting bagi bank. |
| **Bagaimana code-mixing, slang, dan opini implisit Indonesia memengaruhi akurasi ACOS di domain perbankan?** | Review Indonesia sangat informal, sehingga error ekstraksi bisa langsung mendistorsi prioritas perbaikan layanan. |

Kesimpulannya, ACOS **berdampak besar sebagai alat pemetaan dan diagnosis E-S-QUAL**, tetapi di bank digital Indonesia ia masih merupakan agenda implementasi dan validasi, bukan konsensus empiris yang sudah tuntas.
 
_These search results were found and analyzed using Consensus, an AI-powered search engine for research. Try it at https://consensus.app. © 2026 Consensus NLP, Inc. Personal, non-commercial use only; redistribution requires copyright holders’ consent._
 
## References
 
Adiningtyas, H., & Auliani, A. S. (2023). Text Mining for Customer Experience Mobile Banking Analysis. *International Conference on Advanced Information Scientific Development (ICAISD)*, 162-165. https://doi.org/10.5220/0012445800003848
 
Blut, M. (2016). E-Service Quality: Development of a Hierarchical Model. *Journal of Retailing, 92*, 500-517. https://doi.org/10.1016/j.jretai.2016.09.002
 
Blut, M., Chowdhry, N., Mittal, V., & Brock, C. (2015). E-Service Quality: A Meta-Analytic Review. *Journal of Retailing, 91*, 679-700. https://doi.org/10.1016/j.jretai.2015.05.004
 
Cai, H., Xia, R., & Yu, J. (2021). Aspect-Category-Opinion-Sentiment Quadruple Extraction with Implicit Aspects and Opinions. *Proceedings of the 59th Annual Meeting of the Association for Computational Linguistics and the 11th International Joint Conference on Natural Language Processing (Volume 1: Long Papers)*, 340-350. https://doi.org/10.18653/v1/2021.acl-long.29
 
Cai, H., Song, N., Wang, Z., Xie, Q., Zhao, Q., Li, K., Wu, S., Liu, S., H., Yu, J., & Xia, R. (2025). MEMD-ABSA: a multi-element multi-domain dataset for aspect-based sentiment analysis. *Language Resources and Evaluation, 59*, 2501-2529. https://doi.org/10.1007/s10579-025-09820-9
 
Casanova, M. P., Meiriza, A., Tania, K. D., Oktadini, N. R., & Kurniawan, D. (2026). Comparative Sentiment Analysis of Digital Banking Reviews Using Knowledge Discovery IndoBERT. *Journal of Applied Informatics and Computing, 10*, 1253-1262. https://doi.org/10.30871/jaic.v10i2.12436
 
Cristian, N. (2026). Does Customer Satisfaction Mediate the Relationship Between E-Service Quality and Customer Loyalty? myBCA Users Case. *International Journal of Management Science and Information Technology, 6*, 1329-1339. https://doi.org/10.35870/ijmsit.v6i2.7463
 
Divasaputra, P., & Hidayat, D. S. (2026). Hybrid RoBERTa-BERTopic Sentiment Analysis for Information Governance at PT Bank Central Asia Tbk. *Jurnal Tekno Kompak, 20*, 762-775. https://doi.org/10.33365/jtk.v20i2.2012
 
Fachrozi, M. A., & Tania, K. D. (2025). COMPARISON OF NAÏVE BAYES, SVM, K-NN, DECISION TREE, AND RANDOM FOREST IN SENTIMENT ANALYSIS BASED ON SEABANK APPLICATION ASPECTS. *JURTEKSI (Jurnal Teknologi dan Sistem Informasi), 12*, 69-80. https://doi.org/10.33330/jurteksi.v12i1.4189
 
Gautam, D. K., & Sah, G. K. (2023). Online Banking Service Practices and Its Impact on E-Customer Satisfaction and E-Customer Loyalty in Developing Country of South Asia-Nepal. *SAGE Open, 13*. https://doi.org/10.1177/21582440231185580
 
Hua, Y. C., Denny, P. C., Wicker, J. S., & Taškova, K. (2024). A systematic review of aspect-based sentiment analysis: domains, methods, and trends. *Artificial Intelligence Review, 57*, 296. https://doi.org/10.1007/s10462-024-10906-z
 
Kaur, B., Kaur, J., Pandey, S. K., & Joshi, S. K. (2020). E-service Quality: Development and Validation of the Scale. *Global Business Review, 24*, 953-971. https://doi.org/10.1177/0972150920920452
 
Ladhari, R. (2010). Developing e-service quality scales: A literature review. *Journal of Retailing and Consumer Services, 17*, 464-477. https://doi.org/10.1016/j.jretconser.2010.06.003
 
Mao, Y., Liu, Q., & Zhang, Y. (2024). Sentiment analysis methods, applications, and challenges: A systematic literature review. *Journal of King Saud University - Computer and Information Sciences, 36*, 102048-102048. https://doi.org/10.1016/j.jksuci.2024.102048
 
Meilanda, Y., & Rizky, F. (2026). Analisis Sentimen Nasabah Terhadap Pengguna M-Banking Raya Indonesia Menggunakan Metode Naïve Bayes Berbasis NLP. *Jurnal Informatika Dan Tekonologi Komputer (JITEK), 6*, 357-368. https://doi.org/10.55606/jitek.v6i2.11282
 
Mulyanto, S., Yonia, D. L., Situmorang, K. L., & Sutejo, B. (2025). Sentiment Classification of Livin’ by Mandiri Reviews in Indonesia Using LSTM for Digital Banking Service Improvement. *Jurnal Ekonomi Kreatif dan Manajemen Bisnis Digital, 4*, 141-153. https://doi.org/10.55047/jekombital.v4i1.1011
 
Munandar, D., Afdal, M., Zarnelly, Z., & Novita, R. (2024). Analisis Sentimen Ulasan Pengguna Aplikasi Mobile Banking Menggunakan Algoritma K-Nearest Neighbor. *Jurnal Teknologi Sistem Informasi dan Aplikasi, 7*, 1309-1318. https://doi.org/10.32493/jtsi.v7i3.41409
 
Mwiya, B., Katai, M., Bwalya, J., Kayekesi, M., Kaonga, S., Kasanda, E., Munyonzwe, C., Kaulung’ombe, B., Sakala, E., Muyenga, A., & Mwenya, D. (2022). Examining the effects of electronic service quality on online banking customer satisfaction: Evidence from Zambia. *Cogent Business & Management, 9*, 2143017. https://doi.org/10.1080/23311975.2022.2143017
 
Natalia, B., Sunaryono, D., & Purwananto, Y. (2026). Hybrid IndoBERT–LLaMA for Aspect-based Sentiment Analysis of Indonesian Mobile Banking Reviews. *International Conference on Computing Methodologies and Communication (ICCMC)*, 2002-2007. https://doi.org/10.1109/iccmc69250.2026.11624719
 
Oh, Y. K., & Kim, J.-M. (2022). What Improves Customer Satisfaction in Mobile Banking Apps? An Application of Text Mining Analysis. *ASIA MARKETING JOURNAL, 23*. https://doi.org/10.53728/2765-6500.1581
 
Parasuraman, A., Zeithaml, V. A., & Malhotra, A. (2005). E-S-QUAL: A Multiple-Item Scale for Assessing Electronic Service Quality. *Journal of Service Research, 7*, 213-233. https://doi.org/10.1177/1094670504271156
 
Parasuraman, A., Berry, L. L., & Zeithaml, V. A. (1988). SERVQUAL: A multiple-Item Scale for measuring consumer perceptions of service quality. *Zenodo (CERN European Organization for Nuclear Research), 64*, 12-37. https://doi.org/10.5281/zenodo.14579729
 
Pardamean, R. K., Bunyamin, B., & Hasmawati, H. (2025). Aspect-Based Sentiment Analysis of blu Application Reviews Using IndoBERT. *International Conference on Data Science and Geoinformatics (ICDSG)*, 37-42. https://doi.org/10.1109/icdsg67714.2025.11381388
 
Peper, J. J., & Wang, L. (2022). Generative Aspect-Based Sentiment Analysis with Contrastive Learning and Expressive Structure. *Findings of the Association for Computational Linguistics: EMNLP (Findings of EMNLP), abs/2211.07743*, 6089-6095. https://doi.org/10.18653/v1/2022.findings-emnlp.451
 
Ramadhani, M. N., Tania, K. D., & Afrina, M. (2026). Knowledge Discovery in Sharia Mobile Banking Reviews Using Aspect-Based Sentiment Analysis and Machine Learning. *Journal of Applied Informatics and Computing, 10*, 640-650. https://doi.org/10.30871/jaic.v10i1.11753
 
Raza, S. A., Umer, A., Qureshi, M. A., & Dahri, A. S. (2020). Internet banking service quality, e-customer satisfaction and loyalty: the modified e-SERVQUAL model. *The TQM Journal, 32*, 1443-1466. https://doi.org/10.1108/tqm-02-2020-0019
 
Rezeki, R. M., Majid, S. A. M., & Kassim, S. (2023). The effect of e-service quality on e-loyalty of Islamic banking customers: Does e-satisfaction act as mediator?. *Jurnal Ekonomi & Keuangan Islam, 9*, 228-245. https://doi.org/10.20885/jeki.vol9.iss2.art6
 
Sari, P. K., Alamsyah, A., & Wibowo, S. (2018). Measuring e-Commerce service quality from online customer review using sentiment analysis. *Journal of Physics Conference Series, 971*, 012053-012053. https://doi.org/10.1088/1742-6596/971/1/012053
 
Sindi, E. (2024). DEVELOPMENT OF E-SERVQUAL DIMENSIONS FOR BANKING. *Praxis Jurnal Sains Teknologi Masyarakat dan Jejaring, 6*, 178-194. https://doi.org/10.24167/praxis.v6i2.11630
 
Tomasaputra, D., & Siallagan, M. (2025). Enhancing Digital Banking Experience Through Text Mining of e-Service Reviews in Indonesia. *EKONOMIS Journal of Economics and Business, 9*, 1080-1080. https://doi.org/10.33087/ekonomis.v9i2.2653
 
Wardani, R. T. I., Astuti, E. S., Sunarti, S., & Iqbal, M. (2026). Explaining Post-Adoption Mobile Banking Usage in Indonesia Using an Integrated Technology Acceptance Model and IS Success Model: Evidence from PLS-SEM. *International Journal of Environment Engineering and Education, 8*, 138-155. https://doi.org/10.55151/ijeedu.v8i1.372
 
Wicaksana, A. P., & Andryana, S. (2026). Sentiment Analysis of Indonesian Mobile Banking Reviews on Google Play Store in 2025: A Comparison of Machine Learning Algorithms. *Jurnal Informatika, 13*, 113-128. https://doi.org/10.31294/informatika.v13i2.13512
 
Wolfinbarger, M. F., & Gilly, M. C. (2003). eTailQ: dimensionalizing, measuring and predicting etail quality. *Journal of Retailing, 79*, 183-198. https://doi.org/10.1016/s0022-4359(03)00034-4
 
Yekta, A., & Yi, W. H. (2025). Banking on Feedback: Text Analysis of Mobile Banking iOS and Google App Reviews. *arXiv, abs/2503.11861*. https://doi.org/10.48550/arxiv.2503.11861
 
Zahratussyafitri, Z., Hartomo, K. D., & Nataliani, Y. (2026). Analysis of Banking Application Reviews Using a Topic-based Sentiment Analysis Approach with Rule-based Lexicon and LDA. *International Journal of Advances in Data and Information Systems, 7*, 546-556. https://doi.org/10.59395/ijadis.v7i2.1548
 
Zavareh, F. B., Ariff, M. S. M., Jusoh, A., Zakuan, N., Bahari, A. Z., & Ashourian, M. (2012). E-Service Quality Dimensions and Their Effects on E-Customer Satisfaction in Internet Banking Services. *Procedia - Social and Behavioral Sciences, 40*, 441-445. https://doi.org/10.1016/j.sbspro.2012.03.213
 
Zeithaml, V. A., Parasuraman, A., & Malhotra, A. (2002). Service Quality Delivery through Web Sites: A Critical Review of Extant Knowledge. *Journal of the Academy of Marketing Science, 30*, 362-375. https://doi.org/10.1177/009207002236911
 
Zhang, H., Cheah, Y., Alyasiri, O. M., & An, J. (2024). Exploring aspect-based sentiment quadruple extraction with implicit aspects, opinions, and ChatGPT: a comprehensive survey. *Artificial Intelligence Review, 57*, 17. https://doi.org/10.1007/s10462-023-10633-x
 
Zhang, W., Deng, Y., Liu, B., Pan, S. J., & Bing, L. (2024). Sentiment Analysis in the Era of Large Language Models: A Reality Check. *Findings of the Association for Computational Linguistics: NAACL*, 3881-3906. https://doi.org/10.18653/v1/2024.findings-naacl.246
 
Zhu, L., Bao, Y., Xu, M., Li, J., Zhu, Z., & Kong, X. (2023). Aspect sentiment quadruple extraction based on the sentence-guided grid tagging scheme. *World Wide Web, 26*, 3303-3320. https://doi.org/10.1007/s11280-023-01185-9
 

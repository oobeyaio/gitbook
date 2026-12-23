---
hidden: true
icon: trophy
---

# Gamification (Oyunlaştırma)

Gamification, mühendislik KPI'larını dostça bir lige dönüştürür. Takımlar ya da kişiler her turda puan kazanır, kuralları herkes görür ve ilerlemeyi kutlamak kolaylaşır.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2Fu8xR4ItCHDMYgo7LW23K%2Fgam-leaderboard.png?alt=media&#x26;token=9e79ba01-3917-45bb-b193-72a3f0cba6cc" alt="Bir lig: son turların puanlarıyla Leaderboard"><figcaption><p>Bir lig: son turların puanlarıyla Leaderboard</p></figcaption></figure>

## Lig Türünü Seçin

|                         | **Takım ligi (Team)**                                                                   | **Bireysel lig (Individual)**                                                                                                                                                       |
| ----------------------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Kim puan kazanır**    | Takımlar                                                                                | Geliştiriciler                                                                                                                                                                      |
| **Önce ne gerekir**     | Her takım için bir [Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards) | **Individual Scorecard** özelliğinin açık olması ve kişilerin [hesaplarının bağlı](https://docs.oobeya.io/scorecards/adding-a-related-account-information-to-oobeya-profile) olması |
| **KPI'lar**             | Teslimat (DORA) ve semptomlar dahil tüm kategoriler                                     | Tek kişi için ölçülebilen KPI'lar: kod inceleme, geliştirme, kişiye atanmış işler                                                                                                   |
| **Kim görebilir**       | Ligdeki takımların üyeleri ve liderleri                                                 | Katılımcılar ve takımlarının liderleri                                                                                                                                              |
| **Ne zaman uygun**      | Takımın birlikte çalışma ve teslimat biçimini iyileştirmek istediğinizde                | Bir grup, kod inceleme ya da yardımlaşma gibi bir alışkanlık kazanmak istediğinde                                                                                                   |
| **Kurulum (İngilizce)** | [Gamification for Teams](https://docs.oobeya.io/gamification/gamification-for-teams)    | [Gamification for Individuals](https://docs.oobeya.io/gamification/gamification-for-individuals)                                                                                    |

{% hint style="success" %}
**Kararsız mısınız?** Takım ligiyle başlayın. İyi teslimat takım işidir ve takım, sonucu birlikte iyileştirebilir.
{% endhint %}

## Temel Kavramlar

| Terim                             | Anlamı                                                                                     |
| --------------------------------- | ------------------------------------------------------------------------------------------ |
| **League (Lig)**                  | Kendi adı, katılımcıları, KPI'ları ve tarihleri olan yarışma.                              |
| **Round (Tur)**                   | Bir puanlama dönemi: bir hafta, iki hafta ya da bir ay.                                    |
| **KPI**                           | Ölçülen değer. Otomatik KPI'lar bağlı araçlarınızdan gelir. Manuel KPI'ları hakem puanlar. |
| **Scoring rule (Puan kuralı)**    | Bir sınır ve puanı. Örnek: Code Review Cycle Time 1 günün altındaysa 5 puan.               |
| **Referee (Hakem)**               | Her turu kontrol eden, manuel KPI'ları puanlayan ve puanları onaylayan kişi.               |
| **League Admin (Lig yöneticisi)** | Ligin ayarlarını yöneten kişi.                                                             |

## Nasıl Çalışır?

1. Gamification Admin ligi oluşturur: KPI'lar, puan kuralları, katılımcılar ve hakemler.
2. Oobeya turları oluşturur ve her tur bittikten kısa süre sonra puanları hesaplar.
3. Hakem turu kontrol eder ve onaylar.
4. Onaylanan puanlar Leaderboard'da görünür.

**Turun puanı,** tüm KPI'ların puanlarının toplamıdır. **Ligin puanı,** onaylanan tüm turların toplamıdır.

{% hint style="info" %}
**KPI'ların çoğu, turun sonuna kadarki son 30 güne bakar.** Haftalık ligde de böyledir. Bu yüzden bir iyileşme puanlara adım adım yansır: haftalık ligde dört beş, iki haftalık ligde iki üç tur sürer. Bazı KPI'lar bunun yerine son 5 sprinti ya da güncel genel değeri kullanır. Hakemler, turu kontrol ederken her KPI'ın dönemini **Scoring** sütununda görür.
{% endhint %}

**Veri yoksa ne olur?**

* Katılımcının bu KPI için veri kaynağı yoksa KPI puana katılmaz. Sıfır sayılmaz.
* Kaynak bağlı ama hiç hareket yoksa, Pull Request Count gibi sayım yapan bazı KPI'lar en düşük kuralın puanını alır.

## Lig Oluşturma

**Engagement > Gamification > League Management** sayfasında **New League** düğmesine tıklayın. Bunun için Gamification Admin, Admin ya da Super Admin rolü gerekir. **Choose a League Type** ekranı gelirse lig türünü seçin.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FxgqtDoecVIDUXfU5YWqd%2Fgam-choose-type.png?alt=media&#x26;token=92b440ca-af64-4001-9652-f439ceab3a89" alt="Lig türünü seçin"><figcaption><p>Lig türünü seçin</p></figcaption></figure>

| Adım                                         | Ne yapılır                                                                                                                                                                                                                                     |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. League Setup**                          | Lig adı, 1 ile 5 arasında hakem, puanlama aralığı (haftalık, iki haftalık, aylık) ve başlangıç tarihi. Açıklama, lig yöneticileri, bitiş tarihi ve logo isteğe bağlıdır. Bitiş tarihi, başlangıçtan en az 28, en fazla 365 gün sonra olabilir. |
| **2. Metric Selection**                      | KPI'ları işaretleyin ve **>** okuna tıklayın. Takım liginde dört ile altı, bireysel ligde üç ile beş KPI yeterlidir.                                                                                                                           |
| **3. KPI Scoring**                           | Hazır puan kurallarını kullanın ya da kendi sınırlarınızı girin. Hiçbir kuralın kapsamadığı değer 0 puan alır.                                                                                                                                 |
| **4. Manual KPIs**                           | İsteğe bağlı. Hakemin her turda elle puanladığı KPI'lar.                                                                                                                                                                                       |
| **5. Team Selection / Individual Selection** | Takımları ya da kişileri işaretleyin ve **>** okuna tıklayın. Team Scorecard'ı olmayan takımlar ve aktif olmayan kişiler lige alınmaz, ekranda uyarı çıkmaz.                                                                                   |
| **6. Final Review**                          | Kontrol edin ve **Done** düğmesine tıklayın. Lig yaklaşık bir dakika sonra **Active** olur.                                                                                                                                                    |

{% hint style="warning" %}
**Sonradan değiştirilemez:** lig türü, puanlama aralığı ve başlangıç tarihi.
{% endhint %}

## Ligi Okuma

**Engagement > Gamification > Leagues** sayfasını açın.

* **Position Over Time:** her turdaki sıra. Yalnızca o turun puanına bakar, bu yüzden Leaderboard'dan farklı olabilir.
* **Leaderboard:** **Point**, onaylanan tüm turların toplamıdır. **Last Points**, en fazla beş son turu gösterir. Oklar her turu bir öncekiyle karşılaştırır.
* **KPI Trend:** turlara göre puanlar. Bir KPI seçip **Show Points** anahtarını kapatırsanız gerçek değerleri görürsünüz.
* **KPIs applied in this league:** ligin kural kitabı. Sınırları ve puanları görmek için **+** işaretine tıklayın.
* **Last 10 Rounds:** onaylanan ve onay bekleyen turlar. Bir tura tıklayınca her KPI'ın değerini ve puanını görürsünüz.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FyW3ypCZ7Swm5t9pLZAHn%2Fgam-round-detail.png?alt=media&#x26;token=3ee42004-c42e-4c3e-9dd8-165c3920a3b7" alt="Bir tur: değerler, puanlar ve bir KPI&#x27;ın sınırları"><figcaption><p>Bir tur: değerler, puanlar ve bir KPI'ın sınırları</p></figcaption></figure>

## Tur Yönetimi

Puanlar ancak hakem turu onayladıktan sonra geçerli olur. Bekleyen tur için kimseye bildirim gitmez, bu yüzden kontrol için sabit bir gün belirleyin.

1. **League Management** sayfasında ligin yanındaki **Rounds** düğmesine tıklayın.
2. En eski bekleyen turda **View Scores** düğmesine tıklayın. Turlar sırayla onaylanır.
3. Manuel KPI'lara puan verin, gerekirse hesaplanan puanı düzeltin ve her satırda **Update** düğmesine tıklayın.
4. **Approve** ile onaylayın.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FCfpU2Sc9qiksJrdBpg6f%2Fgam-rounds-check.png?alt=media&#x26;token=6e2d8eb0-daf9-40d8-a261-923350321190" alt="Confirm Team Points: her KPI&#x27;ın değeri ve puanı"><figcaption><p>Confirm Team Points: her KPI'ın değeri ve puanı</p></figcaption></figure>

{% hint style="warning" %}
**Recalculate, bu turda yaptığınız puan düzeltmelerini siler.** Bu yüzden önce yeniden hesaplayın, sonra düzeltin. Manuel KPI puanlarını da yeniden kontrol edin.
{% endhint %}

Onaylanmış bir turu yeniden açmak için **Rounds** listesinde **State** filtresinden **Approved** seçin ve **Edit Round** düğmesine tıklayın. Tur yeniden onaylanana kadar puanları Leaderboard'dan çıkar. Ayrıntılar için: [Manage Rounds](https://docs.oobeya.io/gamification/manage-rounds) (İngilizce).

## Yetkilendirme

| İşlem                                          | Kim yapabilir                                                                              |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Lig oluşturma                                  | Gamification Admin, Admin, Super Admin                                                     |
| Ligi güncelleme ya da silme                    | Ligin yöneticileri ve ligi oluşturan kişi (Gamification Admin rolüyle), Admin, Super Admin |
| Puan verme ya da değiştirme                    | Ligin hakemleri                                                                            |
| Turu onaylama, yeniden hesaplama, yeniden açma | Ligin hakemleri, Admin, Super Admin                                                        |

**Gamification Admin** rolü onay yetkisi vermez. Aynı kişi onay da verecekse onu ligin hakemi olarak ekleyin.

## Sağlıklı Bir Lig İçin Öneriler

* **Tek bir alışkanlık seçin.** Çok fazla KPI olursa kimse neye odaklanacağını bilemez.
* **Miktarı değil, alışkanlığı ödüllendirin.** Hızlı kod inceleme, yüksek commit sayısından daha iyi bir hedeftir.
* **Ulaşılabilir sınırlar koyun.** Orta kuralı bugünkü değerlere yakın tutun.
* **Kuralları önceden paylaşın.** KPI'ları, sınırları ve hakemleri ilk turdan önce anlatın.
* **İlerlemeyi kutlayın.** Yalnızca birinciyi değil, en çok gelişeni de anın.
* **Oyun olarak kalsın.** Lig puanlarını maaş ya da performans değerlendirmesinde kullanmayın.

# alpbw.github.io

- `app-ads.txt`: AdMob doğrulaması. Silme, değiştirme.
- `index.html`: geliştirici sitesi.
- `tsukiyo-ads.json`: Tsukiyo reklam ayarları (sürüm 1.7 ve sonrası).

## tsukiyo-ads.json nasıl değiştirilir
Dosyayı aç, kalem simgesine bas, değeri değiştir, **Commit changes** de. Oyunlar yeni ayarı açılışta ve 15 dakikada bir okur.

| Alan | Anlamı |
|---|---|
| `dailyLimitsActive` | `true`: günlük sınırlar sayılır. `false`: günlük sınır yok (sandık zaten hariç) |
| `goldBoost` | Altın artışı reklamı |
| `freeGold` | Bedava altın reklamı |
| `bossTime` | Boss için ek süre reklamı |
| `interstitial` | Savaştan menüye dönünce çıkan geçiş reklamı |
| `enabled` | `true`: açık, `false`: kapalı |
| `dailyLimit` | Oyuncu başına günlük en fazla reklam |
| `waitMinutes` | Aynı reklamı tekrar izlemek için bekleme (dakika) |
| `firstAfterMinutes` | Oyun açıldıktan sonra ilk geçiş reklamına kadar süre |
| `everyMinutes` | İki geçiş reklamı arası en az süre (1'in altına inmez) |
| `afterRewardedMinutes` | Ödüllü reklamdan sonra geçiş reklamı çıkmayan süre |
| `perHour` | Saatte en fazla geçiş reklamı |

Sandık reklamı burada yok: her sandıkta 2 reklam, günlük sınır yok.
Virgülleri ve tırnakları silme; dosya bozulursa oyun son çalışan ayarı kullanır.

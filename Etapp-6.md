## Jõudlustestid

[Link to test](https://app.loadimpact.com/k6/anonymous/ca9803497bdb443f82ae7e0b97f8ed47)

Veeebilehe jõudlust testisime läbi sellise teenuse nagu LoadImpact, mida oli võimalik tasuta proovida 30 päeva jooksul. Testi konfiguratsioon oli järgmine:
* 50 virtuaalkasutajat
* Testi kestvus: 10 minutit
* Testi jaoks kasutatud serverid: Fraknfurt(DE) ja Dublin(IRL)

![](https://i.gyazo.com/60f955895100c37076f99fb8ad2f8f03.png)

Testi jooksul tehti virtuaalkasutajate poolt kuni 15 requesti sekundis ja üldiselt reuestide arvu suurenemisega ei tundunud jõudlus kahanevat, kui üks response time spike 34ms peale välja arvata. Keskmine response time oli 14ms. 
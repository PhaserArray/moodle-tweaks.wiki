* **Kuidas lülitan laienduse saidil sisse?**  
Mine valitud kasutatava Moodle keskkonna saidile ja vajuta laiendus nuppu ![laienduse nupu ikoon](https://i.imgur.com/M2wNrlz.png "laienduse nupu ikoon"). Avanenud aknas peaks olema nupp koos saidi aadressiga, vajuta selle peale sellel saidil laienduse käivitamiseks. Esimest korda saidil joostes küsib laiendus sellele ligipääsuks luba. See ongi kõik, laiendus peaks nüüd antud lehel jooksma.  
&nbsp;  
Märkusena: Pärast laienduse sisselülitamist, oota paar sekundit enne laienduse menüü taasavamist. Kui menüü taasavades ütleb nupp `pole moodle`, siis kontrolli, et sa oled Moodle saidil.

* **Kuidas lülitan laienduse saidil välja?**  
Laienduse antud saidil väljalülitamine on peaaegu sama selle sisselülitamisega: Navigeeri valitud saidile ja vajuta laienduse nuppu, avanud menüüs vajuta kõige ülemist sinist saidi aadressiga nuppu.

* **Kas see laiendus töötab minu Moodle keskkonnaga? Mitmel Moodle saidil saan seda kasutada?**  
See brauseri laiendus töötab ainult Moodle 3.x saitidel, versiooni otsitakse esimeses 250 tähemärgis lehel `/lib/upgrade.txt`. Laiendus võib joosta rohkem kui ühel Moodle saidil, kuid jäta meelde, sätted salvestatakse igale saidil eraldi.

* **Mida tähendavad nupu värvid?**  
Nuppudel on kolm võimalikku olekut: sees (sinine), väljas (valge), mitte-vajutatav (hall)

* **Mis on moodulid?**  
Moodulid on põhimõtteliselt erinevad laienduse funktsioonid. Need on moodulid, kuna need on kõik laaditavad eraldatud väiksed skriptid.

* **Kuidas ma lülitan mooduleid sisse/välja?**  
Mooduleid lülitatakse sisse iga saidi jaoks eraldi. Nende lülitamiseks peab saidil laiendus jooksma, siis muutuvad nähtavaks selle saidi nupu all ka moodulite nupud. Mooduli sisse või välja lülitamiseks vajuta sellele vastavat nuppu.

* **Ma muutsin mooduli olekut, miks see kohe saidil ei muutunud?**  
Moodulid laadivad koos lehega. Pärast nende oleku muutust on vaja värskendada juba lahti olevad Moodle keskkonna lehed.

* **Mis moodulid on hetkel olemas ja mida need teevad?**  
Hetkel on 5 moodulit, kuid [võite siin lingil Inglise keeles rohkem soovitada](https://github.com/PhaserArray/moodle-tweaks/issues). Need moodulid on:  
    * **Ühelehelised Raamatud**  
Moodle keskkonnas on olemas raamatud. Nende erinevad lehed või peatükid on kõik erinevatel linkidel, see moodul kombineerib need üheks pikaks leheks.
![Example of Single Page Books](https://i.imgur.com/NS2jQyU.png "Example of Single Page Books")
    * **Ühelehelised Sõnastikud**  
Moodle sõnastikud näitavad ainult mõne tähenduse ühel lehel, kuid on ka võimalik kõiki korraga näha, see moodul automaatselt näitab kõiki ühel lehel.
    * **Keskklõpsu parandus**  
Keskmise klõpsuga uues vaheles välise lingi avamine alati ei tööta, see tihti teeb lahti teise Moodle vahelehe, kus tuleb teist korda lingile vajutada. Keskklõpsu parandus muudab seda käitumist, nii et ühe keskklõpsuga avaneb väline link uues vaheaknas.
    * **Hüpikaknad vahelehtedena**  
When editing a course, teachers have an option to have links open in tiny popup windows. These little windows are just awful, modern browsers have tabs for a reason, so this module forces these popups to open as normal links.
    * **Väldi välja logimist**  
Moodle sessions expire when you're idle for too long, which can cause issues if you're taking a test or something that shouldn't be interrupted. This module performs a GET request on the Moodle environment's homepage every 10 minutes, thus hopefully preventing logout due to inactivity.
## Saidil on HTTPS ja kasutakse muid turvalisuse norme (nt admin kataloogile on ligipääs keelatud).
Saidil on paigaldatud HTTPS ning admin kataloogile saab ligi ainult kasutaja ja parooliga. Lisasin ka [Theme my login](https://wordpress.org/plugins/theme-my-login/) plug-in millega saab peale panna funktsiooni, et kui lehele 5 korda valesti sisse logid, sulgeb see konto tunniks ajaks. Samast kohast on võimalus sisse lülitada ka funktsioon et admin kataloogile on ligipäes üldsegist võimatu läbi wp-login.php lehe. Kuid hetke seisuga ei tahtnud ma seda sisse panna.
![HTTPS](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-15%20at%2003.10.55.png)
![plug-in](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-15%20at%2003.17.15.png)

## Saidil on näidissisu piisavas mahus. Lehestik paistab korralik ja ei ole liigseid komponente, mida ei kasutata. Lorem, Hipster, Pirate jm Ipsum ei ole lubatud.
Theme on saidil puhas ning sisu panin nii palju, et igal pageil oleks midagi olemas. Üleliigset minu silmis pole ning Lorem, Hipster jadajada puudub, kuigi draftis seisab [Cat Ipsum](http://www.catipsum.com/)'i poolt genereeritud tekst sest see lihtsalt oli nii vahva, et tahaks kohe random postituse teha(pildil olemas draft vaade).
![draft](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-15%20at%2003.56.00.png)

## Saidil on kasutusel oma Post Type nt sündmus/arvustus/vms ja on olemas vastav vaade nt /uritused vms. Post Type on ise loodud, mitte ei ole valmislahendus. Post Type’i ja sellele kohase vaate loomiseks võib kasutada mingisugust lisateeki. E-poe puhul on tootel eriväli nt kaunisus, mehelikkus, naiselikkus (1-10) vms.

Selle jaoks sai alla tõmmatud [Custom Post Type UI](https://wordpress.org/plugins/custom-post-type-ui/) plugin ning lisasin endale Work post type'i.

![post type](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-15%20at%2009.04.55.png)


## Saidil saab lisada kommentaare postitustele või e-poe puhul toodetele, soovitavalt eraldi lisatud DISQUS vms, mitte sisseehitatud moodul.

Saidile on lisatud [DISQUS](https://disqus.com/) millega  saab anda kommentaare blogi postituste all.

![comments](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-15%20at%2004.46.28.png)

## Saidil on kontaktivorm, mis kasutab spämmitõrjeks reCAPTCHA‘t või muud alternatiivi.

https://orusalu.me/contact/

Kontaktivormi jaoks lisasin lehele plugin [Contact Form 7](https://wordpress.org/plugins/contact-form-7/). 

Lõpuks ei lasknud veel WordPress e-kirju läbi, probleemile leitsin lahenduse sellest artiklist : [Setting up Gmail SMTP using OAuth Protocol](http://www.wpbeginner.com/plugins/how-to-send-email-in-wordpress-using-the-gmail-smtp-server/)

![kaitse](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-15%20at%2004.52.02.png)

## Saidile on lisatud Google Analytics või alternatiiv.

Selle funktsiooni sain kätte siit:[Google Analytics](https://analytics.google.com/analytics/web/) .

![analystics](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-15%20at%2005.08.11.png)


## Saidil on üks leht küljemenüüga alamlehtedest ja nendele saab ligi. Näiteks leht Toidumenüü. Lehele navigeerides on seal alamenüü küljel Päevapakkumised, Joogikaart, Desserdid jne). Nendel lehtedel liikudes küljemenüü säilib. 

![menüü](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-15%20at%2005.23.24.png)

## Saidil on galerii (piltide vahetus töötab ka mobiilsel seadmel näpu pühkimisega), e-poe puhul toote juures tootepiltidele sama nõue.

Et luua terve saidile terve porfoolio ala, laadisin alla [Photo Gallery](https://wordpress.org/plugins/photo-gallery/) plugin'i.

Selleks et aru saada kuidas albumeid lehele panna mitte puhtalt pilte läks natukene rohkem aega kui ma tunnistada tahaks aga sain targemaks.

![galerii](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-15%20at%2005.34.47.png)

## Saidil on erilahendusena ilus ja huvitav Not Found 404 leht (mõtteid).

Läksin kergema vastupanu teed ning tõmbasin selle teate tegemiseks alla plugin'i [404 Page by SeedProd](https://wordpress.org/plugins/404-page/).

![404](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-15%20at%2002.02.31.png)


## Saidil on töötav otsing.

Otsing sai footerisse lisatud Widgets'ite alt. Otsing on olemas ka 404 lehel, nagu seda on ülalpool pildilt näha.

![search](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-15%20at%2005.44.42.png)
 
## Saidil on töötav RSS viide.

Selle sain kõrvale lisatud Appearance->Widgets'ite alt.

Kuna ei osanud hetke seisuga midagi targemat sinna panna siis näitab RSS hetkel mu Veebisaidi arendus ja haldus [Veebisaidi arendus ja haldus](mko3inc.wordpress.com) postitusi.

![RSS](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-15%20at%2005.50.55.png)

## Saidil on saidikaart XML kujul (ingl sitemap).

http://orusalu.me/sitemap.xml

Plugin'i selle jaosk sain [Google XML Sitemaps](https://wordpress.org/plugins/google-sitemap-generator/) lehelt.

## Saidi kujundus töötab hästi mobiilsel seadmel.

Nii plaju kui mina seda iPhone'is kasutanud olen on kõik suurepärane.

![iPhone](https://github.com/marioru/veebiarendus/blob/master/26941338_10155957665964720_118290402_o.jpg)

## Saidil on lahendatud varundamine väljaspool serverit (andmebaas ja failid).

Selleks lisasin [UpdraftPlus](https://wordpress.org/plugins/updraftplus/) plugin'i ning ühenduse lõin Google Driveiga.

![backup1](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-15%20at%2006.11.38.png)
![backup2](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-15%20at%2006.12.08.png)

## Saidil on genereeritud sobivad favicon’id (realfavicongenerator.net). 

Favicon'i genereerimiseks sai lisatud plugin [Favicon by RealFaviconGenerator](https://wordpress.org/plugins/favicon-by-realfavicongenerator/).

Logo tegin ise Adobe Illustratoris.

![logo](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-14%20at%2021.01.27.png)

## Saidil on üles ühe lehe või selle osa ulatuses A-B testimine (nt Google Analytcs’i kaudu) (näiteks kontaktivorm erinevate väljadega).

Tõmbasin alla [Simple Page Tester](https://wordpress.org/plugins/simple-page-tester/) plugini ning võtsin testimiseks ette oma esilehe kujunduse.

_### TEST_
![test](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-15%20at%2008.29.31.png)
_### VAR1:_
![test1](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-15%20at%2008.32.59.png)
_### VAR2:_
![test2](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-15%20at%2008.33.20.png)

## Saidil on vähemalt ühe sotsiaalvõrgustiku (Twitter, Instagram, Facebook) postituste voog.

Selleks et lisada saidile Instagram feed, tõmbasin alla [Instagram Feed](https://wordpress.org/plugins/instagram-feed/) plugin'i.

![feed](https://github.com/marioru/veebiarendus/blob/master/Screen%20Shot%202018-01-15%20at%2006.20.02.png)

## On olemas Installeerimise juhis, kuidas sellist lehte üles seada ja eraldi tõendus kogu eelpool loetletud funktsionaalsuste kohta GitHub’i Wiki’i keskkonnas samas repositooriumis.

Well here it is + installeerimis juhend on punktide haaval ka antud Wiki menüüs eraldi olemas.
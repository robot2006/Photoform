# Photoform

[English](README.md) | **Magyar**

Az első kép minden pixele átrendeződik, hogy a második képre hasonlítson. Egyik képből sincs levágva semmi — ugyanazok a pixelek egyszerűen új helyre költöznek.

![Photoform demó: naplementés táj alakul át Vasemberré](docs/demo.gif)

## Próbáld ki most

**[robot2006.github.io/Photoform](https://robot2006.github.io/Photoform/)** — teljes egészében a böngésződben fut, telepítés és feltöltés nélkül. A képeid nem hagyják el az eszközödet.

Az `index.html` fájlt helyben is megnyithatod; egyetlen, önálló fájl, függőségek nélkül.

## Hogyan működik

1. **Miből építkezzen** — válaszd ki a forrásképet, amelynek a pixeleit újra felhasználja.
2. **Mivé alakuljon** — válaszd ki a célképet, amelyre hasonlítania kell.
3. A Photoform szín és helyzet alapján párosítja a pixeleket (a hasonlóság-csúszka szabályozza az arányt: alacsony értéknél a pixelek a helyük közelében maradnak, 100%-nál tisztán szín alapján történik a párosítás).
4. Nyomj a **Lejátszás** gombra, és nézd, ahogy a pixelek az új helyükre repülnek, vagy a **Visszafelé** gombbal repültesd vissza őket.
5. Mentsd el az eredményt PNG-ben, vagy vedd fel az egész átalakulást videóként (MP4/WebM, böngészőtől függően).

## Funkciók

- Egyetlen HTML fájl, nulla függőség, offline is működik
- Magyar / angol felület HU/EN váltóval (megjegyzi a választásodat)
- Hasonlóság-csúszka a „maradj közel” és a „pontos színpárosítás” között
- Állítható animációhossz (10–60 mp), lejátszás előre és visszafelé
- A végeredmény mentése PNG-ben (mobilon megosztással)
- Az átalakulás felvétele videóként
- Világos és sötét mód a rendszerbeállításod szerint
- A pixelpárosítás Web Workerben fut, így az oldal reszponzív marad

## Példaképek

A fenti demó egy naplementés tájat ([`docs/example-a.jpg`](docs/example-a.jpg)) alakít át Vasemberré ([`docs/example-b.jpg`](docs/example-b.jpg)), kizárólag a táj saját pixeleiből. Mindkét fotó vágott és átméretezett a demóhoz.

Képhitelek:

- Tájkép: [Naplemente a Praek Tuek Chhu folyó felett, Kampot, Kambodzsa](https://commons.wikimedia.org/wiki/File:2016_Kampot,_Zach%C3%B3d_s%C5%82o%C5%84ca_nad_rzek%C4%85_Praek_Tuek_Chhu_(07).jpg), Marcin Konsek fotója, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0).
- Vasember cosplay: [Cosplay of Iron Man Expotaku](https://commons.wikimedia.org/wiki/File:Cosplay_of_Iron_Man_Expotaku.jpg), Alvaro Marques Hijazo fotója, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0).

## Licenc

[MIT](LICENSE)

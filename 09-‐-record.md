Dátum: 05.12.2024

Prítomnosť: Mikuláš Zelenák 🦊, Mariia Lementa 🦝, Ján Radovan Zubo 🐤, Ivana Zeleňáková 🐹

Zapisovateľ: Ivana Zeleňáková 🐹
# Agenda
prekonzultovať:
* používateľské rozhranie

* rozdelenie na moduly a ich rozhrania

* plan implementacie


# Conclusion

Používateľské rozhranie

2 stránky:

1. Hlavná stránka
* Azimut Elevácia
* Upozornenie nebezpečenstva

2. Konfigurácia 
* zakázané polohy- textové pole- 2 čísla(stupne) + medzera- # komentár
* levely alarmu- checkbox- audiovizuál, odpojenie
* interval updatov
* interval logovania- možnosť zrušiť logovanie
* stiahnutie logov- od do
* stiahnutie udalostí
* shut down button

Plán implementácie

Modul s inerciálnou jednotkou
* program v jazyku C vytvorený vo vývojovom prostredí Arduino IDE na Teensy doske pre získanie údajov z inerciálnej jednotky 10 DOF IMU Sensor,ICM20948 vo forme Eulerových uhlov, výpočet kvaterniónov
* program na Teensy doske pre vysielač Arduino Lora v jazyku C vytvorený vo vývojovom prostredí Arduino IDE na rádiové zasielanie údajov získaných vo vyššie opísanom programe
Ján Radovan Zubo 🐤

Riadiaca jednotka
* program v jazyku C vytvorený vo vývojom prostredí virtual studio code pre spracovanie údajov prijatých u prijímača arduino lora
* program v jazyku C na vyhodnotenie nebezpečenstva podľa získaných a konfiguračných údajov, spúšťanie alarmu, vypnutie systému
Ján Radovan Zubo 🐤

***

* program v jazyku C pre príjem HTTP requestov a distribúciu statických súborov
* program v jazyku C pre príjem HTTP POST requestov na konfiguráciu systému
* program v jazyku C pre príjem HTTP POST requestov na zipovanie a stiahnutie logovych dat
* program v jazyku C pre upgrade HTTP na WebSocket a naslednu distribuciu aktuálnych dát z inerciálnej jednotky
Mikuláš Zelenák 🦊

***

* program pre logovanie dát, posielanie na webový server
* program na vypísanie dát na displej
Ivana Zeleňaková 🐹

***

* program v html, css a javascript jazyku pre stránky používateľského rozhrania(konfiguračná stránka, informačná stránka)
Mariia Lementa 🦝
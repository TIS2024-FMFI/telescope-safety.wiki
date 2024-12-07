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

Plán implementácie- podrobnejšie v #10

Ján Radovan Zubo 🐤
* program na získavanie údajov z inerciálnej jednotky (modul s inerciálnou jednotkou)
* program na rádiové zasielanie údajov (modul s inerciálnou jednotkou)
* program na vyhodnotenie nebezpečenstva (modul s inerciálnou jednotkou)

Mikuláš Zelenák 🦊
* program na Ethernet komunikáciu
* program na spúšťanie webového servera

Mariia Lementa 🦝
* naprogramovať stránky používateľského rozhrania

Ivana Zeleňáková 🐹
* program na logavanie dát a odosielanie na web server 
* program na vypisovanie údajov na displej
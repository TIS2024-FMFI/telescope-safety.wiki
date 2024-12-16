Dátum: 12.12.2024

Prítomnosť: Mikuláš Zelenák 🦊, Mariia Lementa 🦝, Ján Radovan Zubo 🐤, Ivana Zeleňáková 🐹

Zapisovateľ: Ivana Zeleňáková 🐹

# Agenda
* prekonzultovať používateľské rozhranie

Implementácia
* sd karta
* ziskavanie dat z inercialnej jednotky
* posielanie dat na riadiacu jednotku

# Conclusion

Návrh oužívateľského rozhrania - Ivana Zeleňáková 🐹
* Pridať na hlavnú stránku možnosť prekliknúť sa na konfiguračnú
* Button uložiť konfiguráciu rozdeldeliť na dva- zakázané polohy a alarm+intervaly
* Prerobiť na formulár

Modul s inerciálnou jednotkou - Ján Radovan Zubo 🐤
* Načítavanie údajov z inerciálnej jednotky "waveshare 10 DOF IMU sensor (D) - ICM20948" pomocou Raspberry Pi Pico 2 vo vývojovom prostredí Arduino IDE
* Naštudovanie knižnice a examplov k odosielaniu dát na riadiacu jednotku pomocou Arduino LoRa modemu

Modul pre Ethernet komunikáciu vrámci riadiacej jednotky - Mikuláš Zelenák 🦊
* HTTP server pre distribúciu statických súborov a vyhodnocovanie konfiguračných formulárov
* WS server pre distribúciu aktuálnej polohy teleskopu
* nDNS server pre user friendly pripojenie cez doménové meno v lokalnej sieti

Webové rozhranie - Mariia Lementa 🦝
* Upravenie navrhu do finalneho, funkčného stavu
* JS pre spracovanie prichadzajúcich informacií
* Vyhodnocovanie spojenia so serverom
* Kontrola formátu odosielaného súboru (pre zníženie zaťaženia servera)
* Vyhodnocovanie spätnej správy po odoslaní formularu (úspešné/neúspešné nastavenie na požadované hodnoty)
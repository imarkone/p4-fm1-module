# Budúce projekty

[English](future.md) · **Slovenčina**

Nápady zapísané na obdobie po dokončení portu FM-1. Nič z toho ešte nie je naplánované ani navrhnuté.
Pri rozdiele platí anglická verzia.

## Hardvérový sekvencer na ESP32-P4 so 7" displejom

- **Cieľ:** prehľadný mobilný sekvencer „všetko v jednom“: naťukať bicie na padoch, potom písať melódie v piano
  rolli, sekvencovať externé syntezátory (FM-1, tento modul) cez USB a TRS MIDI. Hlavná vec je čitateľný prehľad
  na veľkej obrazovke; vyhnúť sa malým displejom a grooveboxom s hĺbkovými menu.
- **Displej:** aspoň 7".
- **Prevezme sa z tohto projektu:** USB MIDI host a hub, mapovanie ovládačov a MIDI learn (D5a, D22), MIDI clock,
  zvukový reťazec, prístup ku krabičke.
- **Jazyk:** texty rozhrania sú v `lang/` vrátane slovenčiny, takže nástroj nezávisí od angličtiny.

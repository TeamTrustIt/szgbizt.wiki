# CPP Parser komponens
A biztonsági teszteléshez két eszközt használtunk. Először fuzzolást végeztünk az AFL fuzzer használatával, melynek a célja, hogy le tudjunk ellenőrizni, hogy hogyan viselkedik az alkalmazásunk nem várt bemenetekre. Ezek után pedig memóriaszivárgással kapcsolatos teszteléseket hajtottunk végre a Valgrind eszköz segítségével.

## AFL fuzzer

### Előkészületek
Az eszköz konfigurációjában változtatásokat kellett eszközölni, mivel az eredeti beállítások szerint csak 1MB-s bemeneteket tudott kezelni, azonban nekünk ennél nagyon CAFF fájljaink voltak. Ehhez a `config.h` fájl `MAX_FILE` attribútumát kellett beállítani. Értékként végül 9 MB-t adtunk meg, mivel ez minden bemenetünket kezelni tudta. 

A kódon is változtatni kellett annak érdekében, hogy tudjuk fuzzolni az AFL-lel. Az eszköz csak 1 bemenetet tud kezelni, azonban nekünk 2 volt, így az output fájl értékének egy statikus értéket adtunk meg. Továbbá a `Makefile`-ban a `g++` lecserélésre került az `afl-clang++`-ra, hogy működjön az eszközünkkel.

Az utolsó lépés pedig egy script készítése volt a könnyebb futtatás érdekében:
```bash
#!/bin/sh

# configure core dump notifications
echo core | sudo tee -a /proc/sys/kernel/core_pattern

# compile the code
make all

# fuzz it with afl
afl-fuzz -i test_files -o results ./caff_parser.exe @@
```
A `@@` karakterek hozzáfűzése amiatt volt szükséges, mivel bemenetként fájlokat adunk meg.

### Eredmények
A futtatást a scripttel végeztük és 15 óra 11 perc 32 másodpercig hagytuk futni a széleskörűbb fuzzolás érdekében:
![AFL-fuzzer](https://user-images.githubusercontent.com/61835324/201143505-d1578f78-ab0a-4713-8f16-e333d7467c8a.png)

Eredményként azt kaptuk, hogy egy alkalommal fagyott le az alkalmazásunk, amit reprodukálva láthattuk is, hogy végtelen ciklusba kerülünk. Ez a hiba végül javításra került.

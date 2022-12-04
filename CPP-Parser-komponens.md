## Bevezetés

A CAFF és CIFF fájlok parse-olásáért felelős komponens C++ nyelven lett megvalósítva. A program a paraméterként megadott .caff fájlból egy .json output fájlt generál a paraméterként megadott néven, illetve a CAFF fájlban szereplő CIFF fájlokat .jpg-ként menti le így ezeket a frontend szükség szerint felhasználhatja.

## Third Party könyvtárak

A programban használt third party könyvtárak a következők:
* [nlohmann/json](https://github.com/nlohmann/json) - .json fájl írása
* [nothings/stb image writer](https://github.com/nothings/stb) - .jpg fájl írása

## Build és futtatás

### A program buildelése

A program buildeléséhez g++ compilert és Unix Makefile-t használunk. A caff_parser könyvtárban állva a ```make``` vagy ```make caff_parser``` parancs kiadásával buildelhető a program, mely a ```caff_parser.exe``` bináris futtatható állományt generálja le.

### A program futtatása

A program két paraméterrel futtatható a következő módon:

```caff_parser.exe <input_fájl> <output_fájl>```

Paraméterek:
- <input_fájl>  - a feldolgozandó CAFF fájl, kötelezően .caff kiterjesztéssel
- <output_fájl> - a kimenetként várt JSON fájl, kötelezően .json kiterjesztéssel

## Output

A program kimenetként egy .json fájlt ad, ami az alábbi formátumot követi:
```json
"credits": {
        "date": {
            "year": 2020,
            "month": 7,
            "day": 2,
            "hour": 50,
            "minute": 0
        },
        "creator": "Test Creator"
    },
    "CIFFs": [
        {
            "caption": "Beautiful scenery",
            "tags": [
                "landscape",
                "sunset",
                "mountains"
            ],
            "width": 1000,
            "height": 667,
            "duration": 232,
            "image": "./output_fájl_ciff0.jpg"
        },
        {
            "caption": "Beautiful scenery",
            "tags": [
                "landscape",
                "sunset",
                "mountains"
            ],
            "width": 1000,
            "height": 667,
            "duration": 232,
            "image": "./output_fájl_ciff1.jpg"
        }
    ]
```
Objektumok:
* credits - A CAFF fájl credits block-jának a frontend számára fontos adatai
    * date - A CAFF fájlban szereplő dátum adatok
        * year - év
        * month - hónap
        * day - nap
        * hour - óra
        * minute - perc
   * creator - A CAFF fájlban szereplő készítő 
* CIFFs - A CAFF fájlban szereplő CIFF fájlok  a frontend számára szükséges adatainak listája
   * caption - A CIFF fájl képaláírása
   * tags - A CIFF fájlban szereplő tag-ek listája
   * width - A CIFF fájlban tömörített kép szélessége
   * height - A CIFF fájlban tömörített kép magasság
   * duration - A CIFF fájlban tömörített kép időtartama az animációban
   * image - A CIFF fájlban tömörített kép elérési útja

## Biztonsági tesztelés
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

## Valgrind

### Előkészületek
Ennek az eszköznek a használatánál nem voltak szükségesek különösebb előkészületek. A gyakorlathoz kiadott virtuális gépen már feltelepített szoftvert használtuk. 

### Eredmények
Az első futtatás során az alábbi kimenetet kaptuk:

<img width="978" alt="valgrind1" src="https://user-images.githubusercontent.com/61835324/201147644-ae0e43bd-354b-4c60-9a05-5343847f6d63.png">

Ebből látszódott, hogy még vannak memóriaszivárgások a kódunkban.

Alapos átnézés után ezek a hibák javítva lettek. Ezután újra futtatva az alkalmazást már látszik, hogy nincs további memóriaszivárgás a kódunkban:

<img width="948" alt="valgrind2" src="https://user-images.githubusercontent.com/61835324/201148487-d7b1ba39-7723-4136-83ea-0aaad8193eb9.png">
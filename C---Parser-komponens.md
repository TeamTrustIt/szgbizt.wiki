## Bevezetés

A CAFF és CIFF fájlok parse-olásáért felelős komponens C++ nyelven lett megvalósítva. A program a paraméterként megadott .caff fájlból egy .json output fájlt generál a paraméterként megadott néven, illetve a CAFF fájlban szereplő CIFF fájlokat .jpg-ként menti le így ezeket a frontend szükség szerint felhasználhatja.

## Third Party könyvtárak

A programban használt third party könyvtárak a következők:
- [nlohmann/json](https://github.com/nlohmann/json) - .json fájl írása
- [nothings/stb image writer](https://github.com/nothings/stb) - .jpg fájl írása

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
# Lora

Štichová hra, štich berie vyššia karta.

Počet hráčov v aplikácii: 4 až 5. V jednom kole hrajú najviac štyria.

## Dealer

Dealer rozdáva karty. Prvý je prvý hráč v zozname a po každom kole sa posúva na ďalšieho. Pri odvete s rovnakými hráčmi pokračuje ďalší po dealerovi posledného kola. Pri piatich hráčoch dealer v danom kole nehrá a nezískava body.

## Bodované karty

| Karta | Body | Po nahlásení |
| --- | --- | --- |
| Každá srdcová karta | 1 | - |
| Zelený vyšník | 8 | 16 |
| Žaluďový vyšník | 4 | 8 |

## Maximum bodov v kole

| Nahlásené | Spolu |
| --- | --- |
| nič | 20 |
| žaluďový vyšník | 24 |
| zelený vyšník | 28 |
| oba vyšníky | 40 |

Ak sú nahlásené oba vyšníky, zdvojnásobujú sa **všetky** body v kole, aj srdcia. Zadávajú sa preto len párne počty.

## Hlásenia

Na začiatku kola.

- **Vyšník:** hráč, ktorý ho má, ho môže nahlásiť. Jeho hodnota sa zdvojnásobí.
- **Bodka (.):** hráč hlási, že nezoberie ani jednu bodovanú kartu.
  - Ak sa mu to podarí, odráta si 10 bodov.
  - Ak nejaké body získa, počítajú sa mu dvojnásobne.

## Durch

Hráč, ktorý zoberie všetky body v kole, zahral durch. Dostane 0 a všetci ostatní dostanú plný počet bodov (20, 24, 28 alebo 40). Durch ruší nahlásené bodky.

## Faul

Napríklad keď hráč neprizná farbu alebo zle rozdá karty. Vinník dostane maximum bodov v kole (20, 24, 28 alebo 40), ostatní 0. Nahlásené bodky v tom kole neplatia. Faul môže dostať aj dealer, ktorý v piatich nehrá. Kolo sa počíta a dealer sa posúva ďalej.

## Koniec hry

- Hra končí, keď niekto získa **viac ako 100** bodov.
- Každý, kto má viac ako 100 bodov, je looser. Môže ich byť aj viac naraz.
- Víťazom je hráč s najmenším počtom bodov spomedzi ostatných.
- Ak má hráč **presne 100** bodov, odráta sa mu 20.

## Zápis v aplikácii

Faul sa zapíše ťuknutím na píšťalku pri hráčovi a potom „Zapísať kolo“.

1. Ikonkami pri hráčovi sa nahlási bodka, zelený vyšník (list) alebo žaluďový vyšník (žaluď).
2. Po ťuknutí na skóre sa otvorí slider. Zapisujú sa body z kariet pred zdvojnásobením za bodku.
3. Zvyšok aplikácia dopočíta. Ak jeden hráč dostane 0 a nikto nemá čiastočné body, ide o jeho durch.

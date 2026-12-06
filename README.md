# System obsługi rezerwacji łodzi

Projekt zaliczeniowy z przedmiotu **Inżynieria oprogramowania**: modelowanie systemu w UML (Visual Paradigm 18) i implementacja wybranego fragmentu w Javie.

**Grupa „Przyjaźń”:** Serhii Mosoruk, Bartosz Purc (podział pracy 50/50)

## O systemie

System pozwala turystom przeglądać i rezerwować łodzie (żaglowe, motorowe, jachty), właścicielom zarządzać ogłoszeniami i rozpatrywać rezerwacje, a administratorowi pilnować porządku w serwisie. Rezerwacja przechodzi przez stany: oczekująca → potwierdzona / odrzucona / wygasła (48 h) / anulowana → zakończona.

## Struktura repozytorium

```
IOP_projekt/
├── DOKUMENTACJA/
│   ├── A_Nieformalny_opis_systemu.docx
│   ├── System_obsługi_rezerwacji_łodzi.docx   (aktorzy, wymagania, testy)
│   └── diagramy/
│       ├── IOP_rezerwacja_lodzi.vpp           (projekt Visual Paradigm)
│       └── png/                               (eksport diagramów do podglądu)
├── IMPLEMENTACJA/                             (kod Java)
├── PREZENTACJA/
├── MATERIALY/
│   └── specyfikacja projektu.docx             (wymagania prowadzącego)
├── .gitignore
├── .gitattributes
└── README.md
```

## Postęp

| Część | Status |
|---|---|
| Nieformalny opis systemu | ✅ gotowe |
| Diagram przypadków użycia | ✅ gotowe |
| Diagram klas | ✅ gotowe |
| Diagram czynności | ✅ gotowe |
| Diagram maszyny stanów | ✅ gotowe |
| Diagram sekwencji | ✅ gotowe |
| Diagram komunikacji | ✅ gotowe |
| Diagram czasowy | ✅ gotowe |
| Diagram komponentów i wdrożenia | ✅ gotowe |
| Implementacja Java (min. 5 klas + symulacja „Rezerwacja łodzi”) | ⬜ |
| Prezentacja | ⬜ |

## Narzędzia

- Visual Paradigm 18.0 (diagramy UML)
- Java (JDK 17+), IntelliJ IDEA
- Git + GitHub

## Zasady pracy z repo

- Plik `.vpp` jest binarny: Git nie umie go scalać. Zanim zaczniesz edytować diagramy, zrób `git pull`; po skończeniu od razu commit + push i daj znać drugiej osobie.
- Po każdej zmianie diagramu eksportuj go do `DOKUMENTACJA/diagramy/png/`, żeby zmiany było widać na GitHubie.
- Przed commitem zamknij pliki Word/VP (inaczej zostają pliki tymczasowe, choć `.gitignore` je pomija).

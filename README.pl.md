<div align="right">
  <a href="./README.md">English</a> | <strong>Polski</strong>
</div>

# Dashboard sprzedaży i klientów - hurtownia (Power BI)

**Najważniejsze w projekcie:** czyszczenie danych, model gwiazdy i funkcje czasowe DAX, analiza marży według kategorii i oddziałów, ryzyko koncentracji klientów (Top 10 = 57% przychodu).

> **Uwaga dotycząca danych:** Wszystkie dane w tym projekcie są syntetyczne. Odwzorowują eksport sprzedaży z systemu ERP hurtowni budowlano-ogrodowej (faktury, korekty i typowe błędy w danych) i zostały przygotowane wyłącznie na potrzeby portfolio.

<br>

## Kontekst biznesowy i cel projektu

Hurtownia z pięcioma oddziałami w Polsce chce w jednym miejscu śledzić wyniki sprzedaży: jak wypada ten rok w porównaniu z poprzednim, które oddziały, klienci i produkty generują przychód oraz gdzie traci marżę.

**Cel projektu:**
Zbudowanie kompletnego raportu Power BI na surowych danych w stylu ERP: oczyszczenie danych w Power Query, zaprojektowanie modelu danych w schemacie gwiazdy, utworzenie miar DAX (marża, porównanie rok do roku, udział Top N, korekty) i przedstawienie wyników na dwustronicowym dashboardzie dla zarządu.

**Pytania biznesowe:**
1. Jak przychód w 2026 roku wypada w porównaniu z tym samym okresem 2025 roku?
2. Które oddziały i segmenty klientów generują największy przychód i marżę?
3. Jak bardzo przychód jest skoncentrowany na największych klientach?
4. Które produkty i kategorie łączą wysoki przychód z wysoką marżą?
5. Jak duże są faktury i korekty (zwroty)?

<br>

## Dashboard Power BI

### Strona 1 – Sales & Customers Overview


<img width="1372" height="775" alt="dashboard" src="https://github.com/user-attachments/assets/4000ff5f-e609-4489-9b37-8432a900055e" />


<br>


<img width="1557" height="872" alt="dashboard1" src="https://github.com/user-attachments/assets/114623e1-606f-4724-b87d-6ff40c374f7d" />


<br>


- **Karty KPI:** liczba faktur, przychód, marża %, udział Top 10 klientów % i zmiana r/r %.
- **Revenue & Margin by Branch:** wykres słupkowy porównujący pięć oddziałów.
- **Revenue by Customer Segment:** wykres pierścieniowy z udziałem segmentów w przychodzie.
- **Monthly Revenue vs. Last Year:** wykres liniowy porównujący 2026 z 2025 miesiąc po miesiącu.
- **Top 10 Customers by Revenue:** tabela z przychodem, marżą, marżą %, średnim rabatem i segmentem.
- **Fragmentatory:** rok i oddział.

### Strona 2 – Products & Categories


<img width="1557" height="872" alt="dashboard1" src="https://github.com/user-attachments/assets/a37501f2-dfae-453c-86c0-b56c6483e926" />


<br>



- **Karty KPI:** marża %, średnia wartość faktury i średnia wartość korekty.
- **Revenue vs. Margin % by Product:** wykres punktowy z liniami średnich dzielącymi produkty na cztery ćwiartki, kolory według kategorii.
- **Etykietka ze strony raportu:** po najechaniu na produkt widać jego przychód miesiąc po miesiącu.
- **Avg Invoice Value by Customer Segment:** wykres słupkowy.
- **Top 10 Product Performance:** tabela z kategorią, marżą, marżą % i przychodem.
- **Fragmentator:** produkt.


<br>


<img width="1560" height="872" alt="tooltip" src="https://github.com/user-attachments/assets/1f7cc764-cc02-44f1-813b-a29c799571de" />




<br>

## Przepływ danych

```text
1. Dane źródłowe (data/wholesale_sales_data.xlsx)
   ├── Sprzedaż: ok. 4 100 pozycji faktur (styczeń 2025 – listopad 2026), w tym 25 korekt (KOR)
   ├── Produkty: 20 produktów, cena katalogowa i koszt zakupu
   ├── Klienci: 20 klientów z segmentem i oddziałem
   └── Oddziały: 5 oddziałów z regionem
       │
       ▼
2. Czyszczenie danych (Power Query)
   ├── Typy danych: daty zapisane jako liczby z Excela zamienione na typ Data
   ├── Nazwy klientów: usunięte zbędne spacje i ujednolicona wielkość liter
   ├── Brakujące kategorie produktów zastąpione wartością "No category"
   ├── Usunięte zduplikowane pozycje faktur
   ├── Kolumna Document Type: FV (faktura) / KOR (korekta)
   └── Segmenty, regiony i kategorie przetłumaczone na angielski
       │
       ▼
3. Model danych (schemat gwiazdy)
   ├── Tabela faktów: Sales
   ├── Wymiary: Products, Customers, Branches, Calendar (DAX, oznaczona jako tabela dat)
   └── Relacje jeden do wielu od wymiarów do faktów
       │
       ▼
4. Miary DAX i dashboard
   ├── Revenue, Cost, Margin, Margin %
   ├── Revenue LY, YoY Change %, Revenue YTD
   ├── Top 10 Share %, Invoice Count, Avg Invoice Value
   └── Correction Count, Correction Value, Correction Share %
```

<br>

## Decyzje przy przygotowaniu danych

- **Korekty zostały w danych.** Korekty mają ujemną ilość, więc przychód automatycznie pokazuje sprzedaż po zwrotach. Usunięcie korekt zawyżyłoby sprzedaż, a usunięcie faktury razem z korektą usunęłoby sprzedaż, która faktycznie się odbyła (zwroty częściowe).
- **Usunięte zostały tylko identyczne duplikaty.** Jedna faktura może mieć kilka pozycji, więc duplikaty sprawdzano po wszystkich kolumnach, a nie po samym numerze faktury.
- **Miary oparte na fakturach liczą tylko faktury (FV).** Korekty są mierzone osobno, żeby nie zawyżały liczby transakcji.

<br>

## Najważniejsze miary DAX

```dax
Revenue = SUMX(Sales, Sales[Quantity] * Sales[Net Price])

Cost = SUMX(Sales, Sales[Quantity] * RELATED(Products[Unit Cost]))

Margin % = DIVIDE([Revenue] - [Cost], [Revenue])

Revenue LY = CALCULATE([Revenue], SAMEPERIODLASTYEAR(Calendar[Date]))

YoY Change % = DIVIDE([Revenue] - [Revenue LY], [Revenue LY])

Invoice Count = CALCULATE(DISTINCTCOUNT(Sales[Document No]), Sales[Document Type] = "FV")

Correction Value = ABS(CALCULATE([Revenue], Sales[Document Type] = "KOR"))

Revenue YTD = TOTALYTD([Revenue], Calendar[Date])

Top 10 Revenue = CALCULATE([Revenue], TOPN(10, ALL(Customers[Customer Name]), [Revenue], DESC))

Top 10 Share % = DIVIDE([Top 10 Revenue], [Revenue])

Avg Invoice Value = DIVIDE(CALCULATE([Revenue], Sales[Document Type] = "FV"), [Invoice Count])

Correction Share % = DIVIDE([Correction Value], CALCULATE([Revenue], Sales[Document Type] = "FV"))
```

<br>

## Wnioski analityczne

1. **Wyraźny wzrost w 2026 roku:** przychód od stycznia do listopada 2026 był o 30,8% wyższy niż w tym samym okresie 2025 roku. Różnica rośnie od maja, a największa jest w sierpniu.
2. **Wyraźna sezonowość:** sprzedaż jest najwyższa od kwietnia do sierpnia, głównie dzięki produktom ogrodowym, a najniższa zimą.
3. **Oddziały:** najwyższy przychód generuje Kraków (1,01 mln zł), a najniższy Wrocław (0,42 mln zł). Wrocław obsługuje tylko 2 klientów, ale przychód na klienta (212 tys. zł) jest tam wyższy niż średnia firmy. Niższy wynik wynika więc z małej liczby klientów, a nie ze słabszych klientów, co wskazuje na potencjał wzrostu.
4. **Koncentracja klientów:** 10 największych klientów generuje 57% przychodu i ma nieco wyższą marżę (37,1%) niż średnia (36,7%).
5.** Produkty:** najmocniejszą kategorią jest Garden, która łączy najwyższy przychód z najwyższą marżą (41%). Produkty elektryczne dają wysoki przychód przy marży poniżej średniej (31%), a sprzęt BHP ma najniższą marżę (30%).
6. **Rabaty są pod kontrolą:** średni rabat we wszystkich oddziałach i segmentach wynosi 4–6%, a marża utrzymuje się na stabilnym poziomie 36–37%. Najwyższy rabat ma Gdańsk (6,1%), co warto obserwować.
7. **Korekty są marginalne:** zwroty stanowią ok. 0,3% sprzedaży i nie wpływają istotnie na wyniki.
   
<br>

## Struktura repozytorium

```text
wholesale-sales-performance/
├── data/
│   └── wholesale_sales_data.xlsx     # Syntetyczny eksport sprzedaży w stylu ERP
├── images/                              # Zrzuty ekranu dashboardu
├── sales_customer_dashboard.pbix        # Raport Power BI
├── README.md                            # Dokumentacja po angielsku
└── README.pl.md                         # Dokumentacja po polsku
```

<br>

## Jak uruchomić projekt

Sklonowanie repozytorium
```
git clone https://github.com/laura-szczerbowska/wholesale-sales-performance.git
cd wholesale-sales-performance
```

Uruchomienie raportu Power BI
```
Otwórz plik sales_customer_dashboard.pbix w programie Power BI Desktop.
Model danych jest osadzony w pliku, więc raport działa od razu (fragmentatory, filtrowanie krzyżowe, etykietki).
Aby odświeżyć dane, wskaż w Power Query plik data/wholesale_sales_data.xlsx.
```

<br>

## Stos technologiczny
* **Przygotowanie danych:** Power Query
* **Modelowanie danych:** schemat gwiazdy, tabela kalendarza w DAX
* **Obliczenia:** DAX (funkcje analizy czasowej, CALCULATE, SUMX, RELATED, TOPN)
* **Wizualizacja:** Power BI Desktop
* **Wersjonowanie:** Git / GitHub

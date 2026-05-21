# Algorytm Qu-Dorsey dla Manipulatora EDDA

Projekt realizuje i analizuje działanie adaptacyjnego **algorytmu Qu-Dorsey** dla dwuogniowego manipulatora planarnego **EDDA**. Układ sterowania, estymator parametrów oraz model dynamiczny ramienia zostały zaimplementowane w środowisku MATLAB/Simulink w celu weryfikacji jakości śledzenia trajektorii przy niepewności strukturalnej i parametrycznej modelu.

## Spis treści
1. [Opis Zagadnienia](#opis-zagadnienia)
2. [Struktura Projektu](#struktura-projektu)
3. [Wymagania Systemowe](#wymagania-systemowe)
4. [Uruchomienie i Wizualizacja](#uruchomienie-i-wizualizacja)
5. [Autorzy i Twórcy](#autorzy-i-twórcy)

## Opis Zagadnienia

Algorytm Qu-Dorsey należy do klasy zaawansowanych, adaptacyjnych algorytmów sterowania robotów manipulacyjnych. W przeciwieństwie do klasycznej linearyzacji przez sprzężenie zwrotne, algorytm ten nie wymaga dokładnej, numerycznej znajomości parametrów fizycznych robota (takich jak masy ogniw czy momenty bezwładności). 

Dzięki zastosowaniu odpowiedniej parametryzacji liniowej równań dynamiki oraz prawa adaptacji, struktura sterowania na bieżąco estymuje nieznane parametry i kompensuje wpływ sił odśrodkowych, Coriolisa oraz grawitacji. Zapewnia to asymptotyczne śledzenie zadanej trajektorii w przestrzeni przegubowej, nawet w obecności zakłóceń.

Modelowany manipulator EDDA posiada następujące parametry geometryczne:
* Długość ogniwa 1 ($l_1$): 0.3 m
* Długość ogniwa 2 ($l_2$): 0.58 m

## Struktura Projektu

Główne komponenty repozytorium:
* `lab1.slx` – główny model strukturalny w programie Simulink zawierający implementację dynamiki manipulatora, bloków algorytmu Qu-Dorsey (regulatora i mechanizmu adaptacji) oraz generatora trajektorii odniesienia.
* `wizualizacjaEDDA.m` – skrypt MATLAB odpowiedzialny za odczyt wektora czasu oraz pozycji przegubowych ze struktury wyjściowej `out` i generowanie animacji ruchu ramienia w przestrzeni roboczej 2D.
* `slprj/` – katalog z plikami pamięci podręcznej środowiska Simulink (cache, raporty generowania kodu EML oraz mechanizmu JIT).

## Wymagania Systemowe

Do poprawnego uruchomienia projektu wymagane jest środowisko:
* MATLAB (zalecana wersja R2023a lub nowsza)
* Simulink

## Uruchomienie i Wizualizacja

1. Uruchom program MATLAB i ustaw katalog główny projektu jako bieżący folder roboczy (Current Folder).
2. Otwórz i uruchom model symulacyjny `lab1.slx`. Upewnij się, że symulacja dobiegła końca, a zmienne pozycji złączy ($q_1, q_2$) oraz czasu ($tout$) zostały prawidłowo zapisane w strukturze `out` w przestrzeni `Workspace`.
3. W celu uruchomienia animacji wpisz w oknie komend MATLAB-a:
   ```matlab
   wizualizacjaEDDA

## Autorzy i Twórcy
* Implementacja algorytmu adaptacyjnego i modeli Simulink: Radosław Mijał
* Skrypt wizualizacyjny (wizualizacjiaEDDA.m): dr. inż Filip Dyba (05.10.2023r.)
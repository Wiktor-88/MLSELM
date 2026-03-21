# Klasyfikacja i Selekcja Cech – Multi-layer Stacking Ensemble

## 1. Cel projektu
Celem projektu było zbudowanie modelu klasyfikacyjnego o jak najwyższej mocy predykcyjnej dla sztucznie wygenerowanego, wielowymiarowego zbioru danych (100 zmiennych objaśniających). Projekt został zrealizowany w ramach przedmiotu "Wstęp do uczenia maszynowego". Główną metryką oceny była **Zrównoważona Dokładność (Balanced Accuracy - BA)**.

## 2. Główne wyzwania i zastosowane techniki
Projekt demonstruje pełen proces budowy zaawansowanego potoku uczenia maszynowego, w tym:
* **Redukcja wymiarowości i selekcja cech:** Z początkowych 100 zmiennych wyselekcjonowano 22 najbardziej istotne, skutecznie odfiltrowując szum informacyjny.
* **Zaawansowana architektura (Stacking):** Zaprojektowano 3-warstwowy model zespołowy (Multi-layer Stacking Ensemble):
  * **Warstwa 1 (Modele bazowe):** KNN, Regresja Logistyczna, SVM, LDA, QDA, Random Forest, Extra Trees, XGBoost.
  * **Warstwa 2 (Filtrowanie modeli - top 3 najlepsze):** Random Forest, Extra Trees, XGBoost.
  * **Warstwa 3 (Meta-model):** Estymator końcowy XGBoost.
* **Optymalizacja hiperparametrów:** Przeprowadzono grid Search(m.in. próg selekcji zmiennych, learning rate, max depth).

## 3. Wyniki
Zbudowany model docelowy osiągnął wynik **Balanced Accuracy na poziomie ok. 0.8880**, wykazując wysoką stabilność podczas testów z wykorzystaniem 7-krotnej stratyfikowanej walidacji krzyżowej (Stratified K-Fold).

## 4. Struktura repozytorium
* `Kody.ipynb` - główny notatnik zawierający proces eksploracji, przygotowania danych, selekcji cech, budowy modeli i strojenia.
* `raport.pdf` - szczegółowy raport techniczny opisujący architekturę i wyniki eksperymentów.
* `WUM_P.pdf` - opis oryginalnego zadania projektowego.
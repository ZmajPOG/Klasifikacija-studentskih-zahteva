# Automatska klasifikacija studentskih zahteva pomoću mašinskog učenja

Tema projekta je automatsko razvrstavanje kratkih studentskih poruka u odgovarajuće kategorije pomoću metoda mašinskog učenja.

## Sadržaj projekta

- `klasifikacija_studentskih_zahteva_inteligentni_sistemi.ipynb` - Jupyter notebook sa kodom, rezultatima i grafikonima
- `data/studentski_zahtevi_dataset.csv` - probni skup podataka
- `results/` - sačuvani grafikoni iz analize
- `report/` - Word izveštaj
- `requirements.txt` - biblioteke potrebne za pokretanje

## Pokretanje

Notebook se može pokrenuti lokalno ili u Google Colab okruženju.

Lokalno pokretanje:

```bash
pip install -r requirements.txt
jupyter notebook klasifikacija_studentskih_zahteva_inteligentni_sistemi.ipynb
```

U Google Colab okruženju dovoljno je uploadovati notebook i CSV fajl, zatim pokrenuti `Runtime -> Run all`.

## Kratak opis

Korišćen je probni skup od 439 studentskih poruka. Poruke su podeljene u 8 kategorija, kao što su prijava ispita, raspored nastave, materijali za učenje, tehnički problem, studentska služba, uplate i školarina, stručna praksa i opšte pitanje.

Upoređeno je više modela sa TF-IDF vektorizacijom. Najbolji rezultat ostvario je Linear SVM sa character-level TF-IDF obeležjima.

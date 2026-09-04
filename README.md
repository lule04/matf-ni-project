# Spektralna analiza polisomnografskih signala i klasifikacija faza sna

Projekat iz predmeta Naucno izracunavanje na Matematickom fakultetu, Univerziteta u Beogradu.

- Profesor: Mladen Nikolic

- Asistent: Filip Vidojevic

## Opis

Cilj projekta je automatska klasifikacija faza sna na osnovu EEG signala koristeci spektralnu analizu (Furijeovu transformaciju). Iz EEG signala se ekstrahuju frekventni ficeri (relativna spektralna snaga u Delta, Theta, Alpha, Sigma i Beta opsezima), a zatim se treniraju klasifikatori (MLP, SVM, Random Forest) za razvrstavanje 30-sekundnih epoha u 6 faza sna prema R&K kriterijumima.

## Dataset

Sleep-EDF (Sleep European Data Format) sa PhysioNet platforme. Koriscen je podskup od 10 subjekata sa celonocnim EEG snimcima (kanali Fpz-Cz i Pz-Oz, frekvencija uzorkovanja 100 Hz). Dataset se automatski preuzima pri pokretanju prvog notebooka preko `mne` biblioteke.

## Struktura

- `01-Uvod i ucitavanje podataka.ipynb` — opis problema, preuzimanje i segmentacija podataka
- `02-Eksplorativna analiza.ipynb` — distribucija klasa, statistika signala, analiza po subjektima
- `03-Spektralna analiza.ipynb` — FFT, Welch PSD, relativna spektralna snaga, spektrogrami
- `04-Ekstrakcija ficera.ipynb` — RSP ficeri, FFT ficeri, vremenski ficeri, PCA vizuelizacija
- `05-Klasifikacija i evaluacija.ipynb` — treniranje modela, evaluacija, poredjenje sa literaturom

## Pokretanje

Potreban je Python 3.9+ i sledeci paketi:

- numpy
- pandas
- matplotlib
- scipy
- scikit-learn
- mne

Notebookove pokretati redom (01 -> 02 -> ... -> 05). Prvi notebook preuzima dataset sa interneta (~2GB) i cuva ga lokalno u `data/` folderu, pa moze potrajati pri prvom pokretanju.

## Literatura

1. Kerkeni T. et al., "Automatic classification of sleep stages on EEG signals using time/frequency analysis", 2005.
2. Delimayanti M.K. et al., "Classification of Brainwaves for Sleep Stages by High-Dimensional FFT Features from EEG Signals", Applied Sciences, 2020.

## Tim

- Luka Djekic

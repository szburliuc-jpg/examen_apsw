## Eroarea 1

- Pași de reproducere și date folosite
- Rezultat observat
- Rezultat așteptat
- Fișier, componentă și cauză
- Modificare efectuată
- Retestare și rezultat

## Eroarea 2

- **Pași de reproducere și date folosite:** Aleg categoria „Transport”, scriu „permis” și apăs „Resetează”.
- **Rezultat observat:** Textul se șterge, dar categoria rămâne „Transport”: „Rezultate (2)”.
- **Rezultat așteptat:** Ambele filtre se golesc și apar toate cele 6 servicii.
- **Fișier, componentă și cauză:** `src/Catalog.jsx`, componenta `Catalog`: funcția `reset` reseta doar `query`, nu și `category`.
- **Modificare efectuată:** Am adăugat `setCategory('')` în `reset`.
- **Retestare și rezultat:** Repet pașii: „Toate categoriile”, câmp gol, „Rezultate (6)”.

## Eroarea 3

- **Pași de reproducere și date folosite:** Deschid fișa „Confirmarea domiciliului” (taxă 0 în `services.js`).
- **Rezultat observat:** Cardul arată „Gratuit”, iar fișa arată „Nespecificată”.
- **Rezultat așteptat:** „Gratuit” atât în catalog, cât și în fișă.
- **Fișier, componentă și cauză:** `src/Details.jsx`, componenta `Details`: condiția `service.fee ? ...` tratează 0 ca fals.
- **Modificare efectuată:** Condiția este acum `service.fee === 0 ? 'Gratuit' : service.fee + ' lei'`.
- **Retestare și rezultat:** Am verificat toate cele 6 fișe: cele trei gratuite arată „Gratuit”, celelalte 180, 60 și 120 lei.

## Servicii favorite
- Componente create sau modificate
- Unde se păstrează starea și cum se actualizează
- Teste efectuate și rezultate

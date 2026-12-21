# Rozpoznawanie emocji w polskiej mowie

Projekt indywidualny z przedmiotu „Analiza i przetwarzanie obrazów”.

- **Autor** — Bartosz Niziołek
- **Kategoria F** — Audio i sygnały
- **Zbiór F10** — [nEMO – Dataset of Emotional Speech in Polish](https://huggingface.co/datasets/amu-cai/nEMO)

## Cel projektu

Celem projektu jest rozpoznawanie emocji na podstawie brzmienia wypowiedzi w języku polskim. Nagrania zostaną przekształcone w spektrogramy log-mel, które pokazują, jak zmienia się energia sygnału w poszczególnych pasmach częstotliwości. Do klasyfikacji tych obrazów wykorzystam wstępnie wytrenowaną sieć neuronową.

## Dane

Zbiór nEMO zawiera 4481 nagrań dziewięciu osób odgrywających sześć stanów emocjonalnych. Etykiety obejmują złość, strach, radość, smutek, zaskoczenie i stan neutralny.

Każde nagranie ma przypisany identyfikator mówcy. Dzięki temu podzielę dane tak, aby głosy osób ze zbioru testowego nie pojawiły się podczas treningu ani walidacji. Pozwoli to sprawdzić, jak model radzi sobie z głosami nowych osób.

Dane są dostępne na licencji [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Zbiór opisano w [publikacji Iwony Christop (2024)](https://aclanthology.org/2024.lrec-main.1059/).

## Planowany zakres

- Porównanie dwóch strategii transfer learningu i ocena wyników za pomocą accuracy oraz macro-F1.
- Eksport modelu do ONNX i sprawdzenie wpływu kwantyzacji INT8 na jakość predykcji i czas inferencji na CPU.
- Udostępnienie modelu przez API uruchamiane w Dockerze.

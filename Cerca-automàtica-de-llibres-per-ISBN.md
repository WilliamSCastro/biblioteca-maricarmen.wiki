# 🔍 Cerca automàtica de llibres per ISBN

Aquest projecte et permet **omplir automàticament les dades d’un llibre** al panell d’administració de Django, només introduint o escanejant el seu codi ISBN. Aquesta funció estalvia molt de temps i redueix errors.

---

## 📘 Què és un ISBN?

L’ISBN (International Standard Book Number) és un número únic que identifica cada llibre. Són 13 dígits, i sovint es troba al codi de barres del llibre.

---

## 🛠 Com funciona?

Tens dues opcions per fer la cerca:

### 1. Introdueix manualment l’ISBN

Fes clic a **"Introdueix manualment l'ISBN"**, escriu el número, i el sistema buscarà la informació del llibre per tu.

### 2. Escaneja el codi de barres

Fes clic a **"Llegeix codi de barres de ISBN"**.  
La càmera s’activarà, detectarà el codi, i començarà la cerca automàticament.

---

## 🔗 D’on surt la informació?

1. **Primer es consulta a [Open Library](https://openlibrary.org/)**  
   Es busca pel número ISBN. Si es troba, s'omplen camps com:
   - Títol
   - Autor
   - Editorial
   - Nombre de pàgines
   - Any d’edició
   - Resum

2. **Si no es troba, es consulta [Google Books](https://books.google.com/)**  
   Es fa una cerca alternativa pel mateix ISBN per recuperar les dades.

---
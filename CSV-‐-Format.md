# # 🧾 Format del fitxer CSV per a la importació d’usuaris

Aquest fitxer permet carregar usuaris de forma massiva al sistema des del panell d’administració del frontend.

## 📄 Columnes requerides

El fitxer ha de contenir les següents columnes (amb exactament aquests noms):

| Columna   | Descripció                                                                 |
|-----------|----------------------------------------------------------------------------|
| `nom`     | Nom de l’usuari                                                            |
| `cognom1` | Primer cognom de l’usuari                                                  |
| `cognom2` | Segon cognom de l’usuari                                                   |
| `email`   | Correu electrònic de l’usuari (es fa servir com a nom d’usuari i email)    |
| `telefon` | Número de telèfon (ha de ser numèric, sense espais ni guions)              |
| `centre`  | ID del centre educatiu al qual pertany l’usuari                            |
| `grup`    | ID del cicle/formació (grup) associat a l’usuari                           |

---

## 🧪 Exemple de fitxer

```csv
nom,cognom1,cognom2,email,telefon,centre,grup
Albert,Soler,garcia,alorpez@example.com,666111222,1,2
Maria,García,Pollo,mgarrcia@example.com,666222333,1,3
Joan,Pérez,Ruiz,rs@a.com,666333444,2,2
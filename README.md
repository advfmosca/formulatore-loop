# Capmix

Combo di colori per spray 400 ml, in italiano e in inglese (selettore IT / EN in alto). Procedura guidata: scritta, marchio, partenza (con i colori che ho, da zero, da una foto, a mano) e schema colori. Anteprima del pezzo su sfondo in tinta unita, un'alternativa consigliata per ogni colore (sempre dello stesso marchio), i tuoi colori per marchio e la lista da ordinare.

Marchi e carte colori dentro `index.html` (988 colori in tutto):

| Marchio | Colori | Da dove vengono codici e HEX | Prezzo |
|---|---|---|---|
| Loop Colors 400 ml | 192 | campioni su Astrofat; sei (109, 110, 211, 261, 299, 320) dalla carta ufficiale loopcolors.com | 4,40 € |
| MTN 94 | 204 | carta ufficiale Montana Colors (senza Spectral e metallizzati senza HEX) | non su Astrofat |
| Montana BLACK | 181 | carta ufficiale Montana Cans | non su Astrofat |
| Kobra HP | 91 | campioni su Astrofat | 4,10 € |
| Kobra LP | 107 | campioni su Astrofat (senza i trasparenti) | 4,30 € |
| Molotow Premium | 213 | campioni su Astrofat | 4,95 € |
| Flame Orange | 119 | campioni su Astrofat (solo quelli con campione) | 4,00 € |
| Loop Fluo | 6 (dentro Loop) | campioni su Astrofat; si scelgono solo a mano | 5,00 € |

Letti il 28/11/2026. Sono la resa a schermo: la vernice vera può scostarsi un po'. Lucidi, satinati, cromati, metallizzati e fluo si scelgono solo a mano.

- `combos.json`: le combo personali, comprese quelle nuove chieste in chat (senza `marca` sono Loop). Si vedono solo aprendo la pagina con `?mie` (una volta per dispositivo; `?mie=0` le toglie). Chi apre il link normale parte vuoto.
- In `combos.json`, `colori` è la lista dei gruppi di colori posseduti (`{id, skus, togli}`): con `?mie` ogni gruppo si applica a «I miei colori» una volta sola per dispositivo; `togli` leva i colori finiti.
- Le modifiche fatte nella pagina restano nel browser del dispositivo; «Esporta» e «Importa» le spostano su un altro (si leggono anche i file esportati col vecchio nome Formulatore).
- Da una foto: la foto resta nel browser, non si salva e non si invia. Capmix trova da solo fino a 4 colori principali, e prende quelli che tocchi; ognuno diventa il colore più vicino del marchio scelto.

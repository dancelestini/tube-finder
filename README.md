# Tube finder

Find antibody tubes in a freezer box by the Data Matrix codes on their caps.
A camera looks down at the box; type or scan a name or ID and the tube lights up,
with its grid position (A1, C5…) and a map of the box.

Everything runs in the browser. The tube list is saved only in each browser (localStorage); nothing is uploaded.

## Views
- **Find**: live camera (or a photo), search box, results with positions, box map.
- **Tubes**: paste the list exported from DiData or a spreadsheet: `ID;Name;extra columns`.
- **Labels**: PDF of NitroTAG-size labels (11.1 mm cap circle + 23.9 × 12.7 mm side panel), A4 test sheet or one label per page for the roll printer, plus a test sheet of codes.

## Station use
- Start typing anywhere to search. `Enter` picks the top match, `Esc` clears the search and then all picks, `Backspace` in an empty box removes the last pick.
- A USB barcode scanner (keyboard mode) works: scan a tube's side code and it is highlighted in the box.
- A picked tube that disappears from view for 2 s is marked **Taken out**.
- **Turn view 180°** if the camera is mounted so that A1 shows at the bottom right.
- **Start the camera when this page opens** and **Full screen** for a dedicated screen.
- With several cameras (laptop webcam + USB document camera), choose one in the camera menu; the choice is remembered.

## Hosting
The live camera only works over https, so this repository is served with GitHub Pages
(Settings → Pages → Deploy from branch `main`, folder `/`).

## Files
- `index.html`: the app
- `zxing.js`, `zxing_full.wasm`: [zxing-wasm](https://github.com/Sec-ant/zxing-wasm) 3.1.3 (barcode reading and writing)
- `jspdf.js`: [jsPDF](https://github.com/parallax/jsPDF) 4.2.1 (label PDFs)

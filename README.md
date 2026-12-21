# Tube finder

Find antibody tubes in a freezer box by the Data Matrix codes on their caps.
A camera looks down at the box; type or scan a name or ID and the tube lights up,
with its grid position (A1, C5…) and a map of the box.

Everything runs in the browser. The tube list is saved only in each browser (localStorage); nothing is uploaded.

## Views
- **Find**: live camera (or a photo), search box, results with positions, box map.
- **Tubes**: **Import CSV** (a DiData or spreadsheet export). Only the tube ID column and the antibody–reporter column are used; each entry is read as antibody + reporter, so “Brilliant Violet 421™ anti-human CD19 (HIB19)” becomes `CD19 BV421` (clone HIB19). Columns are guessed from their headers and can be changed in the preview; rows that can't be recognised are marked and keep the text from the file. A separate reporter column is supported too. The list can also be edited by hand (`ID;Name;extra`).
- **Labels**: PDF of NitroTAG-size labels (11.1 mm cap circle with a 6 mm Data Matrix and the short name underneath, + 23.9 × 12.7 mm side panel), A4 test sheet or one label per page for the roll printer, plus a test sheet of codes.

## Station use
- Start typing anywhere to search. `Enter` picks the top match, `Esc` clears the search and then all picks, `Backspace` in an empty box removes the last pick.
- A USB barcode scanner (keyboard mode) works: scan a tube's side code and it is highlighted in the box.
- **Freeze** reads one full-resolution still and keeps the camera (or the paired phone) connected; **Back to live** resumes. With a paired phone, the phone sends its full-resolution photo to the laptop.
- A picked tube that disappears from view for 2 s is marked **Taken out**.
- **Turn view 180°** if the camera is mounted so that A1 shows at the bottom right.
- **Start the camera when this page opens** and **Full screen** for a dedicated screen.
- With several cameras (laptop webcam + USB document camera), choose one in the camera menu; the choice is remembered.

## Phone as camera, laptop as screen
1. On the laptop, open the Find view and press **Phone as camera**. A QR code appears.
2. Scan it with the phone's camera app, open the link, tap **Start camera**, allow the camera.
3. Put the phone on a stand above the box. The phone reads the codes at full resolution and sends
   the video and the results to the laptop. Pick tubes on the laptop (keyboard or scanner); the
   phone shows the same highlights.

The two devices connect directly to each other (WebRTC). The free PeerJS service (0.peerjs.com) is only
used to introduce them; the video does not go through it. Both devices must be online, ideally on the same
Wi-Fi. Some institute Wi-Fi networks block device-to-device traffic: if pairing hangs on
"starting video", connect the laptop to the phone's hotspot instead.
The phone's screen is kept awake while it is the camera; lock the phone's screen rotation.

## Hosting
The live camera only works over https, so this repository is served with GitHub Pages
(Settings → Pages → Deploy from branch `main`, folder `/`).

## Files
- `index.html`: the app
- `zxing.js`, `zxing_full.wasm`: [zxing-wasm](https://github.com/Sec-ant/zxing-wasm) 3.1.3 (barcode reading and writing)
- `peerjs.js`: [PeerJS](https://github.com/peers/peerjs) 1.5.5 (phone–laptop pairing)
- `jspdf.js`: [jsPDF](https://github.com/parallax/jsPDF) 4.2.1 (label PDFs)

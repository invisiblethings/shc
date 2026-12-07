# SY55 Менаџер / SY55 Manager

A single-file program for managing an **Accent Synergy SY55 / SY250** fiscal cash register from a PC.

## Use
1. Connect the cash register to the PC with an RS-232 cable or a USB-RS232 adapter (Accent's driver: https://www.accent.mk/downloads/Win64-bit.zip).
2. Open `index.html` in **Google Chrome** or **Microsoft Edge** (other browsers have no serial-port support).
3. Click **Поврзи / Connect** and choose the COM port. The speed is detected automatically (the default is 9600 baud, 8N1).
4. **Демо / Demo** starts a simulated cash register, so you can try the program without the device.

Close Accent's own Ecr program first: only one program can use the COM port at a time.

## Features
- Dashboard: model, status (paper, open receipt, journal/fiscal memory warnings), the till's clock with a one-click sync to the PC time, the last Z report totals, best-selling items
- Items: read all items, search/sort, edit, add, delete, bulk price change (%), bulk VAT, import from CSV/Excel, export to CSV. Changes are queued locally and written in one go.
- Reports: X, Z (with confirmation), sales/quantity by item, fiscal memory reports by date or Z number
- Cash in / cash out, open the drawer
- Electronic journal: read receipt copies or Z reports by date range or document number, and save them as .txt
- Communication log and a manual command console for service

## CSV columns
`plu;name;price;vat;mk_product;department;group;stock;barcode1;barcode2;barcode3;barcode4`
VAT: A/А=18%, B/Б=5%, V/В=10%, G/Г=0% (or 1-4). mk_product: 1 = Macedonian product.
The separator (`;`, `,` or tab) and the header row are detected automatically.

The program never issues fiscal receipts. It speaks the same serial protocol as Accent's Ecr utility (framed tab-separated commands in Windows-1251).

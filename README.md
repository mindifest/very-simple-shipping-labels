# Very Simple Shipping Labels

The simplest possible **local**, no-server, no-API solution for printing shipping addresses on standard 1" × 2-5/8" (30 labels per sheet) sticker sheets.

- 100% client-side → works offline after download
- Drag-and-drop reordering → never waste half-used sheets again
- Optional icons/logos (just drop images into `/icons`)
- Inactive addresses stay in the file but don’t print
- No dependencies, works in any modern browser

### Quick Start

1. Clone or download the repo  
   ```bash
   git clone https://github.com/yourusername/very-simple-shipping-labels.git
   ```

2. Copy the example file  
   ```bash
   cp addresses.dist.json addresses.json
   ```

3. Edit `addresses.json` → add your real addresses (see format below)

### addresses.json format

```json
[
  {
    "name":   "Alice Wonder",                               // Recipient name or company
    "street": "123 Fairy Tale Lane",                        // Street address (line 1)
    "extra":  "Apartment 42B",                              // Optional second address line
    "city":   "Storybrook",                    
    "state":  "NY",                            
    "zip":    "12345-6789",                    
    "phone":  "(555) 123-4567",                             // Optional phone number
    "icon":   "icons/my-logo.png",                          // Optional logo/icon (path relative to index.html)
    "active": true                                          // Set to false to hide without deleting
  },
  {
    "name":   "Bob Builder",
    "street": "456 Construction Ave",
    "city":   "Bricktown",
    "state":  "CA",
    "zip":    "98765",
    "active": false,                                        // this label will not appear on the sheet
    "_comment": "Old customer – keep for records"           // optional comment
  }
  // ... up to 30+ entries, empty objects are ignored
]
```

### Usage

1. Open `index.html` in your browser.  
   - Easiest: use VS Code + the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension  
   - Or run any local web server, e.g.:  
     ```bash
     # Python 3
     python -m http.server 8000
     # Node
     npx http-server
     ```

2. Drag the address boxes around to match the remaining empty spots on your label sheet.

3. Print → choose "Actual size" / 100% scale → print on your 30-up label sheets.

That's it!

### Where to buy the label sheets

These are standard US-letter size sheets with 30 labels (1" × 2-5/8", same layout as Avery 5160 / 8160).

**Amazon (fast shipping in most countries):**
- [FungLam 1" x 2-5/8" Shipping Address Labels  (900 labels)](https://www.amazon.com/FungLam-Shipping-Address-Stickers-Printable/dp/B0C2P8YTW2?tag=mindifest-20)
- [Avery Easy Peel Printable Address Labels with Sure Feed (750 labels)](https://www.amazon.com/Avery-Address-Printers-Permanent-Adhesive/dp/B00004Z5SM?tag=mindifest-20)
- [Another highly-rated 3,000-label pack](https://www.amazon.com/LabelMore-Labels-Shipping-Address-Printers/dp/B09874PL1W?tag=mindifest-20)

### Tips

- Layout is pixel-perfect for standard sheets. If your printer shifts a bit, set print margins to "None" or 0.1–0.2 inches.
- Want QR codes, or anything else? Just edit the HTML/CSS or add fields to the JSON — everything is open.

Enjoy never wasting labels again!  
Improvements welcome — feel free to open a PR ⭐
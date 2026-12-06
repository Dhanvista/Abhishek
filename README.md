# Dhanvista Billing

Simple offline billing app. Prints the ZZZPLUS tax invoice on the ZZZPLUS letterhead. All data stays on the phone/computer - no online database.

## Get the Android APK (no work needed)
1. Upload all files of this folder to a GitHub repository (branch `main`) and commit.
2. Open the repository > **Actions** tab > wait for "Build Android APK" to turn green (about 5-8 minutes).
3. Open the repository > **Releases** (right side) > download `Dhanvista-Billing.apk`.
4. Send the APK to the phone and install it (allow "Install unknown apps" when asked).
Every new commit builds a new APK automatically.

## iPhone
Apple does not allow installing an app file without a developer account, so iPhone uses the website version:
1. Repository > Settings > Pages > Source: **GitHub Actions** (one time).
2. After the "Website for iPhone" action is green, open the link shown there in **Safari** on the iPhone.
3. Tap Share > **Add to Home Screen**. It then opens like an app, works offline, and Print > Save as PDF works from the Share/Print menu.
(Android phones can use the same link too.)

## Your logo
- `www/logo.png` - shown in the top bar of the app (square PNG, 512x512 is good).
- `assets/icon-only.png` - app icon on the phone (1024x1024 PNG).
- `www/icon-192.png` and `www/icon-512.png` - icon for the iPhone/website version.
Replace these files with your own (same names), commit, done.
The ZZZPLUS letterhead logo is already inside `www/index.html`.

## Using the app
- **New Bill**: pick the party, set the **billing period** (From/To dates or one-tap month picker), add **reference nos.** (Tender ID, Contract ID, Order ID... rename/remove freely), add **manpower items** and **charges**, then Save & Print.
- **Items**: each item has Rate, Persons, Days/Duty and Amount - all optional. Fill Rate + Persons (+ Days) and the amount is calculated automatically (dropdown picks the formula: Rate x Persons, Rate x Persons x Days, Rate x Days) or choose "Type amount directly". Empty columns are hidden on the printed bill.
- **Charges**: EPF, ESI, Bonus, Service Charge or any custom % / fixed amount. Each charge has its own % and its own base: items total, PF wage base (persons x PF ceiling, e.g. 15000), items + charges above, or a fixed amount. GST is added after all charges. Optional round-off to the nearest rupee.
- Quick buttons for manpower categories and defaults (EPF %, ESI %, Bonus %, PF ceiling, HSN/SAC, service charge %) are in **Settings**.
- Long bills automatically continue on page 2, 3... with the letterhead on every page; the totals, bank details and signature come on the last page.
- **Parties**: create each customer once (name, GSTIN, address, state).
- **Bills & GST Report**: month/year wise table with Taxable, CGST, SGST, IGST. Download as Excel (CSV) or print.
- **Settings > Backup**: data stays only on the device. "Backup" saves/shares one .json file (Drive, WhatsApp...), "Copy backup text" is a fallback, restore works from file, pasted text or the automatic daily copy (last 3 days). A warning shows if no backup was taken for 7 days.
- Old saved bills open as before (their Service Charge is converted to a charge row automatically).

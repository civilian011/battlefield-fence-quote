# Battlefield Fence Rental Quote Builder

A single-page app for Battlefield Equipment Rentals sales reps to build temporary fence rental and sales quotations and send them to customers as PDFs.

Open the live app at https://davidwhite.app/battlefield-fence-quote/ (sign in with your toromont.com email), or download `index.html` and open it in Edge or Chrome. No install needed.

- **EN / FR**: the toggle at the top switches the whole app, the preview, the PDF and the email between English and Canadian French (1 234,56 $, 10 décembre 2026). It opens in English the first time, then remembers the rep's last choice in that browser (and matches the language picked on the sign-in page). In French, "Battlefield Equipment Rentals" reads "Location d’équipement Battlefield".
- **Your contact info**: enter it once; it is saved in your browser and printed on every quote and email.
- **Rental Quote / Sales Quote**: the toggle at the top switches between the two forms. Switching a saved quote starts a new quote of the other type with the same customer & jobsite.
- **Customer & jobsite**: who the quote is for, dates and the rental term (number of 28-day periods).
- **Part A / B / C**: enter footage and quantities. Rates are fixed and totals update as you type. Part B rounds up to the $500 minimum; sandbags are raised to 1 per panel when screening is set up.
- **Sales Quote**: Part A (Fence sales) has fixed-price items plus fillable lines for extra items (description, quantity, unit price). Part B (Delivery) is a single drop off only cost the rep enters.
- **Save quote**: gives the quote a number (rentals FQ-DW-2611-0001, sales FS-DW-2611-0001, each with its own count) and keeps it in **Saved quotes** in this browser.
- **Download PDF**: saves the quotation with totals and the terms and conditions.
- **Email quote**: opens a pre-filled email to the customer; attach the PDF before sending.

Saved quotes and contact info live only in the browser you use. They do not sync between computers.

To change rates or terms, edit the `R`, `SALE_ITEMS` and `TERMS` values in the script in `index.html`. `TERMS` has an English and a French list; keep them in step. All other French text is in the `FR` list near the top of the script, keyed by the English text.

## Sign-in

`src/worker.js` runs in front of the page: people enter their @toromont.com email, get a 6-digit code from `sign-in@davidwhite.app`, and stay signed in for 30 days. Codes expire after 10 minutes, work once and lock after 5 wrong tries. Codes and sessions are stored in the `davidwhite-auth` D1 database; settings are in `wrangler.jsonc`. This replaced Cloudflare Access (Zero Trust) in December 2026.

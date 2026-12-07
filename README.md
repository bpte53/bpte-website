# BENES PRONOVA TRADING ENTERPRISE (BPTE) — Website Package

**Slogan:** Inspiring Global Trade  
**Business location:** Accra, Ghana  
**Email:** benespronovaorders@gmail.com  
**WhatsApp:** +233 24 716 5810  

A responsive, mobile-friendly website for BPTE, a Ghanaian importation, wholesale and retail trading enterprise. The site uses the exact original BPTE logo file supplied by the company (displayed without changing its design or wording) and the supplied individual product photographs, displays the confirmed Ghana-cedi prices, and links customers to the live Google Forms.

## Files and folders

- `index.html` — complete website (HTML, CSS and lightweight JavaScript in one file).
- `assets/bpte-logo.webp` — exact original logo image supplied by BPTE, used without redesign, rewriting or recompression.
- `assets/wig-caps.jpg` — supplied wig cap photograph.
- `assets/tambourine.jpg` — supplied tambourine photograph.
- `assets/baby-hand-rattle.jpg` — supplied baby hand rattle photograph.
- `assets/bp-machine.jpg` — crop of the supplied BP machine photograph.
- `assets/gloves.jpg` — crop of the supplied gloves photograph.

## Live customer forms and spreadsheet

### Product order form
- Customer link: https://docs.google.com/forms/d/e/1FAIpQLScupU77TVsNoDnsU34N6DAg_O07ciAUlU8wAhcnclkgMMeYAw/viewform
- Private editing link: https://docs.google.com/forms/d/1xsdIEeQ0lW9TKWmPYd_mwRPGGXqipYXrQL5rpigJYBg/edit

### BPTE Import Agent form
- Customer link: https://docs.google.com/forms/d/e/1FAIpQLScZp5zJSKox3fch2lgevwJUzCNuGkNGh-g6OqsD0s-wlDJQ2w/viewform
- Private editing link: https://docs.google.com/forms/d/1buewnWeWIluK6ehh0oYy8vrQ0Ei4cuKnYBMVEcJfg3k/edit

### Master response spreadsheet
- https://docs.google.com/spreadsheets/d/1DQMVdD7MX0jQg3xCYPUSdGZw-2ZBF38UFODFdan8GtE/edit

**Security:** Only share the customer-facing `viewform` links publicly. Keep the form-editing links and spreadsheet access restricted to authorised BPTE staff. The website does not expose the private edit links.

## Product catalogue and prices

| Product | Price |
|---|---:|
| Wig caps | GHS 20 each for 1–10; GHS 16 each when buying more than 10 |
| Big tambourine | GHS 11 each |
| Small tambourine | GHS 8 each |
| Baby hand rattles | GHS 30 per pack of 60 pieces |
| Electronic BP machine | GHS 120 each; medium cuff size |
| Gloves | GHS 50 for 1 box; GHS 180 for 4 boxes |

All listed products are stated by BPTE to be available in Accra, Ghana. Confirm stock, colour/size availability and delivery charges with BPTE before payment.

## BPTE Import Agent fees

- Orders under USD 150: BPTE service fee GHS 0 (free).
- Orders of USD 150 and above: 10% of product cost or USD 30 minimum.
- Customer also pays product cost, international shipping, Ghana customs and delivery. These costs should be itemised in the quote; do not describe the service fee as covering shipping or customs.
- Shipping estimates shown on the site: air freight 14–21 days; sea freight 30–45 days. Actual timelines depend on supplier, route and customs processing; confirm in each quote.

## Publish with GitHub Pages

1. Sign in to GitHub and create a new repository, e.g. `bpte-website`.
2. Set the repository visibility to **Public** if you intend to use GitHub Pages on a plan that requires a public repository. Otherwise use a supported Pages plan and repository visibility.
3. Upload `index.html` and the entire `assets` folder, preserving the folder structure. The repository root should contain `index.html` and `assets/`.
4. Open the repository **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then click **Save**.
7. Wait for GitHub Pages to publish. The site address will appear in the Pages settings, usually in the form `https://YOUR-USERNAME.github.io/bpte-website/`.
8. Open the published address on both a phone and a computer. Test all navigation links, product form buttons, import form buttons, WhatsApp and email links.

## Updating the website

1. Open `index.html` in the GitHub repository.
2. Click the pencil/edit icon to make a quick text change, or replace the file with an updated copy.
3. To replace a product image, upload the new image into `assets/` using the same filename referenced in `index.html`, or update the relevant image path in the HTML.
4. Commit the changes. GitHub Pages will rebuild the site automatically.

## Google Forms, spreadsheet and email automation

The website links directly to the customer-facing Google Forms supplied by BPTE. Form responses are handled by the Google Forms configuration and Apps Script automation that was set up for those forms. The website itself does not send form submissions or email; customers complete the Google Forms, and the form-side automation is responsible for response recording and email notifications.

Before public launch, submit one test response to each form and verify:
- the response appears in the correct Google Form response destination / master spreadsheet;
- `benespronovaorders@gmail.com` receives the internal notification, if configured;
- the customer receives the personalised confirmation and a copy of their submitted details, if configured;
- the confirmation wording and response destination are correct.

Do not assume the email automation is working until both internal and customer test emails have been received. If either email is missing, review the Apps Script execution log, trigger configuration, authorisation and Google email quotas.

## Final pre-launch checklist

- [ ] Confirm all product prices and stock availability.
- [ ] Test both customer forms from a phone.
- [ ] Confirm the spreadsheet receives each test response.
- [ ] Confirm internal and customer email automation with test submissions.
- [ ] Confirm WhatsApp opens the correct BPTE number: +233 24 716 5810.
- [ ] Keep editing links and spreadsheet permissions private.
- [ ] Add only genuine, authorised customer testimonials if you decide to publish testimonials later.

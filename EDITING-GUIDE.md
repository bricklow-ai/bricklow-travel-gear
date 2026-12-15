# Editing guide (no coding needed)

Everything here is done on the GitHub website. To edit any file: open it on GitHub, click the **pencil icon** (top right of the file), make your change, then click **Commit changes**. The live site updates within about 2 minutes.

## 1. Change the Amazon tracking ID

The site currently uses the same Amazon Associates ID as Bricklow Car Tools. If you make a separate tracking ID for this site (so you can see which site earns what):

1. Open `_config.yml` and click the pencil.
2. Find the `amazon_tag:` line and put the new ID between the quotes, for example:
   ```
   amazon_tag: "bricklowtrav-21"
   ```
3. Commit. Every "Check price on Amazon UK" button on the site now carries the new ID.

That's it. You don't need to touch any guide.

## 2. Use a direct product link instead of a search link

By default each button opens an Amazon UK search for that product. You can swap in an exact product link:

1. On Amazon, open the product while signed in to Associates and use the **SiteStripe** bar at the top to get the link ("Text" option).
2. Open `_data/products.yml`, find the product (for example `anker-nano-10k:`), and paste the link between the quotes on its `link:` line:
   ```
   link: "https://amzn.to/xxxxxxx"
   ```
3. Commit.

## 3. Add your contact email

In `_config.yml`, fill in `contact_email: ""` with the address you want readers to use. It then appears on the About, Privacy and How we research pages. Use a business address rather than your personal one.

## 4. Change a product's details

All product text is in `_data/products.yml`. Each product has `name`, `best_for`, a list of `facts`, a `watch_out` note, the `search` words and an optional `link`. Keep the spacing exactly as it is: YAML files care about indentation.

## 5. Add a new guide

1. Open the `guides` folder and click **Add file → Create new file**.
2. Name it like `best-travel-pillows-uk.md`.
3. Copy the top section (between the two `---` lines) from an existing guide and change the title, description, date and `order` number.
4. Write the guide underneath. To show a product card, add it to `_data/products.yml` first, then put this line in the guide:
   ```
   {% include product.html id="your-product-id" %}
   ```
5. Commit. It appears on the home page and the Guides page automatically.

## Rules to keep the site honest (and keep Amazon happy)

- Don't put prices on the site. Amazon doesn't allow prices that aren't pulled live from their system, and they go out of date quickly anyway.
- Don't say you've tested something unless you really have.
- Keep the disclosure line in the footer. Amazon requires it.
- Airline rules change often. When you update a guide, change its `updated:` date at the top.

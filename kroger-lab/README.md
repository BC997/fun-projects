# kroger-lab

A weekly dinner planner for my house. It shuffles a week of dinners from a box of 336 recipes, prices them against my local grocery store through the Kroger API, checks what's in stock, prints the recipes for the fridge, and sends the groceries to my store cart in one tap. Checkout still happens in the store's app.

It replaced a meal kit subscription. The goal was the same convenience, real store prices, and a budget we actually stick to.

## What it does

- **Shuffles a week of 5 or 6 dinners.** Five dinners are 2 fish, 2 tofu or veggie, and 1 plant based meat. A sixth dinner is fish or tofu/veggie, picked at random. Every week has at least one rice, one grain and one potato or bread dinner, no repeated fish, and a mix of lighter and heartier meals.
- **Keeps to a budget.** Five dinners aim for $60 to $80 and six for $80 to $100, inside a $125 weekly grocery budget. The shuffle pairs pricier fish dinners with cheaper tofu and veggie ones instead of dropping fish.
- **Uses real prices.** About 237 ingredients are matched to real products at the store. Prices refresh every Saturday, and the page can lean toward items on sale. Costs are full package prices, the same as the cart charges, with items shared between dinners counted once.
- **Checks store stock.** One button checks live stock at the store. Any dinner with an ingredient that's out is skipped, and a second button swaps those dinners out of the current week.
- **Draws every dinner.** Each card has a small drawing of the dish, made on the page from the recipe, so there are no photos to find or store.
- **Add ons.** Fruit, bread, eggs, pantry basics like mayo, mustard and soy sauce, snacks, a few household staples and ice cream (only when it's on sale) can ride along with the dinners, grouped by section and counted against the weekly budget. Ice cream is listed by size, pints first.
- **Prints the week.** A button makes a one page PDF of the week's recipes, laid out as cards with the drawing, ingredients, prep steps and cooking steps, sized to stick on the fridge. The shopping list goes on the back.
- **Sends to the cart.** The agreed week, plus any add ons, goes to the store cart with one tap. You review the list first and can uncheck anything already in the pantry.
- **Learns what you don't like.** Any recipe can be removed from the shuffle for good, and put back later.

## The recipes

336 pescatarian dinners, each one:

- 25 minutes or less, start to finish
- under 800 calories and at least 20 g protein per serving, with 6 to 8 oz of fish per person on fish nights
- made with fresh produce wherever possible, and no air fryer needed
- written as real steps: what to prep first, what to start first, and cooking cues like when fish is done

Flavors lean Mediterranean, Mexican and Latin, and Thai, with Japanese, Korean, Spanish, Filipino, Levantine and Cuban or Peruvian dinners mixed in. The shuffle can filter to one cuisine. Dinners light on vegetables get a simple vegetable side added automatically.

## How it works

```
Kroger API  ──>  harvester (weekly)  ──>  prices.json  ──>  shuffle page
                                                              │
                         cart service  <──  "send to cart"  ──┘
                              │
                              └──>  Kroger cart API  ──>  store app (checkout)
```

- **Shuffle page:** one self contained HTML page. The recipes, portions, calories and the shuffle logic all live in the page, and it reads the latest prices from the harvester's output.
- **Harvester:** a small Python script that searches the Kroger products API for each ingredient, uses a hand picked product where one is pinned, works out the package size and what share of it a recipe uses, and writes `prices.json`. It runs from a weekly cron and on demand.
- **Cart service:** a small Python web service that handles the Kroger sign in, checks live stock, builds the cart preview, sends the cart, and renders the printable PDF.
- **Hosting:** three Docker containers (the page behind nginx, the cart service, and the harvester as a run once job) on one VM in my homelab. The whole app is deployed by OpenVox, the community fork of Open Source Puppet, so the files, compose setup and encrypted secrets come from a git repo, not hand edits. The page is LAN only.

## Things I learned

- **An empty cart breaks the Kroger cart API.** Items sent to an empty cart all show "item unavailable." Once the cart holds one item added in the app, everything sent by the API loads fine. The send screen now reminds you.
- **The cart API can only add.** It can't read, remove or check out, so the service keeps its own send history and blocks sending the same week twice.
- **Search terms over 8 words get rejected,** so the harvester trims them.
- **Auto matching products needs a human.** First matches included cat food, baby food and a chicken flavored ramen. Most ingredients are now pinned to a specific product, and anything new gets reviewed after a prices run.
- **Package pricing beats per tablespoon pricing.** Early versions showed tiny per recipe costs that never matched the cart. Pricing whole packages, with shared items counted once, made the page and the checkout agree.
- **A budget search can quietly skew results.** For six dinner weeks the extra slot first landed on tofu almost every time, because cheaper weeks fit the budget sooner. Picking the slot before the search fixed it.

## Built with

Python, a plain HTML and JavaScript page, nginx, Docker Compose, OpenVox, and the [Kroger Public API](https://developer.kroger.com/) (products, locations and cart). PDFs are made with ReportLab.

This is a personal project and isn't affiliated with Kroger or any of its stores.

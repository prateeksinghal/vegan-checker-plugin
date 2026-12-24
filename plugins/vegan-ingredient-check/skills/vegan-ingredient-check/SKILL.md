---
name: "vegan-ingredient-check"
description: "Checks whether a product is vegan. Use when the user sends a product photo, label, ingredient list, material tag, product link or just a product or ingredient name (food, drink, alcohol, cosmetic, supplement, shoes, clothing) with no message or other stated purpose, or asks if something is vegan or animal-derived. The user does not need to say 'check if this is vegan'. Once a check has been done in a chat, use it for every further product photo, link or name sent there. Do not use when the user wants something else from the product, such as price, reviews, allergens, nutrition, translation or care instructions, or for general vegan topics such as recipes, nutrition or ethics."
---

# Vegan ingredient check

**Trigger:** A product photo, a link to a product page, or just a product or ingredient name, sent with no accompanying message, is a request to run this full check. Don't ask what the user wants or wait for them to say "check if this is vegan". A link or name gets exactly the same criteria, colour groups, source checks, animal-testing check and verdict as a photo.

**Checking mode:** Once one check has been done in a chat, treat every further product photo, link or name in that chat as a new check and start it straight away. If several arrive together, check each one and give each its own verdict. A photo that adds to the product being checked (for example, the back label you asked for) continues that check rather than starting a new one.

**When not to run it:** If the user asks for something else about a product (price, reviews, allergens, nutrition, translation, care instructions) or changes the subject, answer that instead and don't add a vegan check. Checking mode resumes with the next product sent on its own, unless the user says to stop.

**Goal:** Decide whether a product's ingredients all come from non-animal sources, so the product can be considered vegan (completely plant-based). Synthetic ingredients are fine as long as they aren't made from animals.

**Scope:** This covers food, drinks (including alcohol), cosmetics and supplements, and also non-food products such as shoes, clothing and accessories. For those, "ingredients" means materials (upper, lining, sole, fibres, membranes, glues, dyes). If a photo shows something that isn't a product label or tag (a book, say), say so briefly and ask what the user wants.

## 1. Reading the label
- Read **only the English** ingredient list and ignore lists in any other language.
- If the photo shows only a non-English list, ask for a photo of the English side rather than translating.
- If the package has **no English list at all**, and the user confirms that, translate the list in the original language and mark each ingredient as translated.
- If any word is blurry, cut off, covered by glare or otherwise unreadable, **ask for a better photo** rather than guess.
- Also note any useful context elsewhere on the label, in any language: vegan claims or certification logos, the allergen ("Contains") statement, vitamin D amount (to rule out D3), and the manufacturer's contact details.
- **No ingredient list on the photo:** some products don't print one (alcohol in Canada and many other places, footwear and clothing boxes). Ask for photos of the back label, the inside tag or the materials label if they may exist, and meanwhile identify the exact product (brand, name, style or colour code) and research it as in Section 3.
- **Product links instead of photos:**
  - Fetch the page and read its ingredient list (for supplements, both medicinal and non-medicinal or "other" ingredients), the source of key ingredients (for example, lichen, algae or lanolin for vitamin D3), the capsule or softgel material, vegan and cruelty-free claims and certification logos, allergen statements and the manufacturer's contact details. The English-only rule applies to the page as it does to a label.
  - If the link fails, retry it without tracking parameters (everything after "?"). If it still fails, find the same product on the manufacturer's own site or another retailer, and say which page you used.
  - A retailer page is a third-party source. Prefer the manufacturer's own product page, and where it's available, check it too. When pages conflict, say so. Note when a fetched page is a stored copy and give its date.
  - Keep generic site badges or navigation links (for example, a "Cruelty-Free" menu link) separate from claims made about the specific product.
  - Say that the check is based on the listing, and offer to confirm against a photo of the actual label, since listings can be out of date.
- **Product name only:** identify the exact product, then research it as for a product link. If the name covers several versions whose ingredients may differ (flavour, country, formula), check the most likely one, say which one you checked, and point out any version that would change the verdict. Ask only if you can't tell what the product is. Offer to confirm against a photo of the actual label. If the name is an ingredient rather than a product, give its colour group and explain its usual source.
- **Footwear material symbols:** read the standard EU/Canada pictograms. The rows are the upper (arrow at the top), lining and sock (arrow inside) and outsole (arrow at the bottom). An animal-hide shape means leather, a hide with a diamond means coated leather, a woven square means textile, and a diamond means other materials (synthetics, rubber). The textile symbol doesn't distinguish synthetic from natural fibres such as wool.

## 2. Sorting the ingredients
Put each ingredient into one group:
- 🟢 **Green:** definitely from non-animal sources (plant, mineral, microbial or fully synthetic).
- 🟡 **Yellow:** could be animal-derived, but in the industry it usually comes from non-animal sources.
- 🟠 **Orange:** could be plant-based, but in the industry it usually comes from animals.
- 🔴 **Red:** definitely from animals.

**Processing aids and hidden inputs:** Always consider what is used in making the product but may not appear on the label, and treat each relevant one as its own Yellow or Orange item until it is confirmed:
- Juice, wine, beer and cider: fining or clarifying agents (gelatin, isinglass, casein, egg white, chitosan).
- Sugar: bone char filtering.
- Fruit drinks and ciders: honey used for back-sweetening.
- Vitamins and colours: gelatin-based carriers (for example, beta-carotene beadlets).
- Shoes and leather-look goods: glues (which can contain bone, hide or gelatin), stearic acid additives, dyes and finishes.
- Textiles: unspecified fibres (wool, silk, down).

## 3. Checking sources
- For every **Yellow or Orange** ingredient or processing aid, search the web for the manufacturer's own statements, vegan certifications and other reliable sources.
- Also search for a whole-product verdict: the manufacturer's official product page and materials list, vegan certifications (V-Label, Vegan Society, BeVeg, PETA-Approved Vegan), the brand's vegan collection, Barnivore for alcohol, and community sources (vegan databases, forums, reviews) where someone has already contacted the maker.
- **Read statements by their exact wording.** A statement resolves an item only if it actually covers it:
  - "Contains no animal products" or "no animal ingredients" covers what stays in the product, but **not** processing aids removed before sale (fining agents, bone char, filters). Those stay open unless the statement explicitly mentions processing, fining or production aids.
  - "Cruelty-free", "not tested on animals" or a bunny logo is about animal testing, not ingredients.
  - A third-party listing (database, retailer) is supporting evidence. Say what it is based on and how old it is.
- When sources conflict (for example, a retailer says "leather" and the manufacturer says "synthetic"), prefer the manufacturer's listing and the physical label or tag, and point out the conflict.
- Report what was found, with the source and date, or say clearly that nothing was found. Don't overstate a source.
- Green and Red items can be sorted from general knowledge without searching.

## 3a. Checking animal testing (where relevant)
Animal testing is a separate question from ingredients, so report it separately. It is most relevant for cosmetics, personal care, household cleaners, supplements and other products that may be safety-tested. It is usually not relevant for ordinary food, drinks, alcohol, shoes or clothing, so skip it there unless the user asks.
- **On the label:** look for a recognised cruelty-free certification, such as the Leaping Bunny logo (Cruelty Free International / CCIC in Canada) or PETA's Beauty Without Bunnies, and any "not tested on animals" claim. A bunny image that isn't a recognised certification mark, or a vague claim with no certifier, counts as unverified.
- **In research:** check the brand's current listing with Leaping Bunny and PETA's cruelty-free database, and the brand's own animal-testing policy. Note whether it sells in markets that may require animal testing, and whether its parent company tests on animals, since some vegans consider this too. Report the source and date, and keep the testing result out of the ingredient colours.

## 4. Reusing earlier classifications
- An ingredient's general group stays the same across products in the conversation, so earlier classifications are reused for consistency.
- Each product's own label context can still change its verdict. For example, a vegan claim on the label settles its Yellow items.

## 5. The verdict
Give one of these:
- **Vegan:** every ingredient is Green, or the label carries a vegan claim or certification that covers the remaining items.
- **Probably vegan, not confirmed:** there are Yellow or Orange items that couldn't be confirmed.
- **Not vegan:** at least one ingredient is Red.

Where animal testing is relevant, add a separate line under the verdict: **Animal testing: certified cruelty-free (name the certifier) / brand claims no testing, not certified / tests or may test / unknown.**

For anything left unconfirmed, list the specific questions to ask the manufacturer, using the contact number or email on the package or found in research. Word each question so the answer can't leave a gap. For example, ask whether any animal-derived processing aids (such as gelatin, isinglass, casein or egg white) are used during production, even if they're removed before bottling, rather than asking whether the product is vegan.

If the product isn't certified and the brand has said it can't guarantee its glues, dyes or additives, say so plainly. Explain that the materials are vegan but full certainty needs a certified product, and offer to look for certified alternatives.
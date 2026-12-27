# MedEvents

**Open the app: https://shawlab-moffitt.github.io/MedEvents/**

One web page that checks a medicine list for interactions, doubled ingredients and side effects that add up. It reads Google Sheets, Excel, CSV and photos of labels, in English and Chinese. The interface is in Traditional Chinese, with an English button at the top.

It is a list of questions for a pharmacist. It is not medical advice, and "nothing flagged" does not mean safe.

## Put it online

1. Add `index.html`, `tw_products.txt` and `MedEvents_Template.xlsx` to a GitHub repository.
2. In the repository, open Settings, then Pages. Choose "Deploy from a branch", then your main branch and the root folder.
3. Open the address GitHub gives you. There is no build step, server, account or API key.

Never commit a real medicine list to the repository.

## Your list

| Column | Needed? | Notes |
|---|---|---|
| Medication / 药名 | Yes | Brand, generic or Chinese name |
| Strength / 规格 | No | |
| Directions / 用法用量 | No | |
| Ingredients / 成分 | No | Separate with commas. Fill this in when a name is not recognized |
| Start date / 开始日期 | No | |
| Status / 状态 | No | Taking or Stopped. Blank counts as Taking |
| Notes / 备注 | No | |

A Google Sheet must be shared as "Anyone with the link", and the page can only read it. Medicines added on the page stay in the browser until you choose "Copy new for sheet" and paste them in.

## How it checks

1. **Built-in dictionary and rules.** About 560 ingredients, common Chinese products, and 116 rules. These work offline.
2. **Taiwan FDA product list.** `tw_products.txt` holds about 16,000 current products with their official ingredients. A photo is matched by the license number on the box (such as 衛部藥輸字第026216號), by the insurance code on a pharmacy bag (such as BC26216100), or by brand name. Typed names and sheet rows use it too. When the label lists an ingredient that the official entry lacks, both are kept.
3. **Name lookup.** If a photo shows no known medicine, the words next to the strength are looked up for you. Unknown names go to RxNorm. Unknown Chinese names go through Chinese Wikipedia first. The page asks you to confirm these matches.
4. **FDA labels.** openFDA label text is searched for each pair, and the matching passage is shown with a link to DailyMed.
5. **Side effect reports.** The reactions most often reported to the FDA. These are counts of reports, not rates or proof of cause.

After a photo, every name and ingredient on the label is listed with its English name and links to translate it or search it. Herbs and fillers come from a built-in glossary and are translated but not checked. When one character looks misread, the page suggests the likely ingredient and waits for you to confirm.

Anything it cannot recognize is listed as "Not checked".

## Limits

- NLM closed its free interaction service in January 2024, so the rules are built in. Coverage here is common interactions, not all of them.
- The rules need review by a pharmacist before you share this with patients.
- It does not consider dose, age, kidney function, allergies or pregnancy.
- The Chinese wording of the warnings needs review by a Chinese-speaking pharmacist.
- Evidence for herbs and traditional medicines is thin, and few have FDA labels.
- Label reading can mistake a digit. The page asks people to compare every field with the package.
- openFDA allows about 1,000 requests a day from one internet address without a key.

## Privacy

The list is stored only in the browser, unencrypted. Photos are read on the device and never uploaded. With lookups on, medicine names go to openFDA, RxNorm and Chinese Wikipedia. The translate and search links send that text to Google, Wikipedia, PubMed or DailyMed only when tapped. The first photo downloads the label reader, about 21 MB, from jsDelivr.

## Updating the Taiwan list

The list was built on 25 December 2026 from the Taiwan FDA license dataset (https://data.gov.tw/dataset/9122), which is updated weekly. Cancelled licenses, raw materials and products only doctors administer are left out. New products will be missing until the file is rebuilt.

## Adding a medicine or rule

Edit `index.html`. Search for `const DRUGS` and add a line:

    id ; flags ; English names ; Chinese names

Products with several ingredients are under `const COMBOS`, and interactions are under `const RULES`. The comments there explain the format. Chinese wording is in `const ZH`, keyed by the English text. A rule without an entry there shows in English.

## Credits

Product list: Taiwan Food and Drug Administration, Open Government Data License version 1.0. openFDA and RxNorm (US government, public). PP-OCRv4 and PP-OCRv5 models by PaddlePaddle (Apache 2.0), packaged by @gutenye/ocr-models (MIT) and pdfmarkdown-ppocrv5-models (Apache 2.0). ONNX Runtime Web (MIT). Traditional to simplified table derived from OpenCC (Apache 2.0).

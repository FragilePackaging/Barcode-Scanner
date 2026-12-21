# Product Scanner 🥫
Type in a product's barcode and get its nutrition facts plus a simple **health rating out of 10**.
## What it does
1. You enter a barcode (UPC) number.
2. It searches the **USDA FoodData Central** database and finds the product with that exact barcode.
3. It prints the nutrition facts: calories, protein, carbs, fat, sugar, sodium and fiber.
4. It scores the product from **0 to 10**:
   - starts at 10
   - loses points for high calories, sugar, sodium and fat
   - gains points for fiber and protein
   - then labels it Excellent, Good, Average or Poor
## Run it
1. Get a free API key from https://fdc.nal.usda.gov/api-key-signup
2. Set it as an environment variable (the key is never stored in the code):
   - Windows (PowerShell): `$env:USDA_API_KEY="your-key"`
   - Mac/Linux: `export USDA_API_KEY="your-key"`
3. `pip install requests`
4. `python yuka.py`
## Built with
Python · requests · USDA FoodData Central API

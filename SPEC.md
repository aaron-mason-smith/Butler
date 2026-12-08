# PrepList — Weekly Meal & Grocery List Generator (v1.1.4 — MVP)

## 1. Product Overview & Architecture
- **Purpose:** Mobile-first, browser-based meal planning and aggregated grocery checklist tool for planning batch meals, scaling serving sizes, and shopping efficiently.
- **Platforms:** Designed for desktop browsers on macOS (Chrome/Safari) and mobile browsers on Android (Google Pixel), running locally from a single `index.html` file without a backend server.
- **Persistence:** State is saved in browser `localStorage` under key `preplist_v1_1_4_state`.
- **Views & Modals:**
  - `1. Plan Meals` view: meal selection, serving steppers, estimated calories per serving, and recipe creation entry point.
  - `2. Shop List` view: ad-hoc item entry with aisle selection, progress counter, aisle-grouped checkboxes, and `Uncheck All`.
  - `+ Add Recipe` modal: recipe metadata + Image (Photo OCR) or Manual Entry (bulk line-by-line paste or single-item entry) + automatic metric conversion + OCR confirmation gate.
  - `Code Tour` modal: plain-English architecture summary for PM learning.

## 2. Initial Baseline Behavior & Edge Cases (v1.0)
- **Baseline Recipes:** Four pre-configured meals with ingredient quantities defined **per 1 serving**:
  1. Burrito bowls (`burrito-bowls`)
  2. Roast vegetable salad (`roast-veg-salad`)
  3. Beef bulgogi (`beef-bulgogi`)
  4. BBQ meat, roast potatoes & garden salad (`bbq-meat-potatoes`)
- **Serving Controls & Bounds:**
  - Tapping a meal card toggles servings between `0` and `2`.
  - Stepper controls (`−` / `+`) increment or decrement servings by `1`, clamped between `0` and `12`.
- **Grocery Aggregation Rules:**
  - Only recipes with `servings > 0` contribute ingredients.
  - Quantities scale linearly (`ing.qty * servings`).
  - Matching ingredients are merged using a normalized key of `name.toLowerCase()|unit.toLowerCase()`, summing quantities and collecting unique contributing meal names.
  - Different units for the same ingredient name do not merge automatically (e.g., `g` vs `can` stay distinct).
- **Quantity Formatting:**
  - Numbers are rounded to 2 decimal places (`Math.round(qty * 100) / 100`).
  - `g >= 1000` displays in `kg` (e.g., `1.5 kg`), and `ml >= 1000` displays in `L`.
- **Custom Items & Checkboxes:**
  - Users can add ad-hoc custom items and delete individual custom items (`✕`).
  - Toggling an item updates `checkedItems` in `localStorage`; unchecked items sort before checked items within each aisle.
  - `Uncheck All` clears checked states; `Reset All` zeroes servings and clears custom items and checked states.

## 3. Data Schema & State Contract
- **Ingredient Object:** `{ name: string, qty: number, unit: string, aisle: string }` (stored per 1 serving on recipes).
- **Recipe Object:** `{ id: string, name: string, emoji: string, prepTime: string, tags: string[], ingredients: Ingredient[] }`.
- **Persisted `appState`:**
  - `activeTab`: `'plan' | 'shop'`
  - `customRecipes`: `Recipe[]`
  - `servings`: `{ [recipeId: string]: number }`
  - `customItems`: `{ id: string, name: string, aisle: string }[]`
  - `checkedItems`: `{ [itemKey: string]: boolean }`

## 4. Implemented Features (v1.1.4 MVP)
### Change A: Woolworths Online Aisle Order & Icons
- **Aisle Order & Icons:**
  1. Fruit & Veg (`🥦`)
  2. Poultry, Meat & Seafood (`🥩`)
  3. Deli (`🧀`)
  4. Dairy, Eggs & Fridge (`🥛`)
  5. Bakery (`🍞`)
  6. Freezer (`❄️`)
  7. Pantry (`🥫`)
  8. Snacks & Confectionery (`🍿`)
  9. Drinks (`🥤`)
  10. Custom Extras (`📝`)
- **Acceptance Criteria:**
  - All baseline recipe ingredients map to Woolworths categories above (no legacy aisle names or uncategorized items).
  - Shopping list sections render in the exact order above when items exist in those aisles.

### Change B: Manual Recipe Entry (Bulk Paste or Line-by-Line) & Metric Conversion
- **Scope Decision:** Direct client-side URL `fetch()` was removed due to browser CORS restrictions on recipe websites.
- **Acceptance Criteria:**
  - Users can add recipes via **Manual Entry** by either pasting a multi-line ingredient block (`Parse Pasted Lines`) or adding single ingredients one by one with `name`, `qty`, `unit`, and Woolworths `aisle`.
  - Parser strips leading bullets and checkbox glyphs (`▢`, `☐`, `□`), ignores standalone checkbox lines and section headings ending in `:`, prefers explicit metric values in parentheses (e.g., `(625ml)`), and converts non-metric units (`oz`, `lb`, `fl oz`, `cup`, `stick`) to metric (`g` or `ml`).
  - Saved custom recipes persist in `customRecipes` via `localStorage` and scale with serving controls.

### Change C: Estimated Calories per Serve
- **Acceptance Criteria:**
  - Each meal calculates estimated calories per serving (`estimateMealKcalPerServing`) from its calibrated per-serving ingredients.
  - Meal cards display `~X kcal / serve`, the recipe modal shows a live per-serve estimate as ingredients/servings change, and the header displays average kcal per serving across active servings.

### Change D: Image (Photo OCR) Extraction + User Confirmation *(Pending Real-Image UAT)*
- **Acceptance Criteria:**
  - Users can choose between **Image (Photo OCR)** and **Manual Entry** when adding a recipe.
  - Photo mode supports image selection/capture (`accept="image/*"`, `capture="environment"`), previews the image, runs OCR (`tesseract.js`) into editable text, converts non-metric units to metric, and stages parsed items.
  - Ingredients extracted via OCR must be explicitly confirmed by the user (via the confirmation checkbox/review step) before being included in the saved recipe.
- **Verification Note:** Unit/bulk line parsing verified in v1.1.4; live photo OCR flow still pending end-to-end test with a recipe photo.

## 5. Future Backlog / Out-of-Scope (Do Not Build Yet — v1.2+)
1. **Grouping & Ordering Recipes:** Allow users to categorize, group (e.g., by meal type, protein, or tag), and reorder recipes in the meal planner view.
2. **Pantry Stock & Auto-Exclusion:** Maintain an editable "Pantry" inventory of staple items already on hand (oils, herbs, spices, condiments) so recipes automatically exclude in-stock pantry staples from the generated shopping list.
3. **In-App Recipe Editing:** Allow editing existing recipes (name, servings, ingredients, quantities, and aisles) directly inside the UI rather than only adding new ones.
4. **Multi-Account & Shared Household Support:** Support multiple user accounts or shared access to a single household meal plan and shopping list (e.g., syncing between Aaron and Claire across devices).
5. **Conversational Pantry Restock via Gemini:** Allow telling Gemini which pantry items need restocking and having them automatically added to the shopping list for the next shop.
6. Fix bug - jambalaya added has 2300kCal per serve, because the ingredients I entered served 5 not 1. This should be a factor in the recipe add section 

## 6. Regression Guardrails
- Preserve the 4 baseline recipes, metric/household units, and duplicate-ingredient merging logic.
- Keep core single-user planning and shopping functional in `localStorage` until multi-user/cloud sync (Backlog #4/#5) is intentionally architected.
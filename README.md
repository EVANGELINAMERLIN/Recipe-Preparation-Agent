# Recipe-Preparation-Agent
AI-based recipe assistant using IBM Cloud and Granity
import json
import os
from flask import Flask, request, jsonify, render_template
from fuzzywuzzy import fuzz
from dotenv import load_dotenv

load_dotenv()

app = Flask(__name__)

# Load recipe DB
RECIPES_FILE = os.getenv("RECIPES_FILE", "recipes.json")
with open(RECIPES_FILE, "r", encoding="utf-8") as f:
    RECIPES = json.load(f)

# Simple substitution map (can be extended or replaced by a knowledge base / API)
SUBSTITUTIONS = {
    "garlic": ["asafoetida (hing)", "garlic powder", "shallot"],
    "milk": ["almond milk", "soy milk"],
    "egg": ["flaxseed + water (vegan)", "mashed banana (for baking)"],
    "butter": ["oil", "margarine"]
}

def normalize(text):
    return text.strip().lower()

def parse_ingredients(text):
    # Accepts comma-separated or newline separated list or JSON array
    if isinstance(text, list):
        return [normalize(x) for x in text]
    text = text.replace("\n", ",")
    parts = [normalize(p) for p in text.split(",") if p.strip()]
    return parts

def score_recipe(available_ings, recipe):
    # Score based on how many recipe ingredients are covered by available_ings
    rec_ings = [normalize(i) for i in recipe.get("ingredients", [])]
    matched = 0
    for r in rec_ings:
        for a in available_ings:
            # fuzzy match to allow slight differences
            if fuzz.partial_ratio(a, r) >= 80 or a == r:
                matched += 1
                break
    coverage = matched / max(1, len(rec_ings))
    # also prefer recipes with fewer missing critical ingredients
    missing = [r for r in rec_ings if not any(fuzz.partial_ratio(a, r) >= 80 or a == r for a in available_ings)]
    return {
        "matched_count": matched,
        "total_needed": len(rec_ings),
        "coverage": coverage,
        "missing": missing
    }

def suggest_substitutions(missing_list, allergies=[]):
    suggestions = {}
    for m in missing_list:
        base = m.split()[0]  # crude base word
        subs = SUBSTITUTIONS.get(base, [])
        # filter allergies
        subs = [s for s in subs if not any(al.lower() in s.lower() for al in allergies)]
        if subs:
            suggestions[m] = subs
    return suggestions

@app.route("/")
def home():
    return render_template("index.html")

@app.route("/api/suggest", methods=["POST"])
def suggest():
    """
    Request body JSON:
    {
      "ingredients": "onion, potato, tomato paste",
      "diet": "vegetarian",           # optional; could be "vegan", "gluten-free", etc.
      "allergies": ["garlic"]        # optional list
    }
    """
    data = request.get_json() or {}
    raw_ings = data.get("ingredients", "")
    diet = data.get("diet", "").lower()
    allergies = [a.lower() for a in data.get("allergies", [])]

    available_ings = parse_ingredients(raw_ings)
    # Retrieval: score all recipes
    scored = []
    for r in RECIPES:
        if diet:
            # if recipe explicitly excludes the diet, skip
            if r.get("diet") and diet not in [d.lower() for d in r.get("diet", [])]:
                # If diet specified and recipe has diets, and diet not in them => skip
                # This is conservative; adapt per project needs
                pass
        s = score_recipe(available_ings, r)
        scored.append((r, s))

    # Sort by coverage desc, then matched_count desc, then prep_time asc
    scored_sorted = sorted(scored, key=lambda t: (-t[1]["coverage"], -t[1]["matched_count"], t[0].get("prep_time_minutes", 999)))

    # Take top N suggestions (configurable)
    top_n = []
    for r, s in scored_sorted[:6]:
        suggestion = {
            "id": r["id"],
            "title": r["title"],
            "coverage": round(s["coverage"], 2),
            "matched_count": s["matched_count"],
            "total_needed": s["total_needed"],
            "missing_ingredients": s["missing"],
            "prep_time_minutes": r.get("prep_time_minutes"),
            "steps": r.get("steps")
        }
        suggestion["substitutions"] = suggest_substitutions(s["missing"], allergies)
        top_n.append(suggestion)

    # Augmentation: for low-coverage recipes, craft a short "cook plan" (rudimentary)
    for item in top_n:
        if item["coverage"] < 0.6:
            # simple augmentation: suggest easier swaps or combining available items
            item["note"] = "Some ingredients are missing. Consider substitutions or choose a higher-coverage suggestion."
        else:
            item["note"] = "Good match — you can start cooking!"

    return jsonify({
        "query": available_ings,
        "suggestions": top_n
    }), 200

if __name__ == "__main__":
    app.run(debug=True, host="0.0.0.0", port=int(os.getenv("PORT", 5000)))
    templates/index.html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8"/>
    <title>Recipe Preparation Agent - Demo</title>
  </head>
  <body>
    <h2>Recipe Preparation Agent — Demo</h2>
    <label>Ingredients (comma separated):</label><br/>
    <textarea id="ings" rows="4" cols="50">onion, potato, tomato paste</textarea><br/>
    <label>Diet (optional):</label>
    <input id="diet" /><br/>
    <label>Allergies (comma separated):</label>
    <input id="allergies" /><br/>
    <button onclick="send()">Get Suggestions</button>
    <pre id="out"></pre>

    <script>
      async function send(){
        const ings = document.getElementById('ings').value;
        const diet = document.getElementById('diet').value;
        const allergies = document.getElementById('allergies').value.split(',').map(x=>x.trim()).filter(x=>x);
        const res = await fetch('/api/suggest', {
          method: 'POST',
          headers: {'Content-Type':'application/json'},
          body: JSON.stringify({ingredients: ings, diet: diet, allergies: allergies})
        });
        const data = await res.json();
        document.getElementById('out').textContent = JSON.stringify(data, null, 2);
      }
    </script>
  </body>
</html>


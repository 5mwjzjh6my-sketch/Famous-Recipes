# Famous-Recipes
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Interactive Cookbook</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <style>
        .modal-animate {
            transition: opacity 0.25s ease, transform 0.25s ease;
        }
    </style>
</head>
<body class="bg-stone-50 text-stone-800 font-sans min-h-screen">

    <header class="bg-white border-b border-stone-200 sticky top-0 z-10 shadow-xs">
        <div class="max-w-6xl mx-auto px-4 py-6 flex justify-between items-center">
            <h1 class="text-3xl font-serif font-bold tracking-wide text-amber-800">✨ My Digital Cookbook</h1>
            <p class="text-sm text-stone-500 italic">Handcrafted Recipes & Nutrition</p>
        </div>
    </header>

    <main class="max-w-6xl mx-auto px-4 py-10">
        <div id="recipe-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            </div>
    </main>

    <div id="recipe-modal" class="fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4 hidden opacity-0 modal-animate">
        <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl transform scale-95 transition-transform duration-250">
            
            <div class="relative h-48 bg-amber-100 flex items-center justify-center overflow-hidden">
                <div id="modal-tag" class="absolute top-4 left-4 bg-amber-800 text-white text-xs font-bold uppercase tracking-wider px-3 py-1 rounded-full"></div>
                <button onclick="closeModal()" class="absolute top-4 right-4 bg-white/80 hover:bg-white text-stone-800 font-bold p-2 rounded-full shadow-md transition-all">
                    ✕
                </button>
                <h2 id="modal-title" class="text-3xl font-serif font-bold text-stone-900 px-6 text-center z-10"></h2>
            </div>

            <div class="p-6 space-y-6">
                <div>
                    <h3 class="text-xs font-bold uppercase tracking-wider text-stone-400 mb-3">Macronutrients & Info</h3>
                    <div class="grid grid-cols-4 gap-2 text-center">
                        <div class="bg-amber-50 p-3 rounded-xl border border-amber-100">
                            <span id="modal-calories" class="block text-lg font-bold text-amber-900"></span>
                            <span class="text-xs text-stone-500">Calories</span>
                        </div>
                        <div class="bg-red-50 p-3 rounded-xl border border-red-100">
                            <span id="modal-protein" class="block text-lg font-bold text-red-900"></span>
                            <span class="text-xs text-stone-500">Protein</span>
                        </div>
                        <div class="bg-blue-50 p-3 rounded-xl border border-blue-100">
                            <span id="modal-carbs" class="block text-lg font-bold text-blue-900"></span>
                            <span class="text-xs text-stone-500">Carbs</span>
                        </div>
                        <div class="bg-yellow-50 p-3 rounded-xl border border-yellow-100">
                            <span id="modal-fats" class="block text-lg font-bold text-yellow-900"></span>
                            <span class="text-xs text-stone-500">Fats</span>
                        </div>
                    </div>
                </div>

                <hr class="border-stone-100">

                <div class="grid grid-cols-1 md:grid-cols-5 gap-6">
                    <div class="md:col-span-2">
                        <h3 class="font-serif font-bold text-lg text-stone-900 mb-3 border-b pb-1 border-stone-200">Ingredients</h3>
                        <ul id="modal-ingredients" class="space-y-2 text-sm text-stone-600 list-disc list-inside">
                            </ul>
                    </div>
                    
                    <div class="md:col-span-3">
                        <h3 class="font-serif font-bold text-lg text-stone-900 mb-3 border-b pb-1 border-stone-200">Instructions</h3>
                        <ol id="modal-instructions" class="space-y-3 text-sm text-stone-600 list-decimal list-inside">
                            </ol>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // ==========================================
        // HOW TO ADD YOUR RECIPES:
        // Just add a new block inside the [ ] brackets below. 
        // Follow the exact formatting of the examples!
        // ==========================================
        const recipes = [
            {
                id: 1,
                title: "Classic Avocado Toast",
                category: "Breakfast",
                description: "Crispy sourdough topped with creamy, seasoned avocado and a perfectly poached egg.",
                macros: { calories: "350 kcal", protein: "14g", carbs: "28g", fats: "22g" },
                ingredients: [
                    "1 thick slice of sourdough bread",
                    "1/2 ripe avocado",
                    "1 fresh egg (poached or fried)",
                    "Red pepper flakes & sea salt to taste",
                    "Squeeze of fresh lemon juice"
                ],
                instructions: [
                    "Toast the sourdough bread to your preferred level of crispiness.",
                    "In a small bowl, mash the avocado with the lemon juice, salt, and pepper flakes.",
                    "Poach or fry your egg in a pan.",
                    "Spread the mashed avocado evenly across the toasted bread.",
                    "Top with the cooked egg, garnish with extra spices, and serve immediately."
                ]
            },
            {
                id: 2,
                title: "Garlic Butter Grilled Salmon",
                category: "Dinner",
                description: "Succulent salmon fillet seared with rich garlic butter and fresh herbs.",
                macros: { calories: "480 kcal", protein: "38g", carbs: "2g", fats: "34g" },
                ingredients: [
                    "1 salmon fillet (approx. 200g)",
                    "1 tbsp unsalted butter",
                    "2 cloves garlic, minced",
                    "1 tbsp fresh dill, chopped",
                    "Lemon wedges for serving"
                ],
                instructions: [
                    "Pat the salmon fillet completely dry and season both sides with salt and pepper.",
                    "Melt butter in a skillet over medium-high heat, then add the minced garlic.",
                    "Place salmon skin-side down in the skillet and sear for 4-5 minutes.",
                    "Flip the fillet and cook for another 3 minutes, spooning the melted garlic butter over the top.",
                    "Remove from heat, garnish with dill, and squeeze fresh lemon juice over it before serving."
                ]
            }
            // 💡 Paste your next recipe right here! Don't forget a comma between blocks.
        ];

        // Function to render all recipes on the home page grid
        function displayRecipes() {
            const grid = document.getElementById('recipe-grid');
            grid.innerHTML = recipes.map(recipe => `
                <div onclick="openModal(${recipe.id})" class="bg-white rounded-2xl overflow-hidden border border-stone-200/80 shadow-xs hover:shadow-xl hover:-translate-y-1 transition-all duration-300 cursor-pointer flex flex-col justify-between">
                    <div class="p-6">
                        <span class="inline-block bg-amber-100 text-amber-900 text-xs font-semibold tracking-wide px-2.5 py-1 rounded-full mb-3">${recipe.category}</span>
                        <h3 class="text-xl font-serif font-bold text-stone-900 mb-2 hover:text-amber-800 transition-colors">${recipe.title}</h3>
                        <p class="text-sm text-stone-500 line-clamp-2">${recipe.description}</p>
                    </div>
                    <div class="bg-stone-50 px-6 py-4 border-t border-stone-100 flex justify-between text-xs font-medium text-stone-500">
                        <span>🔥 ${recipe.macros.calories}</span>
                        <span>💪 P: ${recipe.macros.protein}</span>
                        <span>🍞 C: ${recipe.macros.carbs}</span>
                    </div>
                </div>
            `).join('');
        }

        // Modal Functionality
        const modal = document.getElementById('recipe-modal');

        function openModal(id) {
            const recipe = recipes.find(r => r.id === id);
            if (!recipe) return;

            // Fill in text details
            document.getElementById('modal-title').innerText = recipe.title;
            document.getElementById('modal-tag').innerText = recipe.category;
            document.getElementById('modal-calories').innerText = recipe.macros.calories;
            document.getElementById('modal-protein').innerText = recipe.macros.protein;
            document.getElementById('modal-carbs').innerText = recipe.macros.carbs;
            document.getElementById('modal-fats').innerText = recipe.macros.fats;

            // Fill in ingredients list
            document.getElementById('modal-ingredients').innerHTML = recipe.ingredients
                .map(ing => `<li class="pl-1">${ing}</li>`).join('');

            // Fill in instructions list
            document.getElementById('modal-instructions').innerHTML = recipe.instructions
                .map(step => `<li class="pl-1 mb-1">${step}</li>`).join('');

            // Reveal modal with smooth animation
            modal.classList.remove('hidden');
            setTimeout(() => {
                modal.classList.remove('opacity-0');
                modal.querySelector('.transform').classList.remove('scale-95');
            }, 10);
        }

        function closeModal() {
            modal.classList.add('opacity-0');
            modal.querySelector('.transform').classList.add('scale-95');
            setTimeout(() => {
                modal.classList.add('hidden');
            }, 250);
        }

        // Close modal if user clicks outside the inner box
        modal.addEventListener('click', (e) => {
            if (e.target === modal) closeModal();
        });

        // Initialize the website
        displayRecipes();
    </script>
</body>
</html>

✅ Step 1: Install
npm install -D tailwindcss postcss autoprefixer

✅ Step 2: Init config  

👉 Ye 2 files banata hai:
tailwind.config.js
postcss.config.js

npx tailwindcss init -p

✅ Step 3: Config update
  content: ["./*.html"],


✅ Step 4: CSS file banao

src/input.css


✅ Step 5: Build command run karo
npx tailwindcss -i ./src/input.css -o ./src/output.css --watch

✅ Step 6: HTML me link karo (important 🔥)
<link href="./src/output.css" rel="stylesheet">
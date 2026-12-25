# தமிழர்கள் ஒன்று சேருவோம் — KAMAL

உலகெங்கும் வாழும் தமிழர்கள் இணையும் தளம் (Global Tamil Unity & Registration Portal).

## இந்த ZIP கோப்பில் உள்ளவை
- `index.html` — முக்கிய வெப்சைட் கோப்பு (HTML, CSS, JS அனைத்தும் ஒரே கோப்பில்).
- `.nojekyll` — GitHub Pages-ல் CSS/JS தடையின்றி load ஆக உதவும் கோப்பு.
- `README.md` — இந்த வழிகாட்டி.

## Upload செய்வதற்கு முன் நீங்கள் செய்ய வேண்டியவை
1. இந்த ZIP-ஐ Extract செய்து கொள்ளுங்கள்.
2. அதே folder-க்குள் உங்கள் படங்களை இந்தப் பெயர்களில் (small letters) போடுங்கள்:
   - `hero.jpg` (Hero background image)
   - `me.jpg` (Portrait card image)
   - `img1.jpg`, `img2.jpg`, `img3.jpg` (Gallery images)
3. **Google Sheet இணைக்க:** `index.html` கோப்பை Notepad / VS Code-ல் திறந்து `YOUR_GOOGLE_SCRIPT_WEB_APP_URL` என்ற இடத்தில் உங்கள் Google Apps Script Web App URL-ஐப் போட்டு Save செய்யவும்.
4. **GitHub Pages-ல் Deploy:**
   - GitHub-ல் புதிய Public repository உருவாக்கி எல்லா கோப்புகளையும் upload செய்யவும்.
   - `Settings` → `Pages` → Branch: `main` / `/ (root)` → `Save`.
5. **Vercel-ல் Deploy:**
   - GitHub repository-ஐ Import செய்யவும்.
   - Framework Preset: `Other`, Root Directory: `./` → `Deploy`.

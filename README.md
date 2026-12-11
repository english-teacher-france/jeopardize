# Jeopardize — English Class Jeopardy

*[Version française ci-dessous](#-version-française)*

A mobile-first web app (free to host on **GitHub Pages**) to play Jeopardy in English class with high school students.

- **Default language**: English (can be switched to French in Settings ⚙️).
- **Separate questions file**: all questions are stored in `questions.csv` (semicolon `;` separated).

---

## How to update questions (no coding required)

1. Open **`questions.csv`** on GitHub (or download it and open it with **Excel** / **LibreOffice Calc**).
2. Keep the 5 columns separated by a semicolon (`;`):
   `Category;Points;Question;Answer;Hint`
   - **Category**: the topic (e.g., `Grammar & Tenses`, `UK & US Culture`, etc.)
   - **Points**: `100`, `200`, `300`, `400`, or `500`
   - **Question**: the question asked to students
   - **Answer**: the expected answer
   - **Hint**: an optional hint (can be left empty)
3. On GitHub, click the **pencil icon (Edit this file)**, edit your rows, then click **Commit changes**. The app updates automatically!

---

## How to host on GitHub Pages

1. Go to **Settings** > **Pages** in your GitHub repository.
2. Under **Build and deployment / Source**, select **Deploy from a branch**.
3. Choose the branch (`main` or `testing`) and the **`/ (root)`** folder, then click **Save**.
4. Your app will be live at `https://fred-kite.github.io/jeopardize/`!

---

# 🇫🇷 Version française

Application web mobile-first (hébergeable gratuitement sur **GitHub Pages**) pour jouer à Jeopardy en cours d'anglais avec des lycéens.

- **Langue par défaut** : Anglais (modifiable en Français dans les paramètres ⚙️).
- **Questions séparées** : toutes les questions sont dans `questions.csv` (séparateur point-virgule `;`).

---

## Comment mettre à jour les questions (sans savoir coder)

1. Ouvrez le fichier **`questions.csv`** sur GitHub (ou téléchargez-le et ouvrez-le avec **Excel** / **LibreOffice Calc**).
2. Respectez les 5 colonnes séparées par un point-virgule (`;`) :
   `Category;Points;Question;Answer;Hint`
   - **Category** : le thème (ex : `Grammar & Tenses`, `UK & US Culture`, etc.)
   - **Points** : `100`, `200`, `300`, `400` ou `500`
   - **Question** : la question posée aux élèves
   - **Answer** : la réponse attendue
   - **Hint** : un indice optionnel (peut rester vide)
3. Sur GitHub, cliquez sur l'icône **crayon (Edit this file)**, modifiez vos lignes, puis cliquez sur **Commit changes**. L'application se mettra à jour automatiquement !

---

## Comment héberger l'application sur GitHub Pages

1. Allez dans **Settings** > **Pages** de votre dépôt GitHub.
2. Sous **Source**, sélectionnez **Deploy from a branch**.
3. Choisissez la branche (`main` ou `testing`) et le dossier **`/ (root)`**, puis cliquez sur **Save**.
4. Votre application sera accessible en ligne sur `https://fred-kite.github.io/jeopardize/` !

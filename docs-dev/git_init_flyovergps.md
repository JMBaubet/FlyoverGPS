# FlyoverGPS - Initialisation Git et GitHub

## 1️⃣ Initialiser un dépôt Git local

```bash
git init
```

## 2️⃣ Créer un fichier `.gitignore`

```text
# Node
node_modules/
dist/
.env

# Tauri / Rust
src-tauri/target/
**/*.rs.bk

# VSCode
.vscode/
```

## 3️⃣ Ajouter tous les fichiers et commit initial

```bash
git add .
git commit -m "Initial commit - setup FlyoverGPS project"
```

## 4️⃣ Créer un dépôt GitHub

1. Aller sur [GitHub](https://github.com/) et se connecter.  
2. Cliquer sur **New repository**.  
3. Nom du repo : `FlyoverGPS`.  
4. Laisser vide pour README, licence, gitignore (tu l’as déjà localement).  
5. Cliquer sur **Create repository**.

## 5️⃣ Connecter le dépôt local au dépôt GitHub

```bash
git remote add origin https://github.com/<ton-username>/FlyoverGPS.git
```

> Remplacer `<ton-username>` par ton nom GitHub.

## 6️⃣ Pousser la branche principale sur GitHub

```bash
git branch -M main
git push -u origin main
```

## 7️⃣ Vérifier

- Le dépôt est maintenant sur GitHub avec ton code initial.  
- Les futurs commits pourront être poussés simplement avec `git add .`, `git commit -m "message"` et `git push`.

## 8️⃣ Fichiers standards GitHub

### `README.md`

```markdown
# FlyoverGPS

FlyoverGPS est une application desktop construite avec Tauri v2, Vue 3, Vuetify 3, Vue Router et TypeScript.

## Installation
```

git clone https://github.com/<ton-username>/FlyoverGPS.git
cd FlyoverGPS
npm install

```
### Développement
```

npm run dev       # Lance le serveur Vite
npx tauri dev     # Lance l'application desktop

```
### Build Production
```

npm run build && npx tauri build

```
L’exécutable sera dans `src-tauri/target/release/bundle/<platform>/`.

## Licence
Ce projet est sous licence Apache 2.0. Voir le fichier [LICENSE](LICENSE) pour plus de détails.
```

### `CONTRIBUTING.md`

```markdown
# Guide de contribution - FlyoverGPS

Merci de vouloir contribuer à FlyoverGPS !

## Règles de base
1. Fork le projet et crée une branche : `git checkout -b ma-feature`
2. Commit tes changements : `git add . && git commit -m "Description des changements"`
3. Push sur ta branche forkée : `git push origin ma-feature`
4. Ouvre une Pull Request sur le dépôt principal.

## Bonnes pratiques
- Respecte le style TypeScript / Vue du projet.
- Teste tes modifications avant de soumettre une PR.
- Mets à jour la documentation si nécessaire.
```

### `LICENSE`

> Copier le texte complet de la licence Apache 2.0 depuis : https://www.apache.org/licenses/LICENSE-2.0.txt

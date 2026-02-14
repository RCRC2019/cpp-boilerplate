# Modèle C++ pour VS Code

Un environnement de développement C++ prêt à l'emploi pour Visual Studio Code.  
Idéal pour les étudiants qui démarrent de nouveaux projets C++ — il suffit de copier, renommer et coder !

## 📦 Ce qui est inclus

- **Tâche de compilation** préconfigurée (`tasks.json`) – compile avec `g++` et les avertissements
- **Configuration du débogueur** (`launch.json`) – prêt pour `gdb` (ou `lldb` sur macOS)
- **Paramètres IntelliSense** (`c_cpp_properties.json`) – aide à la complétion de code
- Exemple `main.cpp` dans le dossier `src/`
- `Makefile` optionnel pour ceux qui préfèrent `make`

## 🛠 Prérequis

1. **Visual Studio Code** – [Télécharger](https://code.visualstudio.com/)
2. **Compilateur C++** (au choix) :
   - **Windows** : [MinGW-w64](https://www.msys2.org/) via MSYS2 (installer `gcc` et `gdb`)
   - **macOS** : Xcode Command Line Tools (`xcode-select --install`)
   - **Linux** : `build-essential` et `gdb` (ex. `sudo apt install build-essential gdb`)
3. **Extensions VS Code** (à installer depuis la vue Extensions) :
   - `ms-vscode.cpptools` (extension C/C++ de Microsoft)
   - (Optionnel) `formulahendry.code-runner` pour exécuter rapidement du code

## 🚀 Premiers pas

1. **Clonez ou téléchargez** ce dépôt.
2. Ouvrez le dossier dans VS Code (`Fichier > Ouvrir un dossier...`).
3. Ouvrez `src/main.cpp` – vous verrez un simple programme "Hello, World!".
4. Appuyez sur **`Ctrl+Maj+B`** pour compiler le projet.  
   L'exécutable `program.exe` (ou `program` sur Mac/Linux) sera créé.
5. Appuyez sur **`F5`** pour démarrer le débogage. Le programme s'exécutera et affichera le message.
6. Placez des points d'arrêt en cliquant à gauche des numéros de ligne, puis appuyez à nouveau sur `F5` pour parcourir le code pas à pas.

## 📁 Structure du projet

```
votre-projet/
├── .vscode/               # Paramètres VS Code
│   ├── tasks.json         # Instructions de compilation
│   ├── launch.json        # Configuration du débogueur
│   └── c_cpp_properties.json  # Paramètres IntelliSense
├── src/                   # Tous vos fichiers .cpp vont ici
│   └── main.cpp           # Point d'entrée exemple
├── Makefile               # (Optionnel) Compilation avec make
└── README.md              # Ce fichier
```

## ⚙️ Personnalisation

- **Ajouter d'autres fichiers sources** : Il suffit de placer des fichiers `.cpp` dans `src/`. La tâche de compilation les compile tous.
- **Modifier les options du compilateur** : Éditez le tableau `args` dans `.vscode/tasks.json`.
- **Changer de norme C++** : Modifiez `cppStandard` dans `.vscode/c_cpp_properties.json`.
- **Utiliser `make`** : Si vous préférez, supprimez `tasks.json` et utilisez le `Makefile` fourni. Lancez ensuite `make` dans le terminal.

## ❓ Dépannage

- **"g++ n'est pas reconnu"** – Le compilateur n'est pas dans le PATH. Ajoutez le dossier `bin` du compilateur (ex. `C:\msys64\ucrt64\bin` sous Windows) à votre PATH système et redémarrez VS Code.
- **Le débogueur ne démarre pas** – Vérifiez que `gdb` (ou `lldb` sur macOS) est installé. Sur macOS, vous devrez peut-être installer l'extension `CodeLLDB` si `lldb` ne fonctionne pas directement.
- **IntelliSense affiche des erreurs** – Assurez-vous que `c_cpp_properties.json` pointe vers le bon compilateur. Vérifiez aussi que vous avez sélectionné la bonne configuration (cliquez sur le mode de langue en bas à droite).

## 📄 Licence

Vous êtes libre d'utiliser ce modèle pour tout projet éducatif ou personnel. Aucune attribution requise.

---

Bon code ! 🎉
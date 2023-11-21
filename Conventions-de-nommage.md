
## **Créer une branche ?**

  `<type>/<name>/<issue_ID>` 

**Les types de branche :**

    - feature: Ajout d’une nouvelle fonctionnalité;

    - bugfix: Correction d’un bug;

    - hotfix: Correction d’un bug critique;

    - chore: Nettoyage du code;

    - experiment: Expérimentation de fonctionnalités.

**Le nom de la branche** décrit succinctement le but de celle-ci. Certaines règles doivent être respectées :\

    - Le nom doit faire moins de 50 caractères;
    - Le nom doit respecter la convention kebab-case (les mots doivent être en minuscule et liés par des tirets “-“);

Le reste fait référence au **numéro du ticket** (issue)

**Quelques exemples** \
`feature/add-users-controller`
 
`hotfix/profile-page-error/621`
 
`experiment/try-api-key`
 
`chore/remove-deprecated-method/924`

## **Nommer ses commits?**

**Le format**

    <type>(<portée>): <sujet>

    <description>

    <footer>

**Les types :**

    build: Système de build (example : gulp, webpack, npm)
    ci: Intégration continue (example scopes: Travis, Circle, BrowserStack, SauceLabs)
    docs: Documentation
    feat: Ajout d'une fonctionnalité
    fix: Correction de bogue
    perf: Amélioration des performances
    refactor: Changement du code qui ne change rien au fonctionnement
    style: Changement du style du code (sans changer la logique)
    test: Modification des tests

**Portée** définit quelle partie de votre librairie / application est affectée par le commit (cette information est optionnelle)
**Sujet** contient une description succinte des changements

    En utilisant l'impératif présent ("change", et non pas "changed" ou "changes")
    Sans majuscule au début
    Pas de "." à la fin de la description

Description permet de détailler plus en profondeur les motivations derrière le changement. Les règles sont les mêmes que pour la partie Sujet.
- Commit often!

- Follow [the guidelines](https://cbea.ms/git-commit/)

- Use imperative tense (avoid past tense).

- The title of the commit must be a summary of the content and not be too long (less than 50 characters).

- Prefer putting detailed information inside the commit's description.

- Put special keywords at the last line of your message (`Linked`, `Closes`, ...) to link it to an issue or a pull request.  
  See the [GitHub documentation](https://docs.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue) for more information.

  Example:
  ```sh
  git commit -m 'Infinite loop when pressing Alt-F4

  This was caused by a missing check in the event loop
  The program now checks when the window is set to close
  
  Linked #101'
  ```

### **How to submit a pull request?**

- Format your code using Mix Format & Prettier

- Make sure your code has a proper set of unit tests that all pass

- Once validated, merge to PR to `main` and remove the source branch with `git branch -D <branch_name>`.

### **How to update your feature branch?**

Use the following commands to update your feature branch with the latest changes from `main`:
```sh
# When checked out on your feature branch
git add .     # OPTIONAL: when you have uncommitted changes
git stash     # OPTIONAL: when you have uncommitted changes
git pull --rebase origin main
# Fix conflicts if needed
git stash pop # OPTIONAL: when you have uncommitted changes
```

Additionally, you can configure Git to always rebase by default when running `git pull`:
```sh
git config --global pull.rebase true
```

---

THANKS! 💚
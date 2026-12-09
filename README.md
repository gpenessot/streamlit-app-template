<p align="center">
  <a href="https://github.com/gpenessot/StreamlitTurbo">
    <img src="assets/images/successor-streamlitturbo.svg" alt="Ce template a un successeur : StreamlitTurbo, la même base générée en 30 secondes (uvx copier copy gh:gpenessot/StreamlitTurbo mon-app)" width="100%" />
  </a>
</p>

# streamlit-app-template

Un framework minimaliste mais complet pour développer rapidement des applications data avec Streamlit.

> **Ce template a un successeur : [StreamlitTurbo](https://github.com/gpenessot/StreamlitTurbo).**
> Il génère la même structure en 30 secondes, avec le thème, `uv` et `ruff` déjà câblés,
> au lieu de cloner et de nettoyer à la main. Ce dépôt reste fonctionnel et maintenu
> pour qui préfère partir d'un squelette qu'il lit en entier.

Tu veux aller de ce squelette à une app que ton équipe utilise vraiment, déployée,
authentifiée et rapide ? C'est exactement ce que couvre
**[Streamlit Unleashed](https://www.mes-formations-data.fr/formation/streamlit-unleashed)**.

## Structure

- `.streamlit/` - Configuration de Streamlit
- `assets/` - Ressources statiques (CSS, images)
- `data/` - Dossier pour stocker les données
- `models/` - Dossier pour les modèles ML
- `streamlit_app/` - Application Streamlit
  - `Home.py` - Page d'accueil
  - `pages/` - Pages supplémentaires
  - `data_loader.py` - Chargement des données
  - `utils.py` - Fonctions utilitaires
  - `visualizations.py` - Graphiques et visualisations
- `pyproject.toml` - Configuration du projet et dépendances

## Mise en route

### Méthode 1: Développement local avec uv

1. Cloner le dépôt
2. Installer [uv](https://docs.astral.sh/uv/) si ce n'est pas déjà fait
3. Installer les dépendances: `uv sync`
4. Lancer l'application: `uv run streamlit run streamlit_app/Home.py`

### Méthode 2: Avec Docker

1. Cloner le dépôt
2. Lancer avec Docker Compose: `docker-compose up`
3. Accéder à l'application sur http://localhost:8501

### Méthode 3: Développement avec Docker (hot reload)

1. Lancer le service de développement: `docker-compose --profile dev up streamlit-dev`
2. Accéder à l'application sur http://localhost:8502
3. Les modifications de code sont automatiquement rechargées

## Développement

### Qualité du code

- Linting: `uv run ruff check .`
- Formatage: `uv run ruff format .`
- Tests: `uv run pytest`

### CI/CD

Le projet inclut une pipeline GitHub Actions qui:
- Vérifie le code avec ruff
- Exécute les tests
- S'exécute sur chaque push et pull request

### Déploiement

#### HuggingFace Spaces

Le projet est prêt pour le déploiement sur HuggingFace Spaces grâce à la conteneurisation Docker.

#### Docker

- **Build**: `docker build -t streamlit-app .`
- **Run**: `docker run -p 8501:8501 streamlit-app`
- **Compose**: `docker-compose up` (production) ou `docker-compose --profile dev up` (développement)

## Aller plus loin

Ce template te donne la structure. Il ne te donne pas les décisions qui font la
différence entre une démo et une app qu'on garde en production :

- un design system cohérent plutôt qu'une accumulation de `st.markdown`
- l'authentification et la gestion des accès
- le cache et les performances quand le volume de données augmente
- le passage du local à une URL que tu partages sans rougir

**[Streamlit Unleashed](https://www.mes-formations-data.fr/formation/streamlit-unleashed)**
traite ces quatre points, du local au déploiement. 7 modules, 44 leçons, 297 €.

Si tu veux juste démarrer plus vite sur le même socle,
[StreamlitTurbo](https://github.com/gpenessot/StreamlitTurbo) est gratuit.

## Personnalisation

Ce framework est conçu pour être facilement étendu:

- Ajoutez vos propres fonctions dans `streamlit_app/`
- Créez de nouvelles pages dans `streamlit_app/pages/`
- Personnalisez le thème dans `.streamlit/config.toml`
- Modifiez les styles dans `assets/css/style.css`

---

## Qui maintient ce dépôt

Je suis **[Gaël Penessot](https://linkedin.com/in/gael-penessot)**, formateur Python data
et auteur de *[Business Intelligence avec Python](https://pim.ms/fXwQaXx)* (ENI Éditions).
J'aide les data analysts à sortir leur travail du notebook.

- 🎓 **[Streamlit Unleashed](https://www.mes-formations-data.fr/formation/streamlit-unleashed)** — des apps data production-ready, du local au déploiement
- 📩 **[Newsletter DataGyver](https://pim.ms/t8Oupvs)** — Python, SQL, Git, du code prêt à l'emploi
- 🛠️ **[Tous mes outils open source](https://github.com/gpenessot)**

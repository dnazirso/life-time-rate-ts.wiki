# Guidelines

- Rédaction de la CT
    - une nouvelle page dans [Conception](https://github.com/dnazirso/life-time-rate/wiki/Conception)
    - mettre le lien de la ct en commentaire dans l'issue
    - Description de l’objectif
    - Diagramme de séquence (si besoin)
    - Les objets manipulés
    - Maquette
- Le code
    - Respect la structure de dossier (clean code)
    - Test unitaire de chaque parties
        - infra
        - core
        - ui
    - SOLID / DRY / YAGNI / KISS
        - SOLID :
           - Single (responsibility)
           - Open (open/close)
           - Liskov (cherche sur wikipedia)
           - Interface
           - Dependency injection
        - DRY : Don’t repeat Yourself ( no copier-coller pliz )
        - KISS : Fonction simple facile à tester
        - YAGNI : Ce dont vous n’avez point besoin, vous ne le soumettez pas
    - `export default` directement sur les fonction exporter
        - don’t
        
        ```jsx
        function MaFonction () {
        ...
        }
        export default MaFonction
        ```
        
        - do :
        
        ```jsx
        export default function MaFonction () {
        ...
        }
        ```
        
    - Toujours METTRE EN FORME !
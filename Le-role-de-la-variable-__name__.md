# Explication de la ligne de code `if __name__ == "__main__":`

La variable **__name__** est une variable spéciale de Python dont la valeur est automatiquement déterminée en fonction de la façon dont le code est exécuté.

* si le code est exécuté directement alors Python assigne la string "__main__" à la variable __name__.
* si le code est importé dans un module alors le nom du module sans l'extension .py est assigné à __name__.

`if __name__ == "__main__": main()` est une bonne pratique en Python pour structurer le code de manière à ce qu'il puisse être utilisé à la fois comme script autonome et comme module importable.
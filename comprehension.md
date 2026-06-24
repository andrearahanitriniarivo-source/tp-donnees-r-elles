## Ce qu'on a compris :
- Utilité de la séparation du get_one_line et execute_query
- Le projet utilise PHP pour afficher les données de la base employees.
- La page d’accueil affiche la liste des départements.
- Les pages utilisent des fonctions pour récupérer les données dans MySQL.
- Certaines pages permettent d’afficher les employés par département.
- Le projet utilise des paramètres dans l’URL avec $_GET.

## Ce qu'on  n'a pas compris :
- Le fonctionnement du changement de département (transition fiche.php vers change_dept.php)
- $editing = (bool)$existing (dans emp_form.php)
- trim 
- d'ou on obtient : $mode = $_POST['mode'] ?? 'add'







## Les fonctions utilisés :
-  urlencode()
- htmlspecialchars()
- L’opérateur ??



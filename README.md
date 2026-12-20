# PIlote

Du mur au board de PI planning : PIlote lit tes exports CSV de Jira, place les epics dans
une grille de PI (Program Increment) et produit un fichier ouvrable dans
[Excalidraw](https://excalidraw.com). Il relit ensuite le board une fois qu'il a été
rempli à la main, et rend les totaux par sprint.

Tout tient dans un seul fichier, `PIlote.html`, à ouvrir dans un navigateur. Rien à
installer, rien à lancer, aucun accès réseau nécessaire : la page n'appelle aucun service
et n'envoie aucune donnée. Ce que tu importes reste dans l'onglet. Les réglages (colonnes
choisies, dates des sprints, capacités, nom de l'équipe) sont conservés dans le stockage
local du navigateur, donc retrouvés à l'ouverture suivante.

## Comment ouvrir

Le plus simple : ouvre <https://sca64.github.io/PIlote/PIlote.html> dans un navigateur.
Rien ne s'exécute sur Internet : GitHub ne fait que servir ce fichier, tout se passe dans
ton navigateur, et aucun de tes fichiers ne monte nulle part.

On peut aussi télécharger `PIlote.html` et double-cliquer dessus — l'outil fonctionne même
sans connexion. Le bouton « Essayer avec des tickets fictifs » remplit tout avec un jeu de
démonstration : six besoins, six epics, des dépendances, un sprint IP.

## Le parcours

1. **Importer deux CSV** : les besoins d'un côté, les epics de l'autre, par
   sélection de fichier ou glisser-déposer. Le séparateur (point-virgule, virgule,
   tabulation) et l'encodage (UTF-8 ou Windows-1252) sont reconnus tout seuls. Les fichiers
   Excel ne sont pas acceptés : ils doivent d'abord être enregistrés en CSV.
2. **Vérifier les colonnes** : chaque champ est deviné à partir du titre de la colonne,
   sans accents et sans ordre imposé (« Story Points », « Points », « Estimation »…
   fonctionnent pareil). La colonne « Type de besoin » est reconnue à son contenu et non à
   son titre, parce que le nom du champ personnalisé change d'un Jira à l'autre ; la colonne
   « Besoin parent » est trouvée en croisant les clés avec celles des besoins. Chaque
   choix reste modifiable à la main.
3. **Régler la grille** : lignes = un besoin (avec ses epics alignées à droite) ou une
   équipe, colonnes = les sprints. En option, les dates des sprints se calculent à partir
   du début du PI, de la durée d'un sprint et de celle du sprint IP, avec correction date
   par date possible, et chaque colonne peut porter sa capacité en points. Une adresse Jira
   rend les cartes cliquables, et les dépendances se traceront en flèches rouges, du ticket
   qui bloque vers le ticket bloqué.
4. **Télécharger le board** : un fichier `.excalidraw` avec la grille verrouillée, donc
   seule les cartes bougent. Dans Excalidraw : menu, « Ouvrir », puis ce fichier. Une
   « epic vide à copier » est livrée en bas à gauche pour que chacun en ajoute sur le
   board ; ses textes sont relus plus tard pour retrouver clé, points, équipe et titre.
5. **Relire le board après le PI** : on recharge le fichier `.excalidraw` enregistré depuis
   Excalidraw, et la page recompte les points d'après la position des cartes. Elle écrit
   les totaux dans les titres de colonnes, et sort **un CSV des epics** prêt à réinjecter
   dans Jira : une ligne par epic, avec sa clé, son titre, son équipe, le sprint où elle
   compte, ses points, son statut (engagée, non engagée ou à placer) et son besoin parent.
   Une epic posée à cheval sur deux sprints est comptée dans le dernier, et le premier de
   ce chevauchement apparaît dans la colonne « Sprint de début » — la même valeur que
   « Sprint » quand elle n'en occupe qu'un. **Les besoins n'y figurent pas** : ce sont
   les epics qui portent l'engagement d'un sprint, et un besoin reste ce qu'il est dans Jira.

## Imprimer les tickets

Deux boutons, juste sous l'import : « Imprimer les besoins » et « Imprimer les epics ».
Chacun envoie sur papier les tickets correspondants, **en cartes de 9 × 9 cm, six par
page A4** (deux colonnes de trois), à découper le long des pointillés. L'en-tête reprend la
couleur du board — jaune pour un besoin, violet pour une epic — avec la clé à gauche et le
WSJF ou les points à droite, le titre en dessous, et en bas de carte l'équipe et le besoin
parent. **Les epics sont groupées par besoin, dans l'ordre du board** : ce qui sort de
l'imprimante se retrouve tel quel sur la grille.

Dans la boîte d'impression, prends des **marges « Aucune » ou « Par défaut »** et une mise à
l'échelle à 100 % : avec des marges larges (2 cm), la troisième rangée déborde sur une page
suivante. Le format A4 est demandé tout seul par la page.

Rien ne s'affiche à l'écran : cette vue n'existe que pour l'impression, ou pour
l'enregistrement en PDF, et la page redevient normale dès l'impression terminée ou annulée.

## Ce que la page signale

Elle ne se contente pas de dessiner : une liste d'alertes accompagne le board et la
relecture. Un sprint au-dessus de sa capacité, des dates qui se chevauchent, un nom de
colonne qui regroupe plusieurs sprints Jira, des tickets en double, une epic posée à cheval
sur deux sprints (comptée dans le dernier), une epic sans points, des cartes hors de la
grille, des besoins de type inconnu, des liens pointant vers des tickets absents des CSV.

## Format attendu

Les exports CSV « toutes les colonnes » de Jira, en français comme en anglais. Tout autre
outil qui exporte en CSV convient, dès lors que les clés des tickets sont présentes et que
le lien besoin / epic est dans une colonne. Les colonnes utiles : clé, titre, équipe,
sprint, points, type de besoin, WSJF, besoin parent, bloque, bloqué par, et l'identifiant
interne de Jira quand il existe.

## Limites assumées

- Un seul fichier, aucune dépendance, aucun build : c'est ce qui le rend déplaçable, et ce
  qui fait que tout le code tient dans un fichier de cinquante mille octets.
- Une epic posée sur plusieurs sprints compte en totalité dans le dernier.
- Les capacités saisies dans le fichier de relecture priment si le board vient d'une autre
  équipe que celle réglée dans la page.
- Un titre très long est coupé à cinq lignes avec « … » sur la carte du board ; sur le
  papier, la police se réduit deux fois (au-delà de 110 puis de 190 caractères) et tient
  jusqu'à environ 300 caractères : **plus long, le titre est coupé net, sans signe**.
- Le CSV de sortie ne couvre que les epics. Un besoin refusé pour le PI, ou un besoin auquel
  aucune epic n'a encore été rattachée, ne ressort donc pas dans ce fichier : le board, lui,
  les montre et les compte.
- Un board enregistré depuis une version antérieure de la page est refusé avec une
  explication, plutôt que recraché faux.
- Les flèches de dépendance sont dessinées là où les cartes se trouvent au moment de la
  conversion ; si tu déplaces une carte dans Excalidraw, la flèche suit, mais la relecture
  se fie à la position finale.

## Licence

**Tous droits réservés.** Tu peux ouvrir cette page dans ton navigateur et t'en servir,
chez toi comme au travail, en garder une copie, et lire le code pour comprendre comment
il fonctionne. Republier le code ou la page, le vendre, l'intégrer à un produit, un
service ou un livrable, ou distribuer une version modifiée ou traduite n'est pas autorisé
sans autorisation écrite de l'auteure. Le détail est dans `LICENSE.txt`. Les données que
tu importes restent les tiennes : la page ne les envoie nulle part et ne réclame rien sur
elles. Cette mention vaut pour l'instant et pourra évoluer.

---

## English summary

PIlote turns Jira CSV exports into a PI planning board you can open in Excalidraw: import
your stories/epics CSVs, let the page guess the columns, build the grid (rows = business
needs or teams, columns = iterations, with sprint dates and capacity), download the
`.excalidraw` file, then reload the finished board to get points per sprint, over-capacity
warnings and an epics-only CSV to write back into Jira (business needs are input, not
output). It can also print the tickets as 9 × 9 cm cards, six per A4 sheet, ready to cut out
and stick on a wall. It is a single HTML file, no install, no build,
no network calls: nothing you import ever leaves the browser tab. The interface is in
French.

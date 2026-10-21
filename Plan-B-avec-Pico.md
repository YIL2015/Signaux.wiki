# Plan B — avec Pico (seulement si le plan A est fini)

**On ne commence pas tant que le plan A n'est pas terminé.** Compter environ 4 à 5 jours de plus.

## L'idée

Le Pico W remplace le téléphone. Toutes les 5 minutes, il prend une photo avec l'Arducam et l'envoie au site Flask par Wi-Fi. Le site l'enregistre et la lit, comme une photo du téléphone.

- La **base ne change pas** : chaque photo devient une ligne de plus.
- La **lecture des chiffres reste sur le PC** : le Pico a trop peu de mémoire pour faire du traitement d'image.
- La route `/upload` existe déjà dans `app.py` : c'est elle qui recevra les photos.

## Les étapes

| Étape | Qui | Objectif | C'est fini quand… |
|---|---|---|---|
| B1 | A + B | Brancher l'Arducam au Pico W, prendre **une** photo | On a un fichier JPEG lisible |
| B2 | A | Connecter le Pico au Wi-Fi | Le Pico affiche son adresse IP |
| B3 | A + D | Envoyer la photo au PC en HTTP POST | Flask reçoit le fichier sur `/upload` |
| B4 | D | Dans `/upload` : sauvegarder la photo, ajouter la ligne, lancer la lecture | La photo apparaît sur le site |
| B5 | A | Répéter toutes les 5 min, fixer le Pico devant le compteur | Une nuit de photos sans intervention |
| B6 | C | Comparer les résultats Pico et téléphone | Une ligne de plus dans le tableau de validation |

## Où chercher

- **Arducam** : la documentation de **votre modèle exact** (Arducam Mega SPI ou autre). Arducam fournit des exemples pour le Pico. Vérifier qu'ils existent en MicroPython avant de choisir.
- **Wi-Fi en MicroPython** : module `network`, classe `WLAN`, méthodes `active()`, `connect()`, `isconnected()`.
- **Envoi HTTP** : module `urequests` (ou `requests` selon la version), fonction `post()`.
- **Attendre 5 minutes** : `time.sleep()`, ou mieux une boucle avec `machine.deepsleep()` pour économiser.
- **Côté Flask** : `request.files` pour récupérer le fichier envoyé, méthode `save()` du fichier.

## Pièges

- Flask doit écouter sur le réseau, pas seulement sur le PC : chercher le paramètre `host` de `app.run()`.
- Le PC et le Pico doivent être sur le **même Wi-Fi**.
- Protéger `/upload` avec un petit mot de passe partagé, sinon n'importe qui sur le réseau peut envoyer des images.
- L'image de l'Arducam est moins bonne que celle d'un téléphone : il faudra re-régler la zone des chiffres et le seuillage.
- Noter quand même le **vrai index** sur un échantillon de photos du Pico, sinon on ne peut pas valider.
- Le code du Pico va dans `MicroPython/main.py`.

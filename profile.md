# `/profile` `(pseudo (-u))`
### Affiche le profile d'un compte minecraft
Les arguments sont optionnels

Onglet disponibles 
* Profile minecraft
* Skin avec vue du skin en 3D contrôlable
* Historiques des pseudos
* Profile discord si présent sur le discord

Les données des joueurs ne se mettent pas automatiquement à jour lors d'une nouvelle commandes, a l’exception:
* De l'utilisation de `-u`
* De l'expiration du rendu 3D du skin
* D'une nouvelle version de la commande
* D'un délais de 30 jours expiré depuis la dernière commande

## Les arguments
Argument|Description|Valeur de défaut 
--- | --- | ---
`pseudo (-u)` | Spécifie un compte en particulier (-u permet de forcer une mise a jour) | Le pseudo discord de l'auteur de la commande avec la mise a jour désactivé


## Exemple
```
/profile pseudo:Yomna -u
```
> Affiche le profile minecraft de `Yomna` en forcant une mise a jour des informations

## Images


![](https://media.discordapp.net/attachments/850784713534865440/856311651221372928/unknown.png?width=290&height=388)
![](https://media.discordapp.net/attachments/850784713534865440/856311904581713930/unknown.png?width=290&height=400)
![](https://media.discordapp.net/attachments/850784713534865440/856312096214745088/unknown.png?width=290&height=425)

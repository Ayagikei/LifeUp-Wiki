<h1 align="center" padding="100">Client bureau (API) réseau local 🖥</h1>

Gérez les tâches, le journal et les articles de la boutique de votre téléphone sous Windows, Linux ou macOS. Le client se connecte à LifeUp Cloud via le réseau local.

**Ce n'est pas une App autonome.** Il lit vos données LifeUp hors ligne depuis votre téléphone via l'accès API.

## Aperçu de LifeUp Desktop 2.0 :id=desktop_preview

> [!NOTE]
> **La version 2.0 est en développement et n’est pas encore disponible.** Le minuteur de concentration fonctionne hors ligne sur l’ordinateur. La synchronisation et la lecture des données nécessitent une connexion au téléphone associé. Avec les anciennes versions, effectuez certaines modifications sur le téléphone, comme la suppression de la condition de fin d’une tâche récurrente.

Dans **Paramètres → Langue**, utilisez la langue du système ou choisissez parmi 14 langues. Redémarrez l’application pour appliquer le changement.

Faites défiler les captures horizontalement et cliquez pour les agrandir. L’interface des exemples est en anglais.

<link rel="stylesheet" href="../_media/screenshots/desktop-2/gallery.css">

<div class="desktop-gallery" tabindex="0" style="--previous:'Image précédente';--next:'Image suivante'">
  <figure>
    <img src="../_media/screenshots/desktop-2/en/tasks.png" alt="Retrouvez vos listes, tâches, échéances et récompenses sur l’écran d’accueil.">
    <figcaption>Retrouvez vos listes, tâches, échéances et récompenses sur l’écran d’accueil.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-use.png" alt="Vérifiez les effets avant d’utiliser votre bon de jeu Steam.">
    <figcaption>Vérifiez les effets avant d’utiliser votre bon de jeu Steam.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-editor.png" alt="Associez Steam à un compte à rebours de 30 minutes.">
    <figcaption>Associez Steam à un compte à rebours de 30 minutes.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/feeling.png" alt="Ouvrez le détail d’une émotion pour la copier ou la partager sous forme de carte.">
    <figcaption>Ouvrez le détail d’une émotion pour la copier ou la partager sous forme de carte.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/connection.png" alt="Si la connexion automatique échoue, saisissez l’adresse IP du service indiquée dans LifeUp Cloud.">
    <figcaption>Si la connexion automatique échoue, saisissez l’adresse IP du service indiquée dans LifeUp Cloud.</figcaption>
  </figure>
</div>

<small>Steam™ (Valve) — <a href="https://fontawesome.com/icons/steam?f=brands">Font Awesome Free 6.7.2</a> / Fonticons, Inc. / <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> / SVG → PNG, #173e61</small>

### Lancer Steam avec un bon de jeu :id=desktop_effects

Dans la **Boutique**, créez ou modifiez un bon Steam, puis ouvrez l’onglet **Effets sur ordinateur**. Ajoutez l’action consistant à ouvrir une application, choisissez l’installation de Steam sur cet ordinateur et ajoutez un compte à rebours de `30` minutes. Les flèches permettent de modifier l’ordre. **Tester** exécute réellement l’action : Steam s’ouvre donc sur cet ordinateur, sans dépenser le bon. **Enregistrez** ensuite l’objet entier et achetez-en un si nécessaire. Si vous voulez seulement ouvrir Steam sur votre ordinateur, laissez l’effet URL du téléphone vide.

1. Dans l’**Inventaire**, sélectionnez **Utiliser** sur le bon. Une fenêtre de confirmation s’ouvre sans le dépenser ; les effets sur ordinateur sont affichés en lecture seule.
2. Vérifiez la quantité et les effets, puis cliquez sur **Utiliser**. Une fois l’utilisation confirmée par le téléphone, Steam s’ouvre sur l’ordinateur et le compte à rebours démarre. À la fin, vous entendez un son et voyez un rappel. Le jeu reste ouvert.

L’achat seul ne déclenche rien. Les effets s’exécutent une fois par utilisation confirmée sur cet ordinateur, même pour plusieurs bons à la fois. Utiliser un bon sur le téléphone ou un autre ordinateur ne déclenche rien ici. Les effets du téléphone restent actifs : évitez d’ouvrir deux fois la même URL.

Mettez à jour LifeUp et LifeUp Cloud pour que `item.profile_guard` associe les réglages locaux au bon profil et au bon objet. Les fonctions de base restent disponibles sur les anciennes versions. Le compte à rebours est indépendant du Pomodoro du téléphone. Gardez LifeUp Desktop ouvert jusqu’à la fin.

Un bon d’étude peut ouvrir une application locale, une page HTTP(S), un fichier, un dossier ou une note Obsidian via un lien d’application pris en charge. Vous pouvez aussi afficher un message personnalisé, lancer un raccourci macOS ou envoyer une requête HTTP POST à un webhook sur l’adresse de bouclage locale.

### Après une tâche :id=desktop_activity

Consultez les niveaux de vos attributs ou parcourez la boutique pour acheter un objet. Dans **Émotions**, affichez les photos en taille réelle ou exportez vos entrées en Markdown. Les **Paramètres** présentent les fonctions propres à l’ordinateur, dont une action explicite qui ouvre le dépôt public pour une personnalisation assistée par IA sous [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE) ; aucun identifiant ni donnée utilisateur n’est envoyé. Les statistiques indiquent le taux de réalisation des tâches et le temps de concentration sur la période choisie, ainsi que des graphiques d’activité facultatifs lorsqu’ils sont pris en charge : barres étiquetées de gain/perte d’EXP avec le net, et anneau des sources d’objets avec légende textuelle pour les gains et quantités consommées séparées. Le nombre total de jours ne dépend pas de cette période. Si les données ne s’affichent pas, vérifiez que les deux appareils utilisent le même Wi-Fi et que le service LifeUp Cloud fonctionne.

<br/>

## Téléchargement

Tous les paquets bureau sont publiés sur [LifeUp Desktop Releases](https://github.com/Ayagikei/LifeUp-Desktop/releases).

> [!WARNING]
> Avant d'utiliser le bureau, assurez-vous que LifeUp Cloud est en v2.0.0 ou supérieur.<br/>
> Si vous utilisez la build GitHub Releases, mettez à jour LifeUp Cloud dans `Settings` → `Labs`.<br/>
> Si vous utilisez la build Google Play, vous pouvez mettre à jour depuis [Google Play](https://play.google.com/store/apps/details?id=net.lifeupapp.lifeup.http) ou [LifeUp SDK Releases](https://github.com/Ayagikei/LifeUp-SDK/releases/latest).<br/>
> Certains navigateurs peuvent bloquer le téléchargement de l'installateur pour des raisons de sécurité. Choisissez **Conserver/Autoriser** (libellé variable selon le navigateur), ou utilisez un autre gestionnaire de téléchargements.

### Plateformes d'installation

<!-- tabs:start -->

#### **Windows**

- `LifeUp Desktop.msi`

> [!TIP]
> **Windows SmartScreen**<br/>
> Le MSI n'est pas actuellement signé EV, Windows peut donc afficher un avertissement « application non reconnue ».<br/>
> Après avoir confirmé que le fichier provient de la release officielle GitHub, cliquez sur **Plus d'infos → Exécuter quand même**.

#### **Linux**

- Téléchargez depuis [LifeUp Desktop Releases](https://github.com/Ayagikei/LifeUp-Desktop/releases) et utilisez `lifeup-desktop.deb`.

#### **macOS**

- Intel / x64 : `LifeUp-Desktop-x64.dmg`
- Apple Silicon / ARM64 : `LifeUp-Desktop-arm64.dmg`
- Les builds macOS ne sont pas encore entièrement testées ; certaines fonctions comme **Auto Connect** peuvent être indisponibles.

> [!TIP]
> **Gatekeeper / signature macOS**<br/>
> Les builds macOS actuelles ne sont pas notarisées. Un avertissement « développeur non identifié » peut apparaître.<br/>
> Vous pouvez ouvrir le `.dmg`, déplacer l'App dans Applications, puis clic droit sur l'App et choisir **Ouvrir**,<br/>
> ou aller dans **Réglages système → Confidentialité et sécurité** et cliquer sur **Ouvrir quand même**.<br/>
> Consultez le [guide officiel Apple](https://support.apple.com/en-hk/guide/mac-help/mh40616/mac) pour plus de détails.

<!-- tabs:end -->

Si un paquet manque temporairement, réessayez plus tard. Les assets de release peuvent encore être en cours de téléversement.

<br/>

## Mode d'emploi

### Première configuration

#### Prérequis

- Votre téléphone et le bureau doivent être sur le même LAN (par exemple, le même Wi-Fi).
- <del>Si votre réseau est complexe, testez d'abord si le bureau peut ping l'IP du téléphone.</del>
  - Les versions récentes du bureau prennent en charge la détection automatique de l'IP du téléphone, ce qui rend cette étape souvent inutile.

#### Sur le téléphone

1. Mettez LifeUp à jour vers la dernière version.
2. Dans LifeUp, ouvrez `Settings` → `Labs`, puis installez **LifeUp Cloud**.
3. Ouvrez LifeUp Cloud et accordez les autorisations requises :
   - Autorisation fenêtre flottante / affichage par-dessus les autres apps
   - Autorisation de lecture des données LifeUp
4. Appuyez sur **Start Service** dans LifeUp Cloud. À la fin du compte à rebours, l’ordinateur émet un son et affiche un rappel.

**Configuration supplémentaire recommandée**

- Effectuez la configuration de compatibilité pour LifeUp et LifeUp Cloud, et désactivez l'optimisation batterie pour réduire les arrêts en arrière-plan.
- Si vous utilisez MIUI (Xiaomi/Redmi), autorisez **Display UI in background** pour les deux apps.
- Gardez LifeUp et LifeUp Cloud en cours d'exécution.

#### Sur le bureau

1. Installez l'App bureau depuis le paquet de release.
2. Dans les paramètres bureau, saisissez l'IP de service affichée dans LifeUp Cloud.
   - Sur le bureau v1.1.0+, vous pouvez essayer **Auto Connect**.
3. Si tout est correctement configuré, vous devriez pouvoir consulter les données LifeUp sur le bureau.
   - En cas d'échec, revoyez la configuration supplémentaire ci-dessus.

### Utilisations suivantes

1. Ouvrez LifeUp et LifeUp Cloud sur le téléphone.
2. Appuyez sur **Start Service** dans LifeUp Cloud.
3. Lancez le client bureau.

<br/>

## FAQ

<details>
<summary>Puis-je ajouter des Tâches depuis le bureau ?</summary>

Oui. La build bureau actuelle prend en charge la création basique de Tâches.

Cependant, toutes les options avancées de Tâches in-app ne sont pas encore disponibles sur le bureau. Pour des configurations complexes, utilisez l'App mobile ou appelez les API via LifeUp Cloud.

</details>

<details>
<summary>J'ai cliqué sur « Request LifeUp Permission » dans LifeUp Cloud, mais rien ne s'est passé / API not found.</summary>

1. Si rien ne se passe, vous l'avez peut-être déjà accordée.
2. Si API not found apparaît, rejoignez la bêta adhérent et mettez LifeUp à jour vers la dernière version bêta.

</details>

<details>
<summary>Après verrouillage du téléphone un moment, le bureau ne peut plus lire les données.</summary>

Effectuez la configuration de compatibilité pour LifeUp et LifeUp Cloud.

</details>

<details>
<summary>Quand LifeUp et LifeUp Cloud sont en arrière-plan, certaines API ne s'exécutent pas.</summary>

> Cela n'affecte généralement pas l'usage bureau de base, mais peut affecter les appels API personnalisés.

Assurez-vous que LifeUp Cloud dispose de l'autorisation fenêtre flottante/affichage par-dessus les autres apps.

Si vous êtes sur MIUI (Xiaomi/Redmi), activez aussi l'autorisation **Display UI in background** pour les deux apps.

</details>

<details>
<summary>L'installation Windows échoue avec `Failed to launch JVM`.</summary>

Référence : [Issue #2](https://github.com/Ayagikei/LifeUp-Desktop/issues/2)

Cela est généralement lié à la configuration locale d'accessibilité de la JVM.

Une solution courante consiste à commenter ces lignes dans `~/.accessibility.properties` :

```txt
# assistive_technologies=com.sun.java.accessibility.AccessBridge
# screen_magnifier_present=true
```

Après modification, redémarrez l'App et testez à nouveau.

> `~` désigne votre répertoire personnel utilisateur.

</details>

<br/>

## Contribution

Le code source de LifeUp Desktop est disponible sous [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE) et non sous la licence MIT standard. Consultez les conditions avant de modifier ou de redistribuer le code. Les polices, les icônes et les autres ressources ont leurs propres conditions.

Code source :

- [Ayagikei/LifeUp-SDK](https://github.com/Ayagikei/LifeUp-SDK)
- [Ayagikei/LifeUp-Desktop](https://github.com/Ayagikei/LifeUp-Desktop)

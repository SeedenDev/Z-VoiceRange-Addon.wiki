__Z-VoiceRange est un addon ajoutant un système de SpeakMode, en simple il s'agit de différentes distances de portée de voix !__

- Un SpeakMode est, en plus détaillé, un objet contenant 1 distance maximale à laquelle la voix du joueur porte et des traductions selon différents langCode ("fr_fr", "en_us", ..)
Ces traductions sont utilisées lorsque le joueur change de SpeakMode, avec la touche "H" par défaut (configurable dans les contrôles), pour lui indiquer celui qu'il utilise : la traduction est choisie de deux manières différentes, selon le translateType. La traduction s'affiche au dessus de la hotbar et supporte le code couleur Minecraft (dont aussi le gras, italique, ..).

- Le translateType a comme valeur soit "user", soit "forced". Avec "user", la traduction utilisée dépendra de la langue du client alors qu'avec "forced", la traduction dépendra de la langue choisie dans le fichier de configuration.
Cette langue se retrouve sous le nom de "forcedLang" tout simplement.

- Lors de la connexion d'un joueur, un SpeakMode lui est automatiquement attribué, c'est le "defaultSpeakMode". Ce dernier est aussi configurable dans le fichier de configuration, sous le même nom que cité précédemment.

- C'est bien beau de parler de fichier de configuration, mais où se trouve-t-il ? Et bien il se situe dans le dossier ``.minecraft/config/Z-MVC-Addons/`` et se nomme ``VoiceRangeAddon.json``.
**La configuration se fait, en multijoueur, uniquement sur le serveur.**

- Pour configurer toutes ces options, deux solutions s'offrent à vous : modifier directement le fichier json OU utiliser la commande en jeu /voicerange.
La commande /voicerange est très complète et permet de modifier tout ce qui est possible de faire à la main dans le fichier, ainsi qu'à avoir un aperçu des SpeakModes mais aussi reload la config (en cas de modification du json directement) ou de sauvegarder les changements faits avec la commande dans le json (ce serait bête de les perdre).
    - Chaque changement fait avec la commande ne se modifie pas dans le fichier directement, il faudra absolument sauvegarder avec ``/voicerange save``.
    - Cependant si vous réalisez les changements dans le fichier lui-même, vous pouvez soit redémarrer votre serveur ou rapidement utiliser ``/voicerange rlconfig``.
    - Pour avoir la liste de tous les SpeakModes ainsi que leurs caractéristiques (distance+traductions) tapez ``/voicerange speakmodes``.
    - Pour avoir l'aperçu uniquement d'un SpeakMode, tapez ``/voicerange speakmode SpeakModeKey`` : SpeakModeKey est la clé du SpeakMode (:exploding_head:), dans le json il correspond au (pour la config par défaut) nom anglais du SpeakMode en MAJUSCULE.
    - Pour modifier un SpeakMode, il "suffit" de rajouter un couple <clé:valeur> après le SpeakModeKey, les options étant nombreuses je vous invite à utiliser l'aide intégrée et plus tard le Wiki (ce sera plus clair et plus lisible qu'un chat Minecraft).
    - Certaines options n'étant pas affiliées à un SpeakMode, elles se modifient avec la commande ``/voicerange config <configKey> [configValue]``.
Elles permettent de modifier le "defaultSpeakMode", le "translateType" ainsi que le "forcedLang". Sans configValue, elle permet de voir la valeur actuelle du configKey.
    - Pour avoir la liste des arguments de la commande + leur explication, tapez ``/voicerange help [arg]`` avec [arg] un des arguments ci-dessus (pour avoir ses détails éventuellement si il en a).

N'hésitez pas à faire **vos retours** et **poser vos questions** ici-même.
Une page "Discussions" est disponible pour que vous puissiez communiquer au sujet du mod, donner des idées, etc..

**Si vous avez un quelconque problème ou bug, merci de le signaler dans la catégorie "Issues"**
*Vous pouvez aussi signaler les petits oublis/problèmes de traduction ^^*
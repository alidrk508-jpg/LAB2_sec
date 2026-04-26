# Rapport LAB 2 : Rooting Android

## Introduction

Ce rapport décrit une tentative de rooting d'un émulateur Android. Le rooting permet d'obtenir les privilèges root (superutilisateur) sur un appareil Android, mais dans ce cas, nous rencontrons des limitations dues au bootloader verrouillé de l'émulateur. Cela démontre les défis du rooting sur des appareils sécurisés.

## Matériel et Logiciels Requis

- Émulateur Android (Pixel_6_Pro)
- Outils ADB installés
- Ordinateur avec émulateur configuré

## Étapes de la Tentative de Rooting

### Étape 1 : Lancement de l'Émulateur

Lancement de l'émulateur avec la commande `emulator -list-avds` pour lister les appareils virtuels, puis `emulator -avd Pixel_6_Pro` pour lancer l'émulateur Pixel_6_Pro. Des avertissements apparaissent concernant le support Vulkan et l'ignorance d'IPv6.

![Étape 1](img/1.png)

### Étape 2 : Vérification de la Connexion ADB

Utilisation de `adb devices` pour vérifier la connexion. L'émulateur est détecté mais marqué comme "offline", indiquant qu'il n'est pas encore prêt ou nécessite une autorisation.

![Étape 2](img/2.png)

### Étape 3 : Tentative d'Accès Root et Remount

Commande `adb root` réussit à redémarrer le serveur ADB avec privilèges root. Cependant, `adb remount` échoue car le bootloader est verrouillé, empêchant la modification de la partition système.

![Étape 3](img/3.png)

### Étape 4 : Vérification de l'Identité

Dans le shell ADB, `id` confirme que l'utilisateur est root (uid=0), indiquant des privilèges élevés dans le shell, mais insuffisants pour modifier les partitions protégées sans déverrouillage.

![Étape 4](img/4.png)

### Étape 5 : Vérification de la Sécurité dm-verity

Vérification du mode dm-verity (enforcing), qui protège l'intégrité du système. La commande `adb disable-verity` échoue car le bootloader est verrouillé, empêchant la désactivation de cette sécurité.

![Étape 5](img/5.png)

## Conclusion

La tentative de rooting a partiellement réussi au niveau des privilèges shell, mais a échoué en raison du bootloader verrouillé de l'émulateur, qui empêche les modifications système. Cela illustre l'importance du déverrouillage du bootloader pour un rooting complet. Utilisez les privilèges root avec prudence.

## Références

- Documentation officielle d'Android
- Guides de rooting spécifiques au modèle d'appareil
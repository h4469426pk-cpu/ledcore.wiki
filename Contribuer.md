# Contribuer

Toutes les aides comptent : signaler un modèle qui marche, partager un pilote, corriger ce wiki ou améliorer le code.

## Signaler un modèle compatible

Ouvrez une [issue](https://github.com/h4469426pk-cpu/ledcore/issues) avec la marque, la référence, le nom Bluetooth (sans le numéro propre à votre LED) et les fonctions essayées.

## Partager un pilote

Suivez [Partager un pilote](Partager-un-pilote#publier-pour-les-autres).

## Travailler sur le code

| Dossier | Contenu |
|---|---|
| `ios-app/LEDCore` | App iPhone |
| `ios-app/LEDCoreWidgets` | Widgets et Live Activity |
| `ios-app/Shared` | Code commun |
| `ios-app/LEDCoreTests` | Tests de l'app |
| `led-drivers` | Pilotes intégrés et noyau JavaScript, en TypeScript |
| `reference` | Notes sur les protocoles |

```mermaid
flowchart LR
    A["led-drivers/src<br>TypeScript"] -- "npm run build" --> B["core.js<br>drivers.json"]
    B --> C["App iPhone"]
    C --> D["Base de pilotes<br>sur l'iPhone"]
```

### Modifier un pilote intégré

Il faut Node.js 24 ou plus récent.

1. Modifiez le fichier dans `led-drivers/src/drivers/`.
2. Ajoutez un test dans `led-drivers/test/`, avec une trame **confirmée sur un vrai appareil**.
3. Lancez :

   ```bash
   cd led-drivers
   npm install
   npm test
   npm run build
   ```

4. Ajoutez au commit les fichiers régénérés dans `ios-app/LEDCore/Resources/`.

> [!WARNING]
> Ne modifiez pas `core.js` ni `drivers.json` à la main : `npm run build` les réécrit.

### Ajouter un pilote intégré

1. Écrivez-le et éprouvez-le d'abord sur l'iPhone.
2. Créez `led-drivers/src/drivers/<id>.ts`, avec `manifest` et `driver`, sur le modèle des deux autres.
3. Importez son `manifest` dans `led-drivers/build.ts` et ajoutez-le à la liste.
4. Écrivez ses tests, puis lancez les commandes ci-dessus.

### Règles

- Aucun protocole LED dans le code Swift : tout passe par les pilotes.
- Ne changez jamais l'`id` d'un pilote publié.
- Ne publiez ni adresse Bluetooth réelle, ni identifiant d'équipe Apple, ni capture contenant les appareils d'autrui.
- Indiquez dans le code d'où vient chaque trame, et si elle a été confirmée.
- Le projet est sous licence GPL v3 : n'ajoutez que du code compatible, en citant sa source.

### Lancer les tests de l'app

```bash
xcodebuild -project ios-app/LEDCore.xcodeproj -scheme LEDCore \
  -destination 'platform=iOS Simulator,name=iPhone 18 Pro' test
```

Adaptez le nom du simulateur à ceux installés sur votre Mac.

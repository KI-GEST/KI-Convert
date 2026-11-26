# KiConvert

> Convertissez, traduisez, simplifiez.

## Installer Windows (Inno Setup 6)

- Script : `Installer\KiConvertSetup.iss`.
- Installer généré : `Installer\Output\KiConvertSetup-v2.f.exe` (inclut `KiConvert.exe`, `tools\pandoc.exe`, `tools\nssm.exe` et ce README). Le setup installe le service Windows `KiConvertAI` **en démarrage manuel, sans aucun téléchargement** ; aucun autre service llama/Ollama n'est modifié. L'utilisateur choisit ensuite dans l'onglet AI de télécharger les fichiers IA et d'activer le service (Internet requis une seule fois).
- Recompilation : `ISCC.exe Installer\KiConvertSetup.iss` (ISCC 6.7.3 présent sur le poste).
- Langue de l'installateur : français ; raccourci Démarrage, icône Bureau facultative, désinstallation incluse.

## Mises à jour depuis GitHub

- Un fichier `update.json` est publié à la racine du dépôt ; il indique la dernière version, l'URL du **delta** (ZIP contenant uniquement le nouveau `KiConvert.exe`) et son empreinte SHA-256.
- Au démarrage, KiConvert vérifie ce fichier. Si une version plus récente existe, un bouton **⬆ Mise à jour** apparaît dans l'en-tête. Le bouton **Vérifier les mises à jour** de l'onglet Aide permet aussi de la déclencher manuellement.
- Après confirmation, l'application télécharge le delta, vérifie son intégrité, puis lance un script qui remplace `KiConvert.exe` **après fermeture de l'application** et redémarre KiConvert. Une élévation Windows peut être demandée si l'application est installée dans `Program Files`.
- Le delta ne touche **ni** au service `KiConvertAI`, **ni** aux modèle et fichiers IA locaux, **ni** aux paramètres. Lors d'une réinstallation complète, un service `KiConvertAI` existant est reconfiguré sur place, sans suppression.
- Journal de mise à jour : `%LOCALAPPDATA%\KiConvert\update.log`.

## Interface (v2)

- Sept onglets : **Traduire**, **Convertir**, **Presse-papiers**, **Correcteur d'orthographe**, **AI**, **Paramètres**, **Aide**.
- Barre de menus supprimée : navigation par la barre latérale et raccourcis clavier uniquement.
- Raccourcis : Ctrl+1 à Ctrl+5 pour changer d'onglet, Ctrl+D pour le correcteur d'orthographe, Ctrl+I pour l'assistant AI, Ctrl+O pour ouvrir un fichier, F1 pour l'aide.
- **Design v3** : palette moderne violet / bleu / cyan définie dans `App.xaml` (modifiable en un seul endroit), navigation latérale avec icônes, en-tête dégradé animé, cartes avec ombres douces, boutons avec halo et micro-animations au survol, apparition en fondu/glissement des cartes et de la fenêtre. Le menu circulaire reprend la palette (halo coloré, déploiement animé de la roue, barre de modes arrondie).
- Glisser-déposer d'un fichier sur la fenêtre pour l'ouvrir dans l'onglet Convertir.
- Onglet Convertir compact : zone de dépôt et réglages sur une seule hauteur, défilement automatique si la fenêtre est réduite, chemin de destination toujours lisible.
- Les listes de langues de l'onglet Traduire affichent de vraies images de drapeaux (`Resources\flags\*.png`), avec un globe pour la détection automatique.
- **Traduire un document…** (bouton de l'onglet Traduire) : le sélecteur affiche **Tous les fichiers (`*.*`)** par défaut ; la traduction complète reste assurée pour DOCX et PDF, et le texte lisible (TXT, MD, HTML) est traduit dans une copie. Un champ **Dossier de destination** avec **Changer…** et **Ouvrir** permet de choisir où enregistrer le document traduit, indépendamment du dossier de l'onglet Convertir.
- **Ouvrir le document traduit** : bouton qui apparaît après la traduction d'un fichier. Un clic ouvre le fichier avec son application associée ; Ctrl+clic révèle le fichier dans l'Explorateur (ou ouvre le dossier de destination si le fichier a été supprimé).
- **Orthographe gratuite** : le correcteur Windows intégré (français, hors ligne) souligne les fautes dans les zones source et traduite. Le bouton **✓ Corriger** applique automatiquement la première suggestion pour chaque faute.
- **Page « Correcteur d'orthographe »** (nouvel onglet) : un éditeur dédié avec, à droite, la liste des fautes détectées et jusqu'à cinq suggestions cliquables par faute. Une liste **Langue** permet de choisir le dictionnaire du correcteur (Français, English US/UK, Deutsch, Español, Italiano). Boutons **Coller**, **✓ Corriger tout**, **Copier**, **Effacer** et compteurs de mots/fautes. Tout fonctionne hors ligne, sans quota et sans envoi de données (selon les dictionnaires installés sur Windows).

En plus de l'orthographe, quelques **règles de grammaire françaises** sont appliquées : `ve` → `veux`, préposition `a` → `à` après un verbe de déplacement, ajout de l'article `la` devant les noms féminins singuliers (`banque`, `maison`, `école`…), majuscule initiale et point final. Exemple : `je ve aller a banque` → `Je veux aller à la banque.`

- **AI (DeepSeek)** : page de chat avec historique, bulles utilisateur/assistant, raccourci **Ctrl+I**, boutons **Envoyer**, **Effacer**, **Copier la réponse** et **Tester**. Trois fournisseurs compatibles OpenAI sont proposés :
  - **Local léger (recommandé, gratuit)** : le setup installe le service Windows `KiConvertAI` en démarrage manuel, **sans télécharger llama.cpp ni le modèle**. Dans l'onglet AI, le bouton **Télécharger et activer l'IA locale** télécharge le binaire CPU `llama.cpp` (**24 Mo**) et le modèle `DeepSeek-R1-Distill-Qwen-1.5B-Q4_K_M.gguf` (**1,12 Go**) si l'utilisateur le souhaite, puis active le service qui expose `http://127.0.0.1:8080/v1` **sans fenêtre**. Une connexion Internet est nécessaire pour ce premier téléchargement ; ensuite tout fonctionne hors ligne. Aucun GPU, aucun compte, aucune donnée envoyée en ligne. Fichiers installés dans `AI\` à côté de `KiConvert.exe` (ou `%LOCALAPPDATA%\KiConvert\AI` en version portable). Modèle : `deepseek-r1-1.5b`. Journal : `%LOCALAPPDATA%\KiConvert\install-ai.log`.
  - **Ollama (local, gratuit)** : reste disponible pour ceux qui le possèdent (`ollama run deepseek-r1:1.5b`, `http://localhost:11434/v1`). L'installation pèse ~2 Go : le mode Local léger est préférable.
  - **OpenRouter (en ligne)** : renseignez une clé API et un modèle. Les modèles marqués `:free` sont gratuits lorsqu'ils sont disponibles ; sinon les crédits du compte s'appliquent. La clé est chiffrée avec DPAPI dans `%AppData%\ConvertisseurTraducteur\openrouter.key`.
  - Le fournisseur, l'URL, le modèle et la clé sont enregistrés via **Enregistrer**. Entrée envoie le message, Maj+Entrée ajoute une ligne. Le bouton **Aide** affiche la procédure du mode sélectionné. Le bouton **Tester** vérifie la connexion avant de discuter.
- **✦ Reformuler** (bouton violet → rose) : reformulation locale et gratuite, sans service externe ni quota. Quatre modes sont proposés juste au-dessus : **Standard** (tournures simples), **Fluide** (style plus naturel et suppressions de remplissages ; espace français appliqué devant `! ? ;` dans tous les modes), **Concis** (raccourcissement et suppression des mots de remplissage) et **Formel** (registre soutenu). La casse d'origine est conservée, aucun texte n'est envoyé en ligne.
- **Convertir** : detection du **type réel** du fichier (signature du contenu), puis affichage de **tous les formats manquants** — le format d'entrée n'est jamais proposé comme sortie. Formats possibles : PDF, DOCX, TXT, HTML, MD, ODT, RTF, **XLS, XLSX, CSV**, PNG, JPG, BMP, TIFF. Options tableurs : « Inclure les feuilles cachées » (décochée par défaut) et séparateur CSV `;` ou `,`.
- **◎ Menu circulaire** : secteurs **dynamiques** calculés depuis le fichier (pareil que la liste ci-dessus, format source exclu). Vignette et nom du fichier au centre. Cliquez sur un secteur, glissez un fichier depuis l'explorateur, cliquez au centre pour choisir un fichier, ou utilisez les touches 1 à 9. Échap ferme le cercle. **Le cercle est déplaçable** en le saisissant hors des secteurs ; sa position est mémorisée dans `%AppData%\ConvertisseurTraducteur\radial.position` (option « Recentrer » pour réinitialiser). La barre du bas est **interactive** : clic sur Formats / Outils / Actions, ou touches **Shift / Ctrl / Alt**. Outils : parcourir, dossier de sortie, journal, copier le chemin, aide, paramètres, recentrer, fermer. Actions : convertir, traduire, ouvrir, copier, actualiser, réglages, annuler, fermer.
  - Depuis l'application : bouton « ◎ Menu circulaire… » de l'onglet Convertir.
  - Depuis l'explorateur : activez « ◎ Menu circulaire » dans Paramètres, puis clic droit sur un fichier → « ◎ Menu circulaire (convertir…) ». Le cercle s'ouvre au curseur et la conversion démarre immédiatement après le choix du format.
  - Note : Windows ne permet pas de remplacer visuellement le menu contextuel de l'Explorateur par un cercle ; l'entrée de menu est donc nécessaire pour l'ouvrir.
- **DeepL** (Paramètres) : une clé de plan **gratuit** est intégrée à KiConvert et utilisée par défaut (`api-free.deepl.com`) ; la case « Clé du plan gratuit DeepL (api-free) » est donc cochée au premier lancement. Vous pouvez remplacer la clé dans l'onglet Paramètres : décochez la case pour un plan Pro/payant (`api.deepl.com`). Le test de connexion indique le plan utilisé et le quota (`caractères`), comme sur la page **Compte → Utilisation de l'API** de DeepL.
- **Tester la connexion DeepL** (Paramètres) : diagnostique un blocage firewall/antivirus/proxy.
- **Aide → Ouvrir le journal d'erreurs** : ouvre `logs\erreurs.log` dans le Bloc-notes.

## Informations de développement

- Version affichée : **2.f**.
- Développeur : **KI-Commercial**.
- Contact : **ki-commercial@outlook.com**.
- Téléphone / WhatsApp : **+216 29 952 720**.

## État

- ✅ Traduction de texte et de documents (DeepL), avec confirmation avant envoi.
- ✅ Conversion d'images (WPF), de textes (Pandoc embarqué) et de tableurs complets (NPOI) : XLS ↔ XLSX, XLSM (macros retirées), CSV/TSV → XLS/XLSX, et export CSV/HTML/TXT/MD/PDF/DOCX/ODT/RTF.
- ✅ Tableurs : feuilles cachées exclues par défaut, dates au format `jj/mm/aaaa`, formules remplacées par leur valeur calculée, accents et arabe conservés, CSV en UTF-8 avec BOM (un fichier par feuille), refus des classeurs > 65 536 lignes / 256 colonnes en XLS, fichiers > 200 Mo refusés.
- ✅ Fichiers `.xls` qui sont en réalité un **tableau HTML** (export de logiciel) : détectés par leur contenu et lus comme un classeur, sans erreur « Invalid header signature ».
- ✅ **Conversion haute fidélité via Microsoft Office** (Word/Excel détectés automatiquement sur le poste) : DOCX → PDF et XLS/XLSX/XLSM → PDF/HTML en conservant **en-têtes de tableau, couleurs, marges, polices et styles**. Les macros ne sont jamais exécutées. Si Office est absent ou échoue, un mode de compatibilité prend le relais.
- ✅ **Mise en page PDF des tableurs** : une seule page de large, en-tête et colonne « Article » répétés sur chaque page. Un export HTML de 825 lignes × 12 colonnes passe de 132 pages fragmentées à 23 pages complètes, avec les couleurs exactes (`#0D6B4E`, `#0A5540`) conservées.
- ✅ Export PDF : image intégrée ou texte paginé (PdfPig), sans dépendance externe.
- ✅ Conversion de PDF : rendu des pages en image (moteur PDF de Windows) ; extraction du texte (PdfPig) vers TXT, MD, DOCX, HTML, ODT ou RTF, et **PDF → XLS/XLSX/CSV** par reconstruction des cellules à partir des positions du texte. Un avertissement annonce que les couleurs et la mise en page ne peuvent pas être restituées. Un PDF scanné sans couche texte doit être converti en image.
- ✅ DOCX traduit dans une copie : styles, tableaux et images conservés.
- ✅ TXT, MD et HTML traduits dans une copie (sélecteur « Tous les fichiers »).
- ✅ PDF traduit : texte extrait, avec **repli OCR Windows** pour les PDF scannés.
- ✅ Clé API chiffrée via DPAPI, rechargée au démarrage ; endpoint Pro (`api.deepl.com`) par défaut, endpoint gratuit uniquement sur demande explicite.
- ✅ Journalisation de toutes les erreurs dans `logs\erreurs.log` (rotation à 1 Mo).
- ✅ Menu circulaire de conversion (clic droit, bouton ou glisser-déposer), déplaçable, avec position mémorisée et barre Formats/Outils/Actions fonctionnelle.
- ✅ Détection du type de fichier par signature ; liste dynamique des formats manquants dans l'onglet Convertir et dans le menu circulaire.

## Limites et points à vérifier

- L'OCR Windows utilise les langues installées sur le poste (fr-FR détecté ici) ; un PDF chiffré reste illisible.
- **PDF → DOCX** : Word affiche une boîte de conversion bloquante en mode automatisé ; la conversion repose donc sur l'extraction PdfPig (texte lisible, mais **pas** la mise en page d'origine). **PDF → XLS/XLSX** est proposé mais reste approximatif : un PDF stocke des glyphes positionnés, pas des cellules (les colonnes proches peuvent être fusionnées et les descriptions multi-lignes étalées sur plusieurs lignes). Un moteur dédié (ABBYY, Adobe…) serait nécessaire pour une restitution fidèle.
- **PDF généré depuis du texte** (sans Office) : Helvetica ne couvre que l'ASCII. Les accents latins sont translittérés (`É` → `E`) pour éviter une erreur, et les caractères arabes/CJK sont remplacés par « ? ».
- Formats WEBP, AVIF et ICO : non pris en charge (WPF ne sait pas les écrire sans codec supplémentaire).
- Conversion PDF → image : une image par page (nom-page1.png, nom-page2.png…).
- **PdfPig** est sous double licence AGPL / commerciale : vérifier avant une distribution commerciale.
- Codes de langue cibles DeepL acceptés selon le plan (ex. `AR`) : à confirmer avec votre compte.
- `CommunityToolkit.Mvvm` non ajouté : l'application reste en code-behind.

## Vérifications

- `dotnet build` et `dotnet publish` : OK (0 erreur, 0 avertissement).
- Tests tableurs vérifiés : XLSX → XLS/XLSX/CSV/HTML/PDF/DOCX, CSV → XLSX, limite XLS (65 536 lignes), feuille cachée incluse/exclue, accents + arabe + date + formule conservés. Aucun fichier partiel laissé en cas d'erreur (écritures temporaires).
- Tests Office vérifiés sur le poste : DOCX → PDF (Word) avec tableau et en-tête conservés ; XLSX → PDF (Excel) avec en-tête coloré et marges conservés ; XLSX → HTML (Excel) avec CSS/couleurs conservés.
- Test sur le fichier réel `StockFlow_SIMED_2026-09-22.xls` : avant correction 132 pages avec colonnes séparées en 4 bandes et en-têtes absents ; après correction 23 pages, 12 colonnes et en-têtes présents sur **toutes** les pages, couleurs d'origine intactes.
- Test de détection : le `.xls` HTML est bien identifié comme tableur (formats proposés : PDF, XLSX, CSV, DOCX, TXT, HTML, MD, ODT, RTF) ; le PDF obtenu est identifié comme PDF et propose **XLSX, XLS, CSV** à la place du PDF. Aller-retour XLS → PDF → XLSX vérifié (en-tête « Article » en première ligne, avertissement affiché).
- Tests hors application : DPAPI, DOCX (paragraphes + tableau), PDF exporté, Pandoc, OCR d'un PDF image, diagnostic réseau.
- Test DeepL avec un `HttpMessageHandler` factice : une clé normale appelle `https://api.deepl.com/v2/translate` ; aucune détection automatique du plan gratuit n'est faite, même pour une clé se terminant par `:fx` (l'option doit être cochée).
- Erreur réseau `SocketException 10013` observée uniquement quand l'exe est lancé depuis l'environnement sandbox de l'agent (règle firewall `codex_sandbox_offline_block_outbound`) : un lancement normal n'est pas concerné.

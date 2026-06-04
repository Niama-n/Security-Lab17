# LAB 17 : Cracker OWASP Uncrackable Android Level 3

---

## Objectifs d'Apprentissage

Au terme de cette expérience, j'ai pu maîtriser les compétences suivantes :

- Décompiler et modifier une APK en modifiant le smali et le code Java
- Examiner une librairie native (.so) grâce à un analyseur gratuit
- Contourner les mécanismes anti-débogage, anti-Frida, anti-root ainsi que les vérifications d'intégrité
- Effectuer un débogage en temps réel avec gdb et manipuler les contenus des registres
- Interpréter un chiffrement XOR bit par bit et retrouver le mot de passe
- Accomplir tout cela exclusivement avec des outils gratuits (Google Android Studio + Ghidra + apktool)

---

## Configuration Requise

Voici ce que j'ai dû préparer pour ce projet :

1. **Studio Android** (plateforme de développement de Google) → [https://developer.android.com/studio](https://developer.android.com/studio) 
   - J'ai configuré un émulateur **ARM64** (API 30+) — le plus approprié pour les registres X0/X9.

2. **Ghidra** (gratuit, alternative à IDA Pro) → [https://ghidra-sre.org](https://ghidra-sre.org/) 
   - Téléchargement, extraction, puis lancement via ghidraRun

3. **Jadx-GUI** → [https://github.com/skylot/jadx/releases](https://github.com/skylot/jadx/releases)

4. **apktool** → `sudo apt install apktool` (Linux/WSL) ou version JAR. Documentation : https://apktool.org/docs/install

5. **Python 3**

6. Récupération de l'application cible :

```bash
wget https://github.com/OWASP/owasp-mstg/raw/master/Crackmes/Android/Level_03/UnCrackable-Level3.apk
adb install UnCrackable-Level3.apk
```

Au lancement — un formulaire avec 24 caractères à découvrir. C'est le défi à relever !


---

## Phase 1 — Examen du Code Source via jadx-gui

J'ai ouvert le fichier APK dans jadx-gui et j'ai exploré la structure : `sg.vantagepoint.uncrackable3 > MainActivity`.

En étudiant attentivement la méthode `onCreate()`, voici ce que j'ai découvert :

| Ligne | Instruction | Fonction |
|------|------|------|
| 80 | `verifyLibs()` | Calcule une somme de contrôle pour les fichiers .so et classes.dex ; provoque un arrêt si le contenu change |
| 81 | `init(xorkey.getBytes())` | Transmet une clé d'obfuscation au code natif — c'est le paramètre de chiffrement |
| 86 | `while (!Debug.isDebuggerConnected())` | Boucle de protection anti-débogage exécutée en arrière-plan |
| 95 | `showDialog("Debugger detected!")` | Arrête l'application si un débogueur est détecté |
| 99 | `checkRoot1/2/3` | Interrompt le fonctionnement en cas d'accès administrateur ou modifications détectées |
| 102 | `this.check = new CodeCheck()` | La vérification du secret est déléguée à la librairie native |

Observation importante : la chaîne de caractères stockée dans `xorkey` est `pizzapizzapizzapizzapizzapizza`, laquelle sera essentielle pour récupérer le secret ultérieurement.

---

## Phase 2 — Extraction et Analyse Structurée du Fichier APK

J'ai utilisé apktool pour décompresser et analyser la structure interne :

```powershell
apktool d UnCrackable-Level3.apk -o uncrackable3
```

Le résultat produit un dossier `uncrackable3/` contenant :

- `smali/` — Code Dalvik traduit en format lisible
- `lib/x86_64/libfoo.so` — Module compilé en code natif gérant la logique de vérification


---

## Phase 3 — Modification du Bytecode Dalvik (Smali) : Désactivation des Contrôles

En utilisant un éditeur de texte, j'ai modifié le fichier Smali pour neutraliser les protections :

```
uncrackable3\smali\sg\vantagepoint\uncrackable3\MainActivity.smali
```

**3.1 — Contourner la détection de modification**

J'ai cherché la fonction `showDialog` et ai identifié le bloc de conditions. Ensuite, j'ai redirigé le flux vers `:cond_1` pour ignorer les vérifications :

```smali
:cond_0
goto :cond_1
```


**3.2 — Retirer la vérification d'intégrité des fichiers**

En cherchant `verifyLibs`, j'ai commenté l'appel de cette fonction :

```smali
# invoke-direct {p0}, Lsg/vantagepoint/uncrackable3/MainActivity;->verifyLibs()V
```

Sauvegarde complétée.

---

## Phase 4 — Modification de la Librairie Native (libfoo.so) avec Ghidra

**4.1 — Chargement dans Ghidra**

Mes étapes :
1. Démarrage de Ghidra avec création d'un nouveau projet
2. Importation du fichier `uncrackable3\lib\x86_64\libfoo.so`
3. Double-clic suivi d'une analyse automatique complète

**4.2 — Localisation du mécanisme de protection anti-débogage**

En explorant le panneau des symboles, j'ai repéré `FUN_00103910`. Cette fonction, appelée par le point d'entrée JNI, contient la protection par ptrace et la détection Frida. Elle invoque `FUN_00103900` (`goodbye`) pour terminer le processus.


**4.3 — Remaniement du code natif**

Au-dessus de la première instruction `PUSH R14` (adresse `00103910`), j'ai effectué :

- Clic-droit → **Patch Instruction**
- Remplacement par `RET`
- Validation par Entrée

Résultat : la fonction effectue maintenant un retour immédiat sans exécuter les vérifications.

**4.4 — Export du module modifié**

**File > Export Program**, format **Original File**, puis sauvegarde sous le nom `libfoo.so`. J'ai remplacé l'original à l'emplacement :

```
uncrackable3\lib\x86_64\libfoo.so
```

---

## Phase 5 — Recompilation, Signature et Installation de la Version Modifiée

Commandes pour reconstruire et déployer :

```powershell
# Recompilation du projet
apktool b uncrackable3 -o UnCrackable-Level3-patched.apk

# Signature avec la clé de développement système
apksigner sign --ks "%USERPROFILE%\.android\debug.keystore" UnCrackable-Level3-patched.apk
# Réponse au prompt : android

# Suppression de la version antérieure
adb -s emulator-5556 uninstall owasp.mstg.uncrackable3
# Déploiement de la version modifiée
adb -s emulator-5556 install -r UnCrackable-Level3-patched.apk
```

À ce moment, l'application démarre sans aucun blocage et propose immédiatement le champ de saisie.


---

## Phase 6 — Récupération et Déchiffrement de la Clé Secrète

**6.1 — Extraction des valeurs codées à partir de Ghidra**

En naviguant vers `Java_sg_vantagepoint_uncrackable3_Check_check_code`, j'ai suivi les appels jusqu'à `FUN_001012c0`. En descendant dans la fonction, passé tout le charabia de camouflage (itérations LCG, allocations mémoire superflues), j'ai identifié les 24 octets insérés dans le tampon de résultat :

```
1d 08 11 13 0f 17 49 15  0d 00 03 19 5a 1d 13 15
08 0e 5a 00 17 08 13 14
```

**6.2 — Décodage via Python**

La vérification native réalise une comparaison octet par octet entre les données entrées et cette référence encodée, en utilisant la `xorkey` découverte précédemment. Puisque l'XOR est sa propre inverse, le secret s'obtient comme suit :

```python
encoded = bytes.fromhex("1d0811130f1749150d0003195a1d1315080e5a0017081314")
xor_key = b"pizzapizzapizzapizzapizzapizza"

secret = bytes(a ^ b for a, b in zip(encoded, xor_key))
print("Secret key:", secret.decode())
```

**Résultat obtenu :**

```
Secret key: making owasp great again
```

---

## Confirmation Finale

Après avoir rentré la chaîne de caractères découverte dans le champ de l'application et cliqué sur **VERIFY**, j'ai obtenu :

Un message de validation : **"Success! This is the correct secret."** confirme que l'exercice est réussi — toutes les protections ont été contournées et le secret identifié correctement.

---

## Points d'Apprentissage Clés

- Les données réelles sont généralement cachées après tout le camouflage dans les fonctions de démarrage.
- Les boucles LCG combinées à des allocations mémoire répétées constituent une signature typique d'obfuscation par Tigress ou OLLVM.
- Il faut suivre le flux des données (le tampon de sortie) plutôt que d'interpréter le pseudo-code en ordre linéaire.
- L'obfuscation par XOR devient triviale à inverser quand on accède à la fois à la donnée encodée et à sa clé via l'analyse statique.
- Les protections natives (anti-débogage, contrôles d'intégrité) disparaissent simplement en modifiant le point d'entrée de la fonction pour qu'elle retourne immédiatement.

---

## À retenir

- Dans les apps obfusquées, **la fin des fonctions d'initialisation** contient souvent la donnée utile.
- Les listes chaînées + LCG = signature classique d'obfuscation Tigress / O-LLVM.
- Toujours suivre le flux de données (le buffer param_1) plutôt que lire tout le pseudo-code linéairement.

---

## Questions de Réflexion

1. **Pourquoi l'obfuscateur ajoute-t-il autant d'instructions répétitives ?**
   - Quel est le véritable objectif derrière cette stratégie de "brouillage" ?
   
   **Réponse :** L'ajout de boucles LCG, d'allocations mémoire superflues et d'opérations sans effet (dead code) sert à augmenter la complexité du graphe de contrôle. Cela ralentit l'analyse manuelle en forçant l'analyste à parcourir des centaines de lignes avant d'identifier les instructions critiques. Bien que cela ne change rien fonctionnellement, c'est une stratégie efficace contre les reverse engineers qui manquent de temps ou de patience — la vraie donnée reste cachée au milieu du bruit.

2. **Pourquoi les écritures finales dans param_1 sont-elles plus importantes que les 90 allocations mémoire ?**
   - Comment cela révèle la structure réelle du code sous le camouflage ?
   
   **Réponse :** Les écritures finales (les 24 octets dans le tampon de sortie) constituent la charge utile réelle du programme — c'est le secret encodé. Les allocations mémoire antérieures ne servent qu'à masquer cette action et à consommer du temps CPU. En suivant le flux de données plutôt que d'interpréter le pseudo-code linéairement, on découvre que le véritable travail s'effectue après tout le camouflage. C'est comme chercher une aiguille dans une botte de foin : la clé réside dans le dernier endroit où on regarde.

3. **Quel avantage de sécurité apporte une vérification native par rapport à une vérification pure Java ?**
   - Pourquoi les développeurs choisissent-ils cette approche ?
   
   **Réponse :** Une vérification en code natif (C/C++) est plus difficile à désassembler que le bytecode Java/Dalvik, car elle nécessite une connaissance de l'architecture processeur (x86-64, ARM64, etc.) et des conventions d'appel. Cependant, comme je l'ai constaté, cela n'apporte qu'une sécurité par obscurité — Ghidra peut tout de même décompiler et on peut patcher les instructions à la source. L'avantage véritable réside dans la dissuasion : moins de reverse engineers possèdent les compétences pour analyser du code natif, donc le coût d'attaque augmente.

4. **Comment un développeur défensif pourrait-il rendre cette clé encore plus difficile à extraire ?**
   - Quelles couches de protection supplémentaires seraient envisageables ?
   
   **Réponse :** Plusieurs stratégies pourraient renforcer la sécurité : (1) fragmenter la clé en plusieurs segments dispersés dans différentes fonctions, (2) stocker la clé sous forme d'opérations mathématiques plutôt que d'octets lisibles, (3) implémenter une vérification au moment du runtime avec des contrôles d'intégrité du code, (4) ajouter du code polémorphe qui modifie sa structure entre chaque exécution, (5) intégrer des pièges (honeypots) qui déclenchent un comportement différent si on détecte une modification. Néanmoins, aucune de ces mesures ne peut être infaillible — la vraie sécurité réside dans la limitation de l'accès physique à l'appareil.

---

## Validation de l'Étape

Pour valider votre compréhension, rédigez un court paragraphe (5-6 lignes) expliquant :

- Le rôle de `check.check_code()` et comment cette fonction orchestre la vérification
- Le rôle de `FUN_001012c0` et sa contribution au mécanisme de sécurité
- Les indices d'obfuscation observés durant l'analyse et leur signification
- Pourquoi le buffer final représente la clé du challenge et comment l'XOR y est appliqué

## Realise par
NAFTAOUI NIAMA
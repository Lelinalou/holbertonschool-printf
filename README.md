# holbertonschool-printf

Réimplémentation de la fonction `printf` de la bibliothèque standard C, appelée `_printf`, écrite dans le cadre du cursus Holberton School.

---

## Sommaire

1. [Description](#description)
2. [Prototype et valeur de retour](#prototype-et-valeur-de-retour)
3. [Spécificateurs gérés](#spécificateurs-gérés)
4. [Structure du projet](#structure-du-projet)
5. [Fonctionnement](#fonctionnement)
6. [Contraintes de l'exercice](#contraintes-de-lexercice)
7. [Compilation et tests](#compilation-et-tests)
8. [Avancées par sessions](#avancées-par-sessions)
9. [Auteurs](#auteurs)

---

## Description

`_printf` écrit une chaîne formatée sur la sortie standard. Elle parcourt la chaîne de format caractère par caractère :

- un caractère ordinaire est affiché tel quel ;
- un `%` suivi d'un spécificateur déclenche l'affichage de l'argument correspondant, récupéré avec `va_arg`.

Toute l'écriture passe par `_putchar`, qui appelle `write`.

## Prototype et valeur de retour

```c
int _printf(const char *format, ...);
```

| Cas | Valeur retournée |
|---|---|
| Succès | Nombre de caractères affichés (sans le `\0` final) |
| `format` vaut `NULL` | `-1` |
| `format` se termine par un `%` seul | `-1` |

## Spécificateurs gérés

| Spécificateur | Rôle | Fonction associée |
|---|---|---|
| `%c` | Affiche un caractère | `print_char` |
| `%s` | Affiche une chaîne (`(null)` si le pointeur est `NULL`) | `print_str` |
| `%%` | Affiche le caractère `%` | `print_percent` |
| `%d` | Affiche un entier signé | `print_int` |
| `%i` | Affiche un entier signé (identique à `%d`) | `print_int` |

Si le caractère après `%` n'est pas reconnu, `_printf` affiche le `%` suivi de ce caractère, sans rien consommer dans la liste d'arguments.

Tous les autres spécificateurs non cités ci-dessus ne sont pas des cas gérer par notre fonction _printf.

### Exemples

```c
_printf("Bonjour %s !\n", "monde");      /* Bonjour monde ! */
_printf("Lettre : %c\n", 'A');           /* Lettre : A */
_printf("Nombre : %d et %i\n", 42, -7);  /* Nombre : 42 et -7 */
_printf("Réduction de 50%%\n");          /* Réduction de 50% */
_printf("%s\n", NULL);                   /* (null) */
_printf("%y\n");                         /* %y */
```

## Structure du projet

| Fichier | Contenu |
|---|---|
| `main.h` | Inclusions, structure `print_t`, prototypes de toutes les fonctions |
| `_printf.c` | Fonction principale `_printf` |
| `_putchar.c` | `_putchar` : écrit un caractère avec `write` |
| `get_print_functions.c` | `get_print_functions` : associe un spécificateur à sa fonction |
| `print_functions.c` | `print_number` (statique), `print_char`, `print_str`, `print_percent`, `print_int` |
| `README.md` | Ce fichier |
| `images` | Fichier contenant les diagrammes du projet |

### La structure `print_t`

```c
typedef struct print
{
	char *print;            /* le spécificateur, ex. "c" */
	int (*pf)(va_list);     /* la fonction associée */
} print_t;
```

Ce tableau de correspondance évite une longue suite de `if` ou un `switch` : pour ajouter un spécificateur, il suffit d'ajouter une ligne au tableau et d'écrire la fonction d'affichage.

## Fonctionnement

### Diagramme

- 1er Diagramme réalisé avant le debut de la création du _printf: ![Diagramme initial](images/diagramme_initial.png)

                   --------------------------------------------------------------------

- 2ème Diagramme réalisé après la création du _printf : ![Diagramme final](images/diagramme_finalV2.png)


### Étapes détaillées

1. **Initialisation** : `va_start` prépare la lecture des arguments variables. Si `format` est `NULL`, la fonction retourne `-1`.
2. **Parcours** : une boucle `while` lit `format[j]` jusqu'au `'\0'`.
3. **Caractère ordinaire** : il est envoyé à `_putchar`, puis le compteur et l'indice avancent de 1.
4. **Caractère `%`** :
   - si `%` est le dernier caractère, la fonction appelle `va_end` et retourne `-1` ;
   - sinon `get_print_functions(format[j + 1])` parcourt le tableau `prints[]` et retourne la fonction correspondante, ou `NULL` ;
   - si la fonction existe, elle est appelée avec `args` et le nombre de caractères qu'elle renvoie s'ajoute au compteur ;
   - sinon, `%` et le caractère suivant sont affichés tels quels (compteur + 2) ;
   - l'indice avance de 2 pour sauter le spécificateur.
5. **Fin** : `va_end` libère la liste d'arguments et la fonction retourne le compteur.

### Détails des fonctions d'affichage

- **`print_char`** : récupère un `int` avec `va_arg`, l'affiche, retourne `1`.
- **`print_str`** : récupère un `char *`. S'il vaut `NULL`, il est remplacé par `"(null)"`. Retourne la longueur affichée.
- **`print_percent`** : affiche `%`, retourne `1`. Le `va_list` n'est pas utilisé (`(void)args`).
- **`print_int`** : récupère un `int`. S'il est négatif, affiche `-` puis convertit la valeur absolue en `unsigned int` avec `-(n + 1) + 1`, ce qui évite le dépassement pour `INT_MIN`. Retourne le nombre de caractères affichés (signe inclus).
- **`print_number`** (statique) : affiche un `unsigned int` de façon récursive. Tant que `num >= 10`, elle s'appelle sur `num / 10`, puis affiche le chiffre `'0' + num % 10`. Retourne le nombre de chiffres.

## Contraintes de l'exercice

### Éditeurs et environnement

- Éditeurs autorisés : `vi`, `vim`, `emacs`.
- Compilation sur Ubuntu 20.04 LTS avec `gcc` et les options `-Wall -Werror -Wextra -pedantic -std=gnu89`.
- Tous les fichiers se terminent par une nouvelle ligne.
- Un seul dépôt par groupe. Cloner ou forker un dépôt portant le même nom avant la seconde deadline expose à un score de 0 %.

### Style et organisation

- Code respectant le style **Betty** (vérifié par `betty-style.pl` et `betty-doc.pl`).
- Aucune variable globale.
- Pas plus de 5 fonctions par fichier.
- Tous les prototypes sont déclarés dans `main.h`, protégé par des include guards, et ce fichier doit être poussé.
- Un fichier `README.md` à la racine du projet est obligatoire.
- Aucun fichier contenant un `main` ne doit être poussé à la racine (les tests vont dans un dossier `test`). Les correcteurs utilisent leur propre `main.c`, qui inclut `main.h`.

### Fonctions et macros autorisées

`write`, `malloc`, `free`, `va_start`, `va_end`, `va_copy`, `va_arg`.

L'usage de `printf`, `putchar` ou de toute autre fonction de la bibliothèque standard pour l'affichage est interdit.

## Compilation et tests

```bash
gcc -Wall -Werror -Wextra -pedantic -std=gnu89 -Wno-format *.c -o _printf
```

L'option `-Wno-format` évite les avertissements lorsqu'on compare `_printf` avec le `printf` standard dans un même fichier de test.

Exemple de fichier de test (à placer dans un dossier `test/`, à ne pas pousser à la racine) :

```c
#include <stdio.h>
#include "main.h"

int main(void)
{
	int len, len2;

	len = _printf("Hello %s, %c, %d%%\n", "world", 'x', -98);
	len2 = printf("Hello %s, %c, %d%%\n", "world", 'x', -98);
	printf("Longueurs : %d / %d\n", len, len2);
	return (0);
}
```

## Avancées par sessions

### Session 1 : 25 novembre

- Réflexion autour de la consigne.
- Création d'un diagramme brouillon pour expliquer les étapes.
- Réflexion sur la syntaxe du code et sur les différents cas.
- Réflexion sur les conditions et les problèmes pouvant surgir pendant l'utilisation.

### Session 2 : 26 novembre

- Nouvelle réflexion sur la structure.
- Début de l'écriture du code.
- Apparition des premières erreurs et résolution de celles-ci.
- Premier test concret avec la fonction `print_char` : tests et compilation réussis.
- Tests de toutes les autres fonctions.
- Finalisation de la fonction `_printf` avec tests.

### Session 3 : 3 décembre

- Vérification du diagramme.
- Création du diagramme final.
- Rédaction du README.

## Auteurs

- Jayson Anacharsis : https://github.com/DeepMonkey972
- Lena Innocenti : https://github.com/Lelinalou 
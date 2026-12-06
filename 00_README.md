# 🏰 Remise à niveau C++ — La Guilde de Tavernia

Un fichier par module (CPP00 → CPP05). Chaque module est **un seul mini-projet** découpé en étapes. Pour chaque étape :

1. **Ce que tu fais** : des consignes détaillées, point par point.
2. **✅ Vérifie** : un test concret pour savoir si c'est bon.
3. **Fin de l'étape** puis **📖 Overview** : les notions que tu viens d'utiliser, expliquées **après** les avoir manipulées.

À la fin de chaque module : un **bilan** (checklist), des **questions d'auto-test** et les **pièges classiques**.
Certaines étapes te font **provoquer une erreur volontairement** pour la comprendre avant de la corriger : fais-les, c'est là que ça s'ancre.

> Fais les modules **dans l'ordre** : chacun réutilise les notions du précédent.

## Règles
- `c++ -Wall -Wextra -Werror -std=c++98`, un `Makefile` simple.
- Pas de `using namespace`. Tu écris tout toi-même : l'IA te sert à te faire **interroger**, pas à coder.
- Un exercice qui compile mais que tu ne sais pas expliquer **n'est pas fini**.

## Nommage (identique partout)
| Élément | Règle | Exemple |
|---|---|---|
| Classe | `PascalCase` | `Adventurer` |
| Abstraite / Interface | préfixe `A` / `I` | `ACreature`, `IFlyer` |
| Attribut | `_camelCase` | `_goldAmount` |
| Méthode | `camelCase`, verbe | `earnGold()` |
| Fichiers | `Classe.hpp` / `Classe.cpp` | `Adventurer.hpp` |
| Logs | `[Classe] message` | `[Adventurer] Gareth arrive.` |

## 🔁 Rétention
Une semaine après un module, **refais l'exercice sans regarder ton code**. Là où tu bloques = ton vrai trou.

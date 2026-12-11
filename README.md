# celest

Cascade Templating : une petite bibliothèque PHP de templating par remplacement de clés, avec injection de tableaux imbriqués, zones répétables, modificateurs et rendu de collections.

## Installation

```bash
composer require buu-lam/celest
```

Le namespace est `Celest\`, la classe principale est `Celest\Celest`.

```php
use Celest\Celest;
```

## Utilisation de base

Les clés sont entourées du délimiteur `%` (par défaut). Une clé non injectée est rendue vide.

```php
$tpl = new Celest('Bonjour %prenom% %nom% !');
$tpl->inject(['prenom' => 'Ada', 'nom' => 'Lovelace']);

echo $tpl; // Bonjour Ada Lovelace !
```

`inject()` peut être appelé plusieurs fois : une nouvelle valeur remplace l'ancienne, les clés absentes sont conservées.

```php
$tpl = new Celest('a %x% b %y%');
$tpl->inject(['x' => 1]);
$tpl->inject(['x' => 2, 'y' => 3]);

echo $tpl; // a 2 b 3
```

## Données imbriquées

Les tableaux et les objets sont aplatis avec le séparateur `.` (par défaut) : `%user.name%` lit `$data['user']['name']`.

```php
$tpl = new Celest('%user.name% (%user.mail%)');
$tpl->inject(['user' => ['name' => 'Ada', 'mail' => 'ada@example.org']]);

echo $tpl; // Ada (ada@example.org)
```

Un objet fonctionne de la même façon :

```php
$user = new stdClass();
$user->name = 'Ada';

$tpl = new Celest('%name%');
$tpl->inject($user);

echo $tpl; // Ada
```

## Rendu des clés non remplies

`render()` vide les clés sans valeur. `render(true)` les laisse telles quelles, utile pour un rendu partiel en plusieurs passes.

```php
$tpl = new Celest('a %x% b %y%');
$tpl->inject(['x' => 1]);

echo $tpl->render();     // a 1 b
echo $tpl->render(true); // a 1 b %y%
```

## Zones

Une zone est déclarée dans le modèle par `<!--@nom@-->`. Elle n'a pas de balise fermante : son contenu va jusqu'à la zone suivante ou jusqu'à la fin du modèle. Elle est rendue à l'endroit de sa déclaration, et peut être remplie séparément via `getZone()`.

```php
$tpl = new Celest('Avant <!--@z@-->zone %x%. Après %y%');
$tpl->inject(['x' => 1, 'y' => 2]);

echo $tpl; // Avant zone 1. Après 2

$tpl->getZone('z')->inject(['x' => 9]);

echo $tpl; // Avant zone 9. Après 2
```

`getZone()` renvoie `null` si la zone n'existe pas.

### Zone répétée (collection)

Une zone peut recevoir une liste d'éléments avec `injectArray()`, ou un à un avec `push()`.

```php
$tpl = new Celest('Titre : %titre%<!--@liste@-->[%item%]');
$tpl->inject(['titre' => 'Courses']);
$tpl->getZone('liste')->injectArray([
    ['item' => 'pain'],
    ['item' => 'lait'],
]);

echo $tpl; // Titre : Courses[pain][lait]
```

### Zones imbriquées

Dans une zone, la syntaxe `<!--{@nom@}-->` déclare une sous-zone, accessible via `getZone()` sur la zone parente.

```php
$tpl = new Celest('%key%<!--@zone@--> %key%<!--{@nested@}--> %key%');
$tpl->inject(['key' => 'ok']);
$tpl->getZone('zone')->getZone('nested')->inject(['key' => 'ok3']);

echo $tpl; // ok ok ok3
```

## Collections et séparateur

Pour une collection à la racine du modèle, `injectArray()` produit un rendu par élément, `join()` définit le séparateur entre les éléments.

```php
$tpl = new Celest('<li>%nom%</li>');
$tpl->join("\n")->injectArray([
    ['nom' => 'Ada'],
    ['nom' => 'Grace'],
]);

echo $tpl;
// <li>Ada</li>
// <li>Grace</li>
```

`push()` ajoute un élément sans réinitialiser la collection :

```php
$tpl = new Celest('[%v%]');
$tpl->push(['v' => 1])->push(['v' => 2]);

echo $tpl; // [1][2]
```

## Modificateurs

Un modificateur transforme une valeur à l'injection. La syntaxe est `%clé:modificateur%`. Les modificateurs sont des callables déclarés dans l'option `modifiers`.

```php
$tpl = new Celest(
    '%pwd:md5% %name:upper%',
    ['modifiers' => ['md5' => 'md5', 'upper' => 'strtoupper']]
);
$tpl->inject(['pwd' => 'secret', 'name' => 'ada']);

echo $tpl; // 5ebe2294ecd0e0f08eab7690d2a6ee69 ADA
```

Un modificateur utilisé dans le modèle doit être déclaré dans `modifiers`, sinon l'injection échoue.

## Options

Passées en second argument du constructeur :

| Option | Défaut | Rôle |
| --- | --- | --- |
| `delimiter` | `%` | Délimiteur des clés |
| `sep` | `.` | Séparateur des clés imbriquées |
| `modify` | `:` | Séparateur clé / modificateur |
| `modifiers` | `[]` | Tableau `nom => callable` |
| `join` | `''` | Séparateur de rendu des collections (équivalent à `join()`) |
| `zoneStart` / `zoneStop` | `<!--@` / `@-->` | Déclaration d'une zone |
| `zoneSubStart` / `zoneSubStop` | `<!--{` / `}-->` | Déclaration d'une sous-zone |
| `zoneSupStart` / `zoneSupStop` | `<!--` / `-->` | Marqueurs internes utilisés pour les sous-zones |

```php
$tpl = new Celest('Salut #user/name#', ['delimiter' => '#', 'sep' => '/']);
$tpl->inject(['user' => ['name' => 'Ada']]);

echo $tpl; // Salut Ada
```

## Limites connues

- Deux zones de même nom : la seconde écrase silencieusement la première.
- Un modificateur non déclaré dans `modifiers` provoque une erreur fatale.

## Tests

Les tests utilisent Codeception 3.1 (version verrouillée dans `composer.lock`), qui n'est compatible qu'avec PHP 7.x. Le projet a été testé avec PHP 7.4.

```bash
composer install
vendor/bin/codecept run
```

Sous Windows avec Herd, il faut parfois ajouter `-d register_argc_argv=1` à l'appel de PHP :

```bash
php -d register_argc_argv=1 vendor/codeception/codeception/codecept run
```

## Licence

MIT, voir [LICENSE](LICENSE).

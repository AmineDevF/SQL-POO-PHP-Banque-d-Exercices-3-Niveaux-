# OOP (PHP) — Exercices (10 par niveau)

## Contexte unique : ShopLite

Tu développes **ShopLite** (sans framework). Le système gère :

- des **Produits** (nom, prix, stock),
- des **Utilisateurs** (client/admin),
- des **Commandes** (lignes: produit + quantité),
- des **Paiements** (carte/cash/virement),
- des **Promotions** (réduction).

Objectif soutenance : démontrer **encapsulation**, **héritage**, **abstraction**, **polymorphisme**, **static methods/properties**, et usage de `parent::`.

---

## Série 1 — Niveau Facile (10 exercices)

1) **Encapsulation (`private`)** : crée `Product` avec attributs **privés** `name`, `price`, `stock`. Ajoute des getters `public` pour ces 3 champs.  
2) **Règles métier + exceptions** : dans `Product`, ajoute `public function reserve($qty)` et `public function release($qty)`.
   - `reserve()` refuse `qty <= 0` et refuse si `stock < qty`.
   - `release()` refuse `qty <= 0`.  
3) **Encapsulation + validation** : crée `Customer` avec attributs **privés** `name`, `email`, getters `public`.
   - Le constructeur refuse un email invalide (au minimum : contient `@`).  
4) **Composition d’objets** : crée `OrderLine` avec attributs **privés** `product` (un `Product`) et `qty`.
   - Ajoute `public function getLineTotal()` (prix * quantité).  
5) **Abstraction** : crée `abstract class Document` avec la méthode `abstract public function render()`.  
6) **Héritage (`extends`)** : crée `final class Invoice extends Document`.
   - Constructeur : reçoit `orderNumber` et `total`.
   - `render()` retourne une string lisible (ex: `"Invoice ORD-0001 | Total: 620"`).  
7) **Encapsulation d’une collection** : crée `Order` avec :
   - `private $customer` (un `Customer`)
   - `private $lines` (tableau de `OrderLine`)
   - `private $status` initialisé à `NEW`
8) **Static (propriété + méthode)** : dans `Order`, ajoute :
   - `private static $nextNumber = 1;`
   - `public static function generateNumber()` qui retourne `ORD-0001`, `ORD-0002`, ...
   - `private $number` initialisé dans le constructeur via `self::generateNumber()`.  
9) **Calcul + stock** : dans `Order`, ajoute :
   - `public function addLine($p, $qty)` (où `$p` est un `Product`, doit appeler `Product::reserve($qty)`)
   - `public function getTotal()` (somme des lignes)  
10) **Script (mise en situation)** : écris un script qui :
   - crée 2 produits, 1 client, 1 commande,
   - ajoute 2 lignes,
   - affiche le numéro de commande, le total et `Invoice->render()`.

---

## Série 2 — Niveau Moyen (10 exercices)

1) **Exception métier** : crée `class ShopException extends Exception {}` (à utiliser pour les règles ShopLite).  
2) **Encapsulation d’état** : dans `Order`, `addLine()` doit lever `ShopException` si `status !== 'NEW'`.  
3) **Annulation (restock)** : ajoute `public function cancel()` dans `Order`.
   - Met `status` à `CANCELLED`.
   - Remet le stock des produits (utiliser `Product::release(qty)`).
   - Interdit `cancel()` si `status === 'PAID'` (lève `ShopException`).  
4) **Abstraction** : crée `abstract class PaymentMethod` avec :
   - `abstract public function pay($amount)`
   - `protected function formatRef($prefix)` (référence unique)
5) **Static** : dans `PaymentMethod`, ajoute :
   - `protected static $count = 0;`
   - `public static function countPayments()`
   - `protected function bumpCount()` (incrémente le compteur)
6) **Héritage** : crée `class CardPayment extends PaymentMethod` et `class CashPayment extends PaymentMethod`.
   - Chaque `pay()` doit appeler `bumpCount()` et retourner une ref via `formatRef('CARD')` / `formatRef('CASH')`.  
7) **Polymorphisme** : dans `Order`, crée `public function checkout($m, $amount)` (où `$m` est un `PaymentMethod`).
   - Refuse paiement si `status !== 'NEW'`.
   - Refuse paiement partiel (si `amount < getTotal()`).
   - Si OK : `$m->pay($amount)` puis `status = 'PAID'`.  
8) **Override + parent::** : crée `final class OnlineCardPayment extends CardPayment`.
   - `pay()` appelle `parent::pay($amount)` puis ajoute `"(3DS)"`.  
9) **Visibilité (`protected`)** : vérifie que `formatRef()` est `protected` (inaccessible depuis l’extérieur) et utilisable par les enfants.  
10) **Script** :
   - payer une commande avec `new CardPayment()`,
   - payer une autre avec `new OnlineCardPayment()`,
   - afficher `PaymentMethod::countPayments()`.

---

## Série 3 — Niveau Difficile (10 exercices)

1) **Héritage + abstraction** : crée `abstract class User` avec attributs **privés** `name`, `email` et `abstract public function role()`.  
2) **Polymorphisme (méthode concrète)** : dans `User`, ajoute `public function displayName()` qui retourne `"Name (ROLE)"` en appelant `role()`.  
3) **Héritage** : crée `final class Admin extends User` et `final class ClientUser extends User` et implémente `role()`.  
4) **Static (classe utilitaire)** : crée `final class Logger` :
   - constructeur `private`,
   - `public static function info($msg)`,
   - `private static $count` + `public static function count()`.  
5) **Encapsulation (changement de statut)** : dans `Order`, crée `private function setStatus($status)` qui met à jour `status` et appelle `Logger::info(...)`.  
6) **Interface + polymorphisme** : crée `interface Shippable { public function shippingCost(); }`.  
7) Fais `Order implements Shippable` et implémente `shippingCost()` :
   - si `totalFinal >= 1000` → 0
   - sinon → 40  
8) **Static + interface** : crée `final class ShippingCalculator` avec `public static function compute($s)` (où `$s` est `Shippable`, retourne `$s->shippingCost()`).  
9) **Abstraction + final (template method)** : crée `abstract class DiscountPolicy` avec :
   - `final public function apply($total)` (ne doit pas être override),
   - `protected abstract function compute($total)`,
   - règle : `apply()` ne renvoie jamais un total négatif.  
10) **Implémentations + script soutenance** :
   - implémente `VipDiscount` (ex: -10%) et `CouponDiscount` (ex: -200),
   - crée une commande, applique une promo, calcule la livraison via `ShippingCalculator::compute($order)`,
   - effectue un paiement via un `PaymentMethod` (polymorphisme),
   - affiche `Logger::count()` et `PaymentMethod::countPayments()`.
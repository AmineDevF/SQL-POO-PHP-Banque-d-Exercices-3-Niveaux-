# OOP (PHP) — Exercices (10 par niveau)

## Contexte unique : ShopLite

Tu développes **ShopLite** (sans framework). Le système gère :

- des **Produits** (nom, prix, stock),
- des **Utilisateurs** (client/admin),
- des **Commandes** (lignes: produit + quantité),
- des **Paiements** (carte/cash/virement),
- des **Promotions** (réduction).



---

## Série 1 — Niveau Facile (10 exercices)

1. **Encapsulation** : crée `Product` avec propriétés `private` (`name`, `price`, `stock`) + getters.
2. Ajoute `reserve(int $qty)` et `release(int $qty)` en empêchant stock négatif (exceptions).
3. Crée `Customer` (`private name`, `private email`) et valide l’email (sinon exception).
4. Crée `OrderLine` (un `Product` + `qty`) et `getLineTotal(): float`.
5. **Abstraction** : crée `abstract class Document` avec `abstract public function render(): string;`.
6. Crée `final class Invoice extends Document` et implémente `render()`.
7. Crée `Order` : contient un `Customer` + une collection de `OrderLine`.
8. **Static** : ajoute `Order::$nextNumber` + `Order::generateNumber()` pour générer un numéro `ORD-0001`, `ORD-0002`, ...
9. Ajoute `Order::getTotal()` et une propriété `status` (`NEW`, `PAID`, `CANCELLED`).
10. Script : crée 2 produits, 1 client, 1 commande, ajoute des lignes, affiche total + `Invoice->render()`.

---

## Série 2 — Niveau Moyen (10 exercices)

1. Crée une exception métier `ShopException extends Exception`.
2. Dans `Order`, empêche `addLine()` si statut ≠ `NEW`.
3. Implémente `cancel()` : remet le stock et passe statut `CANCELLED`.
4. **Abstraction + héritage** : crée `abstract class PaymentMethod` avec `abstract public function pay(float $amount): string;`.
5. Crée `CardPayment` et `CashPayment` qui héritent de `PaymentMethod`.
6. **Polymorphisme** : ajoute `Order::checkout(PaymentMethod $m, float $amount): string`.
7. Dans `PaymentMethod`, ajoute `protected function formatRef(string $prefix): string` et réutilise-la dans les enfants.
8. **Static** : ajoute `PaymentMethod::$count` + `PaymentMethod::countPayments()` (compter le nombre total de paiements).
9. **Override + parent::** : crée `OnlineCardPayment extends CardPayment` qui surcharge `pay()` et appelle `parent::pay()` puis ajoute `"(3DS)"`.
10. Script : payer une commande avec `CardPayment`, puis une autre avec `OnlineCardPayment`, afficher `PaymentMethod::countPayments()`.

---

## Série 3 — Niveau Difficile (10 exercices)

1. **Héritage + abstraction** : crée `abstract class User` + `Admin extends User` + `ClientUser extends User` avec `abstract public function role(): string`.
2. Dans `User`, ajoute une méthode concrète `displayName()` qui utilise `role()` (polymorphisme).
3. **Static** : crée `Logger` avec `static info(string $msg)` + compteur `static` des logs (classe non instanciable).
4. Dans `Order`, logge chaque changement de statut via `Logger::info()`.
5. **Interface + polymorphisme** : crée `interface Shippable { public function shippingCost(): float; }`.
6. Fais `Order implements Shippable` et calcule des frais de livraison (ex: gratuit si total >= 1000 sinon 40).
7. Crée `ShippingCalculator` avec `static compute(Shippable $s): float`.
8. **Abstraction + final** : crée `abstract class DiscountPolicy` avec `final public function apply(float $total): float` et `protected abstract function compute(float $total): float`.
9. Implémente 2 policies (`VipDiscount`, `CouponDiscount`) en surchargeant `compute()`.
10. créer une commande, appliquer une promo, calculer livraison (interface), payer (polymorphisme), afficher logs + compteurs statics.


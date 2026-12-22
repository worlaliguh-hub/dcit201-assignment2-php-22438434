# DCIT 201 Assignment 2: Object-Oriented Programming Principles in PHP

- **Name:** Delanyo Worlali Guh
- **Student ID:** 22438334
- **Repository:** https://github.com/Delanyo-Worlaly-Guh/dcit201-assignment2-php-22438434

## How to run each question

Every file starts with `declare(strict_types=1);` and each question runs from the command line.

```
cd q1-encapsulation
php index.php

cd ../q2-inheritance
php index.php

cd ../q3-polymorphism
php index.php

cd ../q4-abstraction
php index.php
```

---

## Question 1: Encapsulation (Student Academic Record)

### Output

```
Created: 20241234 / "Ama Mensah"

--- Adding scores ---
Add DCIT 201: 85 -> true
Add DCIT 205: 72.5 -> true
Add MATH 121: 58 -> true
Add UGRC 110: 49 -> true
Add DCIT 201 again (duplicate) -> false
Add DCIT 301: 101 (too high) -> false
Add DCIT 302: -1 (too low) -> false
Add "dcit 303" (bad code) -> false
Add "DCIT303" (no space) -> false
Add "DCI 303" (3 letters) -> false

--- Summary ---
Course count -> 4
Average -> 66.13
Score for DCIT 205 -> 72.5
Score for CSCI 999 (not added) -> null

--- Grades ---
DCIT 201 (85) -> A
DCIT 205 (72.5) -> B
MATH 121 (58) -> D+
UGRC 110 (49) -> E
CSCI 999 (not added) -> N/A

--- Grade boundaries ---
100 => A
80  => A
79  => B+
75  => B+
74  => B
70  => B
69  => C+
65  => C+
64  => C
60  => C
59  => D+
55  => D+
54  => D
50  => D
49  => E
45  => E
44  => F
0   => F
Average of empty record -> 0.00

--- Rules that must fail ---
Empty name rejected: Name cannot be empty.
Name after setName (trimmed): "Ama K. Mensah"
Reading $scores from outside: Cannot access private property StudentRecord::$scores
Writing $scores from outside: Cannot access private property StudentRecord::$scores
Changing $studentId: Cannot modify readonly property StudentRecord::$studentId
Bad ID "1234567" rejected: Student ID must be exactly 8 digits.
Bad ID "123456789" rejected: Student ID must be exactly 8 digits.
Bad ID "2024abcd" rejected: Student ID must be exactly 8 digits.
Bad ID "" rejected: Student ID must be exactly 8 digits.

--- Final ---
20241234 | Ama K. Mensah | courses: 4 | average: 66.13
```

### Answer

`private` controls **who can access** a property. A private property can only be read or changed from inside its own class, so code outside has to go through the class's methods. `readonly` controls **whether a value can be changed after it is first set**. A readonly property can be assigned only once, from inside the class (here in the constructor), and after that nobody can change it, not even the class's own methods. The two are independent: `private` is about visibility, `readonly` is about changing.

`$studentId` is `public readonly` because it is safe to show: other code may read it, but it can never be changed after the record is created, which is the rule the faculty office asked for. A getter is not needed, because the value cannot be changed anyway. `$scores` is `private` because it has to change (scores are added) and every change must be checked. Making it private forces all additions to go through `addScore()`, which checks the course code format, the 0 to 100 range and duplicates. If it were public, any code could put in an invalid score or overwrite an existing one.

---

## Question 2: Inheritance (Campus Shop Products)

### Output

```
--- Summaries ---
Jasmine Rice 5kg (FD-001) - GHS 120.00 | Expires: 2027-06-30
Fresh Milk 1L (FD-002) - GHS 18.50 | Expires: 2026-12-01
USB Headphones (EL-101) - GHS 150.00 | Warranty: 12 months
Tecno Spark 20 (EL-201) - GHS 1800.00 | Warranty: 24 months | Storage: 128GB

--- Expiry check (today is 2026-12-22) ---
FD-001: not expired
FD-002: EXPIRED

--- Discount on the phone ---
Before: Tecno Spark 20 (EL-201) - GHS 1800.00 | Warranty: 24 months | Storage: 128GB
After 10% off: Tecno Spark 20 (EL-201) - GHS 1620.00 | Warranty: 24 months | Storage: 128GB
Price from getPrice(): 1620.00

--- Is a SmartPhone a Product? ---
instanceof ElectronicItem: yes
instanceof Product: yes
instanceof FoodItem: no
get_parent_class(SmartPhone): ElectronicItem
get_parent_class(ElectronicItem): Product
get_parent_class(Product): none (top of the hierarchy)

--- Rules that must fail ---
Discount of 150% rejected: Discount must be between 0 and 100.
Bad expiry date rejected: Date must be in Y-m-d format: '30/06/2027'
Reading protected $name from outside: Cannot access protected property SmartPhone::$name
```

### Why `SmartPhone` can use `$this->name` but not `$this->sku`

I tested this with a small subclass of `SmartPhone` that tries to read both properties. The result was:

```
name: Tecno Spark 20

Warning: Undefined property: PeekPhone::$sku in peek.php on line 6
sku: 
```

`$name` is declared `protected` in `Product`, so `Product` and every class that extends it, however far down, can use it. `$sku` is declared `private`, so only code written inside `Product` itself can see it. `SmartPhone` inherits from `Product`, but it does not get access to `Product`'s private property. PHP treats `$this->sku` inside the subclass as an undefined property and gives a warning, with no value. The subclass has to call the public `getSku()` method instead.

### Overriding a final method

I tried to override `getSku()` in `FoodItem`. The error was:

```
Fatal error: Cannot override final method Product::getSku() in FoodItem.php on line 21
```

In `Product`, `getSku()` is declared `final public function`, and a `final` method cannot be overridden by any subclass. PHP stops with a fatal error as soon as it loads the `FoodItem` class, so the program does not run at all. It is used here so that no subclass can change what the SKU returns.

---

## Question 3: Polymorphism (Checkout Payment Methods)

### Output

```
--- Network enum ---
MTN = MTN
Telecel = Telecel
AirtelTigo = AirtelTigo
Network::from('MTN'): MTN
Network::tryFrom('Vodafone'): null

--- Checkout for GHS 200 ---
Amount: GHS 200.00 | Method: Mobile Money (MTN, 0241234567) | Fee: GHS 2.00 | Total: GHS 202.00
Amount: GHS 200.00 | Method: Card (**** 1234) | Fee: GHS 5.00 | Total: GHS 205.00
Amount: GHS 200.00 | Method: Cash | Fee: GHS 0.00 | Total: GHS 200.00
Amount: GHS 200.00 | Method: Bank Transfer (GCB Bank) | Fee: GHS 3.50 | Total: GHS 203.50

Total of all fees: GHS 10.50

--- Other mobile money networks ---
Amount: GHS 50.00 | Method: Mobile Money (Telecel, 0201112222) | Fee: GHS 0.50 | Total: GHS 50.50
Amount: GHS 80.00 | Method: Mobile Money (AirtelTigo, 0267778888) | Fee: GHS 0.80 | Total: GHS 80.80

--- Invalid input must be rejected ---
Phone "12345" rejected: Phone number must be 10 digits starting with 0.
Phone "1234567890" rejected: Phone number must be 10 digits starting with 0.
Phone "02412345678" rejected: Phone number must be 10 digits starting with 0.
Phone "024123456a" rejected: Phone number must be 10 digits starting with 0.
Card "12" rejected: Card number must contain at least 4 digits and only digits.
Amount 0 rejected: Amount must be greater than 0.

--- A new payment type needs no change to checkout() ---
Amount: GHS 200.00 | Method: Gift Voucher | Fee: GHS 0.00 | Total: GHS 200.00
```

### Answer

`checkout()` only knows about the `PaymentMethod` interface. It calls `$method->getFee($amount)` and `$method->getName()` and never asks what kind of object it has. PHP decides at run time which version of those methods to run, based on the real object that was passed in. A `MobileMoney` object returns 1% of the amount, a `CardPayment` object returns 2.5% and masks the card number, a `CashPayment` object returns 0 and a `BankTransfer` object returns the flat GHS 3.50. The text of `checkout()` stays the same, but each object gives a different name and fee, so the results are different. That is run-time polymorphism.

To support a new payment type such as a gift voucher, I only need to add one new class that `implements PaymentMethod`, with its own `getName()` and `getFee()`. I do not need to change `checkout()`, the `PaymentMethod` interface, or any of the four existing payment classes, and I do not need to add any `if`, `switch` or `instanceof` anywhere. The only place that changes is the code that creates the new object and passes it to `checkout()`. The last section of the output above shows this, with a gift voucher that goes through the unchanged `checkout()`.

---

## Question 4: Abstraction (Report Exporters)

### Output

```
=== CsvExporter (.csv) ===
name,course,score
Ama Mensah,DCIT 201,85
Kofi Boateng,DCIT 201,72.5
"Yaa, Asantewaa",DCIT 201,91
"Kwame ""KB"" Owusu",DCIT 201,58
Total records: 4 | Generated on 2026-12-22

=== MarkdownExporter (.md) ===
# DCIT 201 Lab Scores

| name | course | score |
| --- | --- | --- |
| Ama Mensah | DCIT 201 | 85 |
| Kofi Boateng | DCIT 201 | 72.5 |
| Yaa, Asantewaa | DCIT 201 | 91 |
| Kwame "KB" Owusu | DCIT 201 | 58 |

*Total records: 4 | Generated on 2026-12-22*

=== Saving files ===
Saved: output/scores.csv
Saved: output/scores.md

=== Rules that must fail ===
new ReportExporter: Cannot instantiate abstract class ReportExporter
No rows: There are no rows to export.
Uneven rows: Every row must have the same columns.
Unsafe file name: Base name may only contain letters, digits, _ and -.
```

The two saved files are in the `output` folder of `q4-abstraction`: `output/scores.csv` and `output/scores.md`.

### Why `export()` is final while `formatHeader()` and `formatRow()` are abstract

`export()` holds the part that must be the same for every format: build the header from the keys of the first row, then one line for each row, then the footer. Making it `final` means no subclass can change that order or skip a step. I tried to override it in a subclass and PHP refused:

```
Fatal error: Cannot override final method ReportExporter::export() in bad.php on line 5
```

`formatHeader()` and `formatRow()` are `abstract` because the steps are the same but the formatting is different, and `ReportExporter` cannot know how every format looks. CSV separates values with commas and Markdown draws a table with `|`. Declaring them abstract forces every subclass to supply its own version, and PHP will not let a subclass be created without them. So the base class fixes **what happens and in what order**, and the subclasses decide **how each piece looks**.

### The roles of the interface, the abstract class and the trait

- **Interface (`Exportable`)** is a contract. It lists what an exporter must be able to do, `export()` and `getFileExtension()`, but has no code and no properties. Any class can implement it, and `saveReport()` accepts any `Exportable`, whatever its parent class.
- **Abstract class (`ReportExporter`)** is a partly finished class. It holds the shared state (`$title` and `$date`) and the shared code (`export()` and `formatFooter()`), and it leaves the format-specific methods to its subclasses. It cannot be instantiated, and a class can extend only one parent.
- **Trait (`Timestampable`)** is a piece of reusable code that a class copies in with `use`. It supplies `stamp()` without any inheritance, so a class that is not an exporter could use it too, and a class can use several traits.

---

## AI tool statement
I used Claude (an AI assistant made by Anthropic) for Questions 1 to 4. It wrote the first version of the code and the test programs, and it ran them. I then reviewed the code, tested it and made sure I can explain every line. The README answers were drafted with its help and I rewrote them in my own words.
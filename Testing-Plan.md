This is the testing plan of the program.
The automation test is done using a JavaScript Testing Framework called [Jest](https://jestjs.io/).

# Advantages for using Jest:
1. Easy to use and effective
2. Lots of examples can be found on the internet
3. Provides code coverage statistics
4. Reliable (used by huge companies like Facebook, Twitter, Spotify, Instagram, ...)

# Unit Testing

Database query functions
```
PASS  tests/dbHelper.test.js
  ✓ Empty table test (2 ms)
  Interact with warehouse table
    ✓ Insert valid warehouse test (2 ms)
    ✓ Insert invalid product test
    ✓ Select all warehouses test (1 ms)
    ✓ Get valid warehouse limit test (1 ms)
    ✓ Get invalid warehouse limit test
  Interact with product table
    ✓ Insert valid product test (1 ms)
    ✓ Insert invalid product test (1 ms)
    ✓ Select all products test
  Interact with stock table
    ✓ Insert valid product and valid warehouse in stock test (1 ms)
    ✓ Insert invalid product and valid warehouse in stock test (1 ms)
    ✓ Insert valid product and invalid warehouse in stock test (1 ms)
    ✓ Insert invalid product and invalid warehouse in stock test (1 ms)
    ✓ Insert existing product and warehouse in stock test
    ✓ Update valid product and valid warehouse in stock test (1 ms)
    ✓ Update invalid product and valid warehouse in stock test (1 ms)
    ✓ Update valid product and invalid warehouse in stock test (1 ms)
    ✓ Update invalid product and invalid warehouse in stock test (1 ms)
    ✓ Select valid warehouse in stock test (1 ms)
    ✓ Select invalid warehouse in stock test
    ✓ Select valid product in valid warehouse in stock test
    ✓ Select invalid product in valid warehouse in stock test (1 ms)
    ✓ Select valid product in invalid warehouse in stock test
    ✓ Select invalid product in invalid warehouse in stock test
    ✓ Get total quantity of existing product in a valid warehouse test (1 ms)
    ✓ Get total quantity of a valid empty warehouse test (1 ms)
    ✓ Remove invalid product and invalid warehouse in stock test
    ✓ Remove invalid product and valid warehouse in stock test
    ✓ Remove valid product and invalid warehouse in stock test
    ✓ Remove valid product and valid warehouse in stock test (1 ms)


Test Suites: 1 passed, 1 total
Tests:       30 passed, 30 total
Snapshots:   0 total
Time:        0.572 s, estimated 1 s
Ran all test suites matching /tests\/dbHelper.test.js/i.
```
# API Testing
```
PASS  tests/command.test.js
  Add product tests
    ✓ Add product valid command test (3 ms)
    ✓ Add product existing product sku test (26 ms)
  Add warehouse tests
    ✓ Add warehouse valid command test (1 ms)
    ✓ Add warehouse existing warehouse num test (2 ms)
    ✓ Add warehouse invalid warehouse num argument test (1 ms)
    ✓ Add warehouse invalid limit argument test (2 ms)
  List products tests
    ✓ List products valid command test (4 ms)
  List warehouses tests
    ✓ List warehouses valid command test (3 ms)
  List warehouse tests
    ✓ List warehouse valid command test (3 ms)
    ✓ List non-existing warehouse test (2 ms)
    ✓ List invalid warehouse argument test (1 ms)
  Stock tests
    ✓ Stock valid command test (2 ms)
    ✓ Stock existing product valid command test (1 ms)
    ✓ Stock invalid product sku test (3 ms)
    ✓ Stock invalid warehouse num argument test (1 ms)
    ✓ Stock invalid warehouse num argument test (1 ms)
    ✓ Stock invalid quantity argument test (1 ms)
  Unstock tests
    ✓ Unstock valid command test (3 ms)
    ✓ Unstock invalid product sku test (2 ms)
    ✓ Unstock invalid warehouse num argument test (1 ms)
    ✓ Unstock invalid warehouse num argument test (2 ms)
    ✓ Unstock invalid quantity argument test (1 ms)

Test Suites: 1 passed, 1 total
Tests:       22 passed, 22 total
Snapshots:   0 total
Time:        0.508 s, estimated 1 s
Ran all test suites matching /tests\/command.test.js/i.
```
# jinwet

Clock page CLK2612230355C, published 2026-12-23 03:55 UTC.

jinwet supports small dairy cooperatives that collect milk from several farms and need a weekly statement for each supplier. It reads the collection log, applies the quality adjustments agreed by the members, and produces a clear statement that a farmer can check against the milk tanker receipt.

## Context

A cooperative with twenty or thirty suppliers faces a real arithmetic problem every week. Each farm delivers a different volume, the butterfat and protein tests vary from load to load, and the agreed price moves with a published index. Spreadsheets handle this well until a single formula is edited by someone who did not understand it, and then the statements stop matching the bank. jinwet keeps the arithmetic in code that can be read and tested.

## Collection log

Each collection is one line in the log. The fields are the date, the farm code, the litres collected, the butterfat percentage, the protein percentage, the temperature on arrival, and the driver's initials. Temperature matters because a load above the agreed limit is rejected or discounted, depending on the rule in force that month.

The log is append only. Corrections are entered as a new line with a reference to the line they replace, so the history of a statement can always be reconstructed.

## Pricing rules

Pricing lives in a rules file that the board approves each quarter. A rule has a name, an effective date, and a formula written as a short expression over the collection fields. Rules can be stacked, so a base price, a quality premium, and a cold chain penalty are each separate lines. jinwet applies them in order and prints the result of each step on the statement.

Because the rules are dated, a statement for a past week always uses the rules that were in force that week. Changing a rule today does not alter yesterday's numbers.

## Statements

The statement command takes a supplier code and a week. It prints the litres collected, the average tests, each adjustment with its amount, and the total payable. The layout is deliberately plain. Farmers who do not use computers can still read it on paper, and the figures add up without a calculator.

A second command prints every statement in one batch for the office to review before payment. Any statement where the total differs from the previous week by more than a set percentage is listed at the top, with the reason codes that drove the change.

## Reconciliation

When the bank transfer file is produced, jinwet compares the total of all statements with the sum of the transfer lines. Any mismatch stops the process and names the supplier whose line differs. This check has caught more errors than any other feature, usually a keying mistake in the collection log.

## Limits

jinwet does not measure milk. It trusts the figures entered from the tanker receipt and the lab sheet. It also does not handle the cooperative's membership shares or its loan repayments. Those are separate ledgers, and the statements show only the payment for milk. A supplier with a dispute must be checked against the original lab sheet, and the tool does not store scanned images.

## Rounding

Money is calculated in whole cents at each step, and rounding follows the rule in the rules file. The default is to round half to even at the final total only, so intermediate rounding does not accumulate over a month. Changing the rounding rule is a board decision and is recorded in the rules file with its effective date.

## Running it

Most of the year, the weekly routine is three commands: import the collection log, print the batch, and run the reconciliation. The import command rejects any line with an unknown farm code, which keeps typing errors out of the statements.

## Testing

The test folder contains a set of frozen weeks with known totals. Each one covers a case the board has discussed, such as a load rejected for temperature or a farm that changed its butterfat contract mid month. A change that alters any frozen total must be explained in the pull request before it is merged.

# Payments

`magntre.payment.v1`: a plugin that knows who is owed how much hands the payments to a plugin that pays them, such
as wages from a payroll or supplier bills from an accounting system. The contract is
[`payment.proto`](../../proto/magntre/payment/v1/payment.proto) and this page. Below, the *server* is the plugin
that implements it and the *caller* the one that calls it.

How to call is in [the index](README.md).

## Who does what

- The caller names whom to pay by a reference of its own, and says how much and when.
- A person gives each payee's bank account number on a page of the server. The caller never has it.
- The server makes a batch of payments. A person downloads it as a file from the server, sends it to the bank, and
  marks it sent. This version has no sending by the server itself.

**No method takes or returns a full bank account number.** No answer, refusal, status message or trailer of this
contract holds an account number or a name. A caller puts neither in a reference, a key or a statement text.

A server knows the rules of the banks and countries it pays in. The contract has none of them: what a server cannot
pay it refuses with `CASE_NOT_SUPPORTED`.

## Scopes

| Scope | Gives | Methods |
|---|---|---|
| `payment.prepare` | registering and renaming any payee of the tenant, preparing batches, replacing and cancelling any batch of the tenant | `PaymentService/RegisterPayee`, `PaymentService/PreparePayments`, `PaymentService/CancelBatch` |
| `payment.read` | the state of payees and batches | `PaymentService/GetPayees`, `PaymentService/GetBatch` |

Payees, batch keys and payment IDs are the tenant's, shared by every caller. A caller with `payment.prepare` can
rename any payee and replace or cancel any batch it knows the key of, and with `payment.read` can read the count and
total of any batch it knows the key of. A grant cannot be limited to some of them yet. No scope lets a caller give
or change an account number, or send money.

## Values

**References and keys.** `payee_ref`, `batch_key` and `payment_id` are chosen by the caller: 1 to 128 characters from
ASCII letters, digits and `- _ . : /`, compared byte for byte. They are permanent. Start each with the plugin's own
name, such as `payroll/run/17`, and put no personal data in it. Payee references, batch keys and payment IDs are
three separate sets. A server
treats them as opaque text, never as a file path.

**Dates and times.** A date is a day of the calendar written `YYYY-MM-DD`, `1900-01-01` or later. A time the server
answers is written as RFC 3339 writes it, in UTC: `2026-04-01T09:00:00Z`. *Today* is the date in the tenant's time
zone, which the operator configures in the server and in the caller alike.

**Amounts.** A `Money` is `amount`, in the currency's smallest unit, as text, and `currency`, three capital letters
of
ISO 4217. A `currency` of another shape is `BAD_LINE`; one the server cannot pay, listed or not, is `CASE_NOT_SUPPORTED`. A
payment's amount is `[1-9][0-9]*` within a signed 64-bit integer: zero and negative amounts are refused. Never read or write it through a floating-point number.

## A changed account number

A payee's first account number takes effect when a person gives it, typed or in a file loaded into the server. A later
one does not: the server holds it as *pending* until it is confirmed, by another user of the tenant if it has another,
and otherwise by the same user after signing in again with their credentials, not with a session already open, and
typing the number again. A pending change waits until it is confirmed or rejected, and rejecting it leaves the old
number in force. A newer number replaces the pending one and needs its own confirmation; giving the number in force
rejects the pending change. A loaded file gives first numbers only: for a payee that has a number it changes nothing
and starts no change.

While a change is pending, the server uses neither number: it refuses new payments to the payee
(`CHANGE_PENDING`) and lets no batch that includes the payee be downloaded, also not one already sent.

`revised_at` changes when a confirmed number takes effect. A batch pays the accounts in force when it was prepared,
never others. So once a change of one of its payees is confirmed, a batch that is not sent cannot be downloaded any
more (`HOLD_REASON_ACCOUNT_CHANGED`): the caller [replaces it](#correcting-and-cancelling), and the new batch pays the new number.
A caller shows `revised_at` to its user, so that a change is seen before the next payment.

## Batches

| State | Meaning | From here |
|---|---|---|
| `BATCH_STATE_READY` | prepared; no file of it is out, or a person has said that the bank does not have it | downloaded, superseded, cancelled |
| `BATCH_STATE_DOWNLOADED` | a person has downloaded the file, and whether the bank has it is not known | sent or ready, by a person |
| `BATCH_STATE_SENT` | a person has marked it sent | nothing: final |
| `BATCH_STATE_SUPERSEDED` | another batch replaced it | nothing: final |
| `BATCH_STATE_CANCELLED` | it was cancelled | nothing: final |

Only a person moves a batch out of `DOWNLOADED`: by marking it sent, or by saying that the bank does not have it,
which makes it `READY` again. The server asks that before it does anything that would replace or cancel the batch.
`SENT` is that person's word, not the bank's.

A batch has **holds** while something stops its download. A hold names a `payment_id`, or none if it is about the
whole batch.

| Hold | `payment_id` | When | What ends it |
|---|---|---|---|
| `HOLD_REASON_CHANGE_PENDING` | the payment's | the payee of this payment has a change pending | the change is confirmed or rejected |
| `HOLD_REASON_ACCOUNT_CHANGED` | the payment's | a change of its payee took effect since the batch was prepared | the caller replaces the batch |
| `HOLD_REASON_DATE_PASSED` | empty | `payment_date` is before today | the caller replaces the batch with a later date |
| `HOLD_REASON_RESTORED` | empty | the server was [restored](#paying-once) and nobody has checked with the bank since | a person says they have |

A sent batch has only `CHANGE_PENDING` and `RESTORED` holds. A person can download a sent batch again, for a file that the bank did
not take: the server first warns that it was sent, and by whom and when, says which accounts have changed since, and
asks the person to
confirm that the bank did not take the earlier file and does not hold it: otherwise the payees are paid twice. The file
pays the same payments to the same accounts. If its payment date has passed, that person gives the file a new one; the
batch keeps its own. The server warns in the same way, without the confirmation, before a second download of a batch
that is not sent. A superseded or cancelled batch is never downloaded.

Calls and a person's actions on the batches of a tenant take effect one after another, so a batch cannot be
downloaded while it is being replaced or cancelled. A page that a person has left open holds nothing back: an action
that no longer applies to the batch is refused.

### Correcting and cancelling

Before a batch is sent, a caller corrects it by preparing a new one, under a new `batch_key`, whose `replaces` is the
old key. The new one is the whole batch, not the difference. In one step the old one becomes superseded and the new
one ready; if the new one is refused, the old one stays as it was. Payment IDs of the old batch may be used again in
the new one. One left out is free again.

A downloaded batch is not replaced or cancelled (`MAY_BE_SENT`) until a person has said on the server's page that the
bank does not hold it. A sent batch is never replaced or cancelled (`ALREADY_SENT`). What was
paid short is paid by a new batch with new payment IDs, for the difference only. What was paid too much cannot be taken back by this contract.

## Paying once

1. A `batch_key` has one batch for ever. Sending the same request again makes nothing and answers that batch as it is
   now, also when it is sent, superseded or cancelled.
2. A `payment_id` is in at most one batch that is ready, downloaded or sent. A request that puts it in a second one is
   refused with `ALREADY_PAID`, unless it replaces the first. After a cancel it is free again. In a sent batch it is
   never free.
3. A `payment_id` names what is owed, such as one line of one pay run or one bill, not one attempt to pay it. A caller
   never gives the same debt a new ID because a call failed, a batch was held or an answer did not come.
4. The server keeps every batch and payment ID, and deletes none. A server that takes over from another starts with
   all of them, or its operator treats it as restored from a backup.

A server restored from a backup may have forgotten batches, downloads and marks. Its operator tells it so. It then
treats every batch that is ready as downloaded, so that a person answers for each. It also lets no batch be downloaded,
also not one made after the restore, until a person has said that they checked with the bank what was sent since the
backup: a caller's repeat can make a forgotten batch again. That word covers the batches there are then. The page of a
batch made later says that the server was restored and when, so that the person compares it with the bank too.

A caller keeps each `batch_key` with the content it sent and the last state it saw. If `GetBatch` answers
`UNKNOWN_BATCH` for a batch the caller was answered before, or another state than sent for one it saw sent, the caller
sends nothing again and tells a person, who checks with the bank. A caller that was itself restored from a backup sends
no payment until a person has compared with the bank what was paid since.

No server can know what was uploaded to the bank and not marked. That is why a downloaded batch cannot be replaced or
cancelled before a person has answered.

## Methods

### `magntre.payment.v1.PaymentService/RegisterPayee`

Makes a payee known to the server, so that a person can give its account number. Answers the `Payee`.

`payee_ref` is a reference as above. `name` is the payee's name as the caller knows it, which the server shows to
persons and may put in the file: 1 to 200 Unicode code points, none of them a control character (category Cc), and
not only spaces. For a known `payee_ref` the name replaces the one held, the later of two calls winning, and nothing else changes: the account number
stays, and a batch already prepared keeps the name it was made with. So sending it again changes at most the name.

### `magntre.payment.v1.PaymentService/GetPayees`

Answers one `Payee` for each of `payee_refs`, in their order: at least 1 and at most 1,000.

| `Payee` field | Holds |
|---|---|
| `payee_ref` | the one asked for |
| `state` | `PAYEE_STATE_NOT_REGISTERED`; `PAYEE_STATE_NOT_GIVEN`, registered without a number; `PAYEE_STATE_GIVEN`; `PAYEE_STATE_CHANGE_PENDING` |
| `account_ending` | the last characters of the number in force, for a person to recognise it: at most 8 and at most half of the number, so never the whole of it. Its form is the server's; show it, do not take it apart. Empty without a number |
| `revised_at` | when the number in force took effect; empty without one |
| `page_url` | the page of the server where a person gives or changes this payee's number; empty if not registered |

A `page_url` is an absolute `https` address. It holds no secret and no account number, and the page asks the person
to sign in. A caller sends the person's browser there and trusts nothing the browser brings back: it asks
`GetPayees`. Where the server links back to the caller, it uses an address that its operator configured, never one
from a request.

`RegisterPayee` answers the same `Payee`.

### `magntre.payment.v1.PaymentService/PreparePayments`

Makes one batch of payments under `batch_key`, whole or not at all, and answers the `Batch` as `GetBatch` does.

| Field | Rules |
|---|---|
| `batch_key` | a key as above |
| `payment_date` | a date; one before today is refused with `DATE_PASSED`, one further ahead than the server pays with `CASE_NOT_SUPPORTED` |
| `lines` | at least 1 and at most 1,000; one payee may be in several |
| `replaces` | empty, or the `batch_key` of the batch that this one [replaces](#correcting-and-cancelling); not this `batch_key` |

| Line field | Rules |
|---|---|
| `payment_id`, `payee_ref` | as above; no `payment_id` twice in a request |
| `amount` | a `Money` as above; every line has the same `currency` |
| `description`, `code`, `reference` | optional [texts for the bank statements](#statement-texts): at most 35 code points each, no control character |

The total of the amounts is within a signed 64-bit integer. A request is at most 4 MiB.

A request repeats the one that made the batch of its key when `payment_date`, `replaces` and the lines in their order,
with every field, are the same as in that request.

#### Statement texts

A payment carries three, so that whoever reads a statement can
tell what it is without opening the caller. The caller chooses what they say; the server puts each wherever the bank has
a place for it, and reads nothing into it.

| Text | Answers | Such as |
|---|---|---|
| `description` | who pays, or what for | a trading name, `rent` |
| `code` | which round or group of payments it belongs to | a pay date, a month |
| `reference` | which debt it settles | `WAGES`, an invoice number |

A server never refuses ASCII letters, digits and spaces: it writes as much of them as its format
takes. Another character it may write differently, or refuse the line with `CASE_NOT_SUPPORTED`. For an empty text it
may put a default. Its page shows what it will write before the download. A person may edit these texts there until the
batch is sent; nothing else of a batch is ever edited. Before the file, the page also shows the payment date, the count, the
total, and each payment's payee name, account ending and amount, marking the accounts that changed since the payee was
last paid.

Whoever reads the payer's bank statement should not learn what each payee was paid: where the bank offers a way to show
a batch there as one total, the server's file asks for it.

### `magntre.payment.v1.PaymentService/GetBatch`

Answers the batch of `batch_key`.

| `Batch` field | Holds |
|---|---|
| `batch_key`, `payment_date` | as prepared |
| `state`, `holds` | as under [Batches](#batches), at the moment of the answer. The whole batch's hold is first, then those of the lines in their order, and of one line in the order of the table |
| `count`, `total` | the number of payments and their sum, to compare with the caller's |
| `replaces`, `replaced_by` | the batch this one replaced and the one that replaced it, or empty |
| `sent_at` | when it was marked sent, or empty |
| `page_url` | the page of the server where a person reviews and downloads it, as a payee's `page_url` is |

### `magntre.payment.v1.PaymentService/CancelBatch`

Cancels a ready batch and answers it. A cancelled or superseded one is answered without change: cancel the
replacement, not the batch it replaced. A downloaded one is refused (`MAY_BE_SENT`) until a person has said that the bank
does not hold it, and a sent one always (`ALREADY_SENT`). After no answer to a `PreparePayments`, send that again before cancelling, so that it cannot
arrive after the cancel.

## Errors

The trailer `magntre-refusal` holds the reason. Some also name where: `magntre-line`, the line's or reference's place
in its list counted from 0, and `magntre-field`, the name of the field.

| Status | Reason | When | What the caller does |
|---|---|---|---|
| `INVALID_ARGUMENT` | `BAD_REQUEST` | `batch_key`, `replaces`, `payment_date`, `name`, `payee_ref` or `payee_refs` breaks a rule (`magntre-field`, and `magntre-line` in `payee_refs`), or there are no lines or references | fixes the request |
| `INVALID_ARGUMENT` | `TOO_MANY_LINES` | more than 1,000 lines or references | splits them; several batches are fine |
| `INVALID_ARGUMENT` | `BAD_LINE` | a field of a line breaks a rule (`magntre-line`, `magntre-field`: `payment_id`, `payee_ref`, `amount`, `currency`, `description`, `code` or `reference`) | fixes the request |
| `INVALID_ARGUMENT` | `SAME_PAYMENT_TWICE` | two lines have one `payment_id` (`magntre-line`, the later) | fixes the request |
| `INVALID_ARGUMENT` | `MIXED_CURRENCIES` | a line's `currency` differs from the first's (`magntre-line`) | makes a batch for each currency |
| `INVALID_ARGUMENT` | `TOTAL_TOO_LARGE` | the total does not fit (`magntre-line`, where it stops fitting) | splits the batch |
| `ALREADY_EXISTS` | `KEY_USED` | the key has a batch with other content | reads it with `GetBatch`; does not send these payments under a new key before it knows what became of them |
| `FAILED_PRECONDITION` | `DATE_PASSED` | `payment_date` is before today | chooses a later date; the key is not used |
| `FAILED_PRECONDITION` | `PAYER_NOT_SET_UP` | the server has no paying account it can use | asks a person to set it up |
| `NOT_FOUND` | `UNKNOWN_BATCH` | the tenant has no batch of `replaces`, or of `batch_key` in `GetBatch` and `CancelBatch` | fixes the request; see [Paying once](#paying-once) |
| `FAILED_PRECONDITION` | `ALREADY_SENT` | the batch to replace or cancel is sent | does not try again |
| `FAILED_PRECONDITION` | `MAY_BE_SENT` | the batch to replace or cancel is downloaded | asks its user to answer on the batch's page, then sends again |
| `FAILED_PRECONDITION` | `BATCH_CLOSED` | the batch to replace is superseded or cancelled | reads it; replaces its replacement, or prepares without `replaces` |
| `FAILED_PRECONDITION` | a [line reason](#refused-lines) | lines cannot be paid | as under that reason |
| `FAILED_PRECONDITION` | `CASE_NOT_SUPPORTED` | the server cannot pay the batch as a whole, such as its currency or date; no `magntre-refused-lines` | changes the request, or pays another way |
| `RESOURCE_EXHAUSTED` | none, no trailer | the request is over 4 MiB, or the server has too many calls at once | does not send a message that large again; otherwise waits and sends it again |
| `ABORTED` | none, no trailer | it waited too long for another call or a person's action | sends it again |

### Refused lines

A `PreparePayments` with any line that cannot be paid is refused whole: nothing is stored and the key stays free. The
one answer names every such line in the trailer `magntre-refused-lines`: each reason, a colon and the places counted
from 0 in ascending order, the reasons apart by semicolons, such as `NUMBER_MISSING:0,3;CHANGE_PENDING:5`. A place
appears once, under the first reason of this table that applies to it, and the reasons come in the order of the table.
`magntre-refusal` is the first reason present. At 1,000 lines the trailer stays under 4 KiB.

| Line reason | The line | What the caller does |
|---|---|---|
| `UNKNOWN_PAYEE` | names a payee that is not registered | registers it |
| `ALREADY_PAID` | has a `payment_id` that is in another batch which is ready, downloaded or sent | leaves the payment out |
| `CASE_NOT_SUPPORTED` | follows the rules but cannot be paid by this server, such as an amount above its limit, its payee's bank or a text | changes it, or pays it another way |
| `NUMBER_MISSING` | has a payee with no account number | asks for the number, or leaves the payment out and pays it another way |
| `CHANGE_PENDING` | has a payee with a change pending | asks for the confirmation, or leaves the payment out |

A caller that leaves a payment out sends the rest; `GetBatch` lists no refused lines.

### Order

A request with a refusal stored nothing. One that breaks several rules is answered for the first of these:

1. the token, its scope, the limit on calls at once and the size of the request;
2. `batch_key`, `replaces` and `payment_date` as written; the number of lines; then each line in turn: its fields in
   the order of `BAD_LINE` above, then `SAME_PAYMENT_TWICE`, `MIXED_CURRENCIES` and `TOTAL_TOO_LARGE`. In
   `RegisterPayee`, `payee_ref` then `name`; in `GetPayees`, the number of references, then each in turn;
3. a repeat, which answers `OK`, or `KEY_USED`;
4. `DATE_PASSED`, then `PAYER_NOT_SET_UP`;
5. for `replaces`: `UNKNOWN_BATCH`, `ALREADY_SENT`, `MAY_BE_SENT`, `BATCH_CLOSED`. `CancelBatch` has the first three, and
   answers a superseded or cancelled batch with `OK`;
6. `CASE_NOT_SUPPORTED` for the batch as a whole;
7. the refused lines.

After `ABORTED`, `UNAVAILABLE`, `INTERNAL`, a deadline or no answer at all, sending the same request again is safe for
every method, because of the keys above; so is one that the server had too many calls for. A caller waits longer before each new try, with a random part, and after a
bounded number of tries stops and tells a person.

A later version of the contract may add states, hold reasons and refusal reasons. A caller that meets one it does not
know sends no payment again on its strength and tells a person.

## Not in the contract yet

These can be added without breaking a caller: sending to the bank by the server, the bank's answer, a way to ask for
each payment to show separately on the payer's statement, and listing payees or batches.

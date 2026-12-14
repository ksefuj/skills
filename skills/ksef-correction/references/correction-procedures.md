# Corrective Invoice Procedures: Official MF Rules

Source: Podręcznik KSeF 2.0, Part II, section 2.13, and MF corrective-invoice guidance.

## Key Principles

1. No editing after submission. Once a KSeF number is assigned, the invoice cannot be modified.
   The only correction mechanism is a corrective invoice (§1.6.2).

2. No cancellation. A KSeF-registered invoice has entered legal circulation. No anulowanie,
   even for wrong-buyer scenarios (§1.6.3).

3. No noty korygujące. Since 1 Feb 2026, buyer-issued correction notes no longer exist.
   All corrections go through corrective invoices issued by the seller (§1.6.2).

4. Invoices are stored for 10 years. Taxpayers cannot delete them (§7).

## Wrong Buyer NIP: Two-Document Procedure (§1.6.4)

When the wrong NIP was entered in Podmiot2/DaneIdentyfikacyjne/NIP, the invoice was delivered to
the wrong entity. The procedure is:

1. Issue a corrective invoice "to zero" addressed to the wrong NIP (negate all amounts)
2. Issue a new original invoice (RodzajFaktury=VAT) with the correct NIP

Do not correct a NIP to a different value. The wrong-NIP invoice belongs to the entity identified
by that NIP, so it must be zeroed out, not re-pointed.

## Correction to Zero vs Data-Only Correction

A correction to zero is for exceptional cases, for example: wrong buyer NIP, full return of
goods, refund of the whole advance, wrong currency. Most other errors are corrected directly. Missing optional fields, or
optional data in a format the buyer does not accept but FA(3) allows, are not errors that require a
correction to zero.

- To zero: `P_13_x`, `P_14_x` and `P_15` carry the differences with a minus sign (the negated
  original amounts). `0.00` in these fields is not a correction to zero.
- Data other than amounts (seller or buyer name or address, sale date, payment term): omit
  `P_13_x` and `P_14_x`, set `P_15` to `0.00`. Omit `FaWiersz` unless a line-level field changes
  (line date, PKWiU, GTU); then give the line before and after.

## Corrective Invoice Types (§2.13.1)

| RodzajFaktury | Corrects |
|---|---|
| KOR | Standard invoice (VAT) or simplified (UPR) |
| KOR_ZAL | Advance invoice (ZAL) |
| KOR_ROZ | Settlement invoice (ROZ) |

## Key Fields

- `PrzyczynaKorekty`: reason (optional but recommended)
- `TypKorekty`: when the correction takes effect:
  - `1` = effective at original invoice date
  - `2` = effective at correction date
  - `3` = effective at another date
- `NrFaKorygowany`: correct invoice number (only when the number itself was wrong)
- `DaneFaKorygowanej`: references to corrected invoices (max 50,000)
- `P_15ZK`: amount before correction (for KOR_ZAL/KOR_ROZ)
- `KursWalutyZK`: exchange rate before correction (for foreign-currency KOR_ZAL)

## Presenting Differences (§2.13.2)

P_13_x, P_14_x, P_14_xW, P_15 are filled by difference relative to the original.

Example: original net 2000, VAT 460, gross 2460. Correction to net 1800: P_13_1 = -200,
P_14_1 = -46, P_15 = -246.

## Multiple Corrections to One Invoice (§2.13.3)

- Each correction refers to the original invoice in `DaneFaKorygowanej`, not to previous corrections
- Deltas are relative to the current state (original plus all previous corrections)

Example: original 1000, correction 1 (-100, to 900), correction 2 (-200, to 700). Correction 2
references the original and has P_13_1 = -200.

## Three FaWiersz Correction Methods (§2.13.4)

1. Delta method: one row per corrected line, showing the difference
2. StanPrzed method: two rows: first with `StanPrzed=1` (before), second without (after).
   Recommended when changing VAT rate or currency.
3. Storno method: like StanPrzed but without the flag; first row uses negative values.

`UU_ID` is an optional universal unique line identifier. Links correction rows to original rows.
Must be assigned in the original invoice. Unique across all invoices of a taxpayer.

## Correcting Advance and Settlement Invoices (§2.13.5)

- Even when the correction does not change order values, include `Zamowienie` before/after state
  (for KOR_ZAL) or `FaWiersz` (for KOR_ROZ)
- `WartoscZamowienia` in correction = correct order value after correction
- `P_15` = difference in advance/settlement amount vs original

## DaneFaKorygowanej: KSeF vs Non-KSeF Originals (§2.13.6)

Original in KSeF:

```
DataWystFaKorygowanej + NrFaKorygowanej + NrKSeF=1 + NrKSeFFaKorygowanej
```

Original outside KSeF:

```
DataWystFaKorygowanej + NrFaKorygowanej + NrKSeFN=1
```

Can mix both in one batch correction (max 50,000 entries).

## Batch Corrections: Korekta Zbiorcza (§2.13.7)

For period-based rebates/discounts (art. 106j ust. 3):

- Multiple DaneFaKorygowanej entries (one per original invoice)
- `OkresFaKorygowanej`: free-text period description (e.g., "January–March 2026")
- When the correction covers all deliveries, `FaWiersz` can be omitted
- When it covers only some items, include `FaWiersz` with `P_7` naming the affected goods or
  services
- Works for both "in minus" and "in plus" corrections

## Podmiot1K and Podmiot2K (§2.13.8)

`Podmiot1K` holds seller data from the original (before correction). Used when seller's name,
address, or other non-NIP data changed. Correct data goes in Podmiot1.

`Podmiot2K` holds buyer data from the original (before correction). Used when buyer's name,
address, or other non-NIP data changed. Correct data goes in Podmiot2.

`IDNabywcy` links `Podmiot2K` to the corresponding `Podmiot2` (max 32 chars). Required when
`Podmiot2K` is present.

A buyer NIP cannot be corrected via `Podmiot2K`. Wrong NIP means zero plus a new invoice. The
identifier in `Podmiot2K` must match the one in `Podmiot2`.

`Podmiot1K` does not cover a wrong seller NIP either; that also needs a correction to zero. It can
only happen when the issuer holds permissions for several taxpayers (contexts) and issued the
invoice in the context of one that did not make the sale.

## Test Invoices Sent to Production (§3.2.3)

If a test invoice was accidentally submitted to production KSeF, it is a legally valid invoice
(art. 108, obligation to pay the tax). Correct it to zero immediately.

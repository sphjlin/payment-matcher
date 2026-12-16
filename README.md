# Payment Matcher

[Download Payment Matcher.html](https://github.com/sphjlin/payment-matcher/releases/latest/download/Payment.Matcher.html) and open the file in a modern browser. No installation or internet connection is needed after download.

1. Choose **Try example** or paste one column of amounts into each box. Use a decimal point and omit thousands separators.
2. Select **Find matches** or press Ctrl+Enter (Command+Enter on Mac).
3. Review the entry numbers before confirming. Equal totals alone cannot establish that a payment belongs to an invoice. Confirming hides overlapping suggestions. Use **Confirmed** to undo.
4. Select **Download CSV** to save all entries. Rows with the same match number belong together. Remaining rows may still have suggestions.

The app processes amounts locally. Editing either list clears confirmations. Reloading the page loses the current session. Keep exported CSV files private.

## Search limits

Paste up to 999 amounts per list. A match can include up to 999 payments and 999 invoices. The app always checks whether the two full lists balance. For larger lists, that suggestion appears first when totals agree. Verify the underlying entries before confirming an entire batch.

The app also searches individual amounts, consecutive groups and selected nonconsecutive combinations. For lists longer than 12 entries, the search for nonconsecutive groups on both sides considers up to four entries per side. Large consecutive groups can share a subtotal, so the app keeps one representative range per subtotal on the indexed side. Zero amounts are excluded from some group searches. Calculation and result limits can omit matches. Try smaller batches when you see a partial results warning.

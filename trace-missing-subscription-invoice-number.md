# Trace a missing subscription invoice number

Use this checklist when the subscription's Billing Summary shows a charge but the invoice number or date is blank.

1. **Identify the affected bill line.** Record the subscription number, charge, bill-from and bill-to dates, and interface date. Confirm which line should appear in Receivables.
2. **Check the billing handoff.** Review the run of **Send Subscription Billing Information to Receivables** that should have picked up the line. Check the process log for errors and confirm the line met the run's selection criteria.
3. **Check AutoInvoice in Receivables.** Review **Import AutoInvoice** for transaction source `ORA_Subscriptions`. Identify any rejection and determine whether a Receivables transaction was created.
4. **Trace the returned invoice details.** If the transaction already exists in Receivables, check the **Fetch Subscription Invoice Information from Receivables** run and confirm that it populated the subscription's Billing Summary. Check this return step before requesting another billing submission.
5. **Capture the first failed handoff.** In the service request, record the subscription and bill-line identifiers, the relevant process request ID, the error, and the Receivables invoice number if one exists.

## Oracle reference

- [Subscription Management scheduled processes](https://docs.oracle.com/en/cloud/saas/subscription-management/fasmq/what-are-the-scheduled-processes-for-subscription-management.html)

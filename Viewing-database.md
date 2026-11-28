_Updated with Claude Opus 5.5 (Nov 2026). The old instructions (a desktop SQL client connecting straight to the AWS database) no longer apply._

# Looking at or changing data

Production data is Stanford Moderate Risk. The production database (Cloud
SQL) accepts connections only through Google's IAM-authenticated connector,
not from a desktop client. In practice:

- **Most fixes:** the Django admin at https://webcdi.org/wcadmin/ (staff
  accounts only).
- **Counts and one-off queries:** run Django code as a one-off Cloud Run job
  (see "Operating production" in
  [deploy/README.md](https://github.com/langcog/web-cdi/blob/master/deploy/README.md)).
  Print aggregates, never participant identifiers.

## Common tasks

### Restore a group a researcher "deleted"
Deleting never removes data; it marks the group inactive. In the admin, open
Studies, find the group by name, tick **active**, and save. The same applies
to administrations (**is active**).

### Reuse a payment code
In Payment codes, clear **hash id** (which links the code to an
administration) and **assignment date**. To move the code to another group,
change **study**.

### Grant access to an instrument
Users → the user → Researcher → allowed instruments. Brookes-licensed forms
(English and Spanish long forms and CAT) also need a Brookes code.

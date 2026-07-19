# Dynamic fields

Most review time goes to struct fields, but the interesting state often sits
in dynamic fields on the object UID.

- `dynamic_field::borrow` reads are invisible in the struct definition. A
  struct can look empty and still carry balances, collateral records, config.
- Enumeration from outside: `suix_getDynamicFields` on the parent object,
  then `suix_getDynamicFieldObject` per entry. Slow but complete.
- Review habit: for every shared object, list its dynamic field types first,
  then decide what the object actually holds.
- Collateral and debt records keyed by market id are a common pattern. The
  VecMap in the struct is then just an index; the balances live underneath.
- Anything that iterates the index but acts on the dynamic fields deserves
  double attention: index says one thing, underlying record says another.

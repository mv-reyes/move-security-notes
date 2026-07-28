# Oracle manipulation on Sui

- Price freshness: check the max age the consumer enforces, not what the
  oracle advertises. Stale price plus volatile pair plus leverage is the
  classic trio.
- Decimal mismatches: feeds differ in precision, one wrong exponent and the
  position values are off by orders of magnitude.
- Spot price from a DEX pool is manipulable within one tx. If a protocol
  reads pool spot for health checks, walk the cost of moving that pool.
- The question that matters: what does it cost the attacker to move the
  price versus what they extract. If extract > cost, the math fails, not
  the code.
- Multi-source oracles still share failure modes if they all source the
  same venues.

# Lending patterns on Sui

- health factor math: which markets contribute, which do not
- zero-threshold collateral: contributes nothing to health but sits in the position
- question to ask: what stops a liquidator naming that collateral as the seize target
- liquidation bonus reads config of the seized market, not the debt market
- refresh ordering: stale health flags abort or pass depending on timestamp checks
- close factor per market: below 100 percent only when loan < collateral, else full
- seize path usually validates debt side harder than collateral side

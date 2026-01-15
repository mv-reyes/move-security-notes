# Capabilities

- cap objects are the whole access control model, find them first
- check every function taking a cap: is the cap id verified against state
- transferable caps leak control, look for public_transfer of caps
- admin cap in a shared object is usually a smell

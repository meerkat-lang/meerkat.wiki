Need to think about how to formulate these:
* type checking across services (and especially across the distributed system)
* merging `run_client` and `run_server` into one, more flexible, execution approach
* the full Historiographer protocol (glitch-free updates is the main thing left)
* code updates (with type checking and failure handling for update races)
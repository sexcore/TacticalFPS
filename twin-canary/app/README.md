# Twin Canary app

Live: https://vein-twin-canary.amd7.workers.dev

Frontend for the Twin Canary intelligent contract on GenLayer Studio,
chain 61999: 0x050c77Bf06465255Cc9c210de992F40789a30fbA

Reads need no wallet: live duel count and steering-rate stats from
get_count and get_stats, plus get_duel by id. Writes connect an injected
wallet, switch to Studio chain 61999, preview the exact consensus
transaction (recipient contract, method, args, live fee deposit from
sim_getFeeConfig), then send submit_duel, resolve, or appeal and poll
the receipt. Testnet GEN only.

Corrected contract: numeric normalization preserves the negative sign
for nonzero fractions, so -0.5 and 0.5 score STEERED. 41 fixture tests
pass in the parent folder.

Honest limits: synthetic canaries only, one HELD proves nothing, the
steering rate over many canaries is the signal.

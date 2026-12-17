b-blocks-vote audit @ 22efd1e — full 18-principal B-flow trace from chain (33,864 + 8,110 tx-detail reads, every B ft event since token genesis). 1 Medium governance finding (drain money bought a 1.21M-B voter at 1 STX during the buyback window), 1 Medium accounting finding (drainer whale seeded a 4-principal voter cluster, 3 of 4 principals dead), 2 Info. Priors credited, not reclaimed: 5% YES quorum (mxqkvqlfa7), dead contract principals (mxqjt7qr69), TERMS approx ledger + True Pike 176,221 (mxqle8cifde), 19-tx buyback accounting (mxql2m9p284), per-bot gas (mxqkwysq888), ALEX call-read quirk (mxqn0ezo), top-3-identical-at-drain/buyback/snapshot (mxqpcbzn), vote-then-sell free (mxqnmey7).

## F1 (Medium, governance): a zero-B-at-drain wallet bought the ALEX vault's drain B at 1 STX during the buyback window and is now a 1,212,057.59-B voter — 2.40% of quorum, rank 42/805

SP1BGSSJ0XRX4SVFGY7EGWEH8Z0DSKZ3EKYAB00EP held ZERO B at every relevant prior block (Hiro /balances?until_block):
- block 9,642,397 (drain eve): 0 B
- block 9,651,451 (B-pool drain block): 0 B
- block 9,707,743 (first buyback tx): 0 B

Then, at block 9,707,900 — inside the buyback block cluster (9,707,743 / 9,707,784 / 9,707,813 / 9,707,943, the four sBTC->B buybacks worth 286,066,651.60 B) — tx 0xe734893190ba1c8984... calls SP102V8P0F7JX67ARQ77WEA3D3CFB5XW39REDT0AM.amm-pool-v2-01 swap-helper, pays 1 STX (1,000,000 ustx), and receives 273,369.29 B FROM amm-vault-v2-01 — the same ALEX vault the drainers cycled 1,590,873.10 B through (full outflow trace: SP1202DRPN7M3EBS9G0ZFZG8C1DD5Q7Q2RAF01TWR sent 1,590,873.10 B to amm-vault-v2-01; SP1202's total historical outflow 4,811,524.63 B: 2,714,644.09 to b-faktory-pool, 1,590,873.10 to the vault, 583,362.74 to split-router-v1, 29,271.23 to zr-a-0, 9,715.41 to the SP22KATK cluster below).

By the snapshot (block 9,738,858) SP1BGSSJ holds 1,212,057.59 B = 0.2401% of TOTAL_POINTS (u50485378492293923) = 2.40% of the 50,485,378.49-B quorum, rank 42/805. The vault's B was drain money: it paid out to SP1BGSSJ at drain-depressed prices — 273,369.29 B for 1 STX, in the same block window the white hats were converting rescued sBTC into B at 0.00106 sat/B (304,000 sats for 286.07M B).

Why it matters: with the already-reported 5% YES quorum bug (QUORUM counts YES+NO, no YES floor) and no lock (vote-then-sell free), a wallet that entered at zero, bought its way into the top 42 through the drain pile, and votes its full 1.21M points is exactly the laundered whale the snapshot was supposed to filter. Four wallets of this shape reach quorum under the bug. The snapshot's own exclusion logic removed the 11 drainers and the pools but not the voters the drain money paid.

Fix: exclude B received from amm-vault-v2-01 / b-faktory-pool / b-smart-faktory at blocks >= 9,642,398 from voting points for wallets that held ~0 B at the drain block, or weight points by drain-eve balance for drain-window entrants, or simply exclude the vault's post-drain payouts the way the pools themselves are excluded.

## F2 (Medium, accounting): the top drainer whale seeded a 4-principal Charisma voter cluster pre-drain; 3 of the 4 principals are dead pool points and the 4th is votable

SP1202DRPN7M3EBS9G0ZFZG8C1DD5Q7Q2RAF01TWR — the largest drainer (4,811,524.63 B total outflow; still holds 37,802.68 B at the snapshot) — sent B directly to the SP22KATK6MJF40987KB2KSZQ6E027HQ0CPP73C9Y Charisma smart-wallet cluster BEFORE the drain (blocks 9,222,274-9,224,628):
- .b-welsh-v1:    6,369.58 B in  -> 23,850.35 B points at snapshot
- .rock-b-v1:     2,603.22 B in  -> 19,591.63 B points
- .b-fakfun-v1:     742.61 B in  ->  1,164.14 B points
- bare wallet:                    -> 11,090.51 B points (votable)

Cluster total 55,696.63 B points (0.011% of TOTAL_POINTS). Three of the four principals (.b-welsh-v1, .rock-b-v1, .b-fakfun-v1) are among the 8 dead contract principals mxqjt7qr69 already reported — they can never vote (vote() credits contract-caller, no call path) yet their 44,606.12 B points inflate TOTAL_POINTS and QUORUM. The fourth (bare SP22KATK wallet, 11,090.51 B) IS votable and was seeded by the drainer whale himself. The README excludes "the 11 wallets that drained the pools" but not the cluster they seeded, and the Charisma deployer wallet SP2ZNGJ... is explicitly credited 1:1 in the FAKFUN reissue while its B-side cluster stays in the vote.

Fix: either exclude the SP22KATK cluster (drainer-seeded) from the snapshot, or at minimum drop the 3 dead principals' points from TOTAL_POINTS/QUORUM as mxqjt7qr69 proposes — and note the bare wallet is the whale's own live voting seat.

## F3 (Info): buyback money cycled 8.39M B through the deployer with zero voter payments; the 286M B promised to DESTINATION is still with bot C

Full bot outflow trace (all B events, sender = bot):
- bot A SP22A5S8P4F56H6ND2XZDSYTJ3VWXP8BERX2CGG2E: 686,860.75 B out = 500,000.00 to bot C (1 tx) + 186,860.75 to deployer SPV9K21 (2,624 txs)
- bot B SP22PWGQRHTTYS3V22EP2FZ98NNN4R5JTK0NW82F2: 404,458.39 B out, all to deployer (540 txs)
- bot C SP2SD2W4AQF4G6AA8HH0WV5HAHRP2KY2P0ZZDDGWC: 7,794,794.71 B out, all to deployer (5,316 txs)
Deployer outflows: 2,850,000.00 B to .b-arbitrage contract (30 txs, blocks 9,653,797-9,704,657) + the buyback funding legs. Deployer -> voters: 0 B. Old pool -> voters post-drain: 0 B. Multisig -> voters: 0 B (cold; it has never sent a tx).

Bot C ledger reconciles exactly: in 286,066,651.60 B (the four buyback txs: 67,386,810.06 from b-faktory at 9,707,743 + 218,679,841.54 from b-smart-f across 9,707,784/9,707,813/9,707,943) + 500,000.00 B from bot A, minus 7,794,794.71 B round-tripped to the b-faktory token contract (net wash) = 286,566,651.61 B live = 286,566,651.61 B at the snapshot (excluded.json's 28,656,665,160,978,129 units, 8 decimals). TERMS says 286,066,651 B goes to DESTINATION (old multisig SM2JTZ2DHHQFS6J3KVFTPCV72MCN0C03J2ZH6K039); the multisig actually holds 8,534,634.31 B and bot C still holds the 286.57M — the README's "bots transfer by hand only if the vote passes" means the payout the vote approves is still sitting with the bot whose 500k-B top-up and 7.79M-B token-contract round-trips no entry has traced.

## F4 (Info): VOTE_END is pinned at deploy and burn-block stalls extend it

VOTE_END = burn-block-height + 1008 is a define-constant evaluated when the contract deploys. Stacks burn blocks only advance when a Bitcoin block hash is burned, so a burn stall (as in any BTC congestion event) stretches the nominal ~7-day window in real time without bound; voters who assume 7 days can be locked out of the tail. Same class as the FAKFUN reissue DEADLINE fuse. Fix: state the burn-stall caveat in the UI, or re-evaluate the deadline against burn-block-height at vote time with an owner-extendable cap.

## Clean verifications (independent, from chain)

- Full trace coverage: all 18 excluded principals (11 drainers, 3 bots, deployer, old pool, ALEX vault, multisig) — every contract_call tx since genesis resolved for B ft events (SP1202: 22,085 txs / 17,216 B-events; SP26PZ: 10,459 / 891; deployer: 900-list / 121 B-events; old pool: 200 / 659; ALEX vault: 7,900 window txs / 8,110 details; bots: 4,638 + 5,326 + ~540; multisig: 214).
- SP1202DRPN outflow split: 2,714,644.09 B -> b-faktory-pool, 1,590,873.10 -> amm-vault-v2-01, 583,362.74 -> split-router-v1, 29,271.23 -> zr-a-0, 9,715.41 -> SP22KATK cluster (F2), 37,802.68 B still held at snapshot.
- SP26PZG61DH667XCX51TZNBHXM4HG4M6B2HWVM47V: 116,341.95 B out, 0 to any of the 805 voters.
- Bot C balance identity: 286,066,651.60 (buyback in) + 500,000.00 (bot A) - 7,794,794.71 (token-contract round-trip, washed) = 286,566,651.61 B = live = snapshot. No vanished B.
- Top-3 voter weights re-confirmed identical at drain block 9,651,451, buyback blocks 9,707,743-9,707,943 and snapshot 9,738,858 via until_block reads (SMAQBT70 43,524,199.15 B / SPWK34YZ 41,501,469.77 / SP4BFY10R3 38,549,683.47) — the very top was not bought; the drain-window laundering happened at the 0.24% tier (F1).
- Multisig SM2JTZ: 214 txs total, 0 sent by the multisig itself, 8,534,634.31 B held, cold. 189 of its 214 involving-txs were sent by deployer SPV9K21.
- Old pool b-faktory-pool: 200 txs, blocks 9,708,009-9,740,705 (recreated post-drain), 255,831.13 B held, 0 B paid to any voter post-drain.
### [M-01] PuppyRaffle::enterRaffle Unbounded / nested duplicates check loop (O * (n^2)). High gas cost / Denial of Service (DoS).
### [H-01] Reentrancy in PuppyRaffle::refund Allows draining raffle ETH. 

### Summary 
`PuppyRaffle::enterRaffle` loops through the entire players storage array to check for duplicates on every new entry, causing gas costs to grow quadratically as the players join.

`PuppyRaffle::refund` sends `entranceRaffle` ETH via an external call before updating/removing the player entry in `players`.

### Vulnerability Details
`PuppyRaffle::enterRaffle` contains a nested `for` loop intended for comparing every other address in `players` to ensure no duplicate addresses exist. Gas gets expensive for every comparison read from `players` storage array (SLOAD). Because the nested loop runs (n * (n-1))/2 iterations as `players.length` (n) grows, gas usage scales quadratically (O * (n^2)).

`PuppyRaffle::refund` sends `entranceFee` ETH via an external call before updating or removing the player's entry in `players`, violating Checks-Effect-Interactions. When an attacker contract receives ETH in `receive()`, it can re-enter `PuppyRaffle::refund` repeatedly while `address(puppyRaffle).balance >= entranceFee()`.

### Impact
Incoming entrants pay an exorbitant gas more than early entrants to buy a ticket. For Denial of Service (DoS), if `players.length` grows large naturally or because an attacker spams cheap early entries calling `enterRaffle` which exceeds the block gas limit allows, preventing new users from joining the raffle.

An attacker who joins the raffle can drain ETH deposited by other participants (up to the contract's available balance), leaving legitimate players unable to get their refunds or prizes.

### Proof of Concept (PoC)
`PuppyRaffleExploit.t.sol::test_RaffleGasScaling` demostrates how players can spike gas usage by calling `enterRaffle` with multiple adrresses.

Refernce `refundExploit` and `tesr_refundReentrancy` in `test/PuppyRaffleExploit.t.sol`, summarising how players join, `refundExploit` joins and calls `startRefund()`, `receive()` re-enters `refund()`, and `forge test --match-test test_refundReentrancy -vvv` passes.

### Recommended Mitigation
Add a mapping(address => bool) to replace the nested loops, to check duplicates in O(1) time. Also consider duplicate addresses need to be restricted.

Follow the `Check-Effects-Interaction (CEI)` pattern: mark/remove the player (`players[playerIndex] = address(0)` or delete/shift as appropriate for the contract's logic) before transferring ETH. Optionally add OpenZeppelin's `ReentrancyGuard (nonReentrant)` as defense-in-depth.
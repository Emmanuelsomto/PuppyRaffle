### [M-01] PuppyRaffle::enterRaffle Unbounded / nested duplicates check loop (O * (n^2)). High gas cost / Denial of Service (DoS).

### Summary 
`PuppyRaffle::enterRaffle` loops through the entire players storage array to check for duplicates on every new entry, causing gas costs to grow quadratically as the players join.

### Vulnerability Details
`PuppyRaffle::enterRaffle` contains a nested `for` loop intended for comparing every other address in `players` to ensure no duplicate addresses exist. Gas gets expensive for every comparison read from `players` storage array (SLOAD). Because the nested loop runs (n * (n-1))/2 iterations as `players.length` (n) grows, gas usage scales quadratically (O * (n^2)).

### Impact
Incoming entrants pay an exorbitant gas more than early entrants to buy a ticket. For Denial of Service (DoS), if `players.length` grows large naturally or because an attacker spams cheap early entries calling `enterRaffle` which exceeds the block gas limit allows, preventing new users from joining the raffle.

### Proof of Concept
`PuppyRaffleExploit.t.sol::test_RaffleGasScaling` demostrates how players can spike gas usage by calling `enterRaffle` with multiple adrresses.

### Recommended Mitigation
Add a mapping(address => bool) to replace the nested loops, to check duplicates in O(1) time. Also consider duplicate addresses need to be restricted.
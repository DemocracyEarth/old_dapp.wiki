Since proposals have no expiration time, `snapshot` is a way to close the usability cycle inside the dApp and `feedback` is a way to connect the dApp with the real world.

## Example 

1. `User A` selects 5 proposals and creates a snapshot called `Referendum A` with a time framework of 20 days (tx value 0.2), and a status feedback set 6 months in the future (tx value 0.06). Also pays the minimum vote fees for a list of 1000 address and provides the list of addresses (tx value 0.1). Total Transaction Fee = 0.36

2. After 10 days, the snapshot registered 1900 movements of votes from 1300 users (500 of them are in the list, therefore they didn't pay tx fees). Total Transaction Fees = 0.08

3. After 20 days, the snapshot is closed, summing 2700 movements of votes from 1950 users (750 of them are in the list). Total Transaction Fee = 0.12

4. The system sends to `User A` 0.025 tokens that represents unspent votes from addresses list.

5. After 6 months, a feedback event is triggered to the addresses that voted in `Referendum A`. It will be open for 20 days. Those addresses from original 1000 list that voted in the snapshot won't pay any tx fee

6. After 6 months and 20 days, the feedback is closed with 1400 feedback from 1400 users

7. After 8 months, `User B` explore the snapshot `Referemdum A`, and see totals and feedback for each proposal

**Actors**
`User A`: political party in a country
`User B`: opposite political party in same country

`User A`: ONG
`User B`: ONG donor

`User A`: Private Organization with public exposure
`User B`: Investor
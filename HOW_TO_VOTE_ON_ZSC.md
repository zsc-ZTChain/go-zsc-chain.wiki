## Vote to change the Signer node

#### Vote operation

Vote operation is a transaction which from voter to candidate. The transaction write custom information (dpos:1:event:vote) in data.

The sample vote in console is like this

```
eth.sendTransaction({from:"<voter_account>",to:"<candidate_account>",data:web3.toHex("dpos:1:event:vote")})
``` 
*   The balance of voter is used to calculate the number of tickets.


#### Devote(cancel vote) operation

Cancel Vote operation is a transaction which from voter to candidate. The transaction write custom information (dpos:1:event:devote) in data.

The sample devote in console is like this

```
eth.sendTransaction({from:"<voter_account>",to:"<voter_account>",data:web3.toHex("dpos:1:event:devote")})
```

#### Check the snapshot status
The name of our DPOS Algorithm is zsc, which provide API with three function.

```
> dpos
{
  getSnapshot: function(),
  getSnapshotAtHash: function(),
  getSnapshotAtNumber: function()
}
```

Anyone can check the current DPOS status by dpos.getSnapshot() or status by block number/hash.

```
> dpos.getSnapshot()
{
  LCRS: 10,
  candidates: {
    0x884e01ac2ca8816c86d1f167524ab192898cdcb1: 1,
    0xaca71dbe4ed4fe773fce11e691dd522bbad259e1: 1,
    0xc4dd76a86e6f59ac9b461a3c3566646a316d5787: 1
  },
  confirmedNumber: 113883,
  confirms: {},
  hash: "0xdfa1e4ee077350a71933e813bdbed1d57835d8745ad20b4eadc465bb07368c0e",
  headerTime: 1614163807,
  historyHash: ["0x22ec0a80bad7aac4b08118bb4168443512a1c181841d14fe4c48a204ac5ace69", "0xb8f5f3a963b52ceda2ba648bbe4f6c667b9e8b41c092e7265f8f3760d1c92ef0", "0x8da2f0c8c97ab6f37e00b1474c209ea2972674ccd0f1067ad56b1f54fe9ae8a4", "0xdf5eb45ac067dea44c02d6af8c967ce1907691309fe450a4319d4d1a920ab741", "0x8d419bc3efc53a35fce364180d616b2110d9b33af4fbc038e004d67e6f1d6891", "0x1f022f94ac565da52e76a9a221ea956835c1c90786e80c69c3af82705b4f03ae", "0x62b42c7ac91312f78c4dbd06d066e16f2653cd0d527fd5fe4752f074620877fa", "0x4e09331674d376ce0451484ae1c177bc7a19dcf11f56bf0676a645af3ea3eee1", "0x27008bc5fe5e029b45af6529dcb9dd712deb2f14d0b237aec70cac37b25dacef", "0x19320ddca3517a9cdad9ecbf12a3125d25a8dc5c48f965028c110cf80830d7ea", "0x79522fb57c68a57af2a7ad9d31b3f2a7160614b48453507bc3c5bf682a2f05f5", "0x688eb1ab900c8d08aed4e35f2f788ca85060c628380590be4250b048d861af8c", "0xbc66f78a38cc0b27d9a185880e78c5abb53def883ea9de2c50c134419b0dffa9", "0x3228da0877cd1567c2fc8631b8f4158a51668f71f38af53a4f1b328ae64b01ac", "0x12bc05dbb640cfe25525571656162bb3abc4c22ddba90642b6eec6210f93dfc1", "0x0565a3144a546168fed0a56757b2daf05a806dc56a69318f688f75b8864fa79f", "0x3d4edee4c864fc35346b13b0474efbc699e5b98539287fcf7d7348089480a030", "0x1c4e0e4e32c3e59b1ecdc87b092cc115347f4447afeebe5d7ad39929a73fdad9", "0xcbfc83ad0a6ed626d8af9da74f6a9ac6b0f4c36f8b94ead86fe0405a88e4c48f", "0x148b8e4a331c7e97c301f6cd736d58a2949cb5763dfb9d563eac02f9d4ddeefb", "0x7f87945faa4f34e4c3bbbf868eebdacb99d517b39a5c5d046a2c0a506738bafe", "0xe511c8e59934f864e961aa448defe1497ee3a7b9e112cde60721dd93f07cce38", "0xe107c088d766e0df89d04d9b094176dcec02ae7b3156087dca32a4972f16925e", "0x20b5b4a254b612ccb1d327e1d5473568a592348288aa2065a24e5122e13a990b", "0xa41c232f181e2364a8b188060a5bd101a6e9226ea113c817f3b7f9bf824ce75d", "0xc62f0152b65f854170da00a2ecea9aa42eca0813ba650677d303aa152223fedc", "0xe55bcc1120efbb974988f1ff07ea35615bfaac33aefa8704cf7db800d8eb3148", "0x43e8c67598c505abc0c45f8d1b898da14edb07bf5abce98036ef8292442b77ac", "0x75e7baf3971a8d8a61e6869f21d88528cac1082279fba549395f8e3f7eb7b156", "0x615754a3fa6199b0fc6314eb8d307686b99d858ab68e6ab2313bc42faa54b309", "0x1dd0fb40c2645ce45ac1d666fdf43c2ab9c8d3be1abcc6f464bca879fb9cf3c0", "0xa198fb0924437d67795cf3055097a0900efe46163f16519b21a2917d113818d0", "0xcc85a0b56192db5f92f635e12c331d16579f0bee5ce2f164e8d6092e06aaf9f0", "0x8413c671b855bc7150ced2972f564f5eb744758697a7115b9dcbf7d7508c8316", "0x8eb03a6879b9d77e79b161c30d80dc2110fbcdcaf41f501b421ca0dee6b45563", "0x5be8d5ced84e2d37b51991e9faa999c041dff0851eaf3853e2d2ac2b1085bb92", "0x1e99ba03ecee70dc3a5907995b1077ef834b04a10822d66603b91871602e5cbc", "0x174b6f562546993f5469f8b8ffbd1b0bbdf73c9fbc22e7b25a2e98140b81c121", "0x0b54ba4403b1640c088ba9372a5b76f51a0c70e94b78aeb06d6b90f4e5a89497", "0x221225d824f64f5b00be8c748a4e8725c6720932bab0ea805ccdff22e6138939", "0x39ab73e96bc31d9990885db6aa003783c3e3d2336814d6e270b65eb1ecea8047", "0xdfa1e4ee077350a71933e813bdbed1d57835d8745ad20b4eadc465bb07368c0e"],
  loopStartTime: 1614135249,
  minVoterBalance: 100000000000000000000,
  minerReward: 618,
  number: 113897,
  period: 3,
  proposalRefund: {},
  proposals: {},
  punished: {
    0x884e01ac2ca8816c86d1f167524ab192898cdcb1: 288014,
    0xaca71dbe4ed4fe773fce11e691dd522bbad259e1: 288024,
    0xc4dd76a86e6f59ac9b461a3c3566646a316d5787: 287898
  },
  signers: ["0xc4dd76a86e6f59ac9b461a3c3566646a316d5787", "0xaca71dbe4ed4fe773fce11e691dd522bbad259e1", "0x884e01ac2ca8816c86d1f167524ab192898cdcb1", "0xc4dd76a86e6f59ac9b461a3c3566646a316d5787", "0x884e01ac2ca8816c86d1f167524ab192898cdcb1", "0xc4dd76a86e6f59ac9b461a3c3566646a316d5787", "0xaca71dbe4ed4fe773fce11e691dd522bbad259e1", "0x884e01ac2ca8816c86d1f167524ab192898cdcb1", "0xaca71dbe4ed4fe773fce11e691dd522bbad259e1", "0x884e01ac2ca8816c86d1f167524ab192898cdcb1", "0x884e01ac2ca8816c86d1f167524ab192898cdcb1", "0xc4dd76a86e6f59ac9b461a3c3566646a316d5787", "0xaca71dbe4ed4fe773fce11e691dd522bbad259e1", "0xc4dd76a86e6f59ac9b461a3c3566646a316d5787", "0xaca71dbe4ed4fe773fce11e691dd522bbad259e1", "0x884e01ac2ca8816c86d1f167524ab192898cdcb1", "0xaca71dbe4ed4fe773fce11e691dd522bbad259e1", "0xc4dd76a86e6f59ac9b461a3c3566646a316d5787", "0xaca71dbe4ed4fe773fce11e691dd522bbad259e1", "0xc4dd76a86e6f59ac9b461a3c3566646a316d5787", "0x884e01ac2ca8816c86d1f167524ab192898cdcb1"],
  tally: {
    0x884e01ac2ca8816c86d1f167524ab192898cdcb1: 1.279444095542074e+23,
    0xaca71dbe4ed4fe773fce11e691dd522bbad259e1: 1e+23,
    0xc4dd76a86e6f59ac9b461a3c3566646a316d5787: 1e+23
  },
  voters: {
    0x884e01ac2ca8816c86d1f167524ab192898cdcb1: 0,
    0xaca71dbe4ed4fe773fce11e691dd522bbad259e1: 0,
    0xc4dd76a86e6f59ac9b461a3c3566646a316d5787: 0
  },
  votes: {
    0x884e01ac2ca8816c86d1f167524ab192898cdcb1: {
      Candidate: "0x884e01ac2ca8816c86d1f167524ab192898cdcb1",
      Stake: 1.279444095542074e+23,
      Voter: "0x884e01ac2ca8816c86d1f167524ab192898cdcb1"
    },
    0xaca71dbe4ed4fe773fce11e691dd522bbad259e1: {
      Candidate: "0xaca71dbe4ed4fe773fce11e691dd522bbad259e1",
      Stake: 1e+23,
      Voter: "0xaca71dbe4ed4fe773fce11e691dd522bbad259e1"
    },
    0xc4dd76a86e6f59ac9b461a3c3566646a316d5787: {
      Candidate: "0xc4dd76a86e6f59ac9b461a3c3566646a316d5787",
      Stake: 1e+23,
      Voter: "0xc4dd76a86e6f59ac9b461a3c3566646a316d5787"
    }
  }
}

```
*   confirmNumber:  Block number confirmed when the snapshot was created
*   confirms    :   The signer confirm given block number
*	hash        :   Block hash where the snapshot was created
*   historyHash :   Block hash list for two recent loop, used to calculate the order of next loop.
*	headerTime  :   Time of the current header
*	loopStartTime:  Start Time of the current loop, used to calculate the right miner(signer) by time
*	number      :   Block number where the snapshot was created
*	punished    :   Each time of missing seal will be record,
*	signers     :   Signers queue in current loop
*	tally       :   Number of tickets (sum of voters balance) for each candidate address
*	voters      :   block number for each voter address, the vote will be expired after one epoch
*	votes       :   All validate votes from genesis block
Trusted computing means that we can obtain a proof that hackers did not compromise computations, an increasingly important problem in the age [when $1B bank heist across 20 countries and a hundred banks](http://www.npr.org/2015/02/16/386758813/hackers-pull-off-massive-cyber-bank-heist-stealing-as-much-as-1b) became a reality.

But implications of trusted computing are much bigger, extending to fair governance (public and corporate), countering massive surveillance, censorship by rogue regimes, etc. The application we are exploring here is the Tradenet - a commercial environment that allows any person or a group to engage in a safe and self-regulated commerce globally without unnecessarily trusting third parties, such as marketplaces. We often call this environment an un-market, or decentralized marketplace.

## A breakthrough
Zero Knowledge Succinct Non-interactive ARgument of Knowledge (zk-SNARK) is considered the biggest breakthrough in crypto today, as it provides a software solution to trusted computing, or computational integrity. Prior hardware based solutions, like secure elements, trusted zones, etc. were limited and expensive. SNARKs goes further as it provides the proof that certain program was faithfully executed, even on an untrusted computer. This means the proof can be generated in the cloud or on a blockchain and verified on personal computers and even on low powered mobiles.

Although SNARKs are not yet fast enough for generic programs, they are becoming practical for small, manually optimized programs.

Zerocash is the most mature practical implementation of zk-SNARKS today. It provides a public ledger with the same guarantees as bitcoin without revealing transaction's sender, receiver and the amount of funds. 

## Further research 

- extend Zerochash concepts to any transactions, like orders, invoices, shipments, verifications, extending the same privacy guarantees to non-monetary transactions.
- use Zerocash approach for [DHT hardening](DHT-hardening), allowing DHT nodes to protect themselves against sybil attacks, by verifying that the new DHT entry has a corresponding one and only one transaction on the blockchain without revealing which one.
- it may be possible to implement Zerocash on bitcoin, using blockchain + DHT.

# Transactional stats, oversight, compliance
public oversight proof of transfer to non profit, solvency proof, 10k proofs, 
   acess  to functions but not the data - i have 30x income to pay for appartment rent
irs on  a blochain

## Resources

- MIT Bitcoin Expo [talk by SNARKS developer Madars](https://www.youtube.com/watch?v=96ULlHhia_Q&feature=youtu.be&t=4h15m6s)
- [The transcript of the above talk](http://diyhpl.us/wiki/transcripts/mit-bitcoin-expo-2015/zerocash-and-zero-knowledge-succint-arguments-of-knowledge-libsnark/)

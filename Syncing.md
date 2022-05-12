# Fuel core initial sync

With PoS and separate validator staking done on Ethereum, we can remove validator consensus votes from history and use only the highest block as a sync point for the initial synchronization of the node. This means that our syncing and chain building starts from the highest blocks and goes down to the genesis block (or highest known block).

An illustrative example of initial syncing

![](https://i.imgur.com/cjI23f4.jpg)


1. Initial state:
We start at the genesis block or some previous block state, additionally, Relayer has synced all data from the DA layer so that we know the newest validator set. Relayer will only need to have close to the newest validator set and the ability to drift if required.

2. Get the newest block from the network
Download the newest block header, its consensus votes and parent header. Verify the newest header against the validator set specified in parent da_haight.

3. Download history headers
We now know our starting point (genesis block) and our ending point (best block) we need to fill the gaps and download all headers and verify that the chain hashes are valid.

4. Download history bodies and execute them
When we have all headers we can start download bodies, pushing them into queue and start executing them.
note: There is always a distinction between header and body. The body is always a few times bigger than the header which is why the download is separated into two steps.

5. Repeat
As initial syncing is underway we will start lagging against the network, we will need to repeat all previous steps to get to best-proposed block.

note: download of header and body can be done with one request. It is done separately as the body is a few times bigger the header and it is not needed when initially creating the chain.


Work to figure out:
What exact condition for switching between initial sync and active sync are we looking for: maybe when the best-known block is the same as the last imported block? Are we waiting for the start of the next consensus round? How do we check when we start lagging what is a condition for that? This needs to be flushed a little bit to cover edge cases.



TODO Relayer:
Get validator set close to finalized DA change. Need to change logic that validator set and do updates on block_commit log and not on new block included.
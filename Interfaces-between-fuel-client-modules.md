# Structures

Main complex structures used as communication data between modules. 

* `FuelBlock`: Header and transactions.
* `SealedFuelBlock`: contains FuelBlock data and needed consensus votes.
* `Transaction`: transaction data
* `ConsensusVote`: Validator sig, block hash, (maybe) block height

# Modules

List of modules and table of channels that every module implements and on other hand needs to function:

Modules are:
* p2p
* BlockImporter
* Sync
* Relayer
* TransactionPool
* BlockProducer
* BFT

## p2p channels 
 
 
```rust
pub enum TransactionBroadcast {
    NewTransaction(Transaction)
}

pub enum ConsensusBroadcast {
    NewVote(ConsensusVote)
}

pub enum BlockBroadcast {
    /// fuel block without consensus data
    NewBlock(FuelBlock)
}

/// Requests made to p2p service from other modules
pub enum P2pRequestEvent {
    RequestBlock {
        height: BlockHeight,
        response: oneshot::Sender<SealedFuelBlock>,
    },
    BroadcastNewTransaction {
        transaction: Arc<Transaction>,
    },
    BroadcastNewBlock {
        block: Arc<FuelBlock>,
    },
    BroadcastConsensusVote {
        vote: Arc<ConsensusVote>,
    },
    Stop,
}

```

Q: How do we battle noise and incorectly send data over network as in spam. Where is feedback loop to enforce peer disconnect.

depends on:
* `BlockImporter::ImportBlockBroadcast::FuelBlockSealed` Needed for initial hello msg.

## BlockImporter channels

```rust
pub enum ImportBlockBroadcast {
    PendingBlockImported {
        Arc<FuelBlock>,
    }
    /// for blocks that imported in initial sync and in active sync.
    SealedFuelBlockImported {
        Arc<SealedFuelBlock>,
        is_created_by_self: bool,
    }
}

pub enum ImportBlockMpsc {
    ImportSealedFuelBlock {
        block: Arc<SeleadFuelBlock>,
    }
    ImportFuelBlock {
        block: Arc<FuelBlock>,
    }
    SealFuelBlock {
        votes: Vec<ConsensusVotes>,
        block_id: Bytes32,
    }
}
```

## Sync channels

```rust
pub enum SyncMpsc {
    Status {
        ret: oneshot,
    }
}

```

depends on:
* `p2p::BlockBroadcast`
* `p2p::P2PMpsc::RequestBlock`
* `relayer::RelayerMpsc::GetStatus`
* `BFT::BFTMpsc::CheckBlockConsensus`
* `BlockImporter::ImportBlockMpsc::ImportSealedFuelBlock`


## Relayer channels

```rust
pub enum RelayerMpsc {
    ///  return list of validator to consensus.
    GetValidatorSet {
        /// represent validator set for current block and it is on relayer to calculate it with slider in mind.
        da_height: u64,
        response: oneshot::Sender<Result<HashMap<Address, u64>, RelayerError>>,
    },
    GetStatus {
        response: oneshot::Sender<RelayerStatus>,
    },
}

```

depends on:
* `blockProducer::ImportBlockBroadcast`


## TransactionPool channels

```rust
pub enum TxPoolMpsc {
    /// Return all sorted transactions that are includable in next block.
    /// This is going to be heavy operation, use it with only when needed.
    Includable { oneshot: Vec<Arc<Transaction>> },
    /// import list of transaction into txpool. All needed parents need to be known
    /// and parent->child order should be enforced in Vec, we will not do that check inside
    /// txpool and will just drop child and include only parent. Additional restrain is that
    /// child gas_price needs to be lower then parent gas_price. Transaction can be received
    /// from p2p **RespondTransactions** or from userland. Because of userland we are returning
    /// error for every insert for better user experience.
    Include {
        tx: Vec<Transaction>,
        response: oneshot::Sender<Vec<anyhow::Result<Vec<Arc<Transaction>>>>>,
    },
    /// find all tx by their hash
    Find {
        hashes: Vec<TxId>,
        response: oneshot::Sender<Vec<Option<TxInfo>>>,
    },
    /// find one tx by its hash
    FindOne {
        hashes: TxId,
        response: oneshot::Sender<Option<TxInfo>>,
    },
    /// find all dependent tx and return them with requsted dependencies in one list sorted by Price.
    FindDependent {
        hashes: Vec<TxId>,
        response: oneshot::Sender<Vec<Arc<Transaction>>>,
    },
    /// remove transaction from pool needed on user demand. Low priority
    Remove { hashes: Vec<TxId> },
    /// stop txpool
    Stop,
}
```

```rust
pub struct TxStatusBroadcast {
    pub tx: Arc<Transaction>,
    pub status: TxStatus,
}


pub enum TxStatus {
    /// Included into txpool.
    Included,
    /// Executed in fuel block.
    Executed,
    /// removed from txpool.
    SqueezedOut { reason: Error },
}
```

depends on:
* `p2p::TransactionBroadcast`: need to change logic in current txpool
* `p2p::P2PMpsc::BroadcastNewTransaction`
* `BlockImporter::ImportBlockBroadcast::ImportBlockBroadcast`

## BlockProducer channels

```rust
pub enum BlockProducerMpsc {
    Produce {
        // add needed information for block to be produced
        height: BlockHeight,
        response: oneshot::<Box<FuelBlock>>
    }
}
```

depends on:
* `TxPoolMpsc::Includable`

## BFT channels

```rust
pub enum BFTMpsc {
    CheckBlockConsensus {
        block: Arc<SealedFuelBlock>,
        ret: oneshot<Result<()>>,
    }
    CheckBlockLeader {
        block: Arc<FuelBlock>,
        ret: oneshot<Result<()>>,
    }
}

```

uses:
* `Relayer::GetValidatorSet`
* `BlockProducer::ProduceBlock`
* `BlockImporter::ImportBlockMpsc::SealFuelBlock`
* `BlockImporter::ImportBlockBroadcast::PendingBlockImported`
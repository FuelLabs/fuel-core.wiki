# Structures

Main complex structures used as communication data between modules. 

* `FuelBlock`: Header and transactions.
* `SealedFuelBlock`: contains FuelBlock data and needed consensus votes.
* `Transaction`: transaction data
* `ConsensusVote`: Validator sig, block hash, (maybe) block height

# Modules

List of modules and table of channels that every modules implement and on other hand needs to function:

Modules are:
* p2p channels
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

pub enum P2PMpsc {
    RequestBlock {
        // it can be height or hash or range or list
        height: BlockHeight,
        response: oneshot<SealedFuelBlock>
    }
    BroadcastNewTransaction {
        tx: Arc<Transaction>,
    }
    BroadcastNewBlock {
        block: Arc<FuelBlock>,
    }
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
    Includable{
        oneshot: Vec<Arc<Transaction>>,
    }
    Include {
        tx: Vec<Transaction>,
    }
    
}

pub enum TransactionStatusBroadcast {
    //Shown we devide NewTx to saparate broadcast
    TxIncluded {
        tx: Arc<Transaction>
    }
    TxReverted {
        tx: Arc<Transaction>
    }
    Tx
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
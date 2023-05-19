# gallery
## internals
- the gallery canister is used by artists to create artist proposals and seed token holders to commit their tokens to a proposal
## interface
### createProposal(collectionSize, collectionName, royalties ...) -> Result<ProposalId,Text>
- basically all data that has to be specified when creating a collection canister has to be specified here as well
- this could potentially at some point result in a canister being created if the proposal id adopted
- each proposal has a voting period associated with it, if the voting period has passed the proposal will be deleted and all the commited tokens sent back to their previous owners
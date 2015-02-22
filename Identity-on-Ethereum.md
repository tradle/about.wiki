```python
# GOALS
#
# 1. Support multiple identities per party.
#    - Achieved by having separate Ethereum accounts (addresses)
# 2. The ability to change keys, while preserving the identity
#    - Achieved by changing Ethereum accounts and transfering ownership to the new account
# 3. Identity theft/loss mitigation
#    - Multiple custodianship of identity can be easily added (e.g. with incremental multisig)
# 4. Identity attributes - public attribuets you might see on a social profile.
#    - Each identity has a key->value store of arbitrary size
# 5. Bond - preventing identity spam
# 6. Validate transactions sent to other contracts against an identity in this one

# NON-GOALS
#
# 1. Unique names/aliases

data idents[][] # identity registry, key->value store per identity

def init():
  # nothing special about the first dude

def create_id():
  # creates an identity for the sender, if it doesn't exist already
  # TODO: charge extra for creation (GOALS#Bond)
  if not self.idents[msg.sender]:
    # attribute store for this identity
    data atts[]
    self.idents[msg.sender] = atts

def delete_id():
  # delete the identity of the sender, if it exists
  if self.idents[msg.sender]:
    self.idents[msg.sender] = 0 # not sure how to delete entry

def update_id(new_ident):
  # transfer ownership of the sender's identity to the specified address [new_ident]
  if self.idents[msg.sender]:
    self.idents[new_ident] = self.idents[msg.sender]
    self.idents[msg.sender] = 0 # can you just call delete_id() here or self.delete_id()?

def set_attr(key, value):
  # update an attribute in the sender's store
  if self.idents[msg.sender]:
    self.idents[msg.sender][key] = value

def get_attr(key):
  # check an attribute's value in the sender's store
  if self.idents[msg.sender]:
    return(self.idents[msg.sender][key])
```
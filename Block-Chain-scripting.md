import hashlib
import json
from time import time

class Blockchain:
    def __init__(self):
        self.chain = []  # List to store the chain of blocks
        self.pending_transactions = []  # List to store transactions waiting to be added to a block
        self.create_block(previous_hash='1', proof=100)  # Create the genesis block

    def create_block(self, proof, previous_hash):
        """Create a new block in the blockchain."""
        block = {
            'index': len(self.chain) + 1,
            'timestamp': time(),
            'transactions': self.pending_transactions,
            'proof': proof,
            'previous_hash': previous_hash,
        }
        self.pending_transactions = []  # Clear the list of pending transactions
        self.chain.append(block)
        return block

    def get_previous_block(self):
        """Get the last block in the blockchain."""
        return self.chain[-1]

    def proof_of_work(self, previous_proof):
        """Implement a simple proof of work algorithm."""
        new_proof = 1
        check_proof = False

        while not check_proof:
            hash_operation = hashlib.sha256(str(new_proof**2 - previous_proof**2).encode()).hexdigest()
            if hash_operation[:4] == '0000':
                check_proof = True
            else:
                new_proof += 1

        return new_proof

    def hash(self, block):
        """Create a SHA-256 hash of a block."""
        encoded_block = json.dumps(block, sort_keys=True).encode()
        return hashlib.sha256(encoded_block).hexdigest()

    def is_chain_valid(self, chain):
        """Verify the validity of the blockchain."""
        previous_block = chain[0]
        block_index = 1

        while block_index < len(chain):
            block = chain[block_index]
            if block['previous_hash'] != self.hash(previous_block):
                return False
            
            previous_proof = previous_block['proof']
            proof = block['proof']
            hash_operation = hashlib.sha256(str(proof**2 - previous_proof**2).encode()).hexdigest()
            if hash_operation[:4] != '0000':
                return False

            previous_block = block
            block_index += 1

        return True

    def add_transaction(self, sender, receiver, amount):
        """Add a new transaction to the list of pending transactions."""
        self.pending_transactions.append({
            'sender': sender,
            'receiver': receiver,
            'amount': amount,
        })
        previous_block = self.get_previous_block()
        return previous_block['index'] + 1

# Instantiate the Blockchain
blockchain = Blockchain()

# Example Usage:
print("Mining a new block...")
previous_block = blockchain.get_previous_block()
previous_proof = previous_block['proof']
proof = blockchain.proof_of_work(previous_proof)
previous_hash = blockchain.hash(previous_block)
block = blockchain.create_block(proof, previous_hash)

print("Block mined:", block)
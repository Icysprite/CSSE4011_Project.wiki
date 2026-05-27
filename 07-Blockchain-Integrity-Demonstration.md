# Blockchain Integrity Demonstration

## Purpose

This project stores its data on blockchain to ensure data integrity.

The blockchain component is not used to store all sensor readings directly. Instead, the raw sensor data remains off-chain in the local csv file while only a compact hash of each sensor record is stored on-chain.

This provides a lightweight way to detect tampering or corruption in the collected environmental data.

## Where Blockchain Fits in the System

```text
Thingy:52 Sensor Nodes
        ↓ BLE Mesh / Flooding
nRF52840 Mobile Node
        ↓ BLE NUS
nRF52840 Base Node
        ↓ USB Serial
PC Dashboard
        ↓
Record Hash Generated
        ↓
Remix VM Smart Contract
        ↓
Record Integrity Verification
```

## Blockchain Role in This Project

For each received sensor record, the dashboard calculates a cryptographic hash. That hash is stored in a smart contract running in Remix VM.

Later, if the stored sensor data is changed, the dashboard recalculates the hash. If the recalculated hash does not match the hash stored in the smart contract, the system flags the record as modified or corrupted.

## Example Sensor Record

A normal sensor record may look like this:

```json
{
    "type": "node",
    "node_id": "node_1",
    "timestamp_ms": 1237824,
    "temperature": 2650,
    "humidity": 8300,
    "eco2": 1607,
    "tvoc": 253
}
```

The dashboard converts this record into a hash.

Example:

```text
record_hash = hash(type + node_id + timestamp_ms + temperature + humidity + eco2 + tvoc)
```

Only the hash is stored in the smart contract.

## Remix VM Demonstration

The blockchain demonstration uses Remix VM. Remix VM is a local simulated blockchain environment inside the Remix IDE. It allows the smart contract to be deployed and tested without using real cryptocurrency or paying real gas fees.

## Smart Contract Concept

The smart contract stores one proof for each sensor record.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.18;

contract SensorRecordRegistry {
    struct RecordProof {
        uint256 timestamp;
        bytes32 recordHash;
        bool exists;
    }

    mapping(string => mapping(uint256 => RecordProof)) private records;

    event RecordStored(
        string nodeId,
        uint256 recordId,
        bytes32 recordHash,
        uint256 timestamp
    );

    function storeRecordHash(
        string memory nodeId,
        uint256 recordId,
        bytes32 recordHash
    ) public {
        require(!records[nodeId][recordId].exists, "Record already exists");

        records[nodeId][recordId] = RecordProof({
            timestamp: block.timestamp,
            recordHash: recordHash,
            exists: true
        });

        emit RecordStored(nodeId, recordId, recordHash, block.timestamp);
    }

    function verifyRecordHash(
        string memory nodeId,
        uint256 recordId,
        bytes32 recordHash
    ) public view returns (bool) {
        if (!records[nodeId][recordId].exists) {
            return false;
        }

        return records[nodeId][recordId].recordHash == recordHash;
    }

    function getRecordHash(
        string memory nodeId,
        uint256 recordId
    ) public view returns (bytes32, uint256, bool) {
        RecordProof memory proof = records[nodeId][recordId];
        return (proof.recordHash, proof.timestamp, proof.exists);
    }
}
```

## Valid Record Example

If the sensor record is unchanged, the recalculated hash matches the blockchain-stored hash.

| Step | Result |
|---|---|
| Dashboard receives record | Record stored locally |
| Dashboard calculates hash | Hash generated |
| Hash stored in smart contract | Proof created |
| Dashboard verifies same record later | Hash match |
| Integrity status | Valid |

Dashboard output:

```text
NODE_1 Record 15: VALID
```

## Tampered Record Example

If someone changes the stored data, the hash changes.

Original record:

```json
{
    "type": "kalman",
    "timestamp_ms": 1237824,
    "eco2_estimate": 1637,
    "tvoc_estimate": 281,
    "eco2_class": "warning",
    "tvoc_class": "good"
}
```

Modified record:

```json
{
    "type": "kalman",
    "timestamp_ms": 1567834,
    "eco2_estimate": 1948,
    "tvoc_estimate": 346,
    "eco2_class": "good",
    "tvoc_class": "warning"
}
```

The dashboard recalculates the hash using the modified record. The new hash will not match the original hash stored in the smart contract.

Dashboard output:

```text
NODE_1 Record 15: INVALID
Tampering or corruption detected
```
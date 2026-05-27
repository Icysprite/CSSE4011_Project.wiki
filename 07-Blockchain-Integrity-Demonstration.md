# Blockchain Integrity Demonstration

## Purpose

This project includes a blockchain-inspired integrity check to prove that collected sensor records have not been modified after they are received by the dashboard.

The blockchain component is not used to store all sensor readings directly. Instead, the raw sensor data remains off-chain in the dashboard log or database, while only a compact hash of each sensor record is stored on-chain.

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

The blockchain layer is used for **data integrity verification**.

It answers the question:

> Has this sensor record been changed after it was collected?

For each received sensor record, the dashboard calculates a cryptographic hash. That hash is stored in a smart contract running in Remix VM.

Later, if the stored sensor data is changed, the dashboard recalculates the hash. If the recalculated hash does not match the hash stored in the smart contract, the system flags the record as modified or corrupted.

## Off-Chain and On-Chain Data

| Data Type | Storage Location | Reason |
|---|---|---|
| Full sensor record | Dashboard CSV / JSON / database | Easier to store, display, and analyse |
| Record hash | Remix VM smart contract | Provides tamper-evident proof |
| Node ID | Smart contract | Identifies which node produced the record |
| Record ID | Smart contract | Identifies which record is being verified |
| Timestamp | Smart contract | Records when the proof was stored |

## Example Sensor Record

A normal sensor record may look like this:

```json
{
  "node_id": "NODE_1",
  "record_id": 15,
  "timestamp_s": 120,
  "temperature_c": 24.3,
  "humidity_percent": 58.2,
  "pressure_hpa": 1012.6,
  "air_quality": 120
}
```

The dashboard converts this record into a hash.

Example:

```text
record_hash = hash(node_id + record_id + timestamp + temperature + humidity + pressure + air_quality)
```

Only the hash is stored in the smart contract.

## Remix VM Demonstration

The blockchain demonstration uses Remix VM. Remix VM is a local simulated blockchain environment inside the Remix IDE. It allows the smart contract to be deployed and tested without using real cryptocurrency or paying real gas fees.

The demonstration process is:

1. Sensor data is received by the PC dashboard.
2. The dashboard generates a hash of the sensor record.
3. The hash is stored in the Remix smart contract.
4. The record is later verified by recalculating the hash.
5. If the recalculated hash matches the blockchain-stored hash, the record is valid.
6. If the recalculated hash does not match, the record has been modified or corrupted.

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

## Demonstration Flow

```mermaid
sequenceDiagram
    participant S as Sensor Node
    participant M as Mobile Node
    participant B as Base Node
    participant PC as PC Dashboard
    participant BC as Remix VM Smart Contract

    S->>M: Send environmental sensor record
    M->>B: Forward record over NUS
    B->>PC: Forward record over USB serial
    PC->>PC: Calculate record hash
    PC->>BC: Store node ID, record ID, and hash
    BC->>PC: Confirm hash stored

    PC->>PC: Later verify stored record
    PC->>PC: Recalculate hash from current record
    PC->>BC: Compare recalculated hash with stored hash
    BC->>PC: Return true or false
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
  "node_id": "NODE_1",
  "record_id": 15,
  "temperature_c": 24.3,
  "humidity_percent": 58.2
}
```

Modified record:

```json
{
  "node_id": "NODE_1",
  "record_id": 15,
  "temperature_c": 99.9,
  "humidity_percent": 58.2
}
```

The dashboard recalculates the hash using the modified record. The new hash will not match the original hash stored in the smart contract.

Dashboard output:

```text
NODE_1 Record 15: INVALID
Tampering or corruption detected
```

## Demo Steps

During the final demonstration, the blockchain feature can be shown using the following steps:

1. Collect environmental data from a sensor node.
2. Show the record arriving on the dashboard.
3. Generate and store the record hash in the Remix VM smart contract.
4. Verify the record and show that the result is valid.
5. Manually edit the stored CSV or JSON value.
6. Recalculate the hash.
7. Verify the modified record against the smart contract.
8. Show that verification fails.
9. Display a tamper warning on the dashboard.

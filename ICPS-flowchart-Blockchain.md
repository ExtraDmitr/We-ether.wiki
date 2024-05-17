To integrate solution into blockchain stack, a following solution _may be_ pursued:

### Blockchain for Data Validation
**Blockchain** acts as the immutable ledger where data validation rules and possibly hashes of the data are stored. When data is sent from sensors, it is first validated against the rules defined in a smart contract on the blockchain. This ensures that only data meeting the preset criteria (correct format, within expected ranges, etc.) is considered valid.

**Data Hashes on Blockchain.** Hashes of the data are stored on the blockchain to ensure integrity and traceability, without storing the actual data on-chain. This allows anyone to verify the data's authenticity by comparing the off-chain data's hash with what's stored on the blockchain.

### OrbitDB for Data Storage
**OrbitDB** uses IPFS for data storage, which offers a distributed method to store and access files. This fits well with systems needing high availability and redundancy without central points of failure.


**Role of IPFS.** IPFS provides the underlying technology that OrbitDB uses for storing data across a peer-to-peer network. It allows files to be stored in a distributed manner and retrieves them based on content-addressable hashes. When OrbitDB stores data, it's essentially adding it to IPFS, and the data can be accessed via these unique hashes.
**Alternatively,** data can be stored on other decentralized data storage services, each with own benefits and limitations. Options are Tableland and Filecoin.

### Flowchart

![SEAS - Blockchain flowchart](https://github.com/ExtraDmitr/We-ether/assets/160846943/133a4d79-c550-4fa6-b2c1-97c5d8bb4680)

Here’s how the components and their interactions would look in the ICPS setup with blockchain validation and OrbitDB storage:

1. **System Initialization:**

* Sensors and communication systems are initialized as before.

2. **Operation Loop:**

* **Data Collection:** Sensors collect data as usual.
* **Data Preparation and Initial Validation:** Data is prepared for validation; initial checks might be performed before sending to blockchain.
* **Data Validation via Blockchain:** Data or its hash is sent to the blockchain, where smart contracts validate it. Validated data gets a corresponding transaction or record on the blockchain confirming its validity.

3. **Data Storage on OrbitDB:**

* **Store Data Off-Chain:** After validation, the actual data is stored in OrbitDB.
* **Retrieve Data via IPFS: **Data in OrbitDB can be fetched using IPFS hashes, ensuring data is accessed securely and distributedly.

4. **Interaction with Blockchain and OrbitDB:**

* **Blockchain for Audit and Verification:** Blockchain stores hashes and validation results, allowing future verification of data integrity.
* **OrbitDB for Regular Use:** For regular operations and queries, data is used directly from OrbitDB.

5. **Front-End and Server-Side Processing:**

* **Data Fetching and Display:** Front-end updates based on data fetched from OrbitDB.
* **Interactions and Updates:** Users or automated systems can interact with the blockchain to verify data hashes or check validation logs.


### Dataflow diagram 
![SEAS - Frame 11 (2)](https://github.com/ExtraDmitr/We-ether/assets/160846943/8a8a5166-0166-4e36-af69-0e37f8986319)


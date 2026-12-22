# Security+ SYO-701 Hash-Integrity

## Objective
Demonstrate data integrity using SHA-256 hashing algorithm to verify file authenticity

## Lab steps
1. #### Create a demo.txt
```bash
   echo "This is demo file for hash integrity" > demo.txt
   ```
2. #### Generate hash of demo.txt
```bash
   sha256sum demo.txt > hashed_demo.txt
```
3. #### Modifying demo.txt to compromise integrity
```bash
   echo "This file has been modified" > demo.txt
```
4. #### Again generate hash of demo.txt
```bash
   sha256sum demo.txt > modified_demo.txt
```
5. #### Compare both hashes
```bash
   diff hashed_demo.txt modified_demo.txt
```
#### Expected Results
- The hashes will be different, demonstrating that even small changes to data will produce completely different hashes.
- This proves the integrity of the original data has been compromised.
## My Lab results: 

### demo.txt creation:
<img width="1278" height="798" alt="Screenshot_25" src="images/Screenshot_25.png" />


### Generating hash of demo.txt:
<img width="1920" height="927" alt="Screenshot_26" src="images/Screenshot_26.png" />


### Modifying demo.txt:
<img width="1920" height="936" alt="Screenshot_27" src="images/Screenshot_27.png" />


### Generating hash again for that modified demo.txt:
<img width="1920" height="945" alt="Screenshot_28" src="images/Screenshot_28.png" />


### Comparing both hashes:
<img width="1920" height="946" alt="Screenshot_29" src="images/Screenshot_29.png" />


## Key Points
- Hash functions are deterministic which means same input always produces same output.
- Even minor changes produce completely different hashes.
- Hashing is essential for data integrity verification.
- SHA-256 is a cryptographically secure hash function.

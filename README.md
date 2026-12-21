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
<img width="1278" height="798" alt="Screenshot_25" src="https://github.com/user-attachments/assets/3b1d4afc-ae33-4d17-af83-636b1b666a89" />


### Generating hash of demo.txt:
<img width="1920" height="927" alt="Screenshot_26" src="https://github.com/user-attachments/assets/75ea9b94-e77f-40ac-a0c4-45b54640d3df" />


### Modifying demo.txt:
<img width="1920" height="936" alt="Screenshot_27" src="https://github.com/user-attachments/assets/3bc42d62-9ade-47be-81f9-fa2d68de45cc" />


### Generating hash again for that modified demo.txt:
<img width="1920" height="945" alt="Screenshot_28" src="https://github.com/user-attachments/assets/7af9a291-9a1a-429e-816c-ff568b8acb6c" />


### Comparing both hashes:
<img width="1920" height="946" alt="Screenshot_29" src="https://github.com/user-attachments/assets/0506b8a8-c603-4fab-a23b-aeede956fdd9" />


## Key Points
- Hash functions are deterministic which means same input always produces same output.
- Even minor changes produce completely different hashes.
- Hashing is essential for data integrity verification.
- SHA-256 is a cryptographically secure hash function.

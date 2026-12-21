Manifest.JSON is a dataset containing every single document's metadata (structured information that describes, explains, locates, or otherwise makes other data easier to find, manage, and use—often summed up as "data about data") and the roles that will be granted. 

## Roles
Roles is a dictionary with the keys as the role while the values is a list of document classification that the respective role can access and retrieve from. For example, the "engineer" role can retrieve all documents in the general category, and the engineers_only category. 


## Documents
Contains metadata regarding each document such as a document ID, its title, path, and more. The important fields are classification, allowed_roles, and sha256. Each document has one classification, like hr_only or general. The allowed_roles is also quite intuitive and is determined by the document classification.

### sha256
SHA-256 (Secure Hash Algorithm 256-bit) is a cryptographic hash function from the SHA-2 family that turns any input into a fixed 256-bit (64-character hexadecimal) fingerprint. It's one-way—not encryption—so you can't "decrypt" it back into the original text. - Google

The sha256 hash becomes important in custom_rag.py:

`if hashlib.sha256(data).hexdigest() != entry["sha256"]:`
    `raise ValueError(...)`

This is important to ensure that the documents being indexed are exactly the documents that the manifest has approved.

This is how sha256 hashes are created: 

`import hashlib`

`from pathlib import Path`


`data = Path("employee_handbook.md").read_bytes()`

`hash_value = hashlib.sha256(data).hexdigest()`

`print(hash_value)`

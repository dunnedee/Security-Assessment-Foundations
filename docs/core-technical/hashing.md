# Hashing & password storage

## The concept

A **hash function** turns input of any size into a fixed size fingerprint. A good
cryptographic hash is **one way** (you can't reverse it to recover the input) and
**collision resistant** (it is infeasible to find two inputs with the same
output). Hashing is how a system can store and check passwords without ever
keeping the actual password, and how it can tell whether data has changed.

## Why it matters

Password storage is one of the most consequential design decisions a system
makes. Store credentials well and a database breach is survivable. Store them
badly and a breach hands attackers usable passwords. Knowing the difference is
core knowledge for both assessing and building systems.

## Hashing vs encryption

A common beginner mix up, worth nailing down:

- **Encryption** is two way. Data is protected but can be recovered with the key.
- **Hashing** is one way. There is no key that turns the fingerprint back into
  the original.

Passwords should be **hashed**, not encrypted. The system never needs to recover
the original password, only to check whether a submitted one matches.

## How password storage actually works

The important part is that the password itself is never stored. At sign-up the
password is combined with a unique random **salt** and hashed, and only the salt
and the resulting hash are saved. At login the same process runs on whatever was
typed, and the result is compared against the stored hash.

![At sign-up the password and salt are hashed and stored; at login the attempt is hashed with the stored salt and compared](../assets/images/password-hashing.svg)

Because the hash is one way, even someone who steals the database does not get
the passwords directly. They only get hashes, and how hard those are to turn back
into passwords depends entirely on the choices below.

## Why not all hashing is equal

Not every hash function is suitable for passwords.

- **General purpose hashes** like the SHA family are designed to be **fast**,
  which is exactly what you do not want for passwords, because speed also helps
  anyone making large numbers of guesses.
- **Older algorithms** such as MD5 are considered broken for security use and
  should not protect anything that matters.
- **Password hashing algorithms** such as **bcrypt**, **scrypt** and **Argon2**
  are deliberately **slow** and resource hungry, built for exactly this job. That
  cost is a feature: it barely affects a single legitimate login but massively
  slows down mass guessing. This tunable cost is often called the **work
  factor**.

On many systems you can recognise the scheme from a prefix on the stored value,
which distinguishes MD5 based, SHA-256 based, SHA-512 based and bcrypt hashes.
Windows environments historically used **NTLM** hashes, which have their own well
known weaknesses.

## Salting, and why it is essential

A **salt** is a unique random value added to each password before hashing.
Without salts:

- Identical passwords produce identical hashes, so patterns leak (you can see who
  shares a password).
- Precomputed lookup tables, known as **rainbow tables**, can reverse common
  hashes almost instantly.

A unique salt per password defeats precomputation and means two users with the
same password still get completely different stored hashes. Modern password
hashing algorithms handle salting for you. (A related idea, a **pepper**, is a
secret value kept separate from the database and added as an extra layer.)

## How weak password storage shows up in an assessment

Conceptually an assessor looks at how credentials and other secrets are stored
and asks:

- Are passwords stored in plaintext, or reversibly encrypted, when they should
  be hashed? That is a serious finding.
- Is a fast or obsolete algorithm used where a slow password hashing algorithm
  should be?
- Are salts used, and are they unique per password?
- Are weak or default passwords in use, which undermine even good hashing?

The tools attackers use to test the strength of recovered hashes exist and are
widely known. The assessment point is simply that **weak storage dramatically
lowers the cost of turning a breach into usable credentials**, and strong storage
raises it enormously.

## Remediation themes

- **Hash passwords with a purpose built, slow algorithm:** bcrypt, scrypt or
  Argon2.
- **Always salt**, uniquely per credential (modern algorithms do this for you).
- **Retire broken algorithms** like MD5 for any security purpose.
- **Enforce strong password policies** and support multi-factor authentication,
  so a single recovered or guessed password is not game over.
- **Never store plaintext or reversibly encrypted passwords.**

!!! note "Check your understanding"
    - Why should passwords be hashed rather than encrypted?
    - Walk through what is stored at sign-up and what happens at login. Where
      does the password itself live?
    - Why is a fast hash function a poor choice for storing passwords?
    - What problem does salting solve that a strong algorithm alone does not?
    - How does multi-factor authentication limit the damage even if a password
      hash is recovered and cracked?

<div align="center">

<img src="assets/logo.png" alt="TrueVote logo" width="170" />

# TrueVote

**A blockchain-powered voting system that makes small elections transparent, private and tamper-proof.**

![OCR A Level Computer Science NEA — 69/70](https://img.shields.io/badge/OCR%20A%20Level%20Computer%20Science%20NEA-69%2F70-2ea043?style=for-the-badge)

</div>

---

## What is TrueVote?

TrueVote is a voting platform for clubs, schools and small organisations that want a result everyone can trust, without trusting one person to count it.

Most elections of this size run on paper slips, shared spreadsheets or online forms. They work, but they all share the same weak point: somebody has to collect, store and count the votes, and everyone else has to take their word for it. Ballots can be lost, forms can be edited, counts can go wrong.

TrueVote removes that single point of trust by writing each vote to the Solana blockchain. Once a ballot is on the chain, it cannot be quietly edited or deleted, and anyone can check it. The system reads the ballots back from the chain and counts them automatically.

The important part is what the voter sees: nothing about crypto. There is no wallet to install and no token to buy. A voter signs in, chooses an option, confirms their identity with three security words, and gets a link to their vote on the blockchain.

The project was shaped by interviews with ten potential users, based around a small chess club deciding its next leader. They wanted three things: a result they could trust, a vote that stayed anonymous, and a system simple enough for someone who had never heard of a blockchain. Those three ideas drove the design as much as the code did.

## How it works

### Signing up

A new voter registers with their name, email, phone number and a strong password, then picks three words from the BIP-39 word list (the standard word list used for recovery phrases) or asks the system to generate them. A six-digit code is emailed to confirm the address. Their password and security words are hashed with Argon2 before being saved, so the database never stores the real values. The system also creates a short 8-digit voter ID from their name and words, so they can be referenced without using their email.

### Creating a vote

A signed-in user can set up a vote with a title, description, start and end times, a list of options and an optional password. TrueVote creates a brand-new Solana wallet for that vote, funds it, and writes a small setup note to the blockchain containing the vote ID, times, options, public organiser name and whether the vote is public or password-protected. That note is the anchor for everything that follows.

### Casting a vote

When a vote is open, a registered voter chooses an option and re-enters their three security words. TrueVote checks the words and makes sure they have not already voted, then generates a fresh encryption key and encrypts their voter ID. The vote is sent to the blockchain as a memo transaction: the chosen option, the vote ID, the encrypted voter ID and a timestamp. The voter's name, email and phone number never go on-chain. The voter receives a transaction signature and a link to view it on Solscan.

### Counting the result

A background service watches every vote's start and end time. When a vote ends, TrueVote sends an end marker to the blockchain, emails the people who registered, and pulls the vote records back from the chain. Only votes timestamped before the end time are counted, so anything sent after the end is ignored. The result and winner are saved automatically, including marking a tie when two options finish level.

### Keeping it accountable

Key actions are written to logs, with a separate log file for each vote as well as a main system log. Administrators can add or remove other admins and auditors and read the system log. Auditors get their own panel for searching vote logs. The web app talks to a separate backend API, and every API request carries a key.

## What's inside

- **Anonymous votes** — a ballot is linked to an encrypted voter ID, never the voter's name, email or phone number.
- **No double voting** — each voter can vote only once in any vote, and the creator of a vote cannot vote in it.
- **A public receipt** — every ballot has a transaction signature and a Solscan link.
- **Automatic start and end** — votes open and close on schedule without anyone pressing a button.
- **Automatic counting** — results are calculated from the chain, late votes are ignored and ties are handled.
- **A simple flow** — registration, choosing an option and confirming a vote are broken into clear steps.
- **Roles and records** — separate admin and auditor panels, plus system and vote logs.
- **No crypto knowledge needed** — all the wallet and blockchain work happens behind the scenes.

## The libraries behind it

| Library | What it did | Why it was chosen |
| --- | --- | --- |
| **Python 3.14** | The whole project: web app, backend, background service and scripts. | One language for every part of the system. |
| **NiceGUI** | Built the interface: pages, forms, buttons, pop-up messages and the admin and audit panels. | Quick to build in pure Python and less complex than a React-based option like Reflex for a project of this size. |
| **FastAPI** + **Uvicorn** + **Pydantic** | The backend API for accounts, votes, results and logs. Pydantic checks incoming data and Uvicorn runs the server. | Clean routing, automatic validation and simple docs for testing. |
| **Solana Python SDK** (`solana`, `solders`) and SPL Memo | Created and funded vote wallets, signed and sent transactions, and read vote records back from the chain. | Solana was chosen over Bitcoin, Ethereum and Ripple for low fees, fast transactions and good Python support. |
| **argon2-cffi** | Hashed passwords and the three security words. | Argon2 is salted, slow and memory-heavy, making brute-force attacks far harder than with a fast hash like SHA-256. |
| **cryptography** (Fernet) | Encrypted voter IDs before they went on-chain, using a freshly generated key for each ballot. | A simple, safe way to encrypt and authenticate values without designing custom cryptography. |
| **python-dotenv** | Loaded email, RPC and API credentials from a local `.env` file. | Kept secrets out of the source code. |
| **requests** | Sent requests from the NiceGUI frontend to the FastAPI backend. | Simple and reliable for the frontend-to-backend connection. |
| **base58** | Encoded Solana keypairs in the format Solana uses. | Small utility needed for the wallet database. |
| **Python standard library** | `json` for the local data files, `smtplib` and `email.message` for emails, `datetime`, `time` and `threading` for scheduling and background work, `random` for picking BIP-39 words, `re` for password rules and `os` for environment values. | Most of it was already built in and did the job. |

## Result

TrueVote was submitted for **OCR A Level Computer Science (NEA)** and scored **69/70**.

Testing covered registration, email verification, login, voter ID generation, vote creation, encryption, vote counting and wallet generation, using normal, boundary and invalid inputs. Usability testing came back at 97% success, with an average response time of around 1.2 seconds. The system is comfortable with a club-sized election of up to around 50 users.

## The honest bits

TrueVote is a working prototype, not a finished public election service. It runs locally, stores its data in JSON files and uses Solana's devnet (the free test network) rather than mainnet.

A few things did not go to plan or would need work before real-world use:

- The planned hardware true-random generator for encryption keys hit too many hardware problems, so keys are generated with Fernet's secure built-in generator instead.
- There is no account recovery, phone verification, backup and rollback system, or API rate limiting yet.
- A production version would need a proper database, real hosting and a larger infrastructure to handle more than around 50 users.

None of that changes what the project set out to prove: a small election can be easy to take part in, private for the voter and open for anyone to check.

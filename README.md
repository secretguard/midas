<div align="center">

# Midas

**Break an online store's API, then attack the fixed version and see what changed.**

A free, hands-on API security lab for beginners. Two copies of the same store run side by side:<br>one vulnerable on purpose, one with those holes closed.

Listed in the [OWASP Vulnerable Web Applications Directory](https://vwad.owasp.org/app/midas/).

<sub>Formerly called ShopEasy.</sub>

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![OWASP API Top 10](https://img.shields.io/badge/OWASP-API%20Top%2010%202023-black?logo=owasp)](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
[![Python 3.11](https://img.shields.io/badge/python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Docker Compose](https://img.shields.io/badge/docker-compose-2496ED?logo=docker&logoColor=white)](#quick-start)

[Quick start](#quick-start) · [The attacks](#the-attacks) · [Vulnerable vs fixed](#vulnerable-vs-fixed) · [Walkthroughs](https://sarathg.me/midas.html?utm_source=github&utm_medium=referral&utm_campaign=midas-readme&utm_content=top)

</div>

| Vulnerable store, port 5000 | Fixed store, port 5001 |
|:---:|:---:|
| ![Vulnerable store home page with orange branding](docs/images/vulnerable.png) | ![Fixed store home page with green branding and a secure version banner](docs/images/secure.png) |

> [!WARNING]
> The vulnerable store is insecure by design and runs Flask in debug mode. Run it only on a machine and network you trust, never on a public server. Docker publishes ports 5000 and 5001 on all network interfaces, so other devices on your network may be able to reach them.

## Why this lab

- **Compare, don't just exploit.** Run the same request against both stores and see how the response changes.
- **Read the fix.** Each app is one short Python file, so you can put the vulnerable and fixed code next to each other.
- **Small enough to finish.** Four attacks, sample accounts and data included, no sign-up and no cloud.

## Quick start

You need [Docker](https://docs.docker.com/get-started/get-docker/) with Docker Compose.

```bash
git clone https://github.com/secretguard/midas.git
cd midas/midas
docker compose up --build -d
```

| Store | Address |
|---|---|
| Vulnerable | http://localhost:5000 |
| Fixed | http://localhost:5001 |

Sign in to either store with one of these accounts:

| Username | Password | User ID |
|---|---|:---:|
| `alice` | `alice123` | 1 (start here) |
| `bob` | `bob456` | 2 |
| `charlie` | `charlie789` | 3 |

There is also an `admin` account. Its password isn't listed, because no attack needs you to be given it.

To stop the lab and reset its data, run `docker compose down`.

<details>
<summary><b>Run only one store, or run without Docker</b></summary>

<br>

To run one store with Docker, start it from its own folder:

```bash
cd midas-vulnerable   # or midas-secure
docker compose up --build -d
```

To run one without Docker, use a virtual environment:

```bash
cd midas-vulnerable   # or midas-secure
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

</details>

## The attacks

Try each goal with only the hint first. When you're stuck, or want to check your answer, the walkthrough explains every step with the expected output.

| # | Goal | Hint | OWASP API 2023 | Walkthrough |
|:---:|---|---|---|---|
| 1 | Find endpoints the store never mentions | Developers often forget to remove debug and admin routes. The wordlist in this repository is a good start. | [API8](https://owasp.org/API-Security/editions/2023/en/0xa8-security-misconfiguration/), [API5](https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/) | [Solution 1](https://sarathg.me/midas.html?utm_source=github&utm_medium=referral&utm_campaign=midas-readme&utm_content=fuzzing#p-fuzzing) |
| 2 | Read Bob's order while signed in as Alice | Every order has a number, and the API serves one at a time from `/api/orders/<number>`. | [API1](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) | [Solution 2](https://sarathg.me/midas.html?utm_source=github&utm_medium=referral&utm_campaign=midas-readme&utm_content=orders#p-bola-orders) |
| 3 | Read the admin's private messages | Open the inbox and look at the request your browser sends. Which part should you not be able to choose? | [API1](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) | [Solution 3](https://sarathg.me/midas.html?utm_source=github&utm_medium=referral&utm_campaign=midas-readme&utm_content=messages#p-bola-msgs) |
| 4 | Turn Alice into an admin and capture the flag | Decode your token. What does it say about you, and how strong is the secret that signs it? | [API2](https://owasp.org/API-Security/editions/2023/en/0xa2-broken-authentication/) | [Solution 4](https://sarathg.me/midas.html?utm_source=github&utm_medium=referral&utm_campaign=midas-readme&utm_content=jwt#p-jwt) |

You need `curl` and Python 3, plus [ffuf](https://github.com/ffuf/ffuf) for the first attack. On Windows, run the commands in WSL or Git Bash.

Attacks 2 to 4 start from Alice's login token:

```bash
TOKEN=$(curl -s http://localhost:5000/api/login \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"alice123"}' \
  | python3 -c "import sys, json; print(json.load(sys.stdin)['token'])")
```

**Then repeat all four on port 5001.** Sign in there for a new token, because each store signs its own. [See how the fixed store responds](https://sarathg.me/midas.html?utm_source=github&utm_medium=referral&utm_campaign=midas-readme&utm_content=fixed-store#labs-secure).

## Vulnerable vs fixed

| Attack | Vulnerable (5000) | Fixed (5001) | What changed |
|---|---|---|---|
| Hidden debug endpoint | Leaks secrets | `404` | Endpoint removed |
| Admin user list, no login | Returns every account | `401` | Login and admin role required, passwords never returned |
| Another customer's order | Returns the order | `403` | Order must belong to the signed-in user |
| Another user's messages | Returns their inbox | Returns only your own | User ID comes from the token only |
| Forged admin token | Accepted | `401` | Random secret created at startup, and the role is read from the database |
| Many login attempts | Never blocked | `429` after 10 a minute | Login rate limit |

To see the fixes in code, compare the two files from the `midas` folder:

```bash
diff -y -W 200 midas-vulnerable/app.py midas-secure/app.py | less
```

> [!NOTE]
> "Fixed" means the attacks above no longer work. It is teaching code, not a template for a real store. For example, passwords use a fast hash with a shared salt, where a real app should use Argon2 or bcrypt. Working out why that matters is a good extra exercise.

## What's inside

```text
.
├── api-wordlist.txt            Wordlist for attack 1
└── midas/
    ├── docker-compose.yml      Starts both stores
    ├── midas-vulnerable/    Flask app on port 5000
    └── midas-secure/        Flask app on port 5001
```

Both stores use Flask, PyJWT and SQLite.

## Troubleshooting

| Problem | Fix |
|---|---|
| Port 5000 is already in use on a Mac | AirPlay Receiver uses it. Turn it off in System Settings, or change `"5000:5000"` to `"5050:5000"` in `docker-compose.yml` and use port 5050. |
| `Cannot connect to the Docker daemon` | Start Docker Desktop, or run `sudo systemctl start docker` on Linux. |
| `Too many login attempts` on port 5001 | That is the rate limit working. Wait a minute. |
| `Invalid or expired token` | Tokens last 24 hours and work only on the store that issued them. The fixed store also creates a new secret each time it starts, which ends old sessions. Sign in again. |

## Contributing

Found a bug, or a step that confused you? [Open an issue](https://github.com/secretguard/midas/issues). Fixes and new attack ideas are welcome as pull requests. If you add a weakness to the vulnerable store, please add its fix to the other one.

## Responsible use

Use these techniques only on this lab, or on systems you have written permission to test.

## Author and licence

Built by [Sarath G](https://sarathg.me/?utm_source=github&utm_medium=referral&utm_campaign=midas-readme&utm_content=author) for anyone who wants to start learning API security. If you want feedback on your findings, see [an example of a reviewed finding](https://sarathg.me/sample-review/?utm_source=github&utm_medium=referral&utm_campaign=midas-readme&utm_content=author), or [learn with Sarath one to one](https://folio.sarathg.me/?utm_source=github&utm_medium=referral&utm_campaign=midas-readme&utm_content=author).

Released under the [MIT License](LICENSE). Icon credits are in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

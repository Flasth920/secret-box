# The Secret Box - Flasth920

This is my Linux Final Project. It is a Docker container with two encrypted messages that other students can try to unlock.

## The Two Levels

Level 1: A message encrypted using a Caesar shift.

Level 2: A message encrypted using AES-256-CBC with PBKDF2. The password is one word from wordlist.txt.

## Build and Run

Build the image directly from GitHub:

```bash
docker build -t test-mine https://github.com/Flasth920/secret-box.git#main
```

Run the container:

```bash
docker run --rm test-mine
```

## Prove You Broke a Lock

If you find a FLAG, calculate its SHA-256 hash without adding a newline:

```bash
echo -n 'FLAG{your-found-flag}' | sha256sum
```

Open an Issue in this GitHub repository with the title "Level 1 broken by your-username" or "Level 2 broken by your-username".

Include only the SHA-256 hash in the Issue body. Do not share the FLAG, shift, or password.


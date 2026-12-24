# Encrypted messaging

A desktop messaging app that stores messages encrypted and decrypts them for the recipient. I built it as a learning exercise on encryption, with Java, Swing, Hibernate and MySQL.

## How it works

1. Each user gets a 128-bit AES key when they register.
2. When a message is sent, it is encrypted with the recipient's key before it is saved.
3. When the recipient opens their inbox, it is decrypted with that same key.

AES is symmetric: the same key encrypts and decrypts. There are no public or private keys in this project. For those, see [the signed messaging app](https://github.com/Syroko8/message_app_hibernate_and_message_integrity), which signs messages with RSA.

## Run it

You need Java 17, Maven and a MySQL server.

1. Create an empty database:

   ```sql
   CREATE DATABASE message_app_1;
   ```

2. Set your MySQL user and password in `messagingApp_1/src/main/resources/META-INF/persistence.xml`. Hibernate creates the tables.

3. Start the app:

   ```bash
   cd messagingApp_1
   mvn compile exec:java -Dexec.mainClass=com.example.Main
   ```

   Or run the `Main` class from your IDE.

## Known limitations

This is a learning project, not a secure messenger:

- The keys are stored in the same database as the messages, so anyone who can read all of it can decrypt them.
- It uses Java's default AES mode (ECB), where identical messages encrypted with the same key give identical ciphertext. AES-GCM would fix that and also detect changes.
- Passwords are hashed with unsalted MD5.

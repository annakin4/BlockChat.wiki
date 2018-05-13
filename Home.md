# Welcome to the BlockChat wiki!

BlockChat is a chat application utilizing the blockchain to de-centralize itself. It will be encrypted, with nodes containing a login with plugin support and address books. Why would we want a blockchain texting service? Using blockchain and making it open source creates a de-centralized services. This means there's no central point to fail, and no one is in charge. It is uncensored, and we can make it operate on the Tor network for anonymity, plus encryption which makes it hopefully secure. No government or company can change or control it, lawless texting.

### In development, fallow the tutorial on [SteemIt](https://steemit.com/@gravit0)

## How BlockChat works
BlockChat is a concept of messaging anyone utilizing the blockchain using nodes that users can login to with a username and password and send messages. A user can create a private key by themselves or on a node, and the public key generated is the address used for an account.

So, how on earth do we keep our messages private and how do we prevent people from submitting messages as another person? You see, we will be using RSA keys which allow you to have a public and private key. You can generate a public key from a private key but not vice versa. Anyone with a public key can encrypt a message, but to decrypt a message the public key is required. We can also hash our message, then apply the private key to create a checksum. Anyone can take the message, and create the hash and check it against the public key and checksum to verify. As long as the private key is kept secret, no one could decrypt your messages or pretend to be you. 
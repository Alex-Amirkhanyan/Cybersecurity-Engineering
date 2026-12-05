
First I download the needed content:

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203192747.png>)

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203192805.png>)

Now I check the tools I am going to use:

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203193157.png>)

### Part A — Fingerprints: integrity, collisions, salt

#### Task A1 - Determinism, then the avalanche.

*Hash `invoice.txt`. Hash it a second time without changing it. Now change one character inside the file — a single digit in the amount — and hash it again.*

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203194044.png>)

They are identical, as there is no salt to make the difference and nothing has been changed in the file. Now, I change the last number in the file and hash it again:

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203194141.png>)

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203194149.png>)

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203194201.png>)

Now I got a totally different output as the result has changed.
#### Task A2 - Catch the tampered download.

*Setup gave you two files, `tool_good.bin` and `tool_evil.bin`, and a published hash, `release.sha256`, that lists only the good file's fingerprint (this is exactly what a project puts on its download page). Read the published hash, then fingerprint both files and compare each one to it by eye. One matches, one does not.*

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203194354.png>)

As we see, the `release.sha256` not only printed the hash, but also the name of the file, and it is clearly visible that the hash value of `tool_evil.bin` does not match with the one provided, and also with the hash of the file itself (the latter 2 are the same).
#### Task A3 - Hold a collision in your hands.

*A collision is two different inputs with the same fingerprint — the thing a good hash must never allow. Setup gave you `collision_A.bin` and `collision_B.bin`. First prove they really are different files. Then fingerprint both with MD5, and then both with SHA-256.*

First I need to prove, that they differ:

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203194750.png>)

Now, I must fingerprint both with MD5 and SHA-256:

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203194903.png>)

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203194919.png>)

As we see, when calculating the has with SHA-256, we got different outputs, but in the case of MD5, we got the same output. 

#### Task A4 - Why stored passwords are salted.

*Take one password. Produce its \$6\$ form twice letting the tool pick the salt. Then produce it twice more with a salt you fix to the same value both times. Line the four results up.*

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203195113.png>)

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203195206.png>)

As we can see, when we let the program choose the salt itself, it generates a new random salt for each value, so the outputs differ even for the same password, but when we provide the same salt twice, we get the same output. This is done intentionally, mainly for two reasons. First, when two people have the same password, it is better for them to have different hashes in the database, so that if the database is stolen, attackers cannot identify which people share the same password. Second, it makes password checking possible during login. When a user tries to log in, the passwords themselves are not compared (and that is basically impossible, as the password is stored only as a hash), but rather their hashes are.
### Part B — Locking a file: symmetric & asymmetric.

#### Task B1 - Symmetric: one password both ways.

*Encrypt `secret.txt` with AES and a password you choose. Look at the encrypted file's bytes. Decrypt it back to a new file and confirm it matches the original. Then try to decrypt it once with the wrong password on purpose and read what happens.*

So, this is the file raw bytes, before the encryption:

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203200017.png>)

Now, I encrypt it:

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203200320.png>)

And these are the raw bytes after the encryption, and they are pretty much not readable. Now I decrypt it to see if it matches with the original, and I will decrypt it one more time, but write the wrong password, in order to see the output:

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203200605.png>)

First, the `cmp` command did not give any output, which means the files are identical. Secondly, the soft note, is that, the output did not tell that the password is wrong, rather it said `bad decrypt`, which is a layer of security itself. 

#### Task B2 - Asymmetric: two keys, opposite jobs.

*Make an RSA key pair. Pull out the public key. Now encrypt `secret.txt` with the public key, and decrypt it with the private key.*

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203201348.png>)

#### Task B3 - Find the wall — and the reason for hybrid.

*Make `big.bin` (500 random bytes). Try to encrypt it with the public key, the same way you just encrypted `secret.txt`.*

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203201804.png>)

As we see, it threw an error, and the error itself, states everything clearly: the encryption has a data limit. 
#### Part C — Be your own certificate authority.

#### Task C1 - Become the CA.

*Make a private key for your authority, then a self-signed root certificate on top of it — give it a clear name like `ACA Training Root CA`. Read back the finished certificate's subject and issuer.*

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203204508.png>)

The subject and the issuer are identical on the root certificate: both read `CN = ACA Training Root CA, O = ACA`. "Self-signed" means the certificate names itself as its own signer: the CA vouches for itself, signed with its own private key. The only thing that makes a root trusted is that it is already in the trust store of the device or browser. These are included with the browsers/OS. Anyone can create a root in a second, but nobody's device trusts it unless someone puts it in their store.
#### Task C2 - Issue a certificate to a website.

*Your pretend site is `shop.aca.local`. Make its own private key, make the request to be signed, write the one-line SAN file (the names the certificate is for), and have your CA sign the request into a certificate valid for a year. Read back the certificate's subject and issuer.*

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203204630.png>)

Subject: `CN = shop.aca.local`. Issuer: `CN = ACA Training Root CA, O = ACA`. They differ because the certificate is now about the website (subject) but signed by the CA (issuer), two different parties, whereas on the root the CA was both. The private key is the one secret that proves the server's identity. If the CA (adversary) ever saw it, the CA could impersonate the site. The CA only needs the public key, which is the part meant to be shared, to bind it to the name and sign.
#### Task C3 - Verify — then make it refuse.

*First, verify your website certificate against your CA. You should get `OK`. Now make verification fail two different ways and copy each error exactly: verify the certificate with no CA file supplied, build the `rogue.crt` impostor (same name, self-signed, no CA) and verify that against your real CA.*

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203204733.png>)

The good case prints: `server.crt: OK`. The two failures, printed the failures causes. First means OpenSSL can't find the certificate that issued this one. Without `-CAfile`, it only checks the default system trust store, which doesn't contain your CA, so the chain can't be completed. Second means the certificate signed itself and its issuer isn't a trusted root, because it isn't your CA. 
#### Task C4 - Sign something — and tamper with it.

*A certificate is a signature over a name. Do the same move in miniature on a plain file: sign `secret.txt` with the server's private key, then pull the server's public key out of its certificate and verify the signature with it. (Use that key, not the `pub.pem` from Part B — a signature checks only against its own matching key.) Then change one character in the file and verify again with the same signature.*

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203204902.png>)

First verify prints `Verified OK`. After changing one character it prints `Verification failure`. A signature proves two things: Authenticity and Integrity. Integrity broke when i changed the character. The has of the file no longer matched the signed hash, so verification failed, even though my key was still the same.
### Part D — Read a real chain, break the browser's checks

#### Task D1 - Read the chain of trust.

*List every certificate in `real_chain.pem`. Read the `subject`/`issuer` lines from the leaf (the website) up to the top.*

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203210138.png>)

As we see there are 4 certificates (+1 the Root's certificate for itself). The leaf, in this case is `*.wikipedia.org`. The last certificate, signed itself, as it is the root CA. 

#### Task D2 - Read the leaf's fields.

*Now read just the leaf certificate's fields — the ones Lesson 2 named: subject, issuer, and the validity dates. Then read its SAN separately.*

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203210626.png>)

The certificate is for `*.wikipedia.org`, and the issuer is `US`. The expiry date is `Jan 2, 18:34:50 2027, GMT`. There are a lot of names in the SAN, which we can see in the 2nd command's output. The browser checks the address bar against the SAN. 

#### Task D3 - Break the browser's checks, by hand.

*Lesson 2 listed what a browser checks: the chain leads to a trusted root, every signature is right, the certificate is not expired, and the name matches. Reproduce three of those failures with your Part C certificates — and copy each error exactly: `Not trusted`/`self-signed`: verify `rogue.crt` against your CA. Expired: verify `server.crt` against your CA, but "as if" the clock were two years ahead. Name mismatch: verify server.crt against your CA, but ask it to check a name the certificate is not for (for example `bank.example.com`).*

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203211556.png>)

As we see, we got three intended errors as outputs, but each error, explains the reason in details. 
#### Task D4 - The missing link — a real misconfiguration.

*In Part C your CA signed the website directly. Real sites sit one step lower (Lesson 2): a root signs an intermediate, and the intermediate signs the site — so the server must hand your browser both the leaf and the intermediate. Build that two-step chain from your Part C root, then see what happens when the intermediate is left out.*

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203212541.png>)

![PowerShell Get-LocalUser output](<Week8/Pasted image 20261203212916.png>)

In the `root-only verify` method, the intermediate CA is unable to be found, as the chain is broken, and there is no way to go up in the chain to the route, as you can access to the root only by the intermediate. In real-world scenario, if something like this happens, it is the fault of the person, who misconfigured the server. The same thing, that is the error repeating, which matches the one of C3, is the 'unable to get local issuer certificate'. As just mentioned, it is the chain broken scenario: The intermediate is missing, and the check cannot go up the chain (through intermediate to the root).
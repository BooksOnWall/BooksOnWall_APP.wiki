# Java keytool import - Import a certificate into a public keystore
Assuming that you've been given a certificate file named "certfile.cer" which contains an alias named "foo", you can import it into a public keystore named "publicKey.store" with the following keytool import command:

`$ keytool -import -alias foo -file certfile.cer -keystore publicKey.store`

This import command can be read as:

Read from the certfile file named certfile.cer.

Look in that file for an alias named "foo".
If you find the alias "foo", import the information into the keystore named "publicKey.store".
Note: The file publicKey.store may already exist, in which case the public key for "foo" will be added to that keystore file; otherwise, publicKey.store will be created.
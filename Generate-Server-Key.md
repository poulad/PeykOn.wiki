## NSec on .NET Core

```c#
// using System.IO;
// using System.Text;
// using NSec.Cryptography;

var algorithm = SignatureAlgorithm.Ed25519;
using (var key = Key.Create(algorithm, new KeyCreationParameters {ExportPolicy = KeyExportPolicies.AllowPlaintextExport})) {
  File.WriteAllText(
    "/tmp/PeykOn-keys/peykon.key.txt",
    Convert.ToBase64String(key.Export(KeyBlobFormat.RawPrivateKey))
  );

  File.WriteAllText(
    "/PeykOn-keys/peykon.pub.txt",
    Convert.ToBase64String(key.Export(KeyBlobFormat.RawPublicKey))
  );
}
```

## GPG CLI

Using GPG v2.1+

```sh
gpg --expert --full-gen-key
# kind of key:       (10) ECC (sign only)
# elliptic curve:    (1) Curve 25519
```

https://www.gnupg.org/faq/whats-new-in-2.1.html#ecc

Example Key:

```text
pub   ed25519 2019-01-05 [SC]
      E9B25A373CC57750F3A9F5C42D643409E02CD1C8
uid                      Poulad (PeykOn) <poulad@example.org>
```

Key passphrase is: `passphrase`

```sh
gpg --export-secret-keys --armor E9B25A373CC57750F3A9F5C42D643409E02CD1C8 > peykon.key.pem
```

```text
-----BEGIN PGP PRIVATE KEY BLOCK-----

lIYEXDAYJxYJKwYBBAHaRw8BAQdAX7kpt9svW8ep1W1ieRPw+YzFdghPpnix2epu
Jl1YHsn+BwMCc+9SdqRRo7P/uWaVmHvVviXe2d3BJCgvfZf66hd5Nw1XcVq9SOr/
hTJlvQuXKqM/zjvm1UzLT7Yx7sj4YEB2y6TdWECGDAfWpYEvyEHa7bQkUG91bGFk
IChQZXlrT24pIDxwb3VsYWRAZXhhbXBsZS5vcmc+iJAEExYIADgWIQTpslo3PMV3
UPOp9cQtZDQJ4CzRyAUCXDAYJwIbAwULCQgHAgYVCgkICwIEFgIDAQIeAQIXgAAK
CRAtZDQJ4CzRyDQ6AQCi9Uh6tcQ0nlhOn/EsGhbVgOwjk/Ewg4S20o797OF2lAEA
tuLP5xaSnyOi4cEhUFVn/vKe22I6yILnsQkV2JS9bwk=
=/7uc
-----END PGP PRIVATE KEY BLOCK-----
```

```sh
gpg --export --armor E9B25A373CC57750F3A9F5C42D643409E02CD1C8 > peykon.pub.pem
```

```text
-----BEGIN PGP PUBLIC KEY BLOCK-----

mDMEXDAYJxYJKwYBBAHaRw8BAQdAX7kpt9svW8ep1W1ieRPw+YzFdghPpnix2epu
Jl1YHsm0JFBvdWxhZCAoUGV5a09uKSA8cG91bGFkQGV4YW1wbGUub3JnPoiQBBMW
CAA4FiEE6bJaNzzFd1DzqfXELWQ0CeAs0cgFAlwwGCcCGwMFCwkIBwIGFQoJCAsC
BBYCAwECHgECF4AACgkQLWQ0CeAs0cg0OgEAovVIerXENJ5YTp/xLBoW1YDsI5Px
MIOEttKO/ezhdpQBALbiz+cWkp8jouHBIVBVZ/7ynttiOsiC57EJFdiUvW8J
=dk+w
-----END PGP PUBLIC KEY BLOCK-----
```
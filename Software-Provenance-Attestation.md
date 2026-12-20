GitHub provides [Artifact Attestation](https://docs.github.com/en/actions/concepts/security/artifact-attestations) to verify where and how your software was built.

## Case Study

### mise

The official guide recommends [installation script](https://mise.jdx.dev/installing-mise.html#mise-run) (`install.sh`) which mainly hosted on https://mise.run.

```sh
curl -fsSL https://mise.run | sh
```

There's also an encrypted installation script hosted on https://mise.jdx.dev/install.sh.sig which can be [decrypted](https://mise.jdx.dev/installing-mise.html#verify-the-install-script) using mise's public key.

```sh
gpg --keyserver hkps://keys.openpgp.org --recv-keys 24853EC9F655CE80B48E6C3A8B81C9D17413A06D
curl -fsSL -o install.sh.sig https://mise.jdx.dev/install.sh.sig
gpg --output install.sh --decrypt install.sh.sig
```

All of those files are also hosted on their GitHub [releases](https://github.com/jdx/mise/releases), which also provide the GitHub's artifact attestation (example: https://github.com/jdx/mise/attestations/62090245).

NOTE: mise downlaod the asset from mise.jdx.dev by default. It should be fine since the checksum is based on the one hosted on github, but for now will prefer using the `MISE_INSTALL_FROM_GITHUB` option.

```sh
cat install.sh | MISE_INSTALL_FROM_GITHUB=1 sh
```
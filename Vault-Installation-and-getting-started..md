# Spring boot application changes for vault:

**Download and install** Hashicorp vault : https://www.vaultproject.io/downloads

Start Vault in **dev** profile:
```
vault server -dev   
```

## Output for this will get the ip and token:
```
==> Vault server configuration:

             Api Address: http://127.0.0.1:8200
                     Cgo: disabled
         Cluster Address: https://127.0.0.1:8201
              Go Version: go1.17.9
              Listener 1: tcp (addr: "127.0.0.1:8200", cluster address: "127.0.0.1:8201", max_request_duration: "1m30s", max_request_size: "33554432", tls: "disabled")
               Log Level: info
                   Mlock: supported: false, enabled: false
           Recovery Mode: false
                 Storage: inmem
                 Version: Vault v1.10.3
             Version Sha: af866591ee60485f05d6e32dd63dde93df686dfb

==> Vault server started! Log data will stream in below:

2022-05-28T15:12:01.267+0530 [INFO]  proxy environment: http_proxy="" https_proxy="" no_proxy=""
2022-05-28T15:12:01.267+0530 [WARN]  no `api_addr` value specified in config or in VAULT_API_ADDR; falling back to detection if possible, but this value should be manually set
2022-05-28T15:12:01.270+0530 [INFO]  core: Initializing versionTimestamps for core
2022-05-28T15:12:01.270+0530 [INFO]  core: security barrier not initialized
2022-05-28T15:12:01.270+0530 [INFO]  core: security barrier initialized: stored=1 shares=1 threshold=1
2022-05-28T15:12:01.272+0530 [INFO]  core: post-unseal setup starting
2022-05-28T15:12:01.273+0530 [INFO]  core: loaded wrapping token key
2022-05-28T15:12:01.273+0530 [INFO]  core: Recorded vault version: vault version=1.10.3 upgrade time="2022-05-28 09:42:01.273737 +0000 UTC"
2022-05-28T15:12:01.274+0530 [INFO]  core: successfully setup plugin catalog: plugin-directory=""
2022-05-28T15:12:01.274+0530 [INFO]  core: no mounts; adding default mount table
2022-05-28T15:12:01.274+0530 [INFO]  core: successfully mounted backend: type=cubbyhole path=cubbyhole/
2022-05-28T15:12:01.276+0530 [INFO]  core: successfully mounted backend: type=system path=sys/
2022-05-28T15:12:01.278+0530 [INFO]  core: successfully mounted backend: type=identity path=identity/
2022-05-28T15:12:01.279+0530 [INFO]  core: successfully enabled credential backend: type=token path=token/ namespace="ID: root. Path: "
2022-05-28T15:12:01.279+0530 [INFO]  rollback: starting rollback manager
2022-05-28T15:12:01.281+0530 [INFO]  core: restoring leases
2022-05-28T15:12:01.283+0530 [INFO]  expiration: lease restore complete
2022-05-28T15:12:01.283+0530 [INFO]  identity: entities restored
2022-05-28T15:12:01.283+0530 [INFO]  identity: groups restored
2022-05-28T15:12:01.417+0530 [INFO]  core: post-unseal setup complete
2022-05-28T15:12:01.417+0530 [INFO]  core: root token generated
2022-05-28T15:12:01.418+0530 [INFO]  core: pre-seal teardown starting
2022-05-28T15:12:01.418+0530 [INFO]  rollback: stopping rollback manager
2022-05-28T15:12:01.418+0530 [INFO]  core: pre-seal teardown complete
2022-05-28T15:12:01.418+0530 [INFO]  core.cluster-listener.tcp: starting listener: listener_address=127.0.0.1:8201
2022-05-28T15:12:01.418+0530 [INFO]  core.cluster-listener: serving cluster requests: cluster_listen_address=127.0.0.1:8201
2022-05-28T15:12:01.418+0530 [INFO]  core: post-unseal setup starting
2022-05-28T15:12:01.418+0530 [INFO]  core: loaded wrapping token key
2022-05-28T15:12:01.418+0530 [INFO]  core: successfully setup plugin catalog: plugin-directory=""
2022-05-28T15:12:01.418+0530 [INFO]  core: successfully mounted backend: type=system path=sys/
2022-05-28T15:12:01.419+0530 [INFO]  core: successfully mounted backend: type=identity path=identity/
2022-05-28T15:12:01.419+0530 [INFO]  core: successfully mounted backend: type=cubbyhole path=cubbyhole/
2022-05-28T15:12:01.419+0530 [INFO]  core: successfully enabled credential backend: type=token path=token/ namespace="ID: root. Path: "
2022-05-28T15:12:01.419+0530 [INFO]  rollback: starting rollback manager
2022-05-28T15:12:01.419+0530 [INFO]  core: restoring leases
2022-05-28T15:12:01.419+0530 [INFO]  identity: entities restored
2022-05-28T15:12:01.419+0530 [INFO]  identity: groups restored
2022-05-28T15:12:01.419+0530 [INFO]  core: post-unseal setup complete
2022-05-28T15:12:01.419+0530 [INFO]  core: vault is unsealed
2022-05-28T15:12:01.419+0530 [INFO]  expiration: lease restore complete
2022-05-28T15:12:01.422+0530 [INFO]  core: successful mount: namespace="" path=secret/ type=kv
2022-05-28T15:12:01.432+0530 [INFO]  secrets.kv.kv_8a153f99: collecting keys to upgrade
2022-05-28T15:12:01.432+0530 [INFO]  secrets.kv.kv_8a153f99: done collecting keys: num_keys=1
2022-05-28T15:12:01.432+0530 [INFO]  secrets.kv.kv_8a153f99: upgrading keys finished
WARNING! dev mode is enabled! In this mode, Vault runs entirely in-memory
and starts unsealed with a single unseal key. The root token is already
authenticated to the CLI, so you can immediately begin using Vault.

You may need to set the following environment variable:

    $ export VAULT_ADDR='http://127.0.0.1:8200'

The unseal key and root token are displayed below in case you want to
seal/unseal the Vault or re-authenticate.

Unseal Key: oFedd7S+efjIHk52Ch0KpCsRdWhvdYike5ZwzqMivDY=
Root Token: hvs.MzlPqmEJCSsLNeBJukJP1AyO

Development mode should NOT be used in production installations!
```

Copy the token and update `**bootstrap.properties**` file token value.

we can create few secret below to access.

Enable ** create new search engine ** `backend` `http://localhost:8200/ui/vault/settings/mount-secret-backend` and update new engine "test" to `bootstrap.properties` file backend value.

<img width="1429" alt="image" src="https://user-images.githubusercontent.com/29483679/170823870-a5a876ba-7fb9-40f6-9159-01aff22b629c.png">

create new secret that can be default or based on env if default can give `spring.application.name` if with env we can provide `spring.application.name\**{profile}**` `http://localhost:8200/ui/vault/secrets/**{new engine name}**/create`

<img width="1432" alt="image" src="https://user-images.githubusercontent.com/29483679/170823885-2ef0d59c-4338-4acd-82c5-073ee3b51674.png">

create **new version secret **for env specific or default.

<img width="1431" alt="image" src="https://user-images.githubusercontent.com/29483679/170823904-369a0ed5-93ed-4899-baf1-ed201fddf5e5.png">

now we will move to spring application [Next](https://github.com/Akavakon72/vault-configuration/wiki/Spring-Starter-application)

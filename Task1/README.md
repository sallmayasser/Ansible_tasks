# Task 1 : Migrate large Tables

## Encrypt sensitive data with Ansible Vault

- Step 1: Create vault file for source DB

```bash
ansible-vault create group_vars/db_source.yml
```

This opens your editor. Paste the db_source.yml content.
Save → the file is now encrypted.

---

- Step 2: Encrypt vault file for destination DB

```bash
ansible-vault create group_vars/db_dest.yml
```

![alt text](images/vaults.png)

---

## Configure ssh betwen host

generate ssh key

```bash
ssh-keygen -d ed25519 ~/.ssh/<key_name> -N ""
```

then copy private key to dest

```bash
ssh-copy-id -i ~/.ssh/<key_name> <user>@<Dest_ip>
```

verify the connection

```bash
ssh -i ~/.ssh/<key_name> <user>@<Dest_ip>
```

![alt text](images/ssh_conf.png)

---

## Running playbook

Using vault in playbook

```bash
ansible-playbook migrate_large_tables.yml --ask-vault-pass
```

![alt text](images/task1.png)

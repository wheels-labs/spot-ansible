# spot-ansible

[Ansible](https://docs.ansible.com) with two machines to work on, for
[wheels](https://github.com/wheels-labs/wheels).

| VM | What it is | CPUs | Memory |
|---|---|---|---|
| `control` | Ubuntu 26.04 with Ansible, from [`vm-ansible`](https://github.com/wheels-labs/vm-ansible) | 2 | 2 GiB |
| `node1`, `node2` | plain Ubuntu 26.04 | 1 each | 1 GiB each |

```bash
wheels spot start ansible --name demo
wheels spot shell demo                 # into control
```

In `control`:

```bash
cd ~/playbooks
ansible-playbook ping.yml              # logs in to both nodes
ansible-playbook web.yml               # installs a web server on them, and checks its page
ansible-playbook web.yml               # again: nothing is changed
curl http://node1/
ssh node1                              # into a node yourself
```

There are no keys or addresses to set up: the VMs of a session find each other by name, and `control`
has the session's SSH key. The nodes don't have it, because [`spot.yaml`](spot.yaml) says
`ssh_key: false`, so they can't log in to other machines.

Your own playbooks can be anywhere in `control`; it has `git`, and reaches public repositories. What's
in the session is deleted with it, so push what you want to keep.

```bash
wheels spot pause demo                 # frees the memory; wheels spot start --name demo brings it back
wheels spot destroy demo
```

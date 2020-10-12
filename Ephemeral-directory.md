Ephemeral directory is a folder where molecule keeps files related to a specific scenario. This aims to contain state information, temporary files and from some points of view it can also be seen an Ansible virtual environment.

This directory is not a pure temporary directory because it is not wiped between different command executions but `molecule reset` command does wipe all of them. 

The default location of ephemeral dirs is in `~/.cache/molecule`.

As molecule may need to install roles or collections to Ansible in order to perform the testing, the tool also attempts to avoid tampering with user-level Ansible configuration from `~/.ansible` location.

In order to achieve this isolation it overrides a set Ansible environment variables and injects the ephemeral directory to the top of them, making Ansible looks first in our own location.

`ANSIBLE_COLLECTIONS_PATHS` (or `ANSIBLE_COLLECTIONS_PATH` for >=2.10) are set to point to `${ephemer_dir}/collections` instead of implicit `~/.ansible/collections`.

* ROLES TBH!
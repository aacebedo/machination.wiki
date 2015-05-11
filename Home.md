Welcome to the machination wiki!

For an instance to take a role modification into account:
> ansible-playbook --user vagrant  ~/.machination/instances/\<instanceName\>/provisioners/ansible/machine.playbook --inventory-file "\<instanceIP\>," --ask-pass --sudo

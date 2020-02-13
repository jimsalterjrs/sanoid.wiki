Welcome to the sanoid wiki!
======
Sanoid and syncoid are policy-driven snapshot management and replication tools, designed for ZFS. When correctly implemented, these tools can help make your system [functionally immortal](http://www.openoid.net/transcend/).

# Sanoid
Sanoid allows you to define policies which will automate ZFS snapshot management. Sanoid is configured using a config file, usually located at `/etc/sanoid/sanoid.conf`. 

[[Learn more about Sanoid|Sanoid]]

# Syncoid
Syncoid is a utility for replicating ZFS datasets. Configured via CLI at runtime, Syncoid can replicate your Sanoid snapshots to another local or remote machine, protecting you from mass hardware failure.

[[Learn more about Syncoid|Syncoid]]
## Setting up a New Server

-- Deploy on Vultr

-- Set up DNS (Namecheap)

-- Configure SSH
---- Login via username and password (root / password from Vultr)
---- Install basic packages
------ apt update / upgrade
------ net-tools
------ vim
------ apache
---- Setup SSH keys
------ add rsa type to ssh config
------ add ssh keys to authorized_keys

------ configure firewall -- iptables // iptables-save // rules.v4 + rules.v6
allow apache 80/443

------ configure apache
-- apache sites
-- apache modules
-- coldfusion stuff 

Welcome to the os SteamBSD!

1. About
2. Installation
`pw usermod ${UZER} -s /usr/local/bin/bash

#need zfs
mkdir -p /usr/home/${AZER}
chown 1001:1001 /usr/home/${AZER}
mkdir -p /usr/home/${UZER}
chown 1002:1002 /usr/home/${UZER}
ln -s /usr/home /home


echo "==> Custom applications"
echo 'alias ls          ls -G' >> /root/.cshrc
echo alias ls=\'ls -G\' > /root/.bashrc
echo 'source .bashrc' > /root/.bash_profile
echo 'alias ls          ls -G' > /home/${AZER}/.cshrc
echo alias ls=\'ls -G\' > /home/${AZER}/.bashrc
echo 'source .bashrc' > /home/${AZER}/.bash_profile
echo 'alias ls          ls -G' > /home/${UZER}/.cshrc
echo alias ls=\'ls -G\' > /home/${UZER}/.bashrc
echo 'source .bashrc' > /home/${UZER}/.bash_profile


echo "==> Tuning of system"
echo 'kern.coredump=0' >> /etc/sysctl.conf
echo 'console.info                                   /var/log/console.log' >> /etc/syslog.conf
touch /var/log/console.log
chmod 600 /var/log/console.log

echo "End of FIRST script"`
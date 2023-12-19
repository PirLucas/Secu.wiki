<details>
<summary>
Mise en place du serveur SFTP
</summary>

Installer OpenSSH Server:
```
sudo apt-get update
sudo apt-get install openssh-server
```
Configurer SSH pour SFTP (éditer '/etc/ssh/sshd_config'):
```
Subsystem sftp /usr/lib/openssh/sftp-server

Match Group sftpgroup
    ChrootDirectory %h
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
```

Créer utilisateur et group dans SFTP:
```
sudo groupadd sftpgroup
sudo adduser --shell /bin/false --ingroup sftpgroup sftpuser
sudo passwd sftpuser
```
Mettre les permissions:
```
sudo mkdir -p /home/sftpuser/files
sudo chown root:root /home/sftpuser
sudo chown sftpuser:sftpgroup /home/sftpuser/files
```
Réinitialiser SSH Service:
```
sudo service ssh restart
```
Vérifier l'accès SFTP:
```
sftp sftpuser@<Linux_machine_IP>
```
</details>

<details>
<summary>
Authentification par clé publique: **(Supplémentaire)**
</summary>

Génération des clés SSH:
```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
Transférer la clé publique:
```
ssh-copy-id -i ~/.ssh/id_rsa.pub user@server
```

> [!IMPORTANT]
> Modification dans les paramètres du serveur SSH dans '/etc/ssh/sshd_config'

> ```
> PasswordAuthentication no
> PubkeyAuthentication yes
> AuthorizedKeysFile .ssh/authorized_keys
> ChallengeResponseAuthentication no
> ```

Après les changement il faut réinitialiser le service SSH:
```
sudo systemctl restart sshd
```

Modifier les permissions pour le directory **.ssh**:
```
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

</details>

Depuis le client externe on peut installer FileZilla pour se connecter via une interface graphique:
```
sudo apt-get install filezilla
```
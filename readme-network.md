# Network
Avec RHEL 8-9: NetworkManager

## Commandes
```
ip a
nmcli   # voir ou configurer une interface en CLI
nmtui   # idem avec une UI texte


systemctl status NetworkManager
ip link set enp0s8 down
ip link set enp0s8 up
```

## Hostname
Fichiers:
```
/etc/hostname
/etc/hosts
```

## Routage et Résolution DNS
Ordre de résolution
1 - /etc/hosts
2 - /etc/resolve.conf
3 - chaque interface (nmcli, nmtui)

```
ip route get 140.82.121.4
dig www.github.com          # resolution de nom
```

## Heure et fuseaux horaire
```
timedatectl
```
Anexar volume em uma instancia EC2

1 - Criar um volume, na mesma zona que a instancia
2 - Dar um attach volume na instancia
3 - Acessar via ssh
4 - Rodar:
 - lsblk
 - sudo mkfs -t ext4 /dev/xvdd
 - sudo mkdir /mnt/volume1
 - sudo mount /dev/xvdd /mnt/volume1

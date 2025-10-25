# Подготовка виртуального стенда
### Подготовка стенда, состоящего из двух машин
### Защищаемая машина (установлено ПО Suricata, Fail2Ban), атакующая машина (nmap,hydra)
# Задание 1

### sudo nmap -sA 10.0.1.14 (ACK-scan)
### [suricata_nmap_sA](image/suricata_nmap_sA.png)  
### sudo nmap -sT 10.0.1.14 (TCP connet)
### [suricata_nmap_sT](image/suricata_nmap_sT.png)
### sudo nmap -sS 10.0.1.14 (SYN scan)
### [suricata_nmap_sS](image/suricata_nmap_sS.png)
### sudo nmap -sV 10.0.1.14 (Определение версий ПО)
### [suricata_nmap_sV](image/suricata_nmap_sV.png)

# Задание 2

### sudo hydra -L users.txt -P pass.txt 10.0.1.14 ssh
### [fail2ban_authlog](image/fail2ban_authlog.png)
### [fail2ban_fail2banlog](image/fail2ban_fail2banlog.png)

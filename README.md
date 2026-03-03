# Hacking_Cracking_Password_-and-_Data-Theft
<h2>Description </h2>

    - This project outlines the exploitation,cracking of password, and data exfiltration.
    
         - Windows PC
         - Vmare Workstation
         - UMGC Course Projects
<h2>Operating System Used </h2>

         - Host machine: Kali Linux - IP- 10.7.4.50
         - Victim machine: Metasploitable - IP- 10..7.4.100

<h2> Check Screenshots below: </h2>

 - Screenshot 1- Exploit

<img width="1111" height="819" alt="Screenshot 6a_Exploit" src="https://github.com/user-attachments/assets/2edcb0ad-1ffc-4da0-b1e6-5b5529730c17" />

    - Host machine type: telnet 10.7.4.100

- Screenshot 2- Cracking Password Using "John the Ripper" from the /etc/shadow file
  
- <img width="1275" height="500" alt="Screenshot 6b- Password Crack_edited" src="https://github.com/user-attachments/assets/881d869d-30de-4cc4-82cf-62487362783a" />

      - Host machine type: john hash.txt
      - Password cracked: 9u
  
   - Screenshot 3- Data Exfiltration (Creditcard data)

<img width="1318" height="738" alt="Screenshot 6c Data Theft" src="https://github.com/user-attachments/assets/392907ad-8396-4ccd-9ad9-b29546842698" />
                    
        - File: redteam7student4_creditcards.txt
        - Host machine type: cp redteam7student_creditcards.txt /home/ftp
     


  

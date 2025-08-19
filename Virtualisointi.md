# Virtualisointi ympäristöt

Työasemiin asennettiin virtualisointia varten Microsoft Hyper v ja VMWare Workstation Pro

## Hyper-V
Hyper-V otettiin käyttöön lisäämällä siihen liittyvät Windows ominaisuudet (feature)
ohjaus paneelin avulla

<img width="1125" height="634" alt="Aa5RmHJYOv" src="https://github.com/user-attachments/assets/9355611d-3403-4e3d-b3f0-8d9e630f02c2" />


### hyper-V hallinta oikeudet
Jotta tietokoneen käyttäjät pääsevät luomaan uusia Hyper-V järjestelmiä. heille on annettava oikeudet käyttää Hyper-V
Manager -sovellusta. Se tehdään lisäämällä käyttäjä paikalliseen `Hyper-V Adminstrator`- käyttäjäryhmään. Jos
halutaan, että kaikki toimialueen käyttäjät saavat luoda ja konfiguroida virtuaalikoneita, lisätään toimialueen `domain users`-Ryhmö paikallisen `Hyper-V Adminstrators`_ryhmän jäseneksi.Asetus tehdään seuraavasti:

avaa `Control Panel` ja sieltä `user account`


<img width="1125" height="634" alt="explorer_wTxL2QfiBl" src="https://github.com/user-attachments/assets/e1bf4d38-ef68-4874-bf9d-da9f7f4a7bee" />

Paina `Manage User Accounts` ja siirrt `Advanced` -välilehdelle ja paina `Advanced`-painiketta. avautavasta ikkunasta valitaan `Hyper-V Manager Ryhmä

<img width="946" height="722" alt="mmc_iXZF4Owh50" src="https://github.com/user-attachments/assets/06d05d83-a2d8-42b4-8b03-1f24bf01c1f4" />


Ryhmän avaamisen jälkeen painetaan `Add...`-painiketta ja lisätään toimialueesta (location starasoft.intra) `Domain
Users`-Ryhmä. Lisäksi lisätään paikallisen asennuksessa käytetty tunnus ryhmään.

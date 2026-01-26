<img width="763" height="595" alt="image" src="https://github.com/user-attachments/assets/609dc42f-b9f8-48fe-b71b-fd35146a2a4d" />
<img width="808" height="187" alt="image" src="https://github.com/user-attachments/assets/ad7362d2-188f-41a9-a521-63bbf63862b4" />


Install net tools for nslookup on AD, MAKE SURE EVERYTHING IS CONNECTED THROUGH DNS!!!

Add roles and features and SMNP tools on MGMT, then add AD to the server list through manage.

Add the SNMP tools to AD too, make sure it doesn't crash, but the error message may stay.

<img width="441" height="23" alt="image" src="https://github.com/user-attachments/assets/2ddd10e9-2827-4611-92d1-9089813fb840" />
<img width="333" height="29" alt="image" src="https://github.com/user-attachments/assets/678f910a-bad2-424f-97bc-5257d4b9ace7" />

on NMON ^

<img width="317" height="18" alt="image" src="https://github.com/user-attachments/assets/67fab998-b667-495e-b486-800a98b7b853" />

and on WEB ^
Make a backup copy of /etc/snmp/snmpd.conf and create a new/blank version.

<img width="455" height="101" alt="image" src="https://github.com/user-attachments/assets/8a7f1a4d-9c2c-400f-af11-49852f016999" />

config ^

<img width="475" height="46" alt="image" src="https://github.com/user-attachments/assets/f468d245-d9d5-4680-b257-5d338309bf3b" />

then DO A NSLOOKUP

<img width="633" height="30" alt="image" src="https://github.com/user-attachments/assets/8025f5eb-1e37-4a71-914f-db1a60ad9683" />

Make this powershell script ^^

<img width="540" height="300" alt="image" src="https://github.com/user-attachments/assets/9faa7a86-ed55-4f6f-9983-21ffdb0cf06d" />
CONFIG FOR AD MACHINE ON SERVER MANAGER ON MGMT ^^^^^
<img width="114" height="24" alt="image" src="https://github.com/user-attachments/assets/1dd986ae-debb-4548-b6fc-14c354913d9f" />

<img width="610" height="32" alt="image" src="https://github.com/user-attachments/assets/c251a54b-508c-44ce-b442-aa87f7508b49" />

then on NMON ^


should run now. Troubleshoot any issues, there are a LOT of random issues that pop up with this project in particular. Good luck to whoever sees this.



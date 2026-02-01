This guidance is for those wanting to use JoinFS as a source for their Euroscope traffic. 

The following steps will explain the process. 

## Step 1: Open JoinFS settings

1) Select 'File'
2) Select 'Settings'

_Figure 1._ Settings page for JoinFS

<img width="360" height="315" alt="Screenshot 2026-02-01 at 13 25 13" src="https://github.com/user-attachments/assets/701ed81b-b50e-4e26-994f-0398fedecd24" />


3) Tick the checkbox 'whazzup.txt'

This will now generate a file in your JoinFS working directory called 'whazzup.txt'. This will broadcast the JoinFS traffic to the file and can be read in FSD format for Euroscope. 

## Step 2: Download and update the JoinFS_config.txt file

1) Your JoinFS_WHAZZUP = C:\Users\'USERNAME'\AppData\Local\JoinFS\whazzup.txt location needs to be updated to reflect where your whazzup.txt is located **(I am updating the settings so that the script will soon auto-detect your JoinFS installations)**

**Please note:** you can amend any additional settings to suit your personalised situation but these will work with the default Euroscope setup. 

## Setting up Euroscope

After setting up JoinFS's settings, as above, Euroscope can then be set up. 

_Figure 2._ Setup configuration for Euroscope

<img width="442" height="336" alt="Screenshot 2026-02-01 at 13 48 13" src="https://github.com/user-attachments/assets/f993dbe1-d7b6-40a7-a348-a0226b511ecc" />


1) If in the UK, you will need to install the UK controller pack. The option to do this is integrated with the script. It will auto-detect the controller pack and advise if it is missing. 

2) Click 'Connect' in the top, left-hand corner of Euroscope

3) Configure Euroscope as you need. You can pick any callsign, facility and rating. **Ensure that your server is localhost or 127.0.0.1**

4) Real name, certificate and password are irrelevant but require something in each field. Go wild!

5) Run the SSC - Euroscope.py file and **then** select 'Connect' in Euroscope.

Everything should now be set up properly and SSC traffic, from your server, should be visible. 

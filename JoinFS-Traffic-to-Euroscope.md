This guidance is for those wanting to use JoinFS as a source for their Euroscope traffic. 

The following steps will explain the process. 

## Step 1: Open JoinFS settings

1) Select 'File'
2) Select 'Settings'

_Figure 1._ Settings page for JoinFS

<img width="360" height="315" alt="Screenshot 2026-02-01 at 13 25 13" src="https://github.com/user-attachments/assets/701ed81b-b50e-4e26-994f-0398fedecd24" />

3) Tick the checkbox 'whazzup.txt'

This will now generate a file in your JoinFS working directory called 'whazzup.txt'. This will broadcast the JoinFS traffic to the file and can be read in FSD format for Euroscope. 

`
[FEATURES]
SSC = False
JoinFS = True
FSHub = False

[EUROSCOPE]
IP = 127.0.0.1
PORT = 6809

[PATHS]
SSC_URL = ""
JoinFS_WHAZZUP = C:\Users\benst\AppData\Local\JoinFS-FS2024\whazzup.txt
FSHUB_FILE = ""

[SETTINGS]
UPDATE_INTERVAL = 5
ASSUME_DELAY = 5
VATSIM_CACHE_TIME = 30
`

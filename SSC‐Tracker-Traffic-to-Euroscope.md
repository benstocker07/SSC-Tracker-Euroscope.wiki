This guidance is for those wanting to use SSC-Tracker as a source for their Euroscope traffic. 

The following steps will explain the process. 

## Step 1: Open SSC-Tracker as normal

1) SSC-tracker will send SSC traffic to Euroscope, so SSC must remain open whenever you are controlling

**Guidance for installing SSC-tracker [can be found here](https://ssc-tracker.org/help.html)**

## Step 2: Setting up Euroscope

### Setting up a profile

After setting up the SSC-Tracker settings, as above, Euroscope can then be set up. 

Euroscope runs on a series of _'Profiles'_ which are pre-made code for a specific airport, position or sector. The profile you select within Euroscope will depend on where you want to control and what type (i.e. ground, tower, approach, director or center). 

Once Euroscope is loaded, it will ask you to load a profile. If in the UK, you can find them within the UK Controller Pack. The UK Controller Pack is automatically downloaded and installed via the script if it is not detected.

You can find the profiles at your **C:\Users'USERNAME'\AppData\Roaming\Euroscope** path, then **UK**, below as Figure 1.

_Figure 1._ Location of UK Controller Pack (will be formatted slightly different to me using Wine on Mac!)

<img width="397" height="228" alt="Screenshot 2026-02-01 at 14 10 15" src="https://github.com/user-attachments/assets/5521d426-2660-45c3-b408-6009037164b6" />

Then, navigate within the **UK** folder 

_Figure 2._ Within the UK folder, each airfield will have a specific folder (i.e. Bristol). 

<img width="380" height="361" alt="Screenshot 2026-02-01 at 14 10 37" src="https://github.com/user-attachments/assets/85ca8f4f-0ab0-4286-82cc-62f72279801c" />

Next, load the appropriate **.prf file ** for your chosen airfield/sector

_Figure 3._ An example of the .prf (again, for Bristol)

<img width="418" height="118" alt="Screenshot 2026-02-01 at 14 17 35" src="https://github.com/user-attachments/assets/ceadd2b6-1399-4156-8618-6e46b605df81" />

**Note:** there are different types of .prf. An SMR is for 'Surface Movement' (i.e. ground), some are ATM (for tower and approach) and some may be for wider sectors. Play around and explore which .prf works for you!

**Military controlling can be found under the folder 'Military' within the UK folder**. You can control various airspaces, but UK airspace can be controlled via **Military APC.prf**.

_Figure 4._ Example (Heathrow; EGLL) configuration for Euroscope

<img width="442" height="336" alt="Screenshot 2026-02-01 at 13 48 13" src="https://github.com/user-attachments/assets/f993dbe1-d7b6-40a7-a348-a0226b511ecc" />


1) If in the UK, you will need to install the UK controller pack. The option to do this is integrated with the script. It will auto-detect the controller pack and advise if it is missing. 

2) Click 'Connect' in the top, left-hand corner of Euroscope

3) Configure Euroscope as you need. You can pick any callsign, facility and rating. **Ensure that your server is localhost or 127.0.0.1**. If you have additional Euroscope servers, they can be used but must have port **6809** exposed. 

4) Real name, certificate and password are irrelevant but require something in each field. Go wild!

5) Run the SSC - Euroscope.py file and **then** select 'Connect' in Euroscope.

Everything should now be set up properly and SSC traffic, from your server, should be visible. 


***
## Note regarding auto-profile loading

Your profile will auto-reload on your next loading of Euroscope. So, for example, if I logged in as EGLL_S_APP (Heathrow Approach) this profile would automatically be reloaded. You can unselect this feature under 'Other Settings', see Figure 5.

_Figure 5._ Untick Auto load last profile on startup to select a new profile on each startup of Euroscope.

<img width="334" height="189" alt="Screenshot 2026-02-01 at 15 28 06" src="https://github.com/user-attachments/assets/667e15e3-dde4-4b82-9e4c-39961a012762" />

**Note:** Euroscope will re-open the exact same profile, automatically, the next time you load it. 

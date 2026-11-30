# Not-So-Bad-USB

## Create a USB drive that exemplifies the dangers of unknown equipment 

This project is designed to educate users on the ability of hackers to modify equipment and use code to perform malicious attacks on systems. I heavily utilized the Youtube tutorial linked in tools for set up then altered the code for my desired HID inputs 

### Skills Learned

- basic python scripting
- basic use of circuit python

### Tools Used

- Seeed Studios XIAO RP2040
- Circuit python
- USB C to USB a male to male adapter
- Creality K1C 3d printer
- [The Cyber Mentors tutorial](https://www.youtube.com/watch?v=MMwDBquDESE)
   
## Steps

- Select which development board works best for your desired outcome (in this case I wanted the smallest formfactor to see the most convincing USB design)
- Download UF2 file from CircuitPython specific to your chosen board
- If using the RP2040 hold down the programming button while plugging, this initiates the ability to program the board.
- Move the downloaded adafruit file to the RP2040
- Download HID libraries from CircuitPython
- Extract folder then copy adafruit_hid to board
- Now Program the board to work as a keyboard
- I used the opening code from the linked tutorial, I typed this out rather than copy and pasting to familiarize myself with the structure of the code however this allowed me to make several coding errors
- I encourage you to make these syntax errors to understand how easily code is broken
- If errors are made a line of code won't run or the board may not run as a keyboard at all.
- Check for errors re-check then utilize AI to check for syntax errors if needed
- Modify the code to desired effects.
<img width="1921" height="939" alt="Screenshot (1)" src="https://github.com/user-attachments/assets/3e92896d-5fd3-45e0-913c-d7f5e448f3c1" />

- Note I modified the timing of sleeps for a faster opening procedure, and it worked well with my gaming pc however it was programmed too fast for the laptop I would use for my first demonstration, this should be considered and I decided slower is better if it means it works 100% of the time and not 50%
- I used a male-to-male adapter purchased from amazon as this board uses a female USB C input.

<img width="1918" height="910" alt="Screenshot (5)" src="https://github.com/user-attachments/assets/37c54375-2cea-4515-8df0-0a067a7204c9" />

- use Preferred 3d modeling software to design housing (I use Onshape, it is open source and free)

<img width="4000" height="3000" alt="1000007550" src="https://github.com/user-attachments/assets/e3e9af50-5402-4b7b-a142-d88467cfe4b3" />
<img width="3000" height="4000" alt="1000007551" src="https://github.com/user-attachments/assets/0f23d2c5-1c7b-428d-aac8-1259b66b5560" />
<img width="3000" height="4000" alt="1000007552" src="https://github.com/user-attachments/assets/33c2cc6f-029e-4296-bbef-addb63a73690" />



- I used a rubber USB A cover from a headset I purchased as an insert to get a protective and snug fit over the male end and set tolerances tight enough the housing would hold the rubber without it staying on the male housing

## Summary 
- This project was NOT intended to be malicious, and was predominantly designed for laymen. In that effect most standard users do not like seeing a command prompt open on its own and a stream of text fill the screen.
So the code I wrote was mostly just a few diagnostic codes and an endless ping to google as I feel this demonstrates the point more effectively then a Rickroll. Powershell does open with admin Privileges, so care should be used with what code is inserted.   

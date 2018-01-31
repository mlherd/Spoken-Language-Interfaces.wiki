# HandFreeMedic

## Tools Used

- Windows 10
- Python 2.7
- Google Speech API
- Pyttysx

This app records patient data in a text file by asking user questions and listening to users voice answers. I used python for building this app. I use Google Cloud Speech for speech recognition and Python pyttsx library for speech to text synthesis. In this app, I used a two-level error check system:

* First, the system checks the confidence rate from Google. If it is less than 0.9 (90%), the system tells the user to say it again. 
* Second, if the confidence rate is more than 0.9, the system repeats what it hears from the user and asks the user if it is correct or wrong. You can find a sample conversation below.

* Google Cloud Credential needs to be set. You will need a google account and .json file set credentials.

System ----------------------------------------------  User
_____________________________________________________________________
Hi. This is hands free medic app!                      -
---------------------------------------------------------------------
What is patient’s name?	                             Julie
---------------------------------------------------------------------
You said Julie. yes or no?	                      yes
---------------------------------------------------------------------
What is patient’s temperature?	                      60
---------------------------------------------------------------------
You said 16. Yes or no?                        	      no
---------------------------------------------------------------------
OK. We should try again.
What is patient’s temperature?	                      60
---------------------------------------------------------------------
You said 60. Yes or no?	                              yes
---------------------------------------------------------------------
What is patient’s pulse rate?	                      40
---------------------------------------------------------------------
You said 40. Yes or no?	                              yes
---------------------------------------------------------------------
What is patient’s pain level? 1 to 10	               4
---------------------------------------------------------------------
You said 4. Yes or no?	                              yes
---------------------------------------------------------------------
What is patient’s blood pressure?	            20 to 30
---------------------------------------------------------------------
You said 20-30. Yes or no?	                      yes
---------------------------------------------------------------------
Patient data is saved	                               -
---------------------------------------------------------------------

Results are in a .txt file. In this scenario, the file is named Julie.txt

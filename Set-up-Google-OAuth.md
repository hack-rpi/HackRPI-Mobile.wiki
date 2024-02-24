Step 1: 
Go to https://console.cloud.google.com/.
Step 2: 
Greate a new project (if the project hasn't created on Google Cloud).
Step 3: 
Search "OAuth" on the search bar on the top of the page, and select "OAuth consent Screen"

<img width="434" alt="image" src="https://github.com/hack-rpi/HackRPI-Mobile2023/assets/102840013/f49e2726-4fce-401b-b23e-b9c2d19ae164">

Step 4: 
Select "External" for "User Type" and click "CREATE" to go to the next page.

<img width="422" alt="image" src="https://github.com/hack-rpi/HackRPI-Mobile2023/assets/102840013/92b7e1b0-417c-4470-8544-8f1aa4388b65">

Step 5: 
Fill out the "App name" and "User support email" under "App information", and also fill "Developer contact information", then click "SAVE AND CONTINUE" to go to the next page.

<img width="299" alt="image" src="https://github.com/hack-rpi/HackRPI-Mobile2023/assets/102840013/8aea02c5-e255-4979-a392-189e185d2bb9">

<img width="268" alt="image" src="https://github.com/hack-rpi/HackRPI-Mobile2023/assets/102840013/bccde49c-b4e1-4080-9caa-fc04cc7c73bd">

Step 6:
Click "Add OR REMOVE SCOPE" and select needed scope. I only select the first two: User email and User profile. Press "SAVE AND CONTINUE" to go to the next page.

<img width="251" alt="image" src="https://github.com/hack-rpi/HackRPI-Mobile2023/assets/102840013/20d1c019-a371-490e-be8b-4f57fd38d268">

<img width="360" alt="image" src="https://github.com/hack-rpi/HackRPI-Mobile2023/assets/102840013/d05b5120-501f-42e2-a5f1-0c3b0e01ebea">

Step 7:
Click "ADD USERS" and enter the google account, which we want to use to test later, on the right side under "Add Users", then click "BACK TO DASHBOArD" to finish creating OAuth for this APP.

<img width="268" alt="image" src="https://github.com/hack-rpi/HackRPI-Mobile2023/assets/102840013/fcc6de4a-7128-4d84-a1c9-4b620df897f9">

<img width="280" alt="image" src="https://github.com/hack-rpi/HackRPI-Mobile2023/assets/102840013/f5900d6d-475a-4421-8c4c-1580d20d97c2">

Step 8: 
Before Creating "OAuth Client" we want first come back to our Project. Run "npx expo start --web --https" to open the app on computer and store the link. The link should be starting with "https://localhost/". This link will be used later.

Step 9: 
Come back on "Google Cloud"(where we just create OAuth). Click "Credential" on the left side. Click "CREATE CREDENTIAL" and then click "OAuth Client ID".

<img width="193" alt="image" src="https://github.com/hack-rpi/HackRPI-Mobile2023/assets/102840013/6dacda39-b55e-4dc3-a29a-c170327db04d">

<img width="523" alt="image" src="https://github.com/hack-rpi/HackRPI-Mobile2023/assets/102840013/c28b7a46-4934-4ad6-8f58-3d1c4c2792be">

Step 10:
Chose "Web application" for "Application type", then click "ADD URI" under "Authorized JavaScript Origins", and enter link we got from the Step 8 here.

<img width="317" alt="image" src="https://github.com/hack-rpi/HackRPI-Mobile2023/assets/102840013/121a47b1-adb2-4d5f-82f1-71fdb3c78614">

Step 11:
Click "CREATE", "Client ID" and "Client Secret" will show on your screen, save it to wherever you want, and you should be able to use Google Login in the with your "Client ID" and "Client Secret".




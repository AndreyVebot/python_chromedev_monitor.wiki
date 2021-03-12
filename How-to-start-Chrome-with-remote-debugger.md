Simple use link like this:
"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --remote-debugging-port=1111 --user-data-dir=C:\temp --multi-profiles --mute-audio

where:
--remote-debugging-port=1111     - port for access to Chrome
--user-data-dir=C:\temp          - folder to save user data (cookies and so). 
--mute-audio                     - without audio


When Chrome will run with this params, your can control Chrome by opening in any browser URL: http://localhost:1111/
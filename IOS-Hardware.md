# Biometrics:
Using fingerprint and face id to authenticate

- I added a new key to my project which is "Privacy - Face ID Usage Description" to ask the user for permission and tell the reason I want access to Face ID.
- And a State variable "isUnlocked" [(here)](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/IOS/Biometrics/Biometrics/ContentView.swift#L17) of type bool to show specific data based on the authentication status.  
- I created an authenticate function, it starts by checking if the device supports biometrics authentication [(here)](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/IOS/Biometrics/Biometrics/ContentView.swift#L36), and if that was the case it asks for permission to use it, and then asks for the finger print or face id and handles the authentication and changes the "isUnlocked" to true if it was successful [(here)](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/IOS/Biometrics/Biometrics/ContentView.swift#L39-46)
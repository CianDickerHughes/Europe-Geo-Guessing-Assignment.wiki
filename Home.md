# Welcome to the Europe-Geo-Guessing-Assignment wiki!

## Getting Started with Europe-Geo-Guessing Ionic (7.2) App

Welcome to the guide on how to run our Ionic app! This wiki will provide you with step-by-step instructions on setting up and running the app locally on your machine. Let's get started!

### Prerequisites
Before you begin, ensure you have the following installed on your machine:

1. Node.js: Install [Node.js](https://nodejs.org/).
2. npm (Node Package Manager): npm comes with Node.js, but you may need to update it. You can do this by running:
cmd - npm install -g npm@latest
3. Ionic CLI: Install Ionic CLI globally by running:
cmd - npm install -g @ionic/cli

### Installation
Follow these steps to install and run the app:

1. Clone the Repository: Clone our repository to your local machine.
cmd - git clone https://github.com/CianDickerHughes/Europe-Geo-Guessing-Assignment.git
2. Navigate to the App Directory: Change into the directory of the cloned repository.
cmd - cd Europe-Geo-Guessing-Assignment
3. Install Dependencies: Run the following command to install all the necessary dependencies.
cmd - npm install

### Running the App
Once you have installed the dependencies, you can run the app. There are different platforms you can run the app on:

Web Browser
To run the app in your web browser, use the following command:
cmd - ionic serve
![image](https://github.com/CianDickerHughes/Europe-Geo-Guessing-Assignment/assets/127740176/67496371-e038-45b5-af37-323bcb2c2750)


Android Emulator
To run the app in the Android emulator (requires Android Studio and open the EuropeGeoGuessing directory), use the following command
cmd - npx cap run android
![image](https://github.com/CianDickerHughes/Europe-Geo-Guessing-Assignment/assets/127740176/16f161b0-869d-4aaf-bf70-43fd508e039c)

Building for Production
To build the app for production, run:
cmd - ionic build --prod

Additional Notes
Make sure you have the necessary dependencies for the platform you want to run the app on (e.g., Android Studio for Android).
You may need to set up Capacitor for Android platforms. Refer to the Capacitor documentation for more information.
With these steps, you should now have our Ionic app up and running on your local machine. Happy coding! If you encounter any issues, feel free to reach out for support.

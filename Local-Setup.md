1. Download Node.js from [here](https://nodejs.org/en/).
2. Check your installations by running `node -v` (`nodejs -v` on Linux) and `npm -v` in your terminal. Both of the commands should give you a version number. If you run into issues, there are many guides online on how to troubleshoot a Node.js installation. You need to have >= v6.9.2
3. Navigate to the AngryCartels/ directory in your terminal (assuming you already cloned the repo).
4. Run `npm install`. Your console will print out a lot of stuff and the node_modules/ directory will appear.
5. Run `npm start`. Your console should print out
`Angry Cartels is running on port 3000`

6. Test the server by navigating to localhost:3000 in a web browser. You should see an experimental home page for the app!

From now on, any time that you want to run the server, simply enter the command `npm start`. Occasionally, the application will need new packages (usually evidenced by an error when starting the server). This can be mitigated by getting the packages by running `npm install`.
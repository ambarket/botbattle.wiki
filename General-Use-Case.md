[Home](https://github.com/ambarket/botbattle/wiki)   

 General Use
        Navigate to the root url of the site. 
        You see the Public Portal this consists of…
            A login link
            A link to the View Tournament Website for the system’s tournament if at least one round has been made public
            The Test Arena 
        Consists of the following screen elements
            Link to the game rules
            Player 1 Human/Bot Checkbox
                Bot 1 Upload (If Bot was selected for player 1)
            Bot 2 Upload
            Human input Element (If Human was selected for player 1)
                This will be determined by the Game (default to a textarea field)
            Move Log Element
                Likely just a text area in which each players moves will be logged.
            Std Err Element
                Likely just a <div> element with each line received from stderr of both bots appearing within <p> tags.
            A move delay input box (if Bot was selected for player 1)
                Enter the delay between moves in seconds
            A Start Button
                Compile the bot(s), and start running the game. 
            A Stop Button
                Forcefully end execution of the game
        Clicking the login link will display the Login Page that has a username, password, (a tournament list when we )
            If you enter invalid credentials you will simply be redirected to the login page and displayed a simple inline error message describing what went wrong. (No Login Error Page is needed)
                If you entered valid student credentials
                You will be redirected to the Enter Tournament Page
                    This page will display the following information about the tournament
                        Tournament name
                        A link to the game rules for the tournament
                        The upload deadline for the tournament
                        An indicator of if you’ve uploaded a bot for the tournament yet
    
                        A upload file input  field and an Upload Bot button if not past the deadline. No need to select the language of the bot just check the file extension and refuse if its not right.
                            Upon clicking submit the system verifies that it compiles, if it doesn’t compile the compiler errors will be displayed somewhere on the Enter Tournament Page. If it was successful then adds it to that tournaments list of bots and sets the indicator that says you have uploaded your bot
                                User should be able to overwrite a previous bot submission if it is not past the deadline
                                The bot will be uploaded to and compiled in [Private Tournaments Folder]/[username]/
                                And an entry will be added to botsList field of the database entry for the tournament mapping this username to the path of the uploaded bot.
            If you entered valid administrator credentials
                the admin portal is displayed 
                    Game Management Area
                        Just list all information about the game module and allow the admin to upload a new rules.html.
                    Tournament Management
                        You are presented with a page listing the tournament for the system
                        The following information will be displayed about the tournament…
                            Tournament Name
                            The upload deadline (editable)
                            An indicator of if all of the students in this tournament have uploaded bots yet (low priority)
                            An edit students button
                            a run button (maybe not necessary if we run as soon as the upload deadline has expired)
                            A delete button (delete from DB and private tournaments directory only). 
                            In addition, if the tournament has been run, 
                                A button that links to the private tournament page, 
                                A copy to public button (and remove from public button)
                                 A download button (low priority)
                        Clicking on the indicator (b.iii) brings up a page that shows the user list for the tournament and whether or not each user has uploaded a bot yet and the date and time that they did so and maybe a count of fails (compile) because he hates when people don’t test. (Seems like this would be quite nice for Blum to know who has and has not uploaded a bot and provide assistance to those who are lagging or struggling more than others) but is certainly a low or medium requirement.
                        Clicking the edit user list button brings up a page that allows you to add additional users manually to the tournament in case you missed them, and delete individual users from the tournament. (probably could be integrated with the list described for the indicator button)
                        Clicking on the run button causes the node program to collect all necessary data and make a call to the gamewrapper’s runTournament method. If everything was successful a success  code is sent back to the node program at which point the tournament is updated to have a public checkbox and a display button that links to the tournament. If there was an error running the tournament, we messed up.
                        Clicking the link to the tournament page displays the webpage generated from running the tournament and allows the admin to click through game by game or round by round of the tournament.
                        These results will be copied into the public tournaments folder when the admin clicks the copy to public button. This button is then changed to the delete from public button after successful copying. The results also remain in the private tournaments folder after this action. 
                        Clicking the remove from public button deletes the tournament from the public folder(In case he checked it by accident)
                        Clicking the download button creates a zip archive of the tournament webpage and initiates a file download (nice and probably not terribly difficult but definitively a low requirement as the admin can get to this manually through the file system)
    
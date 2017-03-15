# User Story 1 - Easy Mode
**Written By:** Rebecca Farnham

**Card:**  As a user I would like to have an easy mode so that I can predict the AI during the course of the game.

**Conversation:**  
* Every game played in easy mode will have the AI ships located in the same positions.
* The AI will always fire at the user in the same pattern every game.

**Confirmation:**  
This user story is confirmed by the following tests in BattleshipModelTest.java:
* shootAtPlayer()

# User Story 2 - Hard mode AI changes
**Written By:** Annie Lei

**Card:** 

**Conversation:**

**Confirmation:**  


# User Story 3 - Allow user to switch between easy and hard mode
**Written By:** Alannah Oleson

**Card:** As a user, I want to be able to switch between hard and easy game modes, so that I can play easy mode when I just want to win and play hard mode if I want a strategic challenge. 

**Conversation:**
* We should default to easy, then have the user tell us they want to switch modes.  
* This will need some changes on the frontend to implement the "picker" page.
* We should send different get requests based on which one the user picks (i.e. get/easymodel or get/hardmodel)
* This will be a lot more fun for the user and allow them to play at their level.

**Confirmation:**  
*TO RUN OUR TESTS:*
* If you have a current instance of the Main.java server running, kill it.
* In IntelliJ, right click on the tests directory and click "Mark Directory as..." > "Test sources Root". The tests directory should turn green. 
* Right click on the tests directory again, and click "Run 'All Tests' with Coverage". Our tests are automated so they will start and stop the server as needed and will not require any interaction to pass. All tests should pass and we currently show >=90% line coverage with this method.  

The mode switching specifically will be confirmed by two tests: *testChangeToEasyMode()* and *testChangeToHardMode()* in MainTest.java.
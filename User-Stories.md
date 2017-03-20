# User Story 1 - Easy Mode
**Written By:** Rebecca Farnham

**Card:**  As a user I would like to have an easy mode so that I can predict the AI's moves during the course of the game.

**Conversation:**  
* Every game played in easy mode will have the AI ships located in the same positions.
* The AI will always fire at the user in the same pattern every game.

**Confirmation:**
See the "**TO RUN OUR TESTS**" section at the end of this page for instructions on how to run our tests.
This particular user story is confirmed by the following tests in ``BattleshipModelTest.java``:
* ``shootAtPlayer()``

Additionally, the computer ships located in BattleshipModel.java all have preset coordinates that do not change upon starting an easy mode game.

# User Story 2 - Hard mode AI changes
**Written By:** Annie Lei

**Card:**  As a user, I would like the game to have a hard mode so that it feels more like I'm playing against a real, decision-making flesh-human than a dumb machine.

**Conversation:**
* Every new game played in hard mode has the AI place its ships in different, randomized locations each time. The ships are always placed such that their starts and ends are contained within the 10x10 grid, and they never overlap each other.
* The AI fires at random locations on the user's board until it hits a coordinate occupied by a ship. After landing a hit on this coordinate, the AI will then strategically hit neighboring coordinates in an attempt to identify and hit where the rest of the ship is (unless the ship is a Civilian ship, in which case one hit is always enough to sink the whole thing). Once the ship's remaining coordinates have all been hit, the AI returns to firing randomly.

**Confirmation:**  
See the "**TO RUN OUR TESTS**" section at the end of this page for instructions on how to run our tests.
This particular user story's firing feature is confirmed by the following tests in ``HardBattleshipModelTest.java``:
*  ``shootAtPlayer()``

The user story's ship placement feature and firing feature can be verified in the browser:
* Uncomment lines 88-92 of ``HardBattleshipModel.java``. Lines 37-48 can be uncommented as well to see what the ship locations originally were prior to and just after entering hard mode.
* Run ``Main``
* Go to localhost:4567
* Optional: Verify that the game defaults to easy mode with patterned AI firing and hardcoded AI ships.
* Hit the HARD MODE button. 
* Return to the IntelliJ console; all the AI's ship locations should be outputted. Confirm that these locations are different from easy mode's hardcoded locations. Then return to the browser and hit those locations/other locations to confirm that the ships are where they should be/not where they shouldn't be. Repeat by mashing HARD MODE as many times as you wish and observing that the console output/game produces different locations each time. Here's some example output-- the third chunk prints ship locations after random placement.
![](http://i.imgur.com/LL7BTs4.png)
* To verify random/smart AI firing, play the game in hard mode and make sure that the game behaves the way described in **Conversation**'s second bullet.

# User Story 3 - Allow user to switch between easy and hard mode
**Written By:** Alannah Oleson

**Card:** As a user, I want to be able to switch between hard and easy game modes, so that I can play easy mode when I just want to win and play hard mode if I want a strategic challenge. 

**Conversation:**
* We should default to easy, then have the user tell us they want to switch modes.  
* This will need some changes on the frontend to implement the "picker" page.
* We should send different get requests based on which one the user picks (i.e. get/easymodel or get/hardmodel)
* This will be a lot more fun for the user and allow them to play at their level.

**Confirmation:**
See the "**TO RUN OUR TESTS**" section at the end of this page for instructions on how to run our tests.
The mode switching specifically will be confirmed by two tests: *testChangeToEasyMode()* and *testChangeToHardMode()* in ``MainTest.java``.

# TO RUN OUR TESTS:
* If you have a current instance of the Main.java server running, kill it.
* In IntelliJ, right click on the tests directory and click "Mark Directory as..." > "Test sources Root". The tests directory should turn green. 
* Right click on the tests directory again, and click "Run 'All Tests' with Coverage". Our tests are automated so they will start and stop the server as needed and will not require any interaction to pass. All tests should pass and we currently show >=90% line coverage with this method.  
As little manual code or database manipulation should be done as possible. Best case is that all steps in the checklist are accomplished by configuration settings or running a script.

1. Close submissions.
     * Needs to block any upload in WebsiteAPI.php:botFile() function
     * Should stop the user from even attempting an upload in the frontend with a nice message
1. Stop game tasks being handed out.
     * See [PR #400](https://github.com/HaliteChallenge/Halite/pull/400)
     * In `halite.ini` set:  
       `[compState]`  
       `noGameTasks = true`
1. Wait for all compilation and game tasks to complete.
     * Game tasks could be killed, but compile tasks should be allowed to complete
     * Worker communication more recent than the time games are stopped indicates game has finished
     * `SELECT COUNT(*) FROM User WHERE compileStatus != 0` returning 0 ensures all compilation has finished.
1. Backup database.
     * Taking a full snapshot of the server wouldn't hurt.
1. Record the maximum gameID in the database and publish it somewhere.
     * This is the final game played in the open contest and will allow those downloading game results to tell where the finals start
1. Reset all workers to get a fresh docker running.
1. Reset player mu, sigma and games played.
     * See [PR #397](https://github.com/HaliteChallenge/Halite/pull/397)
     * `cd Halite/admin`  
       `./rankReset.py`
1. Change seeding method to choose the player ordered by the least number of games played.
     * See [PR #400](https://github.com/HaliteChallenge/Halite/pull/400)
     * In `halite.ini` set:  
       `[compState]`  
       `finalsPairing = true`
1. Enable game tasks again.
     * In `halite.ini` set:  
       `[compState]`  
       `noGameTasks = false`
1. Yay, the finals are running.
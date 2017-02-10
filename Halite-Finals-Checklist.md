As little manual code or database manipulation should be done as possible. Best case is that all steps in the checklist are accomplished by configuration settings or running a script.

1. Close submissions.
1. Stop game tasks being handed out.
     * See [PR #400](https://github.com/HaliteChallenge/Halite/pull/400)
1. Wait for all compilation and game tasks to complete.
     * Game tasks could be killed, but compile tasks should be allowed to complete
1. Backup database.
     * Taking a full snapshot of the server wouldn't hurt.
1. Record the maximum gameID in the database and publish it somewhere.
     * This is the final game played in the open contest and will allow those downloading game results to tell where the finals start
1. Reset all workers to get a fresh docker running.
1. Reset player mu, sigma and games played.
     * It would be really nice if this was done by creating a new fake upload.
     * This would keep the final open contest ranks as the previous version.
     * The previous fully compiled bot should be kept as the new version of course.
     * Essentially the equivalent of the two queries at lines 138 and 134 of ManagerAPI.php
     * See [PR #397](https://github.com/HaliteChallenge/Halite/pull/397)
1. Change seeding method to choose the player ordered by the least number of games played.
     * This is most similiar to the 'least recent' seeding during the open contest but 'least recent' can still lead to game imbalances.
     * See [PR #400](https://github.com/HaliteChallenge/Halite/pull/400)
1. Enable game tasks again.
1. Yay, the finals are running.
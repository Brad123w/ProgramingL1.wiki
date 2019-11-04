Planning:

List of variables you will need (copy paste from your code but simplify = no numbers written in)

Variables
        var name
        var namePass
        var gameRun
        var diffculty
        var diffcultyPass
        var totalBalls
        player vars
        var paddleXpos
        var paddleYpos
        const PADDLE_WIDTH
        const PADDLE_HEIGHT
        var paddleXspeed 
        const LEFT_KEY
        const RIGHT_KEY
        var leftKeyPressed
        var rightKeyPressed
        var startingpos
        var ballCounter
        var lives
        var score
        var balls


Array
        function makeBalls() {
            const BALL_SIZE = 20;
            var ballXpos = Math.floor(Math.random() * (canvas.width - BALL_SIZE));
            var ballYspeed = Math.floor(Math.random() * (10 - 3)) + 3;
            var ballYpos = 0 - BALL_SIZE;

            var ball = {
                BALL_SIZE: BALL_SIZE,
                ballXpos: ballXpos,
                ballYpos: ballYpos,
                ballYspeed: ballYspeed
            }

            balls.push(ball);
        }

        function ballDraw() {
            balls.forEach(function(ball, i) {
                colorRect(ball.ballXpos, ball.ballYpos, ball.BALL_SIZE, ball.BALL_SIZE, 'red');
            });

Ball (hold multiple objects for enemy info)

Object

enemy

Enemy variables

enemyXpos,enemyYpos,

enemySize,enemyXspeed

,enemyYspeed

Events

Keydown // runs keyPressed function

Keyup // runs keyPressed function

Functions

Mainloop // runs 60times per second basic runs game

//if gameRun == true then run all functions inside it

// if gameRun is false then display endgame score and username

playerMove

// if keypressed == true (eg left_key)

Then change playerXpos by playerXspeed

// same applies for vertrical movement by playerYpos and player Yspeed changes needed

makeEnemy

// get all enemy variables

// create enemy object that holds variables

// push enemy object into enemies array

drawEnemies

//forEach loop through enemies array and draw using colorRect function

moveEnemies

//forEach loop through enemies array moving changing x and y pos

// if enemy is out of bottom edge of canvas then move back to top and move down the screen again

// if touching player then set gamerun to false

colorRect

// draws rectangle gets x,y,w,h, color
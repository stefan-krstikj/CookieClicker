# CookieClicker

## 1. Game Description

This is an idle game with a very simple concept that has become increasingly popular in the world of flash games on the internet, as well as in the mobile gaming industry. The core idea of idle games is that the player starts from zero "coins" or any other currency, and then by purchasing upgrades and new power-ups, they begin to passively earn much more. This is a typical snowball principle example, where with each subsequent upgrade the profit gained per second increases. The main goal of this type of game is that the player can leave the game running and perform any other activity, while it automatically increases their coins. Of course, the more active the player is, the faster their earnings will grow. The inspiration for this application was taken from the eponymous game on [link](https://orteil.dashnet.org/cookieclicker/), but the implementation itself and all effects were created independently.

![Original Game](https://i.kinja-img.com/gawker-media/image/upload/s--JNu4Td2L--/c_scale,f_auto,fl_progressive,q_80,w_800/kggronat2bhshdyycncx.png "Original Game")

## 2. How to Play

In this application, the currency is cookies, and the player's goal is to get as many of them as possible. With each click on the large cookie in the center of the form, the number of cookies increases by one. Simultaneously, when starting a new game, a timer activates that adds one cookie every second. By purchasing upgrades of three types:
- Finger
- Grandma
- Robot <br/>

the player increases the number of cookies produced per second. Of course, upgrades that produce more cookies are more expensive, but after a very short time it becomes clear that it is far more efficient to wait for a larger investment than to spend everything immediately. With each purchase, the price of that upgrade increases, but also the cookies produced per second. There are also buttons that can purchase five upgrades at once with a fixed price for one, thereby saving a lot. In the background of the form, cookies continuously fall, starting from a random position. The background itself is made on an interactive principle, where the more cookies per second are produced, the more cookies begin to "rain".

## 3. Implementation

The main class in the game is CookieGame, which calculates how many cookies the player has at the moment and how many are produced per second. Additionally, in this class the code for spending cookies when the player buys an upgrade is written, and the change that was made is recorded. Also key is the class for the cookie itself, called Cookie, which has implemented multiple images that capture a clicking effect. For each type of upgrade, including the option to add five at once, six separate classes have been created that are located in the PowerUps folder. There is also a general PowerUp class that makes the aforementioned six classes much simpler. In the PowerUpRates class, the prices for each upgrade and how they increase are calculated, using constants from the Constants class. The animation with which cookies fall is made in the Fall and FallDoc classes, where the cookie is treated as a ball that falls.

## 4. Falling Cookies

Our goal was for cookies to fall in the background of the game depending on how much production per second the player has. We implemented this using a simple technique where cookies are generated at a random width on the screen and then move vertically downward, as if falling. Then, the challenge was to link the production as a numerical value (cookieGame.ClicksPerSecond) with the actual generation of cookies. We succeeded in doing this in the code:
```csharp
void timerFall_Tick(object sender, EventArgs e)
        {
            int module = 10;

            if (Math.Ceiling(cookieGame.ClicksPerSecond) > 2)
                module = 8;
            if (Math.Ceiling(cookieGame.ClicksPerSecond) > 5)
                module = 5;
            if (Math.Ceiling(cookieGame.ClicksPerSecond) > 7)
                module = 3;
            if (Math.Ceiling(cookieGame.ClicksPerSecond) > 10)
                module = 2;
            if (Math.Ceiling(cookieGame.ClicksPerSecond) > 30)
                module = 1;
            if (generateFall % module == 0)
            {
                int x = random.Next(2 * Fall.RADIUS, Width - (Fall.RADIUS * 2));
                int y = -Fall.RADIUS;
                fallDoc.AddFall(new Point(x, y));
            }

            ++generateFall;
            fallDoc.Move(Width);
            Invalidate(true);
        }
```
This function executes every time the timer makes a tick, and in it the generation of new cookies is executed. A variable called module is set which at the beginning of the function has a value of 10. In the if conditions, it checks whether production exceeds 2, 5, 7, 10, or 30 cookies per second. Depending on what the production is, the value of module is set to smaller values, corresponding to the production (the larger the production, the smaller the module value). Then, with the GenerateFall variable, which increments by 1 with each timer tick, it checks what the remainder is when divided by module. Whenever the remainder equals 0, it enters the part of the code that generates a new cookie. For example, if the module value is 10, it will generate once per 10 ticks, while if module is 2, a cookie will fall on every even-numbered tick. With this, the intensification of the rain of cookies, which grows with production, is simulated.

## 5. Game Screenshots

Start Screen<br/>

![Start Screen](https://i.imgur.com/QXYYx9Y.png "Start Screen")

Playing the Game<br/>

![Game](https://i.imgur.com/JScdC4U.png "Gameplay")

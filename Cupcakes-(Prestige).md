At any time, you may choose to reset your game in Pony Clicker. Resetting means you will lose all your smiles, buildings, upgrades, ponies, friendships, clicks, and clones popped. You will keep your achievements, your muffins, and any previous cupcakes. The precise reset happens as follows:

    Game.store = [1,0,0,0,0,0,0,0,0,0,0,0,0];
    Game.upgrades = [];
    Game.upgradeHash = {};
    Game.smiles = 0;
    Game.totalsmiles = 0;
    Game.pinkies = [];
    Game.clonespopped = 0;
    Game.SPC = 1;
    Game.SPS = 0;
    Game.clicks = 0;

You will be awarded cupcakes for having a total number of smiles exceeding 1,000,000,000,000,000,000, or 1 quintillion. The cupcake number is based on the total number of smiles *for all time*, which includes your previous resets. Your cupcake count is actually *set* based on the total number of smiles you have ever gained, so you will need more and more total smiles as time goes on to gain a single cupcake. The exact formula is:

Cupcakes = ![formula](https://cloud.githubusercontent.com/assets/3387013/8015380/dbdb2446-0b8c-11e5-9278-bb4ec531e178.png)

Where x is the total number of smiles over all resets. The reset dialog box will tell you how many cupcakes you will get by resetting. Each Cupcake gives you a flat 0.5% bonus to your SPS, applied after [[all other bonuses|Upgrades]].
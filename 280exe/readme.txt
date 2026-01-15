I find that some of the ways to manipulate corner weights to be a bit counter intuitive.

Field 19 which is labeled "Weight Balance", shows the percentage of weight of the back half of the car.

Field 12 which is labeled "Fuel Tank Location" is a weight that seems to change depending on the car weight and the -1.95 is not from the front or even the middle of the car. So I'm going to call it just a weight to change the weight balance. So I've used it in these csvs for plus /minus field 19. To test you can do the "gas tank test" of putting it back till the front wheels lift of and then do the same with putting it to the front till the rear wheels lift of. That should show it not being equal placement. Changing car weight also seems to change the weight as well, if you change the weight to 3600 lbs you would have to change the the weight percentage away from whatever end field 12 is at to balance. Test for yourself to see how it works.

Field 8 and 9 I think really are just straight up weight shenanigans.

So I decided to make a base csv to run tests against. This it not trying to be anything NASCAR this just generic stock car.

So I zeroed out the weight and set everything to even corner weights.

This is the first exe.

Using field 19 and 12 I made 2 more exes, that while the garage settings still show a balanced car the csv shows what is happening.

Now as for what is in the exe csvs.

Field 3 and 4 I set to a generic 2800 lb race car as I am not really fond of the 3600 lb station wagons :) This is NOT NASCAR. I would have went lighter but I did not want to make too big of a jump.

Field 5,6 and 7 are just numbers to make everything a little more sporty. You could probably put them back to stock if you want.

If you wanted to see an effect of field 6 and 7 set them both to 10 or -10.

Field 8 and 9 are zeroed out due to weight shenanigans.

Field 14 zeroed out till I find an effect

Field 15 set to a 104 inch wheel base for generic reasons

Field 16 and 17 are there to play with track width.

Field 18 zeroed out till I find an effect

Field 19 is in play to move the weight around.

Field 24, 25, 26 and 27 are there for testing.

Field 29 and 30 are set at 0 by MY choice and testing. If you want to test for yourself set them both at 2 (or minus 2) and drive. While it will drive like crap (it's not about the speed) you are looking for what the wheel is centered on(it gets floppy).

Field 31 is for testing.

Field  37 is the ground clearance setting I think.

Field 39 When set at 0 lets me kill the motor for that chassis so I can limit what chassis can be used used in the exe.

Field 32 33 changes caster/camber for testing. You can see the effects in replay analyzer. I may change this to 0.

Field 38 for testing

Field 40 for testing

Field 45 for testing

Field 55, 56. 57, 58 and 59 zeroed out till I find an effect.

While there are about 7 fields zeroed out, I did test them at plus 5 and minus 5 and did not really see anything as a effect so I am waiting till I see something odd so YMMV.

This like all my choices are just my opinion :)

They also have the balanced tires with a addition.

Tire Field 5a and 5b as I am still trying to understand how those numbers work in relation the front weight balance in garage settings. 

The last bit is the garage section.

Steering ratio is able to go to 1 as I am testing that.

Front and rear springs a min/max at 450 and 1600 just because symmetrical.

Added toe out to .5 as I think it helps with lower steering ratios

All the rest are there to test.

The front sway bar is maxed at 5 as when you start playing with front and left weight you can go over 100 percent front couple and that's a bit annoying.

While I think the cars are a little too easy to drive, I do think it makes them easy to be consistent when driving. I find the stock game is sometimes twitchy just for the sake of being twitchy and giving people what they expect.

So whats in the zip (rar)

4 exe's and csv files because as it turns out I did make a 3600 lb station wagon csv and exe. lol

Each exe and matching csv is in it's own folder.

See each csv for the particulars for that exe


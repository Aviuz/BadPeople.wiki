# Morality progression
Every pawn has a hidden progression bar working similar to needs system. For certain action he will advance in specified direction.

![](https://raw.githubusercontent.com/Aviuz/BadPeople/master/Images/Karma%20system.png "graph displaying concept of morality progression")

Pawn will transform if reach 100% or -100% point. Additionally progression will slowly move toward 0% point. Degradation rate is 10% every 3 days, or 100% every 30 days.

### Actions that will make pawn more moral
Action | Who is affected | Points
------ | --------------- | ------
Releasing prisoner | Every colonist | **-10%**
Being released from prison | Prisoner | **-10%**
Accepting refugee | Every colonist | **-10%**
Rescuing allies/neutrals | Rescuer | **-10%**
Gaining alliance | Every member of faction | **-10%**

### Actions that will make pawn less moral
Action | Who is affected | Points
------ | --------------- | ------
Executing Prisoner | Every colonists | 5%
Executing Prisoner | Executioner | 10%
Selling Prisoner | Pawn that made a deal | 5%
Killing relatives | Killer | 50%
Killing friends | Killer | 30%
Capturing prisoner | Prisoner | 20%
Harvesting organs | Patient | 40%
Harvesting organs | Doctor | 15%
Breaking alliance | Every member of faction | 10%
Witnessing colonist death | Witness | 3%


QuestLong Class Design

Classes: QuestLog, Quest,Sub class/struct QuestStep;

**Class QuestLog**

QuestLog Organizes all current Active Quest, handling GUI display, Static linking them to prevent loss of quest between scenes. This class is Half static so that it can handle GUI Implementation

Variables:
* -Static linkList of Quest;
* -Int TrackedQuest;
* -String Owner; //multiplayer use only

Methods:
* -Void OnGui(this class handles rending of Class UI)
* -Static Void AddQuest(Quest addTarget);

Simply Add QuestTarget to the end of the LinkList, does not check if the quest is in the list, assumes the objects calling this switch off after adding.
	* -Static Void RemoveQuest(int target)

This Method function should be called by Quest.IncrementObjective or a sub function of that function
If TrackedQuest is above or at Target, move it or reset it.
	* -Public Quest GetQuest(Int target);

Return the Quest of the index in the List, for GUI and for finding Quest Objectives for Scripts, though Scripts can assume a Quest is in the QuestLog if acceptable
	* -Public Quest GetCurrentQuest();

Return the Quest of the Currently Tracked Quest, GUI Function,Just calls GetQuest(TrackedQuest); 
	* -Public Int FindQuest(String name);

Returns The Quest matching the String Name location in the List.


**Class Quest**

this class handles the creation of Quest, this is a non-static class that will have multiple instances, Implementation a Quest is attack to an object that adds it to the QuestLng on interaction, passing it from a instance of a scene to a static log; The Game Object holding the QuestLog should be a prefab that is passed through reference in a script;

Variables:
	* -String QuestName;
* 	-LinkList of QuestTarget;
* 	-Int QuestStep;
Methods:
	* -Public void addQuestTarget(); --should almost never be used accept for dynamic quest
* 	-Public Int GetQuestStep();

qetQuestStep organizes collection stages to prevent picking up item before need
	
*         -Public string GetQuestString();
* 	-Public QuestTarget.QuestType getQuestType();
* 	-Public int getQuestValue(QuestType qtype);
* 	-Public int CheckInventory(); 

Method for any quest flag to use inventory items, this project will not use it currently future planning
	
*         -Public IncrementObjective(int value);
* 	-Public IncrementObjective(int value, int target);

Main function of Quest is IncrementObjective, handles moving forward in the Linklist and Completion of it; Called by Objects. Assumes Increment is Called for the Current QuestSTep, objects should test to see if this is true, not this class;

Second construction is for collection that can be done out of order; called by Objects. Target Specifiy which quest Step.

To remove Quest Completion simply decrement by negative value, floor is zero.




**Class QuestTarget** – this is a struct, but a class to be used in inspector while a struct cannot be
	
-Enum QuestTtype;
* 	-QuestType type;
* 	-String QuestText;
* 	-Int objective;
* 	-int objectiveTarget;

Example a get to point has 1 as objective target, A collect quest has 10(abitary number for this). Quest should check this to move to the next stage; Enum QuestTYpe can be define anywhere, it is irrevelent what class it is in.

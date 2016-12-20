## Dialogue Content
Dialogue content is what is displayed in the dialogue panel. Each chunk of dialogue content should be on a separate line in the script. It should be formatted in the form `ACTOR:SPEECH`

**Examples:**  
```
Admiral: I endorse this product 
Pirate: I like pineapples 
```
##Actions
Actions are used to trigger functionality within the game. They should be in the form `<<ACTION|PARAM1|PARAM2|...>>`  

**Examples**  
```
Admiral: It's a trap! <<encounter|ambush|bio>>  
Ship: Let's do a scan! <<scan>>
``` 

**Common uses**  
* `<<encounter|TYPE|FACTION>>` - Start an encounter  
   - TYPE must be one of fixed number supported  
   - FACTION must be one defined in the galaxy config  
* `<<minigame>>` - Start the minigame    
* `<<exit>> <<quit>> <<fin>> <<close>>` - Exit the dialogue   
* `<<reward|AMOUNT>>` - Reward the player  
   - AMOUNT must be a positive number  
* `<<pay|AMOUNT>>` - Charge the player  
   - AMOUNT must be a positive number  

##Goto nodes
You can tell the dialogue to transition to another node in the tree my using the following `[[NodeName]]`. 
When that node finishes (and exit hasn't been triggered) the dialogue will continue from the previous node.

**Examples**  
```
(Start Node)
Ship: Hello Admiral [[AdmiralReply]]  
Ship: Bye Bye!  
``` 
```
(AdmiralReply Node)
Admiral: Why hello ship!
```

---The above with output dialogue in the following order---  
```
Ship: Hello Admiral!  
Admiral: Why hello ship!  
Ship: Bye bye!  
```

##Options
You may wish to give the player options from time to time this can be achieved by using the `->` operator.
The operator indicates an option to be assigned to the above text, therefore it must have the same indentation 

**Example**
```
Ship: Would you like come cake?  
->Yes  
    Ship: Yay!
->No  
    Ship: Awwww, that's a shame
```

##Randomisation
You can randomise any number consecutive of lines with the same indentation using `%` at the start of a line

**Example**
```
%Admiral: I think I'll have tea today
    Ship: Yay tea!
%Admiral: I think I'll have coffee today
    Ship: Yay coffee!
```
Could either output
```
Admiral: I think I'll have tea today
Ship: Yay tea!
```
or
```
Admiral: I think I'll have coffee today
Ship: Yay coffee!
``` 
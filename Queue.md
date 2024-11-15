# Base command
## Description
Base queue command, shows the queue with that name.  
`The words "queue" bellow this are just an example of a queue name`
## Usage
$queue

# Add
### Description
Adds item(s) to the queue (can be multiple) - staff only
### Usage
$queue add (name[])

# Complete
### Description
Move item(s) to queue's completed list (can be multiple) - staff only
## Usage
$queue complete (name[])

# Remove
### Description
removes item(s) to the queue (can be multiple) - staff only
## Usage
$queue remove (name[])

# Clear
### Description
Removes all items of the queue (has confirmation) - staff only
### Usage
$queue clear

# Reset
### Description
Removes all items of both the queue and completed list (full clear) (has confirmation) - staff only
### Usage
$queue reset

# Attach Reward
### Description
Links custom reward of the channel to a queue (for automatic adds or completion/removal of items of the queue).  
The channel owner needs to access [Botijela's Panel](https://www.botijela.brejelinha.net/) to give rewards permissions to the bot  
If problems, contact Brejelinha for help, at discord or twitch's whisper (both @Brejelinha)
### Usage
$queue attachReward (reward name)
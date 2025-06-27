# Base command
## Description
<img src="https://github.com/brejelinha/botijela-docs/blob/master/assets/eua.png" height="15px"> Base queue command, shows the queue with that name.  
`The words "$queue" in this page are just an example of a queue name`

<img src="https://github.com/brejelinha/botijela-docs/blob/master/assets/br.png" height="15px"> Comando base da fila, mostra a fila com o nome designado.
`As palavras "$queue" nesta página são só um exemplo de nome de uma fila`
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
<img src="https://github.com/brejelinha/botijela-docs/blob/master/assets/eua.png" height="15px"> Links custom reward of the channel to a queue (for automatic adds or completion/removal of items of the queue).  
The channel **owner** needs to access and login into [Botijela's Panel](https://botijela.up.railway.app/) to give rewards permissions to the bot  
If problems, contact Brejelinha for help, at discord or twitch's whisper (both @Brejelinha)

<img src="https://github.com/brejelinha/botijela-docs/blob/master/assets/br.png" height="15px"> Linka um resgate do canal em uma fila (para adicionar, remover e completar automaticamente baseado nos resgates feitos).
O **dono** do canal necessita acessar e fazer login no [Painel do Botijela](https://botijela.up.railway.app/) para dar permissões ao bot de leitura de seus resgates.
Se encontrar problemas, contate Brejelinha para ajuda, no discord ou sussuro da twitch (ambos @Brejelinha)

### Usage
$queue attachReward (reward name)
![Automatic Adds from redeems](https://github.com/brejelinha/botijela-docs/blob/master/assets/automatic-add.gif)
![Automatic Completion and Removal](https://github.com/brejelinha/botijela-docs/blob/master/assets/automatic-completion-removal.gif)

# List Rewards
### Description

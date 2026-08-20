> **Note:** The Botijela documentation has moved to the [Botijela dashboard](https://botijela.brejelinha.net/wiki). This wiki is kept as a historical archive.
>
---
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
$queue add (name[]) [--priority|p|furafila]

![queue-add](https://github.com/user-attachments/assets/eb6b205f-e81c-48e7-b58c-9ebe4369ccca)

### Introducing --priority
<img src="https://github.com/brejelinha/botijela-docs/blob/master/assets/eua.png" height="15px"> If parameter --priority (or --p, --p2w, --furafila) is used while adding an item to the queue, it will go into the priority queue and be shown first in the queue.  
<img src="https://github.com/brejelinha/botijela-docs/blob/master/assets/br.png" height="15px"> Se o parâmetro --priority (ou --p, --p2w, --furafila) for usado em conjunto com o add, o(s) item(ns) serão adicionados na fila prioritária e serão mostrados no começo da fila. 

![image](https://github.com/user-attachments/assets/8c4b4956-821c-432e-9663-28ac2d25228b)

# Complete
### Description
Move item(s) to queue's completed list (can be multiple) - staff only
## Usage
$queue complete (name[])

![queue-complete](https://github.com/user-attachments/assets/bcb072ee-fb5b-4326-9766-082a492518a1)

# Remove
### Description
removes item(s) to the queue (can be multiple) - staff only
## Usage
$queue remove (name[])

![queue-remove](https://github.com/user-attachments/assets/1cd30e97-506d-48ef-bd8c-6a55979a58a2)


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

<img src="https://github.com/brejelinha/botijela-docs/blob/master/assets/br.png" height="15px"> Linka um resgate do canal em uma fila (para adicionar, remover e completar itens automaticamente baseado nos resgates feitos).  
O **dono** do canal necessita acessar e fazer login no [Painel do Botijela](https://botijela.up.railway.app/) para dar permissões de leitura de seus resgates ao bot.  
Se encontrar problemas, contate Brejelinha para ajuda, no discord ou sussuro da twitch (ambos @Brejelinha)

### Usage
$queue attachReward (reward name)

![queue-attachReward](https://github.com/user-attachments/assets/f6cb41f6-d14f-4608-8d2c-bad921f73bf8)

| ![automatic-add](https://github.com/user-attachments/assets/e1e7b809-55cf-4a03-9883-4270da8a4537) | ![automatic-completion-removal](https://github.com/user-attachments/assets/8d67cce6-38f2-49c6-8516-6611d45bbc60) |
|---|---|

# List Rewards
### Description
Lists the rewards connected to a queue
### Usage
$queue listRewards

![queue-list-rewards](https://github.com/user-attachments/assets/95db2db2-1551-4db9-a491-d5eea3c8d56f)


# Remove Reward
### Description
Use the index of a reward shown at listRewards to dettach it from the queue
### Usage 
$queue removeReward (reward index)

![queue-remove-reward](https://github.com/user-attachments/assets/f25974d8-d6eb-4437-84e3-962e180b44a2)


# Setup
## C->S
### token
Specify game token

*token:b1efc8aaeba0757eec09a2f00c3b4ccf*
### deck
Specify deck ID to play with

*deck:7*

## S->C
### gamestart
Game starting, specifies starting info

*gamestart:{"board":"default"}*

# Ingame
## S->C
### sync
Updates squads and your items

*sync:{"yourGuys":[{"id":"oddball","health":1},{"id":"oddel","health":1,"enchantments":[{id:"porseh"}]},<...>],"enemies":[<...>],"yourCards":[{"id":"oddman"}],"enemyCardCount":4}*
Welcome to the cz_starterpack wiki!

1.0 How to add other items.
To add/delete items from this list you need to go client.lua and starterpack.lua and change in this code, items codes.
Example:

RegisterNetEvent('givePlayerItem')
AddEventHandler('givePlayerItem', function(itemName, amount, equip, holster)
    TriggerServertEvent('givePlayerItem', playerId, 'phone', 1, true, true) 
    TriggerServerEvent('givePlayerItem', playerId, 'bread', 10) 
    TriggerServerEvent('givePlayerItem', playerId, 'water', 10) 
end)

to:

RegisterNetEvent('givePlayerItem')
AddEventHandler('givePlayerItem', function(itemName, amount)
    TriggerServertEvent('givePlayerItem', playerId, 'burek', 10) 
    TriggerServerEvent('givePlayerItem', playerId, 'kebab', 10) 
    TriggerServerEvent('givePlayerItem', playerId, 'voda', 10) 
end)

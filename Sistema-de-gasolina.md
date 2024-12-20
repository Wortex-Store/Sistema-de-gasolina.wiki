# Sistema de gasolina

🔗 **Aqui você irá encontrar todas as exports disponíveis no sistema de gasolina!**


### wortex_gasolina

```lua

-- Apenas server-side

exports['wortex_gasolina']:setGasolina( veh, value ) -- setar o valor de gasolina de um veiculo, value deve ser sempre numerico acima de 0.


-- Exemplo de uso:

addCommandHandler('gas', function (player, _, value)
    if not tonumber(value) or tonumber(value) < 0 then return end
    local veh = getPedOccupiedVehicle(player)
    if not isElement(veh) then return end 
    exports['wortex_gasolina']:setGasolina( veh, value )
end)
```


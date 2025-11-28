-- Server-side combat system
-- Handles: melee attacks, combos, knockback, abilities, cooldowns, hit detection, server-authoritative damage

-- CONFIGURATION
local CONFIG = {
    HitRange = 6,                      -- Default distance melee attacks can reach
    HitBoxSize = Vector3.new(4,4,4),   -- Size of the region used for melee hit detection
    ComboResetTime = 1.2,              -- Time before a combo resets
    DefaultDamage = 20,                -- Fallback damage if weapon doesn't specify
    CriticalChance = 0.08,             -- 8% chance to deal critical damage
    CriticalMultiplier = 1.6,          -- Critical damage multiplier
    KnockbackForce = 30,               -- Force applied to targets when hit
    AbilityFolderName = "CombatAbilities" -- Folder in ServerStorage for storing abilities
}

-- SERVICES
local Players = game:GetService("Players")                 -- Player management
local ReplicatedStorage = game:GetService("ReplicatedStorage") -- For RemoteEvents
local ServerStorage = game:GetService("ServerStorage")     -- Optional storage for abilities
local Debris = game:GetService("Debris")                   -- Automatic cleanup of temporary objects (e.g., knockback)
local RunService = game:GetService("RunService")           -- For server loops

-- REMOTE EVENTS
-- These handle communication between client and server
local function getOrCreateRemote(name)
    local remote = ReplicatedStorage:FindFirstChild(name)
    if not remote then
        remote = Instance.new("RemoteEvent")
        remote.Name = name
        remote.Parent = ReplicatedStorage
    end
    return remote
end

local Combat_Remote = getOrCreateRemote("Combat_Remote")   -- Client -> Server: melee attacks, equip/unequip
local Combat_Event = getOrCreateRemote("Combat_Event")     -- Server -> Client: VFX, hit feedback, crits
local Ability_Remote = getOrCreateRemote("Ability_Remote") -- Client -> Server: ability usage

-- UTILITY FUNCTIONS
-- Checks if a model is a valid player character
local function isValidCharacter(char)
    return char and char.Parent and char:FindFirstChild("Humanoid") and char:FindFirstChild("HumanoidRootPart")
end

-- Creates a Region3 hitbox for melee or AoE abilities
local function regionFromCenter(center, size)
    local pos = center.Position or center
    local half = size * 0.5
    return Region3.new(pos - half, pos + half)
end

-- Checks if two players are on the same team
local function isFriendly(playerA, playerB)
    if not playerA or not playerB then return false end
    return playerA.Team and playerB.Team and playerA.Team == playerB.Team
end

-- PLAYER DATA STORAGE
-- Keeps track of combo counters, cooldowns, and equipped weapons
local playerData = {} -- [player] = {combo, lastAttackTime, cooldowns, equippedWeapon}
local function ensurePlayerData(player)
    if not playerData[player] then
        playerData[player] = {
            combo = 0,              -- Current combo count
            lastAttackTime = 0,     -- Last attack timestamp
            cooldowns = {},         -- Ability cooldowns
            equippedWeapon = nil    -- Current weapon
        }
    end
    return playerData[player]
end

-- WEAPONS REGISTRY
-- Define weapons with stats and effects
local Weapons = {}

-- Katana example
Weapons["Katana"] = {
    Range = 5,                          -- Melee distance
    Damage = 22,                        -- Base damage
    ComboCount = 3,                      -- Max combo steps
    Animations = {"rbxassetid://0","rbxassetid://0","rbxassetid://0"}, -- Attack animations
    Cooldown = 0.18,                     -- Minimum time between attacks
    Knockback = 20,                       -- Knockback applied to target
    OnHit = function(attacker, target, context) 
        -- Optional custom logic on hit
        -- Context contains: damage, hitPart, etc.
    end
}

Weapons["HeavyAxe"] = {
    Range = 6.5,
    Damage = 36,
    ComboCount = 2,
    Animations = {"rbxassetid://0","rbxassetid://0"},
    Cooldown = 0.8,
    Knockback = 40,
    OnHit = function() end
}

-- ABILITIES REGISTRY
-- Define special abilities with cast times, cooldowns, and effects
local Abilities = {}

Abilities["DashStrike"] = {
    Cooldown = 6,         -- Ability cooldown in seconds
    CastTime = 0.18,      -- Delay before ability executes
    Range = 8,            -- Effective range
    Damage = 45,          -- Damage dealt
    OnCast = function(player, data)
        -- Main ability logic: sweep forward and hit first enemy
        local char = player.Character
        if not isValidCharacter(char) then return end
        local hrp = char:FindFirstChild("HumanoidRootPart")
        if not hrp then return end

        local forward = hrp.CFrame.LookVector
        local startPos = hrp.Position + forward * 2
        local region = regionFromCenter(Vector3.new(startPos.X,startPos.Y+2,startPos.Z), Vector3.new(4,4,CONFIG.HitBoxSize.Z+2))
        local parts = workspace:FindPartsInRegion3WithIgnoreList(region, {char}, 50)

        for _, part in ipairs(parts) do
            local target = part:FindFirstAncestorWhichIsA("Model")
            if target and isValidCharacter(target) and target ~= char then
                local hum = target:FindFirstChildOfClass("Humanoid")
                if hum and hum.Health > 0 then
                    hum:TakeDamage(Abilities["DashStrike"].Damage)
                    -- Notify client about hit (VFX/UI)
                    Combat_Event:FireClient(player, {event="hitConfirm", target=target.Name, damage=Abilities["DashStrike"].Damage})
                    break -- Only hit first enemy
                end
            end
        end
    end
}

-- PROCESS MELEE ATTACKS
-- Handles combo progression, damage calculation, critical hits, knockback, and hit effects
local function processMeleeAttack(player, data)
    local pd = ensurePlayerData(player)
    local now = tick()
    local weapon = Weapons[data.weaponName]
    if not weapon then return end

    -- Rate limiting: respect weapon cooldown
    if weapon.Cooldown and pd.lastAttackTime and (now - pd.lastAttackTime) < weapon.Cooldown then return end

    -- Combo handling: reset if too much time has passed
    pd.combo = (now - pd.lastAttackTime <= CONFIG.ComboResetTime) and math.min(weapon.ComboCount, pd.combo+1) or 1
    pd.lastAttackTime = now
    pd.equippedWeapon = data.weaponName

    local char = player.Character
    if not isValidCharacter(char) then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end

    -- Calculate attack region in front of player
    local origin = data.originCFrame or hrp.CFrame
    local forward = origin.LookVector
    local center = origin.Position + forward * (weapon.Range or CONFIG.HitRange) * 0.6
    local regionSize = Vector3.new(weapon.Range or CONFIG.HitRange, weapon.Range or CONFIG.HitRange, weapon.Range or CONFIG.HitRange)
    local region = regionFromCenter(center, regionSize)

    local ignore = {char}  -- Don't hit self
    local parts = workspace:FindPartsInRegion3WithIgnoreList(region, ignore, 200)
    local hits = {}

    for _, part in ipairs(parts) do
        local target = part:FindFirstAncestorWhichIsA("Model")
        if target and target ~= char and isValidCharacter(target) then
            local hum = target:FindFirstChildOfClass("Humanoid")
            if hum and hum.Health > 0 then
                local targetPlayer = Players:GetPlayerFromCharacter(target)
                -- Skip friendly players
                if not (targetPlayer and isFriendly(player, targetPlayer)) and not hits[target] then
                    hits[target] = true

                    -- Calculate damage including combo bonus
                    local damage = math.floor((weapon.Damage or CONFIG.DefaultDamage) * (1 + (pd.combo-1)*0.12))

                    -- Critical hit check
                    if math.random() < CONFIG.CriticalChance then
                        damage = math.floor(damage*CONFIG.CriticalMultiplier)
                        Combat_Event:FireClient(player, {event="crit", target=target.Name, damage=damage})
                    end

                    -- Apply damage
                    hum:TakeDamage(damage)

                    -- Apply knockback
                    local hrpTarget = target:FindFirstChild("HumanoidRootPart")
                    if hrpTarget then
                        local bv = Instance.new("BodyVelocity")
                        bv.MaxForce = Vector3.new(1e5,1e5,1e5)
                        bv.Velocity = (hrpTarget.Position-hrp.Position).Unit*(weapon.Knockback or CONFIG.KnockbackForce) + Vector3.new(0,8,0)
                        bv.Parent = hrpTarget
                        Debris:AddItem(bv,0.18)
                    end

                    -- Call weapon-specific OnHit function
                    if weapon.OnHit then pcall(function() weapon.OnHit(player,target,{damage=damage,hitPart=part}) end) end

                    -- Notify client for hit effects
                    Combat_Event:FireClient(player,{event="hit",target=target.Name,damage=damage,position=part.Position})
                end
            end
        end
    end
end

-- PROCESS ABILITIES
-- Handles ability cast, cooldown, AoE hits, and notifications to client
local function processAbilityCast(player,key,data)
    local ability = Abilities[key]
    if not ability then return end
    local pd = ensurePlayerData(player)
    local now = tick()

    -- Check cooldown
    local cd = pd.cooldowns[key] or 0
    if now < cd then
        Combat_Event:FireClient(player,{event="abilityCooldown",ability=key,readyAt=cd})
        return
    end

    pd.cooldowns[key] = now + (ability.Cooldown or 1)

    -- Support cast time
    local castTime = ability.CastTime or 0
    if castTime > 0 then
        Combat_Event:FireClient(player,{event="abilityStart",ability=key,castTime=castTime})
        delay(castTime,function()
            if ability.OnCast then pcall(function() ability.OnCast(player,data) end) end
            Combat_Event:FireClient(player,{event="abilityEnd",ability=key})
        end)
    else
        if ability.OnCast then pcall(function() ability.OnCast(player,data) end) end
    end
end

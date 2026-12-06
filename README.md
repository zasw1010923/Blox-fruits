repeat task.wait(0.05) until game:IsLoaded()

if _G.KANLINNIA_CLEANUP then
    pcall(_G.KANLINNIA_CLEANUP)
    task.wait(0.15)
end

local SCRIPT_VERSION = "V2.20"
local SCRIPT_TITLE = "KANLINNIA hubX 喜蝦 " .. SCRIPT_VERSION

--// 載入官方 Rayfield Gen2
local Rayfield = loadstring(game:HttpGet("https://sirius.menu/gen2"))()

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local TweenService = game:GetService("TweenService")
local Lighting = game:GetService("Lighting")
local CollectionService = game:GetService("CollectionService")
local VirtualUser = game:GetService("VirtualUser")
local CoreGui = game:GetService("CoreGui")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
local Camera = Workspace.CurrentCamera
local EnemiesFolder = Workspace:WaitForChild("Enemies")
local WorldOrigin = Workspace:WaitForChild("_WorldOrigin")
local Remotes = ReplicatedStorage:WaitForChild("Remotes")
local CommF_ = Remotes:WaitForChild("CommF_")
local CommE = Remotes:FindFirstChild("CommE")
local Modules = ReplicatedStorage:WaitForChild("Modules")
local NetModule = Modules:WaitForChild("Net")
local RegisterAttack = NetModule:WaitForChild("RE/RegisterAttack")
local RegisterHit = NetModule:WaitForChild("RE/RegisterHit")

local placeId = game.PlaceId
local Sea1 = (placeId == 2753915549 or placeId == 85211729168715)
local Sea2 = (placeId == 4442272183 or placeId == 79091703265657)
local Sea3 = (placeId == 7449423635 or placeId == 100117331123089)

local WeaponMap = {
    ["格鬥拳法 (Melee)"] = "Melee",
    ["劍術 (Sword)"] = "Sword",
    ["惡魔果實 (Blox Fruit)"] = "Blox Fruit",
    ["槍械 (Gun)"] = "Gun"
}

local StatMap = {
    ["近戰 (Melee)"] = "Melee",
    ["防禦 (Defense)"] = "Defense",
    ["刀劍 (Sword)"] = "Sword",
    ["槍砲 (Gun)"] = "Gun",
    ["惡魔果實 (Demon Fruit)"] = "Demon Fruit"
}

local ChipMap = {
    ["火焰晶片 (Flame)"] = "Flame",
    ["冰凍晶片 (Ice)"] = "Ice",
    ["震震晶片 (Quake)"] = "Quake",
    ["閃光晶片 (Light)"] = "Light",
    ["黑暗晶片 (Dark)"] = "Dark",
    ["蜘蛛晶片 (Spider)"] = "Spider",
    ["響雷晶片 (Rumble)"] = "Rumble",
    ["岩漿晶片 (Magma)"] = "Magma",
    ["大佛晶片 (Buddha)"] = "Buddha",
    ["砂礫晶片 (Sand)"] = "Sand",
    ["不死鳥晶片 (Phoenix)"] = "Phoenix",
    ["糯米/麵團晶片 (Dough)"] = "Dough"
}

local BoatMap = {
    ["守護者號 (Guardian)"] = "Guardian",
    ["海賊大帆船 (PirateGrandBrigade)"] = "PirateGrandBrigade",
    ["哨兵號 (Sentinel)"] = "Sentinel",
    ["海賊雙桅船 (PirateBrigade)"] = "PirateBrigade",
    ["執法者號 (Enforcer)"] = "Enforcer",
    ["奇蹟號 (Miracle)"] = "Miracle"
}

local BaitMap = {
    ["基礎魚餌 (Basic Bait)"] = "Basic Bait",
    ["海帶魚餌 (Kelp Bait)"] = "Kelp Bait",
    ["優質魚餌 (Good Bait)"] = "Good Bait",
    ["寒冰魚餌 (Frozen Bait)"] = "Frozen Bait",
    ["深海魚餌 (Abyssal Bait)"] = "Abyssal Bait"
}

local Config = {
    WeaponTool = "Melee",
    TweenSpeed = 300,
    FarmDistance = 6,
    BringMob = true,
    BringRadius = 350,
    AutoPunch = true,
    FastAttack = true,
    AutoSkill = true,
    SkillZ = true,
    SkillX = true,
    SkillC = true,
    AutoHaki = true,
    AutoKen = false,
    AutoFarmLevel = false,
    AutoFarmNearest = false,
    AutoFarmMastery = false,
    MasteryHealthPct = 25,
    AutoCollectChest = false,
    ChooseBoss = "",
    AutoAttackBoss = false,
    AutoAttackAllBoss = false,
    ChooseMaterial = "",
    AutoFarmMaterial = false,
    AutoFarmBones = false,
    AutoCakePrince = false,
    AutoDoughKingPrep = false,
    AutoPhoenixPrep = false,
    AutoEliteHunter = false,
    AutoPiratesSea = false,
    AutoFactory = false,
    AutoBartilo = false,
    AutoDragonDojo = false,
    AutoRainbowHaki = false,
    SelectChip = "Flame",
    AutoRaid = false,
    SelectBoat = "Guardian",
    BoatSpeed = 220,
    AutoSailSea = false,
    AutoFarmSea = false,
    AutoMirageIsland = false,
    AutoCollectAzureEmber = false,
    SelectBait = "Basic Bait",
    AutoBuyBait = true,
    AutoFishing = false,
    AutoRaceV2 = false,
    AutoRaceV3 = false,
    SelectedRaceDoor = "自動偵測當前種族 (Auto)",
    AutoRaceV4Trial = false,
    AutoRaceV4Awaken = false,
    SelectedIsland = "",
    SelectedStat = "Melee",
    AutoStats = false,
    AutoRandomFruit = false,
    AutoFindFruit = false,
    AutoStoreFruit = false,
    ESPFruit = false,
    ESPChest = false,
    ESPPlayer = false
}

local State = {
    Running = true,
    StatusText = "待機中",
    Connections = {},
    ActiveTween = nil,
    LastTweenTarget = nil,
    LastTweenTick = 0,
    Teleporting = false,
    CachedSessionID = nil,
    GCCombatController = nil,
    GCSendHits = nil,
    QuestTryCount = 0,
    LastQuestNpcName = "",
    ToggleControls = {}
}

local seaTag = Sea3 and "第三海" or (Sea2 and "第二海" or (Sea1 and "第一海" or "未知海域"))

local Window = Rayfield:CreateWindow({
    name = "KANLINNIA hubX 喜蝦",
    subtitle = SCRIPT_VERSION .. " • " .. seaTag,
    sidebarLayout = true,
    configuration = {
        enabled = true,
        folderName = "KANLINNIA_HubX",
        fileName = "Config_V220"
    }
})

--// ==========================================
--// 自動把官方縮小膠囊「Rayfield / Tap to show」改成「KANLINNIA hubX 喜蝦」
--// (已移除第三張圖的多餘藍色齒輪，完全沿用原生縮小與展開位置)
--// ==========================================
task.spawn(function()
    local guiParent = CoreGui
    pcall(function() if type(gethui) == "function" then guiParent = gethui() end end)

    local function PatchRayfieldPill(desc)
        if desc:IsA("TextLabel") then
            if desc.Text == "Rayfield" then
                desc.Text = "KANLINNIA hubX 喜蝦"
            elseif desc.Text == "Tap to show" then
                desc.Text = "點擊展開介面"
            end
        end
    end

    for _, d in ipairs(guiParent:GetDescendants()) do
        PatchRayfieldPill(d)
    end

    table.insert(State.Connections, guiParent.DescendantAdded:Connect(function(desc)
        task.defer(function()
            PatchRayfieldPill(desc)
            if desc:IsA("TextLabel") then
                desc:GetPropertyChangedSignal("Text"):Connect(function()
                    PatchRayfieldPill(desc)
                end)
            end
        end)
    end))
end)

local function Notify(title, content, duration)
    Rayfield:Notify({
        title = title or SCRIPT_TITLE,
        content = content or "",
        duration = duration or 3.5
    })
end

local function SetStatus(txt)
    State.StatusText = txt
end

--// 戰鬥 Hook 掃描
local function ScanCombatHooks()
    if type(getgc) == "function" then
        pcall(function()
            for _, obj in ipairs(getgc(true)) do
                if type(obj) == "table" and rawget(obj, "activeController") and type(rawget(obj, "activeController")) == "table" then
                    State.GCCombatController = rawget(obj, "activeController")
                elseif type(obj) == "table" and rawget(obj, "blades") and rawget(obj, "hitboxMagnitude") then
                    State.GCCombatController = obj
                elseif type(obj) == "function" and type(getinfo) == "function" then
                    local info = getinfo(obj)
                    if info and info.name == "SendHitsToServer" then
                        State.GCSendHits = obj
                    end
                end
            end
        end)
    end
    if not State.GCSendHits and type(getrenv) == "function" then
        pcall(function()
            local fn = getrenv()._G.SendHitsToServer
            if type(fn) == "function" then
                State.GCSendHits = fn
            end
        end)
    end
end
ScanCombatHooks()

local function SafeInvoke(...)
    local args = { ... }
    task.spawn(function()
        pcall(function()
            CommF_:InvokeServer(table.unpack(args))
        end)
    end)
end

local function SyncInvoke(...)
    local args = { ... }
    local ok, res = pcall(function()
        return CommF_:InvokeServer(table.unpack(args))
    end)
    return ok, res
end

local function GetHRP()
    local char = LocalPlayer.Character
    return char and char:FindFirstChild("HumanoidRootPart")
end

local function IsAlive(model)
    if not model or not model.Parent then return false end
    if model:FindFirstChildOfClass("ForceField") then return false end
    local hum = model:FindFirstChildOfClass("Humanoid")
    local hrp = model:FindFirstChild("HumanoidRootPart") or model.PrimaryPart or model:FindFirstChildWhichIsA("BasePart")
    if hum then
        return hrp ~= nil and hum.Health > 0
    end
    return false
end

local function GetModelPart(model)
    if not model then return nil end
    return model:FindFirstChild("HumanoidRootPart") or model.PrimaryPart or model:FindFirstChildWhichIsA("BasePart")
end

local function GetDistance(pos)
    local hrp = GetHRP()
    if not hrp or not pos then return math.huge end
    local targetVec = (typeof(pos) == "CFrame") and pos.Position or pos
    return (hrp.Position - targetVec).Magnitude
end

local function TouchPart(targetPart)
    local hrp = GetHRP()
    if not hrp or not targetPart or not targetPart:IsA("BasePart") then return end
    hrp.CFrame = targetPart.CFrame
    if type(firetouchinterest) == "function" then
        pcall(function()
            firetouchinterest(hrp, targetPart, 0)
            task.wait(0.03)
            firetouchinterest(hrp, targetPart, 1)
        end)
    end
end

--// 自動觸發周遭 NPC 對話或按鍵 (ProximityPrompt + ClickDetector)
local function InteractNearbyObjects(radius)
    local hrp = GetHRP()
    if not hrp then return end
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if obj:IsA("ProximityPrompt") and type(fireproximityprompt) == "function" then
            local p = obj.Parent
            local pos = p and (p:IsA("BasePart") and p.Position or (p:IsA("Model") and GetModelPart(p) and GetModelPart(p).Position))
            if pos and (pos - hrp.Position).Magnitude <= radius then
                pcall(fireproximityprompt, obj)
            end
        elseif obj:IsA("ClickDetector") and type(fireclickdetector) == "function" then
            local p = obj.Parent
            local pos = p and (p:IsA("BasePart") and p.Position or (p:IsA("Model") and GetModelPart(p) and GetModelPart(p).Position))
            if pos and (pos - hrp.Position).Magnitude <= radius then
                pcall(fireclickdetector, obj)
            end
        end
    end
end

--// 若跳出遊戲內 NPC 對話框，自動點擊對話選項按鈕 (Option1 / Dialogue)
local function ClickDialogueOptionIfVisible()
    local mainGui = PlayerGui:FindFirstChild("Main")
    if not mainGui then return end
    local dialogue = mainGui:FindFirstChild("Dialogue")
    if dialogue and dialogue.Visible then
        for _, btn in ipairs(dialogue:GetDescendants()) do
            if btn:IsA("TextButton") and btn.Visible and (btn.Name:find("Option") or btn.Name == "Accept" or btn.Name == "Next") then
                if type(firesignal) == "function" then
                    pcall(firesignal, btn.MouseButton1Click)
                    pcall(firesignal, btn.Activated)
                end
            end
        end
    end
end

local function SetAntiGravity(enable)
    local char = LocalPlayer.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    local bv = hrp:FindFirstChild("KANLINNIA_AntiGrav")
    if enable then
        if not bv then
            bv = Instance.new("BodyVelocity")
            bv.Name = "KANLINNIA_AntiGrav"
            bv.MaxForce = Vector3.new(100000, 100000, 100000)
            bv.Velocity = Vector3.zero
            bv.Parent = hrp
        end
        for _, part in ipairs(char:GetDescendants()) do
            if part:IsA("BasePart") and part.CanCollide then
                part.CanCollide = false
            end
        end
    else
        if bv then bv:Destroy() end
    end
end

local function CleanBoatPhysics()
    local boats = Workspace:FindFirstChild("Boats")
    if not boats then return end
    for _, boat in ipairs(boats:GetChildren()) do
        local seat = boat:FindFirstChildWhichIsA("VehicleSeat", true)
        if seat then
            local bv = seat:FindFirstChild("KANLINNIA_BoatDrive")
            if bv then bv:Destroy() end
            local bg = seat:FindFirstChild("KANLINNIA_BoatGyro")
            if bg then bg:Destroy() end
        end
    end
end

local function StopTween()
    if State.ActiveTween then
        pcall(function() State.ActiveTween:Cancel() end)
        State.ActiveTween = nil
    end
    State.LastTweenTarget = nil
    State.Teleporting = false
    SetAntiGravity(false)
    CleanBoatPhysics()
    local hrp = GetHRP()
    if hrp then
        hrp.AssemblyLinearVelocity = Vector3.zero
        hrp.AssemblyAngularVelocity = Vector3.zero
    end
end

local function SetToggleState(key, val)
    Config[key] = val
    local ctrl = State.ToggleControls[key]
    if ctrl and type(ctrl.Set) == "function" then
        pcall(function() ctrl:Set(val) end)
    end
end

local function StopAllAutomation()
    local combatToggles = {
        AutoPunch = true, FastAttack = true, AutoSkill = true,
        SkillZ = true, SkillX = true, SkillC = true,
        AutoHaki = true, BringMob = true, AutoBuyBait = true
    }
    for k, v in pairs(Config) do
        if type(v) == "boolean" and not combatToggles[k] then
            SetToggleState(k, false)
        end
    end
    StopTween()
    SetStatus("已緊急停止全部自動化")
    Notify(SCRIPT_TITLE, "已關閉所有自動農怪、副本與駕船開關！", 3)
end

local function FindNearestPortal(targetPos)
    local portals = {}
    if Sea3 then
        portals = {
            Vector3.new(-5058.77, 314.51, -3155.88),
            Vector3.new(5756.83, 610.42, -253.92),
            Vector3.new(-12463.87, 374.91, -7523.77),
            Vector3.new(28282.57, 14896.85, 105.10)
        }
    elseif Sea2 then
        portals = {
            Vector3.new(-288.46, 306.13, 597.99),
            Vector3.new(2284.91, 15.15, 905.48),
            Vector3.new(923.21, 126.97, 32852.83),
            Vector3.new(-6508.55, 89.03, -132.83)
        }
    elseif Sea1 then
        portals = {
            Vector3.new(-7894.62, 5545.49, -380.24),
            Vector3.new(-4607.82, 872.54, -1667.55),
            Vector3.new(61163.85, 11.75, 1819.78),
            Vector3.new(3876.28, 35.10, -1939.32)
        }
    end
    local hrp = GetHRP()
    if not hrp or #portals == 0 then return nil end
    local currentDist = (hrp.Position - targetPos).Magnitude
    local bestPortal = nil
    local bestDist = math.huge
    for _, portalPos in ipairs(portals) do
        local d = (portalPos - targetPos).Magnitude
        if d < bestDist then
            bestDist = d
            bestPortal = portalPos
        end
    end
    if bestPortal and (bestDist + 300 < currentDist) then
        return bestPortal
    end
    return nil
end

local function TweenTo(targetCFrame, customSpeed)
    local hrp = GetHRP()
    if not hrp or not targetCFrame then return end
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if hum and hum.Health <= 0 then return end
    if hum and hum.Sit then hum.Sit = false end

    local targetPos = targetCFrame.Position
    if targetPos.Y < -500 or targetPos.Magnitude > 120000 then return end

    local dist = (hrp.Position - targetPos).Magnitude
    SetAntiGravity(true)

    if dist <= 18 then
        if State.ActiveTween then
            pcall(function() State.ActiveTween:Cancel() end)
            State.ActiveTween = nil
        end
        hrp.CFrame = targetCFrame
        hrp.AssemblyLinearVelocity = Vector3.zero
        return
    end

    if not State.Teleporting and dist > 1600 then
        local portal = FindNearestPortal(targetPos)
        if portal then
            State.Teleporting = true
            if State.ActiveTween then
                pcall(function() State.ActiveTween:Cancel() end)
                State.ActiveTween = nil
            end
            SafeInvoke("requestEntrance", portal)
            task.delay(1.0, function() State.Teleporting = false end)
            return
        end
    end

    local now = tick()
    if State.ActiveTween and State.LastTweenTarget then
        if (State.LastTweenTarget - targetPos).Magnitude < 5 and (now - State.LastTweenTick) < 0.25 then
            return
        end
    end
    if State.ActiveTween then
        pcall(function() State.ActiveTween:Cancel() end)
    end

    local speed = math.clamp(tonumber(customSpeed) or tonumber(Config.TweenSpeed) or 300, 60, 450)
    local duration = math.max(0.05, dist / speed)
    State.LastTweenTarget = targetPos
    State.LastTweenTick = now

    local tween = TweenService:Create(hrp, TweenInfo.new(duration, Enum.EasingStyle.Linear), { CFrame = targetCFrame })
    State.ActiveTween = tween
    tween.Completed:Connect(function()
        if State.ActiveTween == tween then
            State.ActiveTween = nil
            State.LastTweenTarget = nil
        end
    end)
    tween:Play()
end

table.insert(State.Connections, LocalPlayer.Idled:Connect(function()
    pcall(function()
        VirtualUser:CaptureController()
        VirtualUser:ClickButton2(Vector2.new())
    end)
end))

table.insert(State.Connections, LocalPlayer.CharacterAdded:Connect(function()
    task.wait(0.8)
    State.CachedSessionID = nil
    State.QuestTryCount = 0
    ScanCombatHooks()
    StopTween()
end))

local function ResolveHitSessionID()
    if State.CachedSessionID and #State.CachedSessionID >= 8 then
        return State.CachedSessionID
    end
    local userSlice = tostring(LocalPlayer.UserId):sub(2, 4)
    if State.GCSendHits and type(getupvalues) == "function" then
        local ok, sid = pcall(function()
            local upvals = getupvalues(State.GCSendHits)
            for _, v in pairs(upvals) do
                local s = tostring(v)
                if s:find("thread:") then
                    local hex = s:match("0x([0-9a-fA-F]+)") or s:sub(11, 16)
                    return userSlice .. hex:sub(-5)
                end
            end
            return nil
        end)
        if ok and sid and #sid >= 8 then
            State.CachedSessionID = sid
            return sid
        end
    end
    local rawThread = tostring(coroutine.running())
    local hexPart = rawThread:match("0x([0-9a-fA-F]+)") or ""
    local suffix = (#hexPart >= 5) and hexPart:sub(-5) or tostring(math.random(10000, 99999))
    State.CachedSessionID = userSlice .. suffix
    return State.CachedSessionID
end

local lastHakiTick, lastAttackTick, lastSkillTick, lastBringTick, lastHookScanTick = 0, 0, 0, 0, 0
local skillRotateIdx, fruitComboIdx = 0, 0
local vimService = nil
pcall(function() vimService = game:GetService("VirtualInputManager") end)

local function EquipWeapon(overrideType)
    local char = LocalPlayer.Character
    local backpack = LocalPlayer.Backpack
    if not char or not backpack then return nil end
    local targetType = overrideType or Config.WeaponTool or "Melee"
    local equipped = char:FindFirstChildOfClass("Tool")
    if equipped and equipped.ToolTip == targetType then return equipped end
    local hum = char:FindFirstChildOfClass("Humanoid")
    for _, tool in ipairs(backpack:GetChildren()) do
        if tool:IsA("Tool") and tool.ToolTip == targetType then
            if hum then hum:EquipTool(tool) end
            return tool
        end
    end
    return equipped
end

local function EnsureHaki()
    if not Config.AutoHaki then return end
    local char = LocalPlayer.Character
    if char and not char:FindFirstChild("HasBuso") then
        local now = tick()
        if now - lastHakiTick >= 2.5 then
            lastHakiTick = now
            SafeInvoke("Buso")
        end
    end
end

local function BringMobs(anchorEnemy, anchorCFrame)
    if not Config.BringMob or not anchorEnemy or not anchorCFrame then return end
    local now = tick()
    if now - lastBringTick < 0.12 then return end
    lastBringTick = now

    if type(sethiddenproperty) == "function" then
        pcall(sethiddenproperty, LocalPlayer, "SimulationRadius", math.huge)
        pcall(sethiddenproperty, LocalPlayer, "MaxSimulationRadius", math.huge)
    end

    local radius = tonumber(Config.BringRadius) or 350
    local anchorPos = anchorCFrame.Position
    local targetName = anchorEnemy.Name
    for _, enemy in ipairs(EnemiesFolder:GetChildren()) do
        if enemy ~= anchorEnemy and enemy.Name == targetName and IsAlive(enemy) then
            if not table.find({ "Shark", "Piranha", "Terrorshark", "Sea Beast" }, enemy.Name) then
                local eHrp = GetModelPart(enemy)
                if eHrp and (eHrp.Position - anchorPos).Magnitude <= radius then
                    eHrp.CanCollide = false
                    eHrp.CFrame = anchorCFrame
                    eHrp.AssemblyLinearVelocity = Vector3.zero
                end
            end
        end
    end
end

local function CastEnabledSkill(targetPos)
    if not Config.AutoSkill then return end
    local pool = {}
    if Config.SkillZ then table.insert(pool, { enum = Enum.KeyCode.Z, code = 0x5A }) end
    if Config.SkillX then table.insert(pool, { enum = Enum.KeyCode.X, code = 0x58 }) end
    if Config.SkillC then table.insert(pool, { enum = Enum.KeyCode.C, code = 0x43 }) end
    if #pool == 0 then return end

    skillRotateIdx = (skillRotateIdx % #pool) + 1
    local chosen = pool[skillRotateIdx]
    if Camera and targetPos then
        pcall(function() Camera.CFrame = CFrame.new(Camera.CFrame.Position, targetPos) end)
    end

    if vimService then
        pcall(function()
            vimService:SendKeyEvent(true, chosen.enum, false, game)
            task.delay(0.06, function()
                pcall(function() vimService:SendKeyEvent(false, chosen.enum, false, game) end)
            end)
        end)
    elseif type(keypress) == "function" and type(keyrelease) == "function" then
        pcall(function()
            keypress(chosen.code)
            task.delay(0.06, function() pcall(keyrelease, chosen.code) end)
        end)
    end
end

local function PerformCombatAttack(targetEnemy, overrideWeaponType, customYOffset)
    local char = LocalPlayer.Character
    local hrp = GetHRP()
    if not char or not hrp or not IsAlive(targetEnemy) then return end

    local tool = EquipWeapon(overrideWeaponType)
    EnsureHaki()
    local eHrp = GetModelPart(targetEnemy)
    if not eHrp then return end

    BringMobs(targetEnemy, eHrp.CFrame)
    local distOffset = tonumber(Config.FarmDistance) or 6
    local yOffset = customYOffset or 1.2
    local standPos = (eHrp.CFrame * CFrame.new(0, yOffset, distOffset)).Position
    local lookCFrame = CFrame.new(standPos, Vector3.new(eHrp.Position.X, standPos.Y, eHrp.Position.Z))
    TweenTo(lookCFrame)

    if (hrp.Position - eHrp.Position).Magnitude > 32 then return end
    hrp.CFrame = CFrame.new(hrp.Position, Vector3.new(eHrp.Position.X, hrp.Position.Y, eHrp.Position.Z))
    if not tool then return end

    local now = tick()
    if not State.GCCombatController and (now - lastHookScanTick >= 5.0) then
        lastHookScanTick = now
        ScanCombatHooks()
    end

    local attackInterval = Config.FastAttack and 0.085 or 0.22
    if Config.AutoPunch and (now - lastAttackTick >= attackInterval) then
        lastAttackTick = now
        pcall(function() tool:Activate() end)
        local ctrl = State.GCCombatController
        if ctrl then
            pcall(function()
                ctrl.hitboxMagnitude = 75
                ctrl.timeToNextAttack = 0
                ctrl.attacking = false
                if ctrl.increment then ctrl.increment = (ctrl.increment % 3) + 1 end
                if type(ctrl.attack) == "function" then ctrl:attack() end
            end)
        end
        local tip = tool.ToolTip
        if tip == "Blox Fruit" and tool:FindFirstChild("LeftClickRemote") then
            fruitComboIdx = (fruitComboIdx % 4) + 1
            pcall(function()
                tool.LeftClickRemote:FireServer((eHrp.Position - hrp.Position).Unit, fruitComboIdx)
            end)
        elseif tip == "Melee" or tip == "Sword" or tip == "Blox Fruit" then
            local primaryPart = targetEnemy:FindFirstChild("Head") or eHrp
            local extraHits = {}
            for _, enemy in ipairs(EnemiesFolder:GetChildren()) do
                if enemy ~= targetEnemy and IsAlive(enemy) then
                    local otherPart = enemy:FindFirstChild("Head") or GetModelPart(enemy)
                    if otherPart and (otherPart.Position - hrp.Position).Magnitude <= 50 then
                        table.insert(extraHits, { enemy, otherPart })
                    end
                end
            end
            if type(State.GCSendHits) == "function" then
                pcall(function()
                    RegisterAttack:FireServer(0)
                    State.GCSendHits(primaryPart, extraHits)
                end)
            else
                local sessionID = ResolveHitSessionID()
                pcall(function()
                    RegisterAttack:FireServer(0)
                    RegisterHit:FireServer(primaryPart, extraHits, sessionID)
                end)
            end
        end
    end

    if Config.AutoSkill and (now - lastSkillTick >= 0.75) then
        lastSkillTick = now
        CastEnabledSkill(eHrp.Position)
    end
end

local function GetActiveQuestText()
    local mainGui = PlayerGui:FindFirstChild("Main")
    if not mainGui then return nil end
    local questFrame = mainGui:FindFirstChild("Quest")
    if questFrame and questFrame.Visible then
        for _, desc in ipairs(questFrame:GetDescendants()) do
            if desc:IsA("TextLabel") and desc.Visible and desc.Text ~= "" then
                if desc.Text:find("/") or desc.Text:find("Defeat") then
                    return desc.Text
                end
            end
        end
        local titleLbl = questFrame:FindFirstChild("Container") and questFrame.Container:FindFirstChild("QuestTitle") and questFrame.Container.QuestTitle:FindFirstChild("Title")
        if titleLbl and titleLbl.Text ~= "" then
            return titleLbl.Text
        end
    end
    return nil
end

local function FindEnemyByNames(nameList, maxRange)
    local hrp = GetHRP()
    if not hrp then return nil end
    local myPos = hrp.Position
    local minDist = maxRange or math.huge
    local lookup = {}
    for _, n in ipairs(nameList) do
        lookup[n] = true
        lookup[n:lower()] = true
    end
    local best = nil
    for _, enemy in ipairs(EnemiesFolder:GetChildren()) do
        if IsAlive(enemy) then
            local clean = enemy.Name:match("^(.-)%s*%[") or enemy.Name
            if lookup[clean] or lookup[enemy.Name] or lookup[clean:lower()] then
                local part = GetModelPart(enemy)
                if part then
                    local d = (part.Position - myPos).Magnitude
                    if d < minDist then
                        minDist = d
                        best = enemy
                    end
                end
            end
        end
    end
    return best
end

local function GetSpawnPoints(mobName, fallbackCFrame)
    local list = {}
    local spawnsFolder = WorldOrigin:FindFirstChild("EnemySpawns")
    if spawnsFolder then
        for _, sp in ipairs(spawnsFolder:GetChildren()) do
            local clean = sp.Name:match("^(.-)%s*%[") or sp.Name
            if (clean == mobName or sp.Name:find(mobName, 1, true)) and sp:IsA("BasePart") then
                table.insert(list, sp.CFrame)
            end
        end
    end
    if #list == 0 and fallbackCFrame then
        table.insert(list, fallbackCFrame)
    end
    return list
end

local QuestDatabase = {
    { min = 1, max = 9, quest = "BanditQuest1", idx = 1, mob = "Bandit", npc = CFrame.new(1059.99, 16.92, 1549.28), spawn = CFrame.new(1145, 17, 1634) },
    { min = 10, max = 14, quest = "JungleQuest", idx = 1, mob = "Monkey", npc = CFrame.new(-1598.08, 35.55, 153.37), spawn = CFrame.new(-1448, 67, 11) },
    { min = 15, max = 29, quest = "JungleQuest", idx = 2, mob = "Gorilla", npc = CFrame.new(-1598.08, 35.55, 153.37), spawn = CFrame.new(-1129, 40, -525) },
    { min = 30, max = 39, quest = "BuggyQuest1", idx = 1, mob = "Pirate", npc = CFrame.new(-1141.07, 4.10, 3831.54), spawn = CFrame.new(-1103, 13, 3896) },
    { min = 40, max = 59, quest = "BuggyQuest1", idx = 2, mob = "Brute", npc = CFrame.new(-1141.07, 4.10, 3831.54), spawn = CFrame.new(-1140, 14, 4322) },
    { min = 60, max = 74, quest = "DesertQuest", idx = 1, mob = "Desert Bandit", npc = CFrame.new(894.48, 5.14, 4392.43), spawn = CFrame.new(924, 6, 4481) },
    { min = 75, max = 89, quest = "DesertQuest", idx = 2, mob = "Desert Officer", npc = CFrame.new(894.48, 5.14, 4392.43), spawn = CFrame.new(1608, 8, 4371) },
    { min = 90, max = 99, quest = "SnowQuest", idx = 1, mob = "Snow Bandit", npc = CFrame.new(1389.74, 88.15, -1298.90), spawn = CFrame.new(1354, 87, -1393) },
    { min = 100, max = 119, quest = "SnowQuest", idx = 2, mob = "Snowman", npc = CFrame.new(1389.74, 88.15, -1298.90), spawn = CFrame.new(1201, 144, -1550) },
    { min = 120, max = 149, quest = "MarineQuest2", idx = 1, mob = "Chief Petty Officer", npc = CFrame.new(-5039.58, 27.35, 4324.68), spawn = CFrame.new(-4881, 22, 4273) },
    { min = 150, max = 174, quest = "SkyQuest", idx = 1, mob = "Sky Bandit", npc = CFrame.new(-4839.53, 716.36, -2619.44), spawn = CFrame.new(-4953, 295, -2899) },
    { min = 175, max = 189, quest = "SkyQuest", idx = 2, mob = "Dark Master", npc = CFrame.new(-4839.53, 716.36, -2619.44), spawn = CFrame.new(-5259, 391, -2229) },
    { min = 190, max = 209, quest = "PrisonerQuest", idx = 1, mob = "Prisoner", npc = CFrame.new(5308.93, 1.65, 475.12), spawn = CFrame.new(5098, -0.3, 474) },
    { min = 210, max = 249, quest = "PrisonerQuest", idx = 2, mob = "Dangerous Prisoner", npc = CFrame.new(5308.93, 1.65, 475.12), spawn = CFrame.new(5654, 15, 866) },
    { min = 250, max = 274, quest = "ColosseumQuest", idx = 1, mob = "Toga Warrior", npc = CFrame.new(-1580.04, 6.35, -2986.47), spawn = CFrame.new(-1820, 51, -2740) },
    { min = 275, max = 299, quest = "ColosseumQuest", idx = 2, mob = "Gladiator", npc = CFrame.new(-1580.04, 6.35, -2986.47), spawn = CFrame.new(-1292, 56, -3339) },
    { min = 300, max = 324, quest = "MagmaQuest", idx = 1, mob = "Military Soldier", npc = CFrame.new(-5313.37, 10.95, 8515.29), spawn = CFrame.new(-5411, 11, 8454) },
    { min = 325, max = 374, quest = "MagmaQuest", idx = 2, mob = "Military Spy", npc = CFrame.new(-5313.37, 10.95, 8515.29), spawn = CFrame.new(-5802, 86, 8828) },
    { min = 375, max = 399, quest = "FishmanQuest", idx = 1, mob = "Fishman Warrior", npc = CFrame.new(61122.65, 18.49, 1569.39), spawn = CFrame.new(60878, 18, 1543) },
    { min = 400, max = 449, quest = "FishmanQuest", idx = 2, mob = "Fishman Commando", npc = CFrame.new(61122.65, 18.49, 1569.39), spawn = CFrame.new(61922, 18, 1493) },
    { min = 450, max = 474, quest = "SkyExp1Quest", idx = 1, mob = "God's Guard", npc = CFrame.new(-4721.88, 843.87, -1949.96), spawn = CFrame.new(-4710, 845, -1927) },
    { min = 475, max = 524, quest = "SkyExp1Quest", idx = 2, mob = "Shanda", npc = CFrame.new(-7859.09, 5544.19, -381.47), spawn = CFrame.new(-7678, 5566, -497) },
    { min = 525, max = 549, quest = "SkyExp2Quest", idx = 1, mob = "Royal Squad", npc = CFrame.new(-7906.81, 5634.66, -1411.99), spawn = CFrame.new(-7624, 5658, -1467) },
    { min = 550, max = 624, quest = "SkyExp2Quest", idx = 2, mob = "Royal Soldier", npc = CFrame.new(-7906.81, 5634.66, -1411.99), spawn = CFrame.new(-7836, 5645, -1790) },
    { min = 625, max = 649, quest = "FountainQuest", idx = 1, mob = "Galley Pirate", npc = CFrame.new(5259.81, 37.35, 4050.02), spawn = CFrame.new(5551, 78, 3930) },
    { min = 650, max = 699, quest = "FountainQuest", idx = 2, mob = "Galley Captain", npc = CFrame.new(5259.81, 37.35, 4050.02), spawn = CFrame.new(5441, 78, 4950) },
    { min = 700, max = 724, quest = "Area1Quest", idx = 1, mob = "Raider", npc = CFrame.new(-429.54, 71.76, 1836.18), spawn = CFrame.new(-728, 52, 2345) },
    { min = 725, max = 774, quest = "Area1Quest", idx = 2, mob = "Mercenary", npc = CFrame.new(-429.54, 71.76, 1836.18), spawn = CFrame.new(-1004, 80, 1424) },
    { min = 775, max = 799, quest = "Area2Quest", idx = 1, mob = "Swan Pirate", npc = CFrame.new(638.43, 71.76, 918.28), spawn = CFrame.new(1068, 137, 1322) },
    { min = 800, max = 874, quest = "Area2Quest", idx = 3, mob = "Factory Staff", npc = CFrame.new(632.69, 73.10, 918.66), spawn = CFrame.new(73, 81, -27) },
    { min = 875, max = 899, quest = "MarineQuest3", idx = 1, mob = "Marine Lieutenant", npc = CFrame.new(-2440.79, 71.71, -3216.06), spawn = CFrame.new(-2821, 75, -3070) },
    { min = 900, max = 949, quest = "MarineQuest3", idx = 2, mob = "Marine Captain", npc = CFrame.new(-2440.79, 71.71, -3216.06), spawn = CFrame.new(-1861, 80, -3254) },
    { min = 950, max = 974, quest = "ZombieQuest", idx = 1, mob = "Zombie", npc = CFrame.new(-5497.06, 47.59, -795.23), spawn = CFrame.new(-5657, 78, -928) },
    { min = 975, max = 999, quest = "ZombieQuest", idx = 2, mob = "Vampire", npc = CFrame.new(-5497.06, 47.59, -795.23), spawn = CFrame.new(-6037, 32, -1340) },
    { min = 1000, max = 1049, quest = "SnowMountainQuest", idx = 1, mob = "Snow Trooper", npc = CFrame.new(609.85, 400.11, -5372.25), spawn = CFrame.new(549, 427, -5563) },
    { min = 1050, max = 1099, quest = "SnowMountainQuest", idx = 2, mob = "Winter Warrior", npc = CFrame.new(609.85, 400.11, -5372.25), spawn = CFrame.new(1142, 475, -5199) },
    { min = 1100, max = 1124, quest = "IceSideQuest", idx = 1, mob = "Lab Subordinate", npc = CFrame.new(-6064.06, 15.24, -4902.97), spawn = CFrame.new(-5707, 15, -4513) },
    { min = 1125, max = 1174, quest = "IceSideQuest", idx = 2, mob = "Horned Warrior", npc = CFrame.new(-6064.06, 15.24, -4902.97), spawn = CFrame.new(-6341, 15, -5723) },
    { min = 1175, max = 1199, quest = "FireSideQuest", idx = 1, mob = "Magma Ninja", npc = CFrame.new(-5428.03, 15.06, -5299.43), spawn = CFrame.new(-5449, 76, -5808) },
    { min = 1200, max = 1249, quest = "FireSideQuest", idx = 2, mob = "Lava Pirate", npc = CFrame.new(-5428.03, 15.06, -5299.43), spawn = CFrame.new(-5213, 49, -4701) },
    { min = 1250, max = 1274, quest = "ShipQuest1", idx = 1, mob = "Ship Deckhand", npc = CFrame.new(1037.80, 125.09, 32911.60), spawn = CFrame.new(1212, 150, 33059) },
    { min = 1275, max = 1299, quest = "ShipQuest1", idx = 2, mob = "Ship Engineer", npc = CFrame.new(1037.80, 125.09, 32911.60), spawn = CFrame.new(919, 43, 32779) },
    { min = 1300, max = 1324, quest = "ShipQuest2", idx = 1, mob = "Ship Steward", npc = CFrame.new(968.80, 125.09, 33244.12), spawn = CFrame.new(919, 129, 33436) },
    { min = 1325, max = 1349, quest = "ShipQuest2", idx = 2, mob = "Ship Officer", npc = CFrame.new(968.80, 125.09, 33244.12), spawn = CFrame.new(1036, 181, 33315) },
    { min = 1350, max = 1374, quest = "FrostQuest", idx = 1, mob = "Arctic Warrior", npc = CFrame.new(5667.65, 26.79, -6486.08), spawn = CFrame.new(5966, 62, -6179) },
    { min = 1375, max = 1424, quest = "FrostQuest", idx = 2, mob = "Snow Lurker", npc = CFrame.new(5667.65, 26.79, -6486.08), spawn = CFrame.new(5407, 69, -6880) },
    { min = 1425, max = 1449, quest = "ForgottenQuest", idx = 1, mob = "Sea Soldier", npc = CFrame.new(-3054.44, 235.54, -10142.81), spawn = CFrame.new(-3028, 64, -9775) },
    { min = 1450, max = 1499, quest = "ForgottenQuest", idx = 2, mob = "Water Fighter", npc = CFrame.new(-3054.44, 235.54, -10142.81), spawn = CFrame.new(-3352, 285, -10534) },
    { min = 1500, max = 1524, quest = "PiratePortQuest", idx = 1, mob = "Pirate Millionaire", npc = CFrame.new(-290.07, 42.90, 5581.58), spawn = CFrame.new(-245, 47, 5584) },
    { min = 1525, max = 1574, quest = "PiratePortQuest", idx = 2, mob = "Pistol Billionaire", npc = CFrame.new(-290.07, 42.90, 5581.58), spawn = CFrame.new(-187, 86, 6013) },
    { min = 1575, max = 1599, quest = "DragonCrewQuest", idx = 1, mob = "Dragon Crew Warrior", npc = CFrame.new(6735.11, 126.99, -711.09), spawn = CFrame.new(6709, 52, -1139) },
    { min = 1600, max = 1624, quest = "DragonCrewQuest", idx = 2, mob = "Dragon Crew Archer", npc = CFrame.new(6735.11, 126.99, -711.09), spawn = CFrame.new(6668, 481, 329) },
    { min = 1625, max = 1649, quest = "VenomCrewQuest", idx = 1, mob = "Female Islander", npc = CFrame.new(5446.87, 601.62, 749.45), spawn = CFrame.new(4685, 735, 815) },
    { min = 1650, max = 1699, quest = "VenomCrewQuest", idx = 2, mob = "Giant Islander", npc = CFrame.new(5446.87, 601.62, 749.45), spawn = CFrame.new(4729, 590, -36) },
    { min = 1700, max = 1724, quest = "MarineTreeIsland", idx = 1, mob = "Marine Commodore", npc = CFrame.new(2180.54, 27.81, -6741.54), spawn = CFrame.new(2286, 73, -7159) },
    { min = 1725, max = 1774, quest = "MarineTreeIsland", idx = 2, mob = "Marine Rear Admiral", npc = CFrame.new(2180.54, 27.81, -6741.54), spawn = CFrame.new(3656, 160, -7001) },
    { min = 1775, max = 1799, quest = "DeepForestIsland3", idx = 1, mob = "Fishman Raider", npc = CFrame.new(-10581.65, 330.87, -8761.18), spawn = CFrame.new(-10407, 331, -8368) },
    { min = 1800, max = 1824, quest = "DeepForestIsland3", idx = 2, mob = "Fishman Captain", npc = CFrame.new(-10581.65, 330.87, -8761.18), spawn = CFrame.new(-10994, 332, -8940) },
    { min = 1825, max = 1849, quest = "DeepForestIsland", idx = 1, mob = "Forest Pirate", npc = CFrame.new(-13234.04, 331.48, -7625.40), spawn = CFrame.new(-13274, 332, -7769) },
    { min = 1850, max = 1899, quest = "DeepForestIsland", idx = 2, mob = "Mythological Pirate", npc = CFrame.new(-13234.04, 331.48, -7625.40), spawn = CFrame.new(-13680, 501, -6991) },
    { min = 1900, max = 1924, quest = "DeepForestIsland2", idx = 1, mob = "Jungle Pirate", npc = CFrame.new(-12680.38, 389.97, -9902.01), spawn = CFrame.new(-12256, 331, -10485) },
    { min = 1925, max = 1974, quest = "DeepForestIsland2", idx = 2, mob = "Musketeer Pirate", npc = CFrame.new(-12680.38, 389.97, -9902.01), spawn = CFrame.new(-13457, 391, -9859) },
    { min = 1975, max = 1999, quest = "HauntedQuest1", idx = 1, mob = "Reborn Skeleton", npc = CFrame.new(-9479.21, 141.21, 5566.09), spawn = CFrame.new(-8763, 165, 6159) },
    { min = 2000, max = 2024, quest = "HauntedQuest1", idx = 2, mob = "Living Zombie", npc = CFrame.new(-9479.21, 141.21, 5566.09), spawn = CFrame.new(-10144, 138, 5838) },
    { min = 2025, max = 2049, quest = "HauntedQuest2", idx = 1, mob = "Demonic Soul", npc = CFrame.new(-9516.99, 172.01, 6078.46), spawn = CFrame.new(-9505, 172, 6158) },
    { min = 2050, max = 2074, quest = "HauntedQuest2", idx = 2, mob = "Posessed Mummy", npc = CFrame.new(-9516.99, 172.01, 6078.46), spawn = CFrame.new(-9582, 6, 6205) },
    { min = 2075, max = 2099, quest = "NutsIslandQuest", idx = 1, mob = "Peanut Scout", npc = CFrame.new(-2104.39, 38.10, -10194.21), spawn = CFrame.new(-2143, 47, -10029) },
    { min = 2100, max = 2124, quest = "NutsIslandQuest", idx = 2, mob = "Peanut President", npc = CFrame.new(-2104.39, 38.10, -10194.21), spawn = CFrame.new(-1859, 38, -10422) },
    { min = 2125, max = 2149, quest = "IceCreamIslandQuest", idx = 1, mob = "Ice Cream Chef", npc = CFrame.new(-820.64, 65.81, -10965.79), spawn = CFrame.new(-872, 65, -10919) },
    { min = 2150, max = 2199, quest = "IceCreamIslandQuest", idx = 2, mob = "Ice Cream Commander", npc = CFrame.new(-820.64, 65.81, -10965.79), spawn = CFrame.new(-558, 112, -11290) },
    { min = 2200, max = 2224, quest = "CakeQuest1", idx = 1, mob = "Cookie Crafter", npc = CFrame.new(-2021.32, 37.79, -12028.72), spawn = CFrame.new(-2374, 37, -12125) },
    { min = 2225, max = 2249, quest = "CakeQuest1", idx = 2, mob = "Cake Guard", npc = CFrame.new(-2021.32, 37.79, -12028.72), spawn = CFrame.new(-1598, 43, -12244) },
    { min = 2250, max = 2274, quest = "CakeQuest2", idx = 1, mob = "Baking Staff", npc = CFrame.new(-1927.91, 37.79, -12842.53), spawn = CFrame.new(-1887, 77, -12998) },
    { min = 2275, max = 2299, quest = "CakeQuest2", idx = 2, mob = "Head Baker", npc = CFrame.new(-1927.91, 37.79, -12842.53), spawn = CFrame.new(-2216, 82, -12869) },
    { min = 2300, max = 2324, quest = "ChocQuest1", idx = 1, mob = "Cocoa Warrior", npc = CFrame.new(233.22, 29.87, -12201.23), spawn = CFrame.new(-21, 80, -12352) },
    { min = 2325, max = 2349, quest = "ChocQuest1", idx = 2, mob = "Chocolate Bar Battler", npc = CFrame.new(233.22, 29.87, -12201.23), spawn = CFrame.new(582, 77, -12463) },
    { min = 2350, max = 2374, quest = "ChocQuest2", idx = 1, mob = "Sweet Thief", npc = CFrame.new(150.50, 30.69, -12774.50), spawn = CFrame.new(165, 76, -12600) },
    { min = 2375, max = 2399, quest = "ChocQuest2", idx = 2, mob = "Candy Rebel", npc = CFrame.new(150.50, 30.69, -12774.50), spawn = CFrame.new(134, 77, -12876) },
    { min = 2400, max = 2424, quest = "CandyQuest1", idx = 1, mob = "Candy Pirate", npc = CFrame.new(-1150.04, 20.37, -14446.33), spawn = CFrame.new(-1310, 26, -14562) },
    { min = 2425, max = 2449, quest = "CandyQuest1", idx = 2, mob = "Snow Demon", npc = CFrame.new(-1150.04, 20.37, -14446.33), spawn = CFrame.new(-880, 71, -14538) },
    { min = 2450, max = 2474, quest = "TikiQuest1", idx = 1, mob = "Isle Outlaw", npc = CFrame.new(-16547.74, 61.13, -173.41), spawn = CFrame.new(-16442, 116, -264) },
    { min = 2475, max = 2499, quest = "TikiQuest1", idx = 2, mob = "Island Boy", npc = CFrame.new(-16547.74, 61.13, -173.41), spawn = CFrame.new(-16901, 84, -192) },
    { min = 2500, max = 2524, quest = "TikiQuest2", idx = 1, mob = "Sun-kissed Warrior", npc = CFrame.new(-16539.07, 55.68, 1051.57), spawn = CFrame.new(-16349, 86, 1004) },
    { min = 2525, max = 2549, quest = "TikiQuest2", idx = 2, mob = "Isle Champion", npc = CFrame.new(-16539.07, 55.68, 1051.57), spawn = CFrame.new(-16641, 235, 1031) },
    { min = 2550, max = 2574, quest = "TikiQuest3", idx = 1, mob = "Serpent Hunter", npc = CFrame.new(-16665.19, 104.59, 1579.69), spawn = CFrame.new(-16521, 106, 1488) },
    { min = 2575, max = 9999, quest = "TikiQuest3", idx = 2, mob = "Skull Slayer", npc = CFrame.new(-16665.19, 104.59, 1579.69), spawn = CFrame.new(-16855, 122, 1478) }
}

local function GetCurrentQuestData()
    local data = LocalPlayer:FindFirstChild("Data")
    local lvObj = data and data:FindFirstChild("Level")
    local lv = lvObj and lvObj.Value or 1
    local team = tostring(LocalPlayer.Team)
    if lv >= 1 and lv <= 9 and team == "Marines" then
        return { quest = "MarineQuest", idx = 1, mob = "Trainee", npc = CFrame.new(-2709.67, 24.52, 2104.24), spawn = CFrame.new(-2709, 24, 2104) }
    end
    local selected = QuestDatabase[1]
    for _, entry in ipairs(QuestDatabase) do
        if lv >= entry.min and lv <= entry.max then
            selected = entry
            break
        elseif lv > entry.max then
            selected = entry
        end
    end
    return selected
end

local function HasItemInInventory(itemName)
    for _, box in ipairs({ LocalPlayer.Backpack, LocalPlayer.Character }) do
        if box then
            for _, obj in ipairs(box:GetChildren()) do
                if obj.Name:lower():find(itemName:lower(), 1, true) then
                    return true
                end
            end
        end
    end
    return false
end

local function CountMaterialInData(matName)
    local ok, inv = SyncInvoke("getInventory")
    if ok and type(inv) == "table" then
        for _, item in ipairs(inv) do
            if type(item) == "table" and tostring(item.Name):find(matName, 1, true) then
                return tonumber(item.Count) or 1
            end
        end
    end
    return 0
end

--// ==========================================
--// 深度修復：覺醒副本買晶片 + 進入傳送艙並啟動按鈕
--// ==========================================
local function BuyRaidChip(chipName)
    local targetChip = chipName or Config.SelectChip or "Flame"
    local _, res1 = SyncInvoke("RaidsNpc", "Select", targetChip)
    local _, res2 = SyncInvoke("RaidsNpc", "Buy", targetChip)
    local _, res3 = SyncInvoke("BuyMicrochip", targetChip)
    return res2 or res3 or res1
end

local lastRaidActionTick = 0
local function RunAutoRaidStep()
    if Sea1 then
        SetToggleState("AutoRaid", false)
        Notify(SCRIPT_TITLE, "覺醒副本僅限第二海或第三海！", 4)
        return
    end
    local hrp = GetHRP()
    if not hrp then return end

    -- 1. 若已在副本島嶼內 (Island 1 ~ 5)，優先清怪並推進
    local locs = WorldOrigin:FindFirstChild("Locations")
    local inRaid = false
    if locs then
        for i = 1, 5 do
            local isl = locs:FindFirstChild("Island " .. i)
            if isl and (isl.Position - hrp.Position).Magnitude < 4500 then
                inRaid = true
                break
            end
        end
    end

    if inRaid then
        SetStatus("覺醒副本：清怪推進島嶼中")
        State.QuestTryCount = 0
        local nearestEnemy, minD = nil, math.huge
        for _, e in ipairs(EnemiesFolder:GetChildren()) do
            if IsAlive(e) then
                local part = GetModelPart(e)
                if part then
                    local d = (part.Position - hrp.Position).Magnitude
                    if d < minD then
                        minD = d
                        nearestEnemy = e
                    end
                end
            end
        end
        if nearestEnemy then
            PerformCombatAttack(nearestEnemy)
            return
        end
        if locs then
            for i = 5, 1, -1 do
                local isl = locs:FindFirstChild("Island " .. i)
                if isl and (isl.Position - hrp.Position).Magnitude > 140 then
                    TweenTo(isl.CFrame * CFrame.new(0, 75, 0))
                    return
                end
            end
        end
        return
    end

    -- 2. 檢查背包或手上是否有晶片；沒有則先飛向神秘科學家旁邊購買
    local hasChip = HasItemInInventory("Microchip") or HasItemInInventory("Chip")
    local sciCFrame = Sea2 and CFrame.new(-6438.73, 250.64, -4501.50) or CFrame.new(-5017.40, 314.84, -2823.01)

    if not hasChip then
        SetStatus("覺醒副本：前往神秘科學家購買晶片 (" .. Config.SelectChip .. ")")
        if GetDistance(sciCFrame) > 45 then
            TweenTo(sciCFrame)
            return
        end
        if tick() - lastRaidActionTick >= 1.8 then
            lastRaidActionTick = tick()
            task.spawn(function()
                BuyRaidChip(Config.SelectChip)
            end)
        end
        return
    end

    -- 3. 持有晶片：自動搜尋傳送艙綠色/紅色啟動按鈕與艙內地板
    SetStatus("覺醒副本：進入傳送艙並啟動按鈕")
    local targetButtonPart = nil
    local targetPadPart = nil
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if obj:IsA("BasePart") and (obj.Position - sciCFrame.Position).Magnitude <= 160 then
            if obj:FindFirstChildOfClass("ClickDetector") or obj:FindFirstChildOfClass("ProximityPrompt") then
                targetButtonPart = obj
            elseif obj.Name == "Pad" or obj.Name == "RaidPad" or obj.Name == "TeleportPad" or (obj.BrickColor == BrickColor.new("Lime green") and obj.Size.Y < 3) then
                targetPadPart = obj
            end
        end
    end

    local standCFrame = targetPadPart and (targetPadPart.CFrame * CFrame.new(0, 3.5, 0)) or sciCFrame
    if GetDistance(standCFrame) > 10 then
        TweenTo(standCFrame)
    else
        StopTween()
        SetAntiGravity(true)
        hrp.CFrame = standCFrame
        if tick() - lastRaidActionTick >= 1.0 then
            lastRaidActionTick = tick()
            SafeInvoke("RaidsNpc", "Start")
            if targetButtonPart then
                local cd = targetButtonPart:FindFirstChildOfClass("ClickDetector")
                if cd and type(fireclickdetector) == "function" then
                    pcall(fireclickdetector, cd)
                end
                local pp = targetButtonPart:FindFirstChildOfClass("ProximityPrompt")
                if pp and type(fireproximityprompt) == "function" then
                    pcall(fireproximityprompt, pp)
                end
            end
            InteractNearbyObjects(180)
        end
    end
end

local lastPrepTick = 0
local function RunAutoDoughKingPrepStep()
    if not Sea3 then
        SetToggleState("AutoDoughKingPrep", false)
        Notify(SCRIPT_TITLE, "麵團王前置與討伐僅限第三海！", 4)
        return
    end
    local boss = FindEnemyByNames({ "Dough King", "Cake Prince" })
    if boss then
        SetStatus("麵團王前置：正在討伐 " .. boss.Name)
        PerformCombatAttack(boss)
        return
    end
    if HasItemInInventory("Sweet Chalice") then
        SetStatus("麵團王前置：已持有甜聖杯，向 NPC 召喚")
        local npcPos = CFrame.new(-2151.82, 36.96, -12400.38)
        if GetDistance(npcPos) > 16 then
            TweenTo(npcPos)
        else
            StopTween()
            if tick() - lastPrepTick >= 1.5 then
                lastPrepTick = tick()
                SafeInvoke("CakePrinceSpawner", true)
                SafeInvoke("CakePrinceSpawner")
            end
        end
        return
    end
    if HasItemInInventory("God's Chalice") then
        local cocoaCount = CountMaterialInData("Conjured Cocoa")
        if cocoaCount >= 10 then
            SetStatus("麵團王前置：聖杯與可可齊全，合成甜聖杯中")
            local crafterPos = CFrame.new(-2151.82, 36.96, -12400.38)
            if GetDistance(crafterPos) > 16 then
                TweenTo(crafterPos)
            else
                StopTween()
                if tick() - lastPrepTick >= 1.5 then
                    lastPrepTick = tick()
                    SafeInvoke("SweetChaliceNpc")
                end
            end
            return
        else
            SetStatus("麵團王前置：持有聖杯，刷魔法可可 (" .. cocoaCount .. "/10)")
            local cocoaMob = FindEnemyByNames({ "Cocoa Warrior", "Chocolate Bar Battler" })
            if cocoaMob then
                PerformCombatAttack(cocoaMob)
            else
                TweenTo(CFrame.new(400, 81, -12257))
            end
            return
        end
    end
    SetStatus("麵團王前置：刷蛋糕島 500 怪累積進度")
    local cakeMob = FindEnemyByNames({ "Cookie Crafter", "Cake Guard", "Baking Staff", "Head Baker" })
    if cakeMob then
        PerformCombatAttack(cakeMob)
    else
        TweenTo(CFrame.new(-2091, 70, -12142))
    end
    if tick() - lastPrepTick >= 3.0 then
        lastPrepTick = tick()
        SafeInvoke("CakePrinceSpawner")
    end
end

local function RunAutoPhoenixPrepStep()
    if not Sea3 then
        SetToggleState("AutoPhoenixPrep", false)
        Notify(SCRIPT_TITLE, "鳳凰覺醒前置與開啟僅限第三海！", 4)
        return
    end
    local hrp = GetHRP()
    if not hrp then return end
    local locs = WorldOrigin:FindFirstChild("Locations")
    if locs then
        for i = 1, 5 do
            local isl = locs:FindFirstChild("Island " .. i)
            if isl and (isl.Position - hrp.Position).Magnitude < 4500 then
                SetStatus("鳳凰副本：清怪推進第 " .. i .. " 島")
                local nearest, minD = nil, math.huge
                for _, e in ipairs(EnemiesFolder:GetChildren()) do
                    if IsAlive(e) then
                        local part = GetModelPart(e)
                        if part then
                            local d = (part.Position - hrp.Position).Magnitude
                            if d < minD then
                                minD = d
                                nearest = e
                            end
                        end
                    end
                end
                if nearest then
                    PerformCombatAttack(nearest)
                    return
                end
                if (isl.Position - hrp.Position).Magnitude > 140 then
                    TweenTo(isl.CFrame * CFrame.new(0, 75, 0))
                    return
                end
            end
        end
    end

    if not HasItemInInventory("Phoenix") then
        SetStatus("鳳凰前置：對話神秘科學家 & 購買鳳凰晶片")
        local sciPos = CFrame.new(-2130.65, 38.05, -12242.15)
        if GetDistance(sciPos) > 18 then
            TweenTo(sciPos)
        else
            StopTween()
            if tick() - lastPrepTick >= 1.5 then
                lastPrepTick = tick()
                InteractNearbyObjects(40)
                SafeInvoke("SickScientist", "Check")
                SafeInvoke("SickScientist", "Buy")
                BuyRaidChip("Phoenix")
            end
        end
        return
    end

    SetStatus("鳳凰副本：進入傳送艙啟動鳳凰覺醒")
    local padCFrame = CFrame.new(-5017.40, 314.84, -2823.01)
    if GetDistance(padCFrame) > 8 then
        TweenTo(padCFrame)
    else
        StopTween()
        SetAntiGravity(true)
        hrp.CFrame = padCFrame
        if tick() - lastPrepTick >= 1.2 then
            lastPrepTick = tick()
            SafeInvoke("RaidsNpc", "Start")
            InteractNearbyObjects(180)
        end
    end
end

--// 駕船出海與海上事件
local function FindAnySeaEventTarget()
    local seaMob = FindEnemyByNames({
        "Shark", "Piranha", "Terrorshark", "Fish Crew Member",
        "Fish Crew Captain", "Pirate Brigade", "Pirate Grand Brigade", "Sea Beast"
    })
    if seaMob then return seaMob, 14 end
    local seaBeasts = Workspace:FindFirstChild("SeaBeasts")
    if seaBeasts then
        for _, sb in ipairs(seaBeasts:GetChildren()) do
            if GetModelPart(sb) then return sb, 25 end
        end
    end
    return nil, nil
end

local function FindMyOwnedBoat()
    local folder = Workspace:FindFirstChild("Boats")
    if not folder then return nil end
    for _, boat in ipairs(folder:GetChildren()) do
        local owner = boat:FindFirstChild("Owner")
        if owner and (tostring(owner.Value) == LocalPlayer.Name or tostring(owner.Value) == tostring(LocalPlayer.UserId)) then
            return boat
        end
    end
    return nil
end

local lastBoatActionTick = 0
local boatClearOfShore = false
local function RunAutoSailAndSeaFarm()
    local seaTarget, yOff = FindAnySeaEventTarget()
    if seaTarget then
        CleanBoatPhysics()
        SetStatus("討伐海上事件：" .. seaTarget.Name)
        PerformCombatAttack(seaTarget, nil, yOff)
        return
    end
    if not Config.AutoSailSea then return end

    local hrp = GetHRP()
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hrp or not hum then return end

    local myBoat = FindMyOwnedBoat()
    if not myBoat then
        boatClearOfShore = false
        SetStatus("前往港口購買船隻")
        local dockPos = Sea3 and CFrame.new(-16202.0, 12.0, 439.5) or (Sea2 and CFrame.new(-4914.0, 12.0, -2518.0) or CFrame.new(-1141.0, 12.0, 3831.0))
        if GetDistance(dockPos) > 25 then
            TweenTo(dockPos)
        else
            SetAntiGravity(true)
            if tick() - lastBoatActionTick >= 2.0 then
                lastBoatActionTick = tick()
                SafeInvoke("BuyBoat", Config.SelectBoat or "Guardian")
            end
        end
        return
    end

    local seat = myBoat:FindFirstChildWhichIsA("VehicleSeat", true)
    if not seat then return end

    if hum.SeatPart ~= seat then
        boatClearOfShore = false
        SetStatus("登船準備出海")
        TweenTo(seat.CFrame * CFrame.new(0, 4, 0))
        if GetDistance(seat.CFrame) <= 14 then
            StopTween()
            hrp.CFrame = seat.CFrame * CFrame.new(0, 1.5, 0)
        end
        return
    end

    if State.ActiveTween then
        pcall(function() State.ActiveTween:Cancel() end)
        State.ActiveTween = nil
    end
    SetAntiGravity(false)

    for _, part in ipairs(myBoat:GetDescendants()) do
        if part:IsA("BasePart") then
            part.Anchored = false
        end
    end

    local deepSeaGoal = Sea3 and Vector3.new(-36000, seat.Position.Y, 24000) or (Sea2 and Vector3.new(-18500, seat.Position.Y, 18500) or Vector3.new(25000, seat.Position.Y, 25000))
    local flatDir = Vector3.new(deepSeaGoal.X - seat.Position.X, 0, deepSeaGoal.Z - seat.Position.Z)
    if flatDir.Magnitude < 200 then
        deepSeaGoal = Vector3.new(-deepSeaGoal.X, seat.Position.Y, -deepSeaGoal.Z)
        flatDir = Vector3.new(deepSeaGoal.X - seat.Position.X, 0, deepSeaGoal.Z - seat.Position.Z)
    end
    local unit = flatDir.Unit

    if not boatClearOfShore then
        seat.CFrame = CFrame.new(seat.Position + Vector3.new(0, 3.5, 0), seat.Position + Vector3.new(0, 3.5, 0) + unit)
        boatClearOfShore = true
    end

    local bv = seat:FindFirstChild("KANLINNIA_BoatDrive")
    if not bv then
        bv = Instance.new("BodyVelocity")
        bv.Name = "KANLINNIA_BoatDrive"
        bv.MaxForce = Vector3.new(1e7, 1e6, 1e7)
        bv.Parent = seat
    end
    local bg = seat:FindFirstChild("KANLINNIA_BoatGyro")
    if not bg then
        bg = Instance.new("BodyGyro")
        bg.Name = "KANLINNIA_BoatGyro"
        bg.MaxTorque = Vector3.new(1e6, 1e7, 1e6)
        bg.P = 8000
        bg.Parent = seat
    end

    local speed = math.clamp(tonumber(Config.BoatSpeed) or 220, 80, 380)
    bg.CFrame = CFrame.new(seat.Position, seat.Position + unit)
    bv.Velocity = Vector3.new(unit.X * speed, 0, unit.Z * speed)
    SetStatus("全速駕船巡航中 (速度: " .. speed .. ")")
end

local lastRaceTaskTick = 0
local function RunAutoRaceV2Step()
    if not Sea2 then
        SetToggleState("AutoRaceV2", false)
        Notify(SCRIPT_TITLE, "種族 V2 任務僅限第二海！", 4)
        return
    end
    local f1 = HasItemInInventory("Flower 1")
    local f2 = HasItemInInventory("Flower 2")
    local f3 = HasItemInInventory("Flower 3")
    if f1 and f2 and f3 then
        SetStatus("種族 V2：三朵花齊全，回報進化中")
        local alchemistPos = CFrame.new(-2779.83, 72.96, -3574.02)
        if GetDistance(alchemistPos) > 16 then
            TweenTo(alchemistPos)
        else
            StopTween()
            if tick() - lastRaceTaskTick >= 1.5 then
                lastRaceTaskTick = tick()
                SafeInvoke("Alchemist", "3")
            end
        end
        return
    end
    if not f1 or not f2 then
        for _, obj in ipairs(Workspace:GetChildren()) do
            if (obj.Name == "Flower1" and not f1) or (obj.Name == "Flower2" and not f2) then
                local part = obj:IsA("BasePart") and obj or obj:FindFirstChildWhichIsA("BasePart")
                if part and part.Transparency < 1 then
                    SetStatus("種族 V2：採集 " .. obj.Name)
                    TweenTo(part.CFrame)
                    if GetDistance(part.CFrame) <= 20 then
                        TouchPart(part)
                    end
                    return
                end
            end
        end
    end
    if not f3 then
        SetStatus("種族 V2：擊殺天鵝海賊刷黃花")
        local swanMob = FindEnemyByNames({ "Swan Pirate" })
        if swanMob then
            PerformCombatAttack(swanMob)
        else
            TweenTo(CFrame.new(1068, 137, 1322))
        end
        return
    end
    SetStatus("種族 V2：向練金術士接任務")
    local alchemistPos = CFrame.new(-2779.83, 72.96, -3574.02)
    if GetDistance(alchemistPos) > 16 then
        TweenTo(alchemistPos)
    else
        StopTween()
        if tick() - lastRaceTaskTick >= 1.5 then
            lastRaceTaskTick = tick()
            SafeInvoke("Alchemist", "1")
            task.wait(0.2)
            SafeInvoke("Alchemist", "2")
        end
    end
end

local function RunAutoRaceV3Step()
    if not Sea2 then
        SetToggleState("AutoRaceV3", false)
        Notify(SCRIPT_TITLE, "種族 V3 任務僅限第二海！", 4)
        return
    end
    SetStatus("種族 V3：前往 Arowe 接取/回報進化")
    local arowePos = CFrame.new(-1981.14, 123.38, -76.54)
    if GetDistance(arowePos) > 16 then
        TweenTo(arowePos)
    else
        StopTween()
        if tick() - lastRaceTaskTick >= 1.5 then
            lastRaceTaskTick = tick()
            SafeInvoke("Wenlocktoad", "1")
            task.wait(0.2)
            SafeInvoke("Wenlocktoad", "2")
            task.wait(0.2)
            SafeInvoke("Wenlocktoad", "3")
        end
    end
end

local RaceDoorCoords = {
    ["Human"] = CFrame.new(29221.82, 14890.97, -205.99),
    ["Shark"] = CFrame.new(28224.05, 14889.42, -210.58),
    ["Angel"] = CFrame.new(28967.40, 14918.07, 234.31),
    ["Rabbit"] = CFrame.new(29020.66, 14889.42, -379.26),
    ["Cyborg"] = CFrame.new(28492.41, 14894.42, -422.11),
    ["Ghoul"] = CFrame.new(28672.72, 14889.12, 454.59)
}

local RaceDoorLabelMap = {
    ["自動偵測當前種族 (Auto)"] = "Auto",
    ["人類試煉大門 (Human)"] = "Human",
    ["魚人試煉大門 (Shark)"] = "Shark",
    ["天使試煉大門 (Angel)"] = "Angel",
    ["兔子試煉大門 (Rabbit)"] = "Rabbit",
    ["賽博格試煉大門 (Cyborg)"] = "Cyborg",
    ["食屍鬼試煉大門 (Ghoul)"] = "Ghoul"
}

local function GetPlayerRaceName()
    local data = LocalPlayer:FindFirstChild("Data")
    local raceObj = data and data:FindFirstChild("Race")
    return raceObj and tostring(raceObj.Value) or "Human"
end

local function GoToRaceDoor()
    if not Sea3 then
        Notify(SCRIPT_TITLE, "種族 V4 試煉僅限第三海時間神殿！", 4)
        return
    end
    local mapped = RaceDoorLabelMap[Config.SelectedRaceDoor] or "Auto"
    local raceKey = (mapped == "Auto") and GetPlayerRaceName() or mapped
    local doorCFrame = RaceDoorCoords[raceKey] or CFrame.new(28286.35, 14896.53, 102.62)
    SafeInvoke("requestEntrance", Vector3.new(28282.57, 14896.85, 105.10))
    task.delay(0.4, function() TweenTo(doorCFrame) end)
    Notify(SCRIPT_TITLE, "正在前往 [" .. raceKey .. "] V4 試煉大門！", 3)
end

local function PullTempleLever()
    if not Sea3 then
        Notify(SCRIPT_TITLE, "時間神殿僅限第三海！", 3)
        return
    end
    task.spawn(function()
        SafeInvoke("requestEntrance", Vector3.new(28282.57, 14896.85, 105.10))
        task.wait(0.4)
        local leverCFrame = CFrame.new(28575.18, 14936.62, 72.31)
        local deadline = tick() + 12
        while GetDistance(leverCFrame) > 15 and tick() < deadline do
            TweenTo(leverCFrame)
            task.wait(0.2)
        end
        StopTween()
        InteractNearbyObjects(120)
        Notify(SCRIPT_TITLE, "已嘗試拉動時間神殿 V4 拉桿！", 3)
    end)
end

local lastV4KeyTick = 0
local function RunAutoRaceV4Step()
    local hrp = GetHRP()
    if not hrp then return end
    if Config.AutoRaceV4Awaken then
        local char = LocalPlayer.Character
        local raceEnergy = char and char:FindFirstChild("RaceEnergy")
        local raceTransformed = char and char:FindFirstChild("RaceTransformed")
        if raceEnergy and raceEnergy.Value >= 1 and (not raceTransformed or not raceTransformed.Value) then
            if tick() - lastV4KeyTick >= 1.5 then
                lastV4KeyTick = tick()
                if vimService then
                    pcall(function()
                        vimService:SendKeyEvent(true, Enum.KeyCode.Y, false, game)
                        task.delay(0.06, function()
                            pcall(function() vimService:SendKeyEvent(false, Enum.KeyCode.Y, false, game) end)
                        end)
                    end)
                elseif type(keypress) == "function" and type(keyrelease) == "function" then
                    pcall(function()
                        keypress(0x59)
                        task.delay(0.06, function() pcall(keyrelease, 0x59) end)
                    end)
                end
            end
        end
    end
    if Config.AutoRaceV4Trial then
        SetStatus("種族 V4：執行試煉中")
        for _, e in ipairs(EnemiesFolder:GetChildren()) do
            if IsAlive(e) then
                local part = GetModelPart(e)
                if part and (part.Position - hrp.Position).Magnitude <= 1200 then
                    PerformCombatAttack(e)
                    return
                end
            end
        end
        local locs = WorldOrigin:FindFirstChild("Locations")
        local trialEnd = locs and locs:FindFirstChild("Trial")
        if trialEnd then
            TweenTo(trialEnd.CFrame)
            return
        end
        for _, obj in ipairs(Workspace:GetDescendants()) do
            if obj:IsA("BasePart") and (obj.Name == "Finish" or obj.Name == "TrialEnd" or obj.Name == "WinPad") then
                if (obj.Position - hrp.Position).Magnitude <= 1500 then
                    TweenTo(obj.CFrame)
                    return
                end
            end
        end
    end
end

--// ==========================================
--// 深度修復：龍族道場與彩色武裝色自動接任邏輯
--// ==========================================
local lastSpecialQuestTick = 0
local dojoQuestClaimed = false
local function RunAutoDragonDojoStep()
    if not Sea3 then
        SetToggleState("AutoDragonDojo", false)
        Notify(SCRIPT_TITLE, "龍族道場與龍緞帶任務僅限第三海！", 4)
        return
    end

    -- 1. 優先收集地面上的火焰餘燼 / 龍緞帶
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if obj:IsA("BasePart") and (obj.Name == "BlazeEmber" or obj.Name == "DragonRibbon" or obj.Name == "Ember") then
            if GetDistance(obj.CFrame) <= 2500 then
                SetStatus("龍族道場：採集 " .. obj.Name)
                TweenTo(obj.CFrame)
                if GetDistance(obj.CFrame) <= 22 then
                    TouchPart(obj)
                end
                return
            end
        end
    end

    -- 2. 先飛到龍族道場 NPC (Dojo Trainer) 面前並觸發對話與全套接任協定
    local dojoPos = CFrame.new(5863.45, 1208.35, 872.60)
    local activeText = GetActiveQuestText()
    if not activeText and not dojoQuestClaimed then
        SetStatus("龍族道場：前往道場接取任務中")
        if GetDistance(dojoPos) > 15 then
            TweenTo(dojoPos)
            return
        end
        StopTween()
        SetAntiGravity(true)
        if tick() - lastSpecialQuestTick >= 1.2 then
            lastSpecialQuestTick = tick()
            InteractNearbyObjects(45)
            ClickDialogueOptionIfVisible()
            SafeInvoke("DragonDojo", "RequestQuest")
            SafeInvoke("DragonDojo", "Claim")
            SafeInvoke("DojoTrainer", "RequestQuest")
            SafeInvoke("DojoTrainer", "Accept")
            SafeInvoke("DojoTrainer", "1")
            SafeInvoke("DojoTrainer", "2")
            dojoQuestClaimed = true
            task.delay(25, function() dojoQuestClaimed = false end)
        end
        return
    end

    -- 3. 接完任務後自動飛去刷九頭蛇島龍族怪物
    SetStatus("龍族道場：刷龍族怪推進進度")
    local dragonMob = FindEnemyByNames({ "Dragon Crew Warrior", "Dragon Crew Archer", "Hydra Enforcer", "Venomous Assailant" })
    if dragonMob then
        PerformCombatAttack(dragonMob)
    else
        TweenTo(CFrame.new(6709, 52, -1139))
    end
end

local RainbowBossOrder = { "Stone", "Island Empress", "Kilo Admiral", "Captain Elephant", "Beautiful Pirate" }
local function RunAutoRainbowHakiStep()
    if not Sea3 then
        SetToggleState("AutoRainbowHaki", false)
        Notify(SCRIPT_TITLE, "彩色武裝色任務僅限第三海！", 4)
        return
    end
    local activeText = GetActiveQuestText()
    if not activeText then
        SetStatus("彩色武裝色：前往 Horned Man 接取任務")
        local hornedPos = CFrame.new(-11892.07, 930.57, -8760.15)
        if GetDistance(hornedPos) > 15 then
            TweenTo(hornedPos)
        else
            StopTween()
            SetAntiGravity(true)
            if tick() - lastSpecialQuestTick >= 1.2 then
                lastSpecialQuestTick = tick()
                InteractNearbyObjects(45)
                ClickDialogueOptionIfVisible()
                SafeInvoke("HornedMan", "Bet")
                SafeInvoke("HornedMan", "1")
                SafeInvoke("HornedMan", "2")
            end
        end
        return
    end

    for _, bossName in ipairs(RainbowBossOrder) do
        if activeText:find(bossName, 1, true) then
            SetStatus("彩色武裝色：討伐 " .. bossName)
            local boss = FindEnemyByNames({ bossName })
            if boss then
                PerformCombatAttack(boss)
            else
                local spawns = GetSpawnPoints(bossName)
                if #spawns > 0 then
                    TweenTo(spawns[1] * CFrame.new(0, 15, 0))
                end
            end
            return
        end
    end
    local anyBoss = FindEnemyByNames(RainbowBossOrder)
    if anyBoss then
        SetStatus("彩色武裝色：討伐 " .. anyBoss.Name)
        PerformCombatAttack(anyBoss)
    end
end

local IslandNames = {
    ["Windmill Village"] = "風車村 (海賊新手島)",
    ["Pirate Starter"] = "海賊新手島",
    ["Marine Starter"] = "海軍新手島",
    ["Middle Town"] = "中心小鎮",
    ["Town"] = "中心小鎮",
    ["Jungle"] = "叢林島",
    ["Pirate Village"] = "海賊村 (巴其島)",
    ["Desert"] = "沙漠島",
    ["Frozen Village"] = "冰封村 (雪島)",
    ["Marine Fortress"] = "海軍要塞",
    ["Skylands"] = "空島第一層 (下層)",
    ["Sky 2"] = "空島第二層 (雲上神殿)",
    ["Sky 3"] = "空島第三層 (聖地)",
    ["Prison"] = "推進城監獄",
    ["Colosseum"] = "鬥技場",
    ["Magma Village"] = "岩漿村",
    ["Underwater City"] = "魚人島 / 海底城市 (第一海)",
    ["Fountain City"] = "噴泉城 (水之七島)",
    ["Kingdom of Rose"] = "薔薇王國 (德雷斯羅薩)",
    ["Cafe"] = "咖啡廳 (第二海安全區)",
    ["Mansion"] = "明哥豪宅 / 龜島豪宅",
    ["Green Zone"] = "綠色地帶 (格林比特)",
    ["Graveyard"] = "墓地島",
    ["Snow Mountain"] = "雪山",
    ["Hot and Cold"] = "冰火島 (龐克哈薩特)",
    ["Cursed Ship"] = "詛咒幽靈船",
    ["Ice Castle"] = "冰之城堡 (覺醒青雉)",
    ["Forgotten Island"] = "被遺忘的島嶼",
    ["Dark Arena"] = "黑暗競技場 (黑鬍子祭壇)",
    ["Factory"] = "SMILE 工廠",
    ["Port Town"] = "港口小鎮",
    ["Hydra Island"] = "九頭蛇島 (女帝島)",
    ["Dragon Dojo"] = "龍族道場 (龍緞帶任務)",
    ["Great Tree"] = "巨樹島 (佐烏)",
    ["Floating Turtle"] = "浮龜島 (龜島)",
    ["Castle on the Sea"] = "海上城堡 (安全區)",
    ["Haunted Castle"] = "鬧鬼城堡 (刷骨頭)",
    ["Sea of Treats"] = "甜點之海 (萬國)",
    ["Peanut Island"] = "花生島",
    ["Ice Cream Island"] = "冰淇淋島",
    ["Cake Loaf"] = "蛋糕島 (蛋糕王子)",
    ["Chocolate Island"] = "巧克力島",
    ["Candy Cane"] = "糖果島",
    ["Tiki Outpost"] = "提基前哨站 (潛水艇港口)",
    ["Submerged Island"] = "第三海海底城 (潛水艇自動傳送)",
    ["Temple of Time"] = "時間神殿 (種族 V4)",
    ["Mirage Island"] = "海市蜃樓島",
    ["Prehistoric Island"] = "史前火山島",
    ["Kitsune Island"] = "狐狸島"
}

local DisplayToRawIsland = {}
local function BuildIslandDropdownList()
    local list = {}
    local seen = {}
    DisplayToRawIsland = {}
    local locs = WorldOrigin:FindFirstChild("Locations")
    if locs then
        for _, loc in ipairs(locs:GetChildren()) do
            if not seen[loc.Name] then
                seen[loc.Name] = true
                local label = IslandNames[loc.Name] or ("島嶼 (" .. loc.Name .. ")")
                DisplayToRawIsland[label] = loc.Name
                table.insert(list, label)
            end
        end
    end
    if Sea1 then
        DisplayToRawIsland[IslandNames["Sky 2"]] = "Sky 2"
        DisplayToRawIsland[IslandNames["Sky 3"]] = "Sky 3"
        table.insert(list, IslandNames["Sky 2"])
        table.insert(list, IslandNames["Sky 3"])
    end
    if Sea3 then
        for _, extraKey in ipairs({ "Dragon Dojo", "Submerged Island", "Temple of Time" }) do
            local lbl = IslandNames[extraKey]
            if lbl and not DisplayToRawIsland[lbl] then
                DisplayToRawIsland[lbl] = extraKey
                table.insert(list, lbl)
            end
        end
    end
    return list
end

local function EnterSubmergedIsland()
    if not Sea3 then
        Notify(SCRIPT_TITLE, "請先傳送至第三海再前往海底城！", 4)
        return
    end
    task.spawn(function()
        StopTween()
        Notify(SCRIPT_TITLE, "正在前往提基前哨站尋找潛水艇工人...", 4)
        local portCFrame = CFrame.new(-16269.4, 24.5, 1371.6)
        local deadline = tick() + 25
        while GetDistance(portCFrame) > 25 and tick() < deadline do
            TweenTo(portCFrame, 300)
            task.wait(0.2)
        end
        StopTween()
        task.wait(0.25)
        local hrp = GetHRP()
        local worker = nil
        for _, obj in ipairs(Workspace:GetDescendants()) do
            if obj:IsA("Model") and obj.Name == "Submarine Worker" and obj:FindFirstChild("HumanoidRootPart") then
                worker = obj
                break
            end
        end
        if hrp and worker then
            hrp.CFrame = worker.HumanoidRootPart.CFrame * CFrame.new(0, 0, 4)
            task.wait(0.2)
            InteractNearbyObjects(40)
        end
        SafeInvoke("SubmarineWorker", "Submerged Island")
        SafeInvoke("TravelSubmerged")
    end)
end

local function GoToIsland(displayLabel)
    local rawName = DisplayToRawIsland[displayLabel] or displayLabel
    if rawName == "Submerged Island" then EnterSubmergedIsland() return end
    if rawName == "Dragon Dojo" then TweenTo(CFrame.new(5863.45, 1208.35, 872.60)) return end
    if rawName == "Temple of Time" then SafeInvoke("requestEntrance", Vector3.new(28282.57, 14896.85, 105.10)) return end
    if rawName == "Sky 2" then SafeInvoke("requestEntrance", Vector3.new(-4607.82, 872.54, -1667.55)) return end
    if rawName == "Sky 3" then SafeInvoke("requestEntrance", Vector3.new(-7894.61, 5547.14, -380.29)) return end

    local locs = WorldOrigin:FindFirstChild("Locations")
    if locs then
        for _, loc in ipairs(locs:GetChildren()) do
            if loc.Name == rawName then
                TweenTo(loc.CFrame * CFrame.new(0, 160, 0))
                return
            end
        end
    end
end

local function BuyRandomFruitNow(silent)
    task.spawn(function()
        local _, res1 = SyncInvoke("Cousin", "Check")
        local _, res2 = SyncInvoke("Cousin", "Buy")
        if not silent then
            local msg = "已發送抽果實請求！"
            if type(res2) == "string" and res2 ~= "" then
                msg = "抽果實回應：" .. res2
            elseif type(res1) == "string" and res1 ~= "" then
                msg = "抽果實狀態：" .. res1
            elseif res2 == false then
                msg = "抽果實失敗：冷卻時間未到或貝里不足！"
            end
            Notify(SCRIPT_TITLE .. " - 抽果實", msg, 4)
        end
    end)
end

local function StoreAllBackpackFruits()
    local char = LocalPlayer.Character
    local backpack = LocalPlayer.Backpack
    if not char or not backpack then return end
    for _, container in ipairs({ backpack, char }) do
        for _, item in ipairs(container:GetChildren()) do
            if item:IsA("Tool") and (item.Name:find("Fruit") or item:GetAttribute("OriginalName")) then
                local rawName = item:GetAttribute("OriginalName") or item.Name:gsub(" Fruit", "")
                local fruitKey = rawName .. "-" .. rawName
                SafeInvoke("StoreFruit", fruitKey, item)
            end
        end
    end
end

local function FindNearestChest()
    local hrp = GetHRP()
    if not hrp then return nil end
    local bestChest, minD = nil, math.huge
    for _, chest in ipairs(CollectionService:GetTagged("_ChestTagged")) do
        if chest and chest:IsA("BasePart") and not chest:GetAttribute("IsDisabled") and chest.Transparency < 1 then
            local d = (chest.Position - hrp.Position).Magnitude
            if d < minD then
                minD = d
                bestChest = chest
            end
        end
    end
    return bestChest
end

local function FindNearestDroppedFruit()
    local hrp = GetHRP()
    if not hrp then return nil end
    local bestPart, minD = nil, math.huge
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if (obj:IsA("Tool") or obj:IsA("Model")) and (obj.Name:find("Fruit") or obj:GetAttribute("OriginalName")) then
            if not obj:IsDescendantOf(LocalPlayer.Character or Workspace) and not Players:GetPlayerFromCharacter(obj.Parent) then
                local handle = obj:FindFirstChild("Handle") or obj:FindFirstChildWhichIsA("BasePart")
                if handle then
                    local d = (handle.Position - hrp.Position).Magnitude
                    if d < minD then
                        minD = d
                        bestPart = handle
                    end
                end
            end
        end
    end
    return bestPart
end

local function GetBossDropdownList()
    local list = {}
    local seen = {}
    for _, folder in ipairs({ ReplicatedStorage, EnemiesFolder }) do
        for _, obj in ipairs(folder:GetChildren()) do
            local hum = obj:FindFirstChildOfClass("Humanoid")
            if hum and hum.DisplayName:find("Boss") and not seen[obj.Name] then
                seen[obj.Name] = true
                table.insert(list, obj.Name)
            end
        end
    end
    if #list == 0 then table.insert(list, "目前無已載入 Boss") end
    return list
end

local MaterialTable = {
    ["天使之翼 (Angel Wings)"] = { mobs = { "Royal Soldier", "Royal Squad" }, pos = CFrame.new(-7742, 5634, -1564) },
    ["皮革與廢金屬 (Leather + Scrap)"] = Sea1 and { mobs = { "Pirate", "Brute" }, pos = CFrame.new(-1257, 54, 4091) } or { mobs = { "Pirate Millionaire" }, pos = CFrame.new(-364, 116, 5692) },
    ["廢金屬 (Scrap Metal)"] = { mobs = { "Mercenary", "Raider" }, pos = CFrame.new(-1026, 73, 1375) },
    ["岩漿礦石 (Magma Ore)"] = Sea1 and { mobs = { "Military Soldier" }, pos = CFrame.new(-5408, 11, 8456) } or { mobs = { "Lava Pirate" }, pos = CFrame.new(-5241, 50, -4713) },
    ["魚尾 (Fish Tail)"] = Sea1 and { mobs = { "Fishman Warrior" }, pos = CFrame.new(60931, 19, 1574) } or { mobs = { "Fishman Captain", "Fishman Raider" }, pos = CFrame.new(-10679, 398, -8975) },
    ["神秘水滴 (Mystic Droplet)"] = { mobs = { "Water Fighter" }, pos = CFrame.new(-3350, 282, -10527) },
    ["放射性物質 (Radioactive)"] = { mobs = { "Factory Staff" }, pos = CFrame.new(-73, 149, -112) },
    ["吸血鬼尖牙 (Vampire Fang)"] = { mobs = { "Vampire" }, pos = CFrame.new(-6030, 6, -1281) },
    ["火藥 (Gunpowder)"] = { mobs = { "Pistol Billionaire" }, pos = CFrame.new(-394, 135, 5981) },
    ["迷你象牙 (Mini Tusk)"] = { mobs = { "Mythological Pirate" }, pos = CFrame.new(-13510, 584, -6986) },
    ["魔法可可 (Conjured Cocoa)"] = { mobs = { "Cocoa Warrior", "Chocolate Bar Battler" }, pos = CFrame.new(400, 81, -12257) },
    ["龍鱗 (Dragon Scale)"] = { mobs = { "Dragon Crew Archer" }, pos = CFrame.new(6689, 378, 331) }
}

local function GetMaterialDropdownList()
    if Sea1 then
        return { "天使之翼 (Angel Wings)", "皮革與廢金屬 (Leather + Scrap)", "岩漿礦石 (Magma Ore)", "魚尾 (Fish Tail)" }
    elseif Sea2 then
        return { "廢金屬 (Scrap Metal)", "岩漿礦石 (Magma Ore)", "神秘水滴 (Mystic Droplet)", "放射性物質 (Radioactive)", "吸血鬼尖牙 (Vampire Fang)" }
    elseif Sea3 then
        return { "皮革與廢金屬 (Leather + Scrap)", "魚尾 (Fish Tail)", "火藥 (Gunpowder)", "迷你象牙 (Mini Tusk)", "魔法可可 (Conjured Cocoa)", "龍鱗 (Dragon Scale)" }
    end
    return { "無可用材料" }
end

local function RunDeepEnvironmentDump()
    local lines = {}
    table.insert(lines, "=== KANLINNIA " .. SCRIPT_VERSION .. " 深度環境探測報告 ===")
    table.insert(lines, "海域：" .. seaTag .. " | 狀態：" .. State.StatusText)
    local hrp = GetHRP()
    if hrp then
        table.insert(lines, string.format("當前座標：%.1f, %.1f, %.1f", hrp.Position.X, hrp.Position.Y, hrp.Position.Z))
        table.insert(lines, "--- 周遭 150 格內 NPC 與互動物件 ---")
        for _, obj in ipairs(Workspace:GetDescendants()) do
            if (obj:IsA("ProximityPrompt") or obj:IsA("ClickDetector")) and obj.Parent then
                local pos = obj.Parent:IsA("BasePart") and obj.Parent.Position or (obj.Parent:IsA("Model") and GetModelPart(obj.Parent) and GetModelPart(obj.Parent).Position)
                if pos and (pos - hrp.Position).Magnitude <= 150 then
                    table.insert(lines, string.format("[%s] %s -> 父物件: %s", obj.ClassName, obj.Name, obj.Parent:GetFullName()))
                end
            end
        end
    end
    table.insert(lines, "--- ReplicatedStorage.Remotes 列表 ---")
    for _, r in ipairs(Remotes:GetChildren()) do
        table.insert(lines, r.Name .. " (" .. r.ClassName .. ")")
    end
    local fullText = table.concat(lines, "\n")
    if type(setclipboard) == "function" then
        pcall(setclipboard, fullText)
        Notify("深度環境探測完成", "已將周遭 NPC 與 Remote 列表複製到剪貼簿！", 6)
    else
        warn(fullText)
        Notify("深度環境探測完成", "已輸出至 F9 控制台！", 5)
    end
end

--// ==========================================
--// 建立官方 Rayfield Gen2 分頁 (全繁體中文)
--// ==========================================
local Tabs = {
    Main = Window:CreateTab({ name = "自動農等 / 首領", icon = "rbxassetid://10734950309" }),
    RaidPrep = Window:CreateTab({ name = "覺醒前置 / 副本", icon = "rbxassetid://10723407389" }),
    Dragon = Window:CreateTab({ name = "龍族道場 / 霸氣", icon = "rbxassetid://10734949856" }),
    Race = Window:CreateTab({ name = "種族進化 V2/3/4", icon = "rbxassetid://10747373176" }),
    Quest = Window:CreateTab({ name = "進階任務 / 事件", icon = "rbxassetid://10723345749" }),
    Sea = Window:CreateTab({ name = "駕船出海 / 釣魚", icon = "rbxassetid://10709782497" }),
    Teleport = Window:CreateTab({ name = "全中文島嶼傳送", icon = "rbxassetid://10734886202" }),
    Shop = Window:CreateTab({ name = "完整功能商店", icon = "rbxassetid://10734952273" }),
    StatsFruit = Window:CreateTab({ name = "加點 / 果實 / 透視", icon = "rbxassetid://10723346959" }),
    Misc = Window:CreateTab({ name = "普攻設定 / 探測器", icon = "rbxassetid://10734950020" })
}

--// 分頁 1：自動農等 / 首領
Tabs.Main:CreateButton({
    name = "⏹ 緊急停止全部自動化 (一鍵關閉農怪、副本與駕船)",
    callback = StopAllAutomation
})
Tabs.Main:CreateDivider()

Tabs.Main:CreateDropdown({
    name = "選擇使用武器類型",
    options = { "格鬥拳法 (Melee)", "劍術 (Sword)", "惡魔果實 (Blox Fruit)", "槍械 (Gun)" },
    default = "格鬥拳法 (Melee)",
    flag = "WeaponToolCN",
    callback = function(v) Config.WeaponTool = WeaponMap[v] or "Melee" end
})

State.ToggleControls["AutoFarmLevel"] = Tabs.Main:CreateToggle({
    name = "自動農等級 (自動接任 + 普攻與招式)",
    default = false,
    flag = "AutoFarmLevel",
    callback = function(v)
        Config.AutoFarmLevel = v
        State.QuestTryCount = 0
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoFarmNearest"] = Tabs.Main:CreateToggle({
    name = "自動擊殺最近敵人",
    default = false,
    flag = "AutoFarmNearest",
    callback = function(v)
        Config.AutoFarmNearest = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoFarmMastery"] = Tabs.Main:CreateToggle({
    name = "自動刷果實專精 (殘血切換果實擊殺)",
    default = false,
    flag = "AutoFarmMastery",
    callback = function(v)
        Config.AutoFarmMastery = v
        if not v then StopTween() end
    end
})

Tabs.Main:CreateSlider({
    name = "專精切換血量百分比 (%)",
    min = 5,
    max = 80,
    default = 25,
    flag = "MasteryHealthPct",
    callback = function(v) Config.MasteryHealthPct = v end
})

State.ToggleControls["AutoCollectChest"] = Tabs.Main:CreateToggle({
    name = "自動收集寶箱 (最近優先 + 強制拾取)",
    default = false,
    flag = "AutoCollectChest",
    callback = function(v)
        Config.AutoCollectChest = v
        if not v then StopTween() end
    end
})

Tabs.Main:CreateDivider()

Tabs.Main:CreateDropdown({
    name = "選擇指定首領 (Boss)",
    options = GetBossDropdownList(),
    flag = "ChooseBoss",
    callback = function(v) Config.ChooseBoss = v end
})

State.ToggleControls["AutoAttackBoss"] = Tabs.Main:CreateToggle({
    name = "自動討伐指定首領",
    default = false,
    flag = "AutoAttackBoss",
    callback = function(v)
        Config.AutoAttackBoss = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoAttackAllBoss"] = Tabs.Main:CreateToggle({
    name = "自動討伐所有已生成首領",
    default = false,
    flag = "AutoAttackAllBoss",
    callback = function(v)
        Config.AutoAttackAllBoss = v
        if not v then StopTween() end
    end
})

Tabs.Main:CreateDivider()

Tabs.Main:CreateDropdown({
    name = "選擇農取材料",
    options = GetMaterialDropdownList(),
    flag = "ChooseMaterial",
    callback = function(v) Config.ChooseMaterial = v end
})

State.ToggleControls["AutoFarmMaterial"] = Tabs.Main:CreateToggle({
    name = "自動農取選定材料",
    default = false,
    flag = "AutoFarmMaterial",
    callback = function(v)
        Config.AutoFarmMaterial = v
        if not v then StopTween() end
    end
})

--// 分頁 2：覺醒前置 / 副本
State.ToggleControls["AutoDoughKingPrep"] = Tabs.RaidPrep:CreateToggle({
    name = "麵團王專屬前置自動化 (刷可可 + 合成甜聖杯 + 召喚討伐)",
    default = false,
    flag = "AutoDoughKingPrep",
    callback = function(v)
        Config.AutoDoughKingPrep = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoPhoenixPrep"] = Tabs.RaidPrep:CreateToggle({
    name = "鳳凰覺醒專屬前置自動化 (解鎖神秘科學家 + 買晶片開打)",
    default = false,
    flag = "AutoPhoenixPrep",
    callback = function(v)
        Config.AutoPhoenixPrep = v
        if not v then StopTween() end
    end
})

Tabs.RaidPrep:CreateDivider()

Tabs.RaidPrep:CreateDropdown({
    name = "選擇覺醒副本晶片",
    options = {
        "火焰晶片 (Flame)", "冰凍晶片 (Ice)", "震震晶片 (Quake)", "閃光晶片 (Light)",
        "黑暗晶片 (Dark)", "蜘蛛晶片 (Spider)", "響雷晶片 (Rumble)", "岩漿晶片 (Magma)",
        "大佛晶片 (Buddha)", "砂礫晶片 (Sand)", "不死鳥晶片 (Phoenix)", "糯米/麵團晶片 (Dough)"
    },
    default = "火焰晶片 (Flame)",
    flag = "SelectChipCN",
    callback = function(v) Config.SelectChip = ChipMap[v] or "Flame" end
})

Tabs.RaidPrep:CreateButton({
    name = "立即購買選定副本晶片 (自動飛近科學家並購買)",
    callback = function()
        task.spawn(function()
            local res = BuyRaidChip(Config.SelectChip)
            Notify(SCRIPT_TITLE, "晶片購買回應：" .. tostring(res or "已發送購買請求"), 3.5)
        end)
    end
})

State.ToggleControls["AutoRaid"] = Tabs.RaidPrep:CreateToggle({
    name = "全自動覺醒副本 (飛近科學家買晶片 + 進艙按按鈕 + 清怪)",
    default = false,
    flag = "AutoRaid",
    callback = function(v)
        Config.AutoRaid = v
        if not v then StopTween() end
    end
})

--// 分頁 3：龍族道場 / 霸氣
Tabs.Dragon:CreateButton({
    name = "一鍵飛往龍族道場",
    callback = function()
        if Sea3 then
            TweenTo(CFrame.new(5863.45, 1208.35, 872.60))
        else
            Notify(SCRIPT_TITLE, "龍族道場位於第三海九頭蛇島山頂！", 3)
        end
    end
})

State.ToggleControls["AutoDragonDojo"] = Tabs.Dragon:CreateToggle({
    name = "全自動龍族道場 & 龍緞帶 / 火焰餘燼任務 (含自動接任)",
    default = false,
    flag = "AutoDragonDojo",
    callback = function(v)
        dojoQuestClaimed = false
        Config.AutoDragonDojo = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoRainbowHaki"] = Tabs.Dragon:CreateToggle({
    name = "全自動彩色武裝色任務 (自動飛往接任 + 討伐 5 首領)",
    default = false,
    flag = "AutoRainbowHaki",
    callback = function(v)
        Config.AutoRainbowHaki = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoBartilo"] = Tabs.Dragon:CreateToggle({
    name = "自動巴托洛米奧任務 (第二海鬥技場前置)",
    default = false,
    flag = "AutoBartilo",
    callback = function(v)
        Config.AutoBartilo = v
        if not v then StopTween() end
    end
})

--// 分頁 4：種族進化 V2/3/4
State.ToggleControls["AutoRaceV2"] = Tabs.Race:CreateToggle({
    name = "全自動種族 V2 進化 (自動接任 + 採集三色花)",
    default = false,
    flag = "AutoRaceV2",
    callback = function(v)
        Config.AutoRaceV2 = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoRaceV3"] = Tabs.Race:CreateToggle({
    name = "全自動種族 V3 進化 (第二海接任與回報)",
    default = false,
    flag = "AutoRaceV3",
    callback = function(v)
        Config.AutoRaceV3 = v
        if not v then StopTween() end
    end
})

Tabs.Race:CreateDivider()

Tabs.Race:CreateButton({
    name = "傳送至時間神殿",
    callback = function()
        SafeInvoke("requestEntrance", Vector3.new(28282.57, 14896.85, 105.10))
    end
})

Tabs.Race:CreateButton({
    name = "自動飛往並拉動神殿拉桿",
    callback = PullTempleLever
})

Tabs.Race:CreateDropdown({
    name = "選擇目標種族試煉大門",
    options = {
        "自動偵測當前種族 (Auto)", "人類試煉大門 (Human)", "魚人試煉大門 (Shark)",
        "天使試煉大門 (Angel)", "兔子試煉大門 (Rabbit)", "賽博格試煉大門 (Cyborg)", "食屍鬼試煉大門 (Ghoul)"
    },
    default = "自動偵測當前種族 (Auto)",
    flag = "SelectedRaceDoor",
    callback = function(v) Config.SelectedRaceDoor = v end
})

Tabs.Race:CreateButton({
    name = "飛往選定種族試煉大門",
    callback = GoToRaceDoor
})

State.ToggleControls["AutoRaceV4Trial"] = Tabs.Race:CreateToggle({
    name = "全自動通過種族 V4 試煉關卡",
    default = false,
    flag = "AutoRaceV4Trial",
    callback = function(v)
        Config.AutoRaceV4Trial = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoRaceV4Awaken"] = Tabs.Race:CreateToggle({
    name = "能量滿自動開啟 V4 覺醒變身 (自動按 Y)",
    default = false,
    flag = "AutoRaceV4Awaken",
    callback = function(v) Config.AutoRaceV4Awaken = v end
})

--// 分頁 5：進階任務 / 事件
State.ToggleControls["AutoFarmBones"] = Tabs.Quest:CreateToggle({
    name = "自動農骨頭 (第三海鬧鬼城堡)",
    default = false,
    flag = "AutoFarmBones",
    callback = function(v)
        Config.AutoFarmBones = v
        if not v then StopTween() end
    end
})

Tabs.Quest:CreateButton({
    name = "骨頭隨機抽獎 (死亡之王)",
    callback = function() SafeInvoke("Bones", "Buy", 1, 1) end
})

State.ToggleControls["AutoCakePrince"] = Tabs.Quest:CreateToggle({
    name = "自動蛋糕王子 / 麵團王 (刷怪與討伐)",
    default = false,
    flag = "AutoCakePrince",
    callback = function(v)
        Config.AutoCakePrince = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoEliteHunter"] = Tabs.Quest:CreateToggle({
    name = "自動精英獵人",
    default = false,
    flag = "AutoEliteHunter",
    callback = function(v)
        Config.AutoEliteHunter = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoPiratesSea"] = Tabs.Quest:CreateToggle({
    name = "自動海賊襲擊 (海上城堡防守)",
    default = false,
    flag = "AutoPiratesSea",
    callback = function(v)
        Config.AutoPiratesSea = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoFactory"] = Tabs.Quest:CreateToggle({
    name = "自動打 SMILE 工廠核心 (第二海工廠事件)",
    default = false,
    flag = "AutoFactory",
    callback = function(v)
        Config.AutoFactory = v
        if not v then StopTween() end
    end
})

--// 分頁 6：駕船出海 / 釣魚
Tabs.Sea:CreateDropdown({
    name = "選擇自動購買船隻",
    options = {
        "守護者號 (Guardian)", "海賊大帆船 (PirateGrandBrigade)", "哨兵號 (Sentinel)",
        "海賊雙桅船 (PirateBrigade)", "執法者號 (Enforcer)", "奇蹟號 (Miracle)"
    },
    default = "守護者號 (Guardian)",
    flag = "SelectBoatCN",
    callback = function(v) Config.SelectBoat = BoatMap[v] or "Guardian" end
})

Tabs.Sea:CreateSlider({
    name = "船隻巡航加速倍率 (預設 220)",
    min = 80,
    max = 380,
    default = 220,
    flag = "BoatSpeed",
    callback = function(v) Config.BoatSpeed = v end
})

State.ToggleControls["AutoSailSea"] = Tabs.Sea:CreateToggle({
    name = "全自動買船駕船出海巡航 (防卡岸邊 + 高速推進)",
    default = false,
    flag = "AutoSailSea",
    callback = function(v)
        Config.AutoSailSea = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoFarmSea"] = Tabs.Sea:CreateToggle({
    name = "自動擊殺附近海上事件 (海王類/恐怖鯊/海賊船)",
    default = false,
    flag = "AutoFarmSea",
    callback = function(v)
        Config.AutoFarmSea = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoMirageIsland"] = Tabs.Sea:CreateToggle({
    name = "自動飛往海市蜃樓島 / 史前火山島",
    default = false,
    flag = "AutoMirageIsland",
    callback = function(v)
        Config.AutoMirageIsland = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoCollectAzureEmber"] = Tabs.Sea:CreateToggle({
    name = "自動收集狐狸島藍焰",
    default = false,
    flag = "AutoCollectAzureEmber",
    callback = function(v)
        Config.AutoCollectAzureEmber = v
        if not v then StopTween() end
    end
})

Tabs.Sea:CreateDivider()

Tabs.Sea:CreateDropdown({
    name = "選擇自動購買魚餌類型",
    options = {
        "基礎魚餌 (Basic Bait)", "海帶魚餌 (Kelp Bait)", "優質魚餌 (Good Bait)",
        "寒冰魚餌 (Frozen Bait)", "深海魚餌 (Abyssal Bait)"
    },
    default = "基礎魚餌 (Basic Bait)",
    flag = "SelectBaitCN",
    callback = function(v) Config.SelectBait = BaitMap[v] or "Basic Bait" end
})

Tabs.Sea:CreateButton({
    name = "立即購買選定魚餌 (10 個)",
    callback = function()
        task.spawn(function()
            local _, res = SyncInvoke("Fishing", "BuyBait", Config.SelectBait, 10)
            if res == nil then
                _, res = SyncInvoke("BuyBait", Config.SelectBait, 10)
            end
            Notify(SCRIPT_TITLE, "魚餌購買回應：" .. tostring(res or "已發送購買請求"), 3)
        end)
    end
})

State.ToggleControls["AutoBuyBait"] = Tabs.Sea:CreateToggle({
    name = "釣魚時魚餌不足自動購買",
    default = true,
    flag = "AutoBuyBait",
    callback = function(v) Config.AutoBuyBait = v end
})

State.ToggleControls["AutoFishing"] = Tabs.Sea:CreateToggle({
    name = "全自動釣魚 (自動買餌 + 偵測浮標下沉收竿)",
    default = false,
    flag = "AutoFishing",
    callback = function(v) Config.AutoFishing = v end
})

--// 分頁 7：全中文島嶼傳送
Tabs.Teleport:CreateButton({
    name = "傳送至第一海",
    callback = function() SafeInvoke("TravelMain") end
})

Tabs.Teleport:CreateButton({
    name = "傳送至第二海",
    callback = function() SafeInvoke("TravelDressrosa") end
})

Tabs.Teleport:CreateButton({
    name = "傳送至第三海",
    callback = function() SafeInvoke("TravelZou") end
})

Tabs.Teleport:CreateButton({
    name = "前往第三海海底城 (潛水艇自動傳送)",
    callback = EnterSubmergedIsland
})

Tabs.Teleport:CreateDivider()

Tabs.Teleport:CreateDropdown({
    name = "選擇目標島嶼",
    options = BuildIslandDropdownList(),
    flag = "SelectedIsland",
    callback = function(v) Config.SelectedIsland = v end
})

Tabs.Teleport:CreateButton({
    name = "前往選定島嶼",
    callback = function()
        if Config.SelectedIsland ~= "" then
            GoToIsland(Config.SelectedIsland)
        end
    end
})

Tabs.Teleport:CreateButton({
    name = "緊急停止飛行 / 解除空中卡死",
    callback = StopTween
})

--// 分頁 8：完整功能商店
local ShopItems = {
    { "購買月步 (Geppo)", { "BuyHaki", "Geppo" } },
    { "購買武裝色霸氣 (Buso)", { "BuyHaki", "Buso" } },
    { "購買剃 (Soru)", { "BuyHaki", "Soru" } },
    { "購買見聞色霸氣 (Ken)", { "KenTalk", "Buy" } },
    { "購買暗黑腿 (Black Leg)", { "BuyBlackLeg" } },
    { "購買電擊 (Electro)", { "BuyElectro" } },
    { "購買魚人空手道 (Fishman Karate)", { "BuyFishmanKarate" } },
    { "購買龍爪 (Dragon Claw)", { "BlackbeardReward", "DragonClaw", "2" } },
    { "購買超人拳 (Superhuman)", { "BuySuperhuman" } },
    { "購買死亡之步 (Death Step)", { "BuyDeathStep" } },
    { "購買鯊人空手道 (Sharkman Karate)", { "BuySharkmanKarate" } },
    { "購買電爪 (Electric Claw)", { "BuyElectricClaw" } },
    { "購買龍爪拳 (Dragon Talon)", { "BuyDragonTalon" } },
    { "購買神人拳 (Godhuman)", { "BuyGodhuman" } },
    { "購買血腥藝術 (Sanguine Art)", { "BuySanguineArt" } },
    { "購買靈魂手杖 (Soul Cane)", { "BuyItem", "Soul Cane" } },
    { "購買比森托大刀 (Bisento)", { "BuyItem", "Bisento" } },
    { "購買卡布查彈弓 (Kabucha)", { "BlackbeardReward", "Slingshot", "2" } },
    { "切換食屍鬼種族 (Ghoul)", { "Ectoplasm", "Change", 4 } },
    { "切換賽博格種族 (Cyborg)", { "CyborgTrainer", "Buy" } },
    { "重置屬性點數 (Reset Stats)", { "BlackbeardReward", "Refund", "2" } },
    { "隨機重抽種族 (Race Reroll)", { "BlackbeardReward", "Reroll", "2" } }
}

for _, entry in ipairs(ShopItems) do
    Tabs.Shop:CreateButton({
        name = entry[1],
        callback = function()
            task.spawn(function()
                local _, res = SyncInvoke(table.unpack(entry[2]))
                local msg = (type(res) == "string" and res ~= "") and res or (res == false and "條件不足或已擁有！" or "已執行：" .. entry[1])
                Notify(SCRIPT_TITLE .. " - 商店", msg, 3)
            end)
        end
    })
end

--// 分頁 9：加點 / 果實 / 透視
Tabs.StatsFruit:CreateDropdown({
    name = "選擇自動加點屬性",
    options = { "近戰 (Melee)", "防禦 (Defense)", "刀劍 (Sword)", "槍砲 (Gun)", "惡魔果實 (Demon Fruit)" },
    default = "近戰 (Melee)",
    flag = "SelectedStatCN",
    callback = function(v) Config.SelectedStat = StatMap[v] or "Melee" end
})

State.ToggleControls["AutoStats"] = Tabs.StatsFruit:CreateToggle({
    name = "自動分配屬性點數",
    default = false,
    flag = "AutoStats",
    callback = function(v) Config.AutoStats = v end
})

Tabs.StatsFruit:CreateDivider()

Tabs.StatsFruit:CreateButton({
    name = "立即隨機抽取惡魔果實",
    callback = function() BuyRandomFruitNow(false) end
})

State.ToggleControls["AutoRandomFruit"] = Tabs.StatsFruit:CreateToggle({
    name = "自動定時抽果實 (每 5 秒嘗試)",
    default = false,
    flag = "AutoRandomFruit",
    callback = function(v) Config.AutoRandomFruit = v end
})

State.ToggleControls["AutoFindFruit"] = Tabs.StatsFruit:CreateToggle({
    name = "自動尋找並飛行拾取地圖果實",
    default = false,
    flag = "AutoFindFruit",
    callback = function(v)
        Config.AutoFindFruit = v
        if not v then StopTween() end
    end
})

Tabs.StatsFruit:CreateButton({
    name = "立即將背包所有果實存入倉庫",
    callback = function()
        StoreAllBackpackFruits()
        Notify(SCRIPT_TITLE, "已嘗試存入所有背包果實！", 3)
    end
})

State.ToggleControls["AutoStoreFruit"] = Tabs.StatsFruit:CreateToggle({
    name = "自動將背包果實存入倉庫",
    default = false,
    flag = "AutoStoreFruit",
    callback = function(v) Config.AutoStoreFruit = v end
})

Tabs.StatsFruit:CreateDivider()

State.ToggleControls["ESPFruit"] = Tabs.StatsFruit:CreateToggle({
    name = "惡魔果實位置透視",
    default = false,
    flag = "ESPFruit",
    callback = function(v) Config.ESPFruit = v end
})

State.ToggleControls["ESPChest"] = Tabs.StatsFruit:CreateToggle({
    name = "寶箱位置透視",
    default = false,
    flag = "ESPChest",
    callback = function(v) Config.ESPChest = v end
})

State.ToggleControls["ESPPlayer"] = Tabs.StatsFruit:CreateToggle({
    name = "玩家位置透視",
    default = false,
    flag = "ESPPlayer",
    callback = function(v) Config.ESPPlayer = v end
})

--// 分頁 10：普攻設定 / 探測器
Tabs.Misc:CreateButton({
    name = "📡 深度環境探測器 (抓取周遭 NPC 與 Remote 並複製)",
    callback = RunDeepEnvironmentDump
})

State.ToggleControls["AutoPunch"] = Tabs.Misc:CreateToggle({
    name = "全自動普攻連擊",
    default = true,
    flag = "AutoPunch",
    callback = function(v) Config.AutoPunch = v end
})

State.ToggleControls["FastAttack"] = Tabs.Misc:CreateToggle({
    name = "極速攻速連擊",
    default = true,
    flag = "FastAttack",
    callback = function(v) Config.FastAttack = v end
})

State.ToggleControls["AutoSkill"] = Tabs.Misc:CreateToggle({
    name = "自動施放招式總開關",
    default = true,
    flag = "AutoSkill",
    callback = function(v) Config.AutoSkill = v end
})

State.ToggleControls["SkillZ"] = Tabs.Misc:CreateToggle({
    name = "自動施放 Z 招式",
    default = true,
    flag = "SkillZ",
    callback = function(v) Config.SkillZ = v end
})

State.ToggleControls["SkillX"] = Tabs.Misc:CreateToggle({
    name = "自動施放 X 招式",
    default = true,
    flag = "SkillX",
    callback = function(v) Config.SkillX = v end
})

State.ToggleControls["SkillC"] = Tabs.Misc:CreateToggle({
    name = "自動施放 C 招式",
    default = true,
    flag = "SkillC",
    callback = function(v) Config.SkillC = v end
})

State.ToggleControls["AutoHaki"] = Tabs.Misc:CreateToggle({
    name = "自動開啟武裝色霸氣",
    default = true,
    flag = "AutoHaki",
    callback = function(v) Config.AutoHaki = v end
})

State.ToggleControls["AutoKen"] = Tabs.Misc:CreateToggle({
    name = "自動開啟見聞色霸氣",
    default = false,
    flag = "AutoKen",
    callback = function(v) Config.AutoKen = v end
})

State.ToggleControls["BringMob"] = Tabs.Misc:CreateToggle({
    name = "自動聚怪",
    default = true,
    flag = "BringMob",
    callback = function(v) Config.BringMob = v end
})

Tabs.Misc:CreateSlider({
    name = "飛行移動速度 (預設 300)",
    min = 80,
    max = 450,
    default = 300,
    flag = "TweenSpeed",
    callback = function(v) Config.TweenSpeed = v end
})

Tabs.Misc:CreateSlider({
    name = "貼身出拳距離 (預設 6 格)",
    min = 3,
    max = 18,
    default = 6,
    flag = "FarmDistance",
    callback = function(v) Config.FarmDistance = v end
})

Tabs.Misc:CreateButton({
    name = "一鍵兌換所有經驗序號",
    callback = function()
        local codes = {
            "KITT_RESET", "Sub2CaptainMaui", "kittgaming", "Sub2Fer999", "Enyu_is_Pro",
            "Magicbus", "JCWK", "Starcodeheo", "Bluxxy", "fudd10_v2", "SUB2GAMERROBOT_EXP1",
            "Sub2NoobMaster123", "Sub2UncleKizaru", "Sub2Daigrock", "Axiore", "TantaiGaming",
            "StrawHatMaine", "Sub2OfficialNoobie", "Fudd10", "Bignews", "TheGreatAce"
        }
        local redeem = Remotes:FindFirstChild("Redeem")
        if redeem then
            task.spawn(function()
                for _, c in ipairs(codes) do
                    pcall(function() redeem:InvokeServer(c) end)
                    task.wait(0.15)
                end
                Notify(SCRIPT_TITLE, "已完成序號兌換！", 4)
            end)
        end
    end
})

Tabs.Misc:CreateButton({
    name = "移除霧氣與雨天特效",
    callback = function()
        Lighting.FogEnd = 100000
        local rain = Lighting:FindFirstChild("RainCorrection")
        if rain then rain.Enabled = false end
    end
})

--// ==========================================
--// 主自動化迴圈
--// ==========================================
local patrolIdx = 1
local lastQuestAcceptTick = 0

task.spawn(function()
    while State.Running do
        local ok, err = pcall(function()
            if Config.AutoRaceV4Trial then RunAutoRaceV4Step() return end
            if Config.AutoRaceV2 then RunAutoRaceV2Step() return end
            if Config.AutoRaceV3 then RunAutoRaceV3Step() return end
            if Config.AutoDoughKingPrep then RunAutoDoughKingPrepStep() return end
            if Config.AutoPhoenixPrep then RunAutoPhoenixPrepStep() return end
            if Config.AutoDragonDojo then RunAutoDragonDojoStep() return end
            if Config.AutoRainbowHaki then RunAutoRainbowHakiStep() return end
            if Config.AutoSailSea or Config.AutoFarmSea then RunAutoSailAndSeaFarm() return end
            if Config.AutoRaid then RunAutoRaidStep() return end

            if Config.AutoFactory then
                if not Sea2 then SetToggleState("AutoFactory", false) return end
                SetStatus("討伐 SMILE 工廠核心")
                local core = FindEnemyByNames({ "Core" })
                if core then PerformCombatAttack(core) else TweenTo(CFrame.new(448.46, 199.35, -441.38)) end
                return
            end

            if Config.AutoBartilo then
                if not Sea2 then SetToggleState("AutoBartilo", false) return end
                SetStatus("執行巴托洛米奧任務")
                local jeremy = FindEnemyByNames({ "Jeremy" })
                if jeremy then PerformCombatAttack(jeremy) return end
                local swan = FindEnemyByNames({ "Swan Pirate" })
                if swan then PerformCombatAttack(swan) else TweenTo(CFrame.new(1068, 137, 1322)) end
                return
            end

            if Config.AutoFarmLevel then
                local q = GetCurrentQuestData()
                SetStatus("自動農等：" .. q.mob)
                if State.LastQuestNpcName ~= q.quest then
                    State.LastQuestNpcName = q.quest
                    State.QuestTryCount = 0
                end
                local activeText = GetActiveQuestText()
                local hasValidQuest = activeText and string.find(activeText, q.mob, 1, true) ~= nil
                if hasValidQuest then
                    State.QuestTryCount = 0
                elseif State.QuestTryCount < 3 then
                    if activeText and not string.find(activeText, q.mob, 1, true) then
                        SafeInvoke("AbandonQuest")
                    end
                    if GetDistance(q.npc) > 14 then
                        TweenTo(q.npc * CFrame.new(0, 3, 0))
                    else
                        SetAntiGravity(true)
                        local hrp = GetHRP()
                        if hrp then hrp.AssemblyLinearVelocity = Vector3.zero end
                        if tick() - lastQuestAcceptTick >= 1.2 then
                            lastQuestAcceptTick = tick()
                            State.QuestTryCount += 1
                            SafeInvoke("StartQuest", q.quest, q.idx)
                        end
                    end
                    return
                end

                local target = FindEnemyByNames({ q.mob })
                if target then
                    if Config.AutoFarmMastery then
                        local hum = target:FindFirstChildOfClass("Humanoid")
                        local hpPct = (hum and hum.MaxHealth > 0) and (hum.Health / hum.MaxHealth * 100) or 100
                        if hpPct <= Config.MasteryHealthPct then
                            PerformCombatAttack(target, "Blox Fruit")
                            return
                        end
                    end
                    PerformCombatAttack(target)
                else
                    local spawns = GetSpawnPoints(q.mob, q.spawn)
                    if #spawns > 0 then
                        if patrolIdx > #spawns then patrolIdx = 1 end
                        local nextPt = spawns[patrolIdx] * CFrame.new(0, 12, 0)
                        TweenTo(nextPt)
                        if GetDistance(nextPt) < 30 then
                            patrolIdx = patrolIdx + 1
                            if patrolIdx > #spawns then State.QuestTryCount = 0 end
                        end
                    end
                end
                return
            end

            if Config.AutoFarmNearest then
                local hrp = GetHRP()
                if hrp then
                    local nearest, minD = nil, math.huge
                    for _, e in ipairs(EnemiesFolder:GetChildren()) do
                        if IsAlive(e) then
                            local part = GetModelPart(e)
                            if part then
                                local d = (part.Position - hrp.Position).Magnitude
                                if d < minD then minD = d nearest = e end
                            end
                        end
                    end
                    if nearest then
                        SetStatus("擊殺最近敵人：" .. nearest.Name)
                        PerformCombatAttack(nearest)
                    else
                        local q = GetCurrentQuestData()
                        TweenTo(q.spawn * CFrame.new(0, 15, 0))
                    end
                end
                return
            end

            if Config.AutoAttackBoss and Config.ChooseBoss ~= "" and Config.ChooseBoss ~= "目前無已載入 Boss" then
                SetStatus("討伐指定首領：" .. Config.ChooseBoss)
                local boss = FindEnemyByNames({ Config.ChooseBoss })
                if boss then
                    PerformCombatAttack(boss)
                else
                    local spawns = GetSpawnPoints(Config.ChooseBoss)
                    if #spawns > 0 then TweenTo(spawns[1] * CFrame.new(0, 15, 0)) end
                end
                return
            end

            if Config.AutoAttackAllBoss then
                for _, e in ipairs(EnemiesFolder:GetChildren()) do
                    if IsAlive(e) and e:GetAttribute("IsBoss") then
                        SetStatus("討伐首領：" .. e.Name)
                        PerformCombatAttack(e)
                        return
                    end
                end
                return
            end

            if Config.AutoFarmMaterial and Config.ChooseMaterial ~= "" then
                SetStatus("農取材料：" .. Config.ChooseMaterial)
                local matInfo = MaterialTable[Config.ChooseMaterial]
                if matInfo then
                    local mob = FindEnemyByNames(matInfo.mobs)
                    if mob then PerformCombatAttack(mob) elseif matInfo.pos then TweenTo(matInfo.pos) end
                end
                return
            end

            if Config.AutoFarmBones then
                SetStatus("第三海鬧鬼城堡刷骨頭")
                local mob = FindEnemyByNames({ "Reborn Skeleton", "Living Zombie", "Demonic Soul", "Posessed Mummy" })
                if mob then PerformCombatAttack(mob) else TweenTo(CFrame.new(-9506, 172, 6032)) end
                return
            end

            if Config.AutoCakePrince then
                SetStatus("刷怪召喚 / 討伐蛋糕王子")
                local boss = FindEnemyByNames({ "Cake Prince", "Dough King" })
                if boss then PerformCombatAttack(boss) return end
                local mob = FindEnemyByNames({ "Cookie Crafter", "Cake Guard", "Baking Staff", "Head Baker" })
                if mob then PerformCombatAttack(mob) else TweenTo(CFrame.new(-2091, 70, -12142)) end
                return
            end

            if Config.AutoEliteHunter then
                SetStatus("尋找並討伐精英獵人")
                local elite = FindEnemyByNames({ "Diablo", "Deandre", "Urban" })
                if elite then
                    PerformCombatAttack(elite)
                else
                    local activeText = GetActiveQuestText()
                    if not activeText then SafeInvoke("EliteHunter") end
                end
                return
            end

            if Config.AutoPiratesSea then
                SetStatus("海上城堡海賊襲擊防守")
                local pirate = FindEnemyByNames({
                    "Galley Pirate", "Galley Captain", "Raider", "Mercenary", "Vampire", "Zombie",
                    "Snow Trooper", "Winter Warrior", "Lab Subordinate", "Horned Warrior", "Magma Ninja",
                    "Lava Pirate", "Ship Deckhand", "Ship Engineer", "Ship Steward", "Ship Officer",
                    "Arctic Warrior", "Snow Lurker", "Sea Soldier", "Water Fighter"
                }, 1800)
                if pirate then PerformCombatAttack(pirate) else TweenTo(CFrame.new(-5543, 313, -2964)) end
                return
            end

            if Config.AutoMirageIsland then
                SetStatus("搜尋海市蜃樓島 / 史前火山島")
                local locs = WorldOrigin:FindFirstChild("Locations")
                local mirage = locs and (locs:FindFirstChild("Mirage Island") or locs:FindFirstChild("Prehistoric Island"))
                if mirage then TweenTo(mirage.CFrame * CFrame.new(0, 140, 0)) end
                return
            end

            if Config.AutoCollectAzureEmber then
                SetStatus("收集狐狸島藍焰")
                local ember = Workspace:FindFirstChild("AttachedAzureEmber") or Workspace:FindFirstChild("AzureEmber")
                if not ember then
                    for _, obj in ipairs(Workspace:GetDescendants()) do
                        if obj:IsA("BasePart") and (obj.Name == "AzureEmber" or obj.Name == "AttachedAzureEmber") then
                            ember = obj
                            break
                        end
                    end
                end
                if ember and ember:IsA("BasePart") then
                    TweenTo(ember.CFrame)
                    if GetDistance(ember.CFrame) <= 22 then TouchPart(ember) end
                end
                return
            end

            if Config.AutoFindFruit then
                local fruitPart = FindNearestDroppedFruit()
                if fruitPart then
                    SetStatus("拾取地圖果實")
                    TweenTo(fruitPart.CFrame)
                    if GetDistance(fruitPart.CFrame) <= 22 then TouchPart(fruitPart) end
                    return
                end
            end

            if Config.AutoCollectChest then
                local chest = FindNearestChest()
                if chest then
                    SetStatus("收集最近寶箱")
                    TweenTo(chest.CFrame)
                    if GetDistance(chest.CFrame) <= 22 then TouchPart(chest) end
                    return
                end
            end

            SetStatus("待機中")
        end)

        if not ok then
            warn("[" .. SCRIPT_TITLE .. " MainLoop]: " .. tostring(err))
            task.wait(0.25)
        else
            task.wait(0.06)
        end
    end
end)

--// 次要背景迴圈 (屬性加點 / 存果 / 自動買餌與釣魚 / 見聞色)
local lastFishCastTick = 0
local lastBaitBuyTick = 0
local lastBobberY = nil
local lastKenTick = 0

task.spawn(function()
    while State.Running do
        pcall(function()
            if Config.AutoRaceV4Awaken and not Config.AutoRaceV4Trial then
                RunAutoRaceV4Step()
            end
            if Config.AutoStats then
                local data = LocalPlayer:FindFirstChild("Data")
                local pts = data and data:FindFirstChild("Points")
                if pts and pts.Value > 0 then
                    SafeInvoke("AddPoint", Config.SelectedStat or "Melee", math.min(pts.Value, 3))
                end
            end
            if Config.AutoStoreFruit then
                StoreAllBackpackFruits()
            end

            if Config.AutoFishing then
                if Config.AutoBuyBait and (tick() - lastBaitBuyTick >= 15.0) then
                    lastBaitBuyTick = tick()
                    SafeInvoke("Fishing", "BuyBait", Config.SelectBait, 5)
                    SafeInvoke("BuyBait", Config.SelectBait, 5)
                end

                local char = LocalPlayer.Character
                local hum = char and char:FindFirstChildOfClass("Humanoid")
                local tool = char and char:FindFirstChildWhichIsA("Tool")
                if (not tool or not tool.Name:lower():find("rod")) and hum then
                    for _, t in ipairs(LocalPlayer.Backpack:GetChildren()) do
                        if t:IsA("Tool") and t.Name:lower():find("rod") then
                            hum:EquipTool(t)
                            tool = t
                            break
                        end
                    end
                end

                if tool and tool.Name:lower():find("rod") then
                    local bobber = tool:FindFirstChild("Bobber", true) or Workspace:FindFirstChild(LocalPlayer.Name .. "_Bobber")
                    if not bobber then
                        lastBobberY = nil
                        if tick() - lastFishCastTick >= 2.0 then
                            lastFishCastTick = tick()
                            tool:Activate()
                        end
                    else
                        local bPart = bobber:IsA("BasePart") and bobber or bobber:FindFirstChildWhichIsA("BasePart")
                        if bPart then
                            local curY = bPart.Position.Y
                            if (lastBobberY and (lastBobberY - curY) > 0.65) or (tick() - lastFishCastTick >= 12.0) then
                                lastFishCastTick = tick()
                                lastBobberY = nil
                                tool:Activate()
                            else
                                lastBobberY = curY
                            end
                        end
                    end
                end
            end

            if Config.AutoKen and CommE then
                local char = LocalPlayer.Character
                if char and not char:FindFirstChild("Highlight") and (tick() - lastKenTick >= 2.5) then
                    lastKenTick = tick()
                    pcall(function() CommE:FireServer("Ken", true) end)
                end
            end
        end)
        task.wait(0.35)
    end
end)

--// 定時抽果迴圈
task.spawn(function()
    while State.Running do
        pcall(function()
            if Config.AutoRandomFruit then
                BuyRandomFruitNow(true)
            end
        end)
        task.wait(5.0)
    end
end)

--// ESP 透視迴圈
task.spawn(function()
    while State.Running do
        pcall(function()
            for _, obj in ipairs(Workspace:GetDescendants()) do
                if (obj:IsA("Tool") or obj:IsA("Model")) and (obj.Name:find("Fruit") or obj:GetAttribute("OriginalName")) and obj:FindFirstChild("Handle") then
                    local hl = obj:FindFirstChild("KANLINNIA_ESP")
                    if Config.ESPFruit then
                        if not hl then
                            hl = Instance.new("Highlight")
                            hl.Name = "KANLINNIA_ESP"
                            hl.FillColor = Color3.fromRGB(255, 80, 80)
                            hl.Parent = obj
                        end
                    elseif hl then
                        hl:Destroy()
                    end
                end
            end
            for _, chest in ipairs(CollectionService:GetTagged("_ChestTagged")) do
                if chest and chest:IsA("BasePart") then
                    local hl = chest:FindFirstChild("KANLINNIA_ESP")
                    if Config.ESPChest and not chest:GetAttribute("IsDisabled") then
                        if not hl then
                            hl = Instance.new("Highlight")
                            hl.Name = "KANLINNIA_ESP"
                            hl.FillColor = Color3.fromRGB(255, 215, 0)
                            hl.Parent = chest
                        end
                    elseif hl then
                        hl:Destroy()
                    end
                end
            end
            for _, plr in ipairs(Players:GetPlayers()) do
                if plr ~= LocalPlayer and plr.Character then
                    local hl = plr.Character:FindFirstChild("KANLINNIA_ESP")
                    if Config.ESPPlayer then
                        if not hl then
                            hl = Instance.new("Highlight")
                            hl.Name = "KANLINNIA_ESP"
                            hl.FillColor = Color3.fromRGB(0, 200, 255)
                            hl.Parent = plr.Character
                        end
                    elseif hl then
                        hl:Destroy()
                    end
                end
            end
        end)
        task.wait(1.0)
    end
end)

--// 清理函數
_G.KANLINNIA_CLEANUP = function()
    State.Running = false
    StopTween()
    for _, conn in ipairs(State.Connections) do
        pcall(function() conn:Disconnect() end)
    end
    pcall(function() Rayfield:Destroy() end)
end

Notify(SCRIPT_TITLE, "V2.20 載入完成！原生縮小膠囊已改名為 KANLINNIA hubX 喜蝦。", 5)

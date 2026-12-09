repeat task.wait(0.05) until game:IsLoaded()

if _G.KANLINNIA_CLEANUP then
    pcall(_G.KANLINNIA_CLEANUP)
    task.wait(0.15)
end

local SCRIPT_VERSION = "V3.25"
local SCRIPT_TITLE = "KANLINNIA hubX 喜蝦 " .. SCRIPT_VERSION

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local CollectionService = game:GetService("CollectionService")
local VirtualUser = game:GetService("VirtualUser")
local CoreGui = game:GetService("CoreGui")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

--// 清理舊版殘留介面與踏板
for _, root in ipairs({ CoreGui, PlayerGui }) do
    for _, g in ipairs(root:GetChildren()) do
        if g:IsA("ScreenGui") and (g.Name:find("KANLINNIA") or g.Name:find("Rayfield")) then
            pcall(function() g:Destroy() end)
        end
    end
end
pcall(function()
    if type(gethui) == "function" then
        for _, g in ipairs(gethui():GetChildren()) do
            if g:IsA("ScreenGui") and (g.Name:find("KANLINNIA") or g.Name:find("Rayfield")) then
                pcall(function() g:Destroy() end)
            end
        end
    end
end)
if Workspace:FindFirstChild("KANLINNIA_WaterPad") then
    pcall(function() Workspace.KANLINNIA_WaterPad:Destroy() end)
end

--// 載入 Rayfield Gen2 UI
local Rayfield = loadstring(game:HttpGet("https://sirius.menu/gen2"))()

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
local SeaTag = Sea3 and "第三海" or (Sea2 and "第二海" or (Sea1 and "第一海" or "未知海域"))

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
    AutoKen = true,
    AutoRaceSkillT = false,
    AutoSafeMode = false,
    SafeHealthPct = 30,
    WaterWalk = false,
    InfiniteJump = false,
    NoFogLoop = true,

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
    AutoEliteHunter = false,
    AutoPiratesSea = false,
    AutoFactory = false,
    AutoDragonDojo = false,
    AutoRainbowHaki = false,

    SelectChip = "Flame",
    AutoRaid = false,

    SelectBoat = "Guardian",
    BoatSpeed = 240,
    AutoSailSea = false,
    AutoFarmSea = false,
    AutoVolcanoEvent = false,
    AutoMirageIsland = false,
    AutoCollectAzureEmber = false,
    SelectBait = "Basic Bait",
    AutoBuyBait = true,
    AutoFishing = false,

    AutoRaceV2 = false,
    AutoRaceV3 = false,
    AutoRaceV4Awaken = false,

    SelectedIsland = "",
    SelectedStat = "Melee",
    AutoStats = false,
    AutoRandomFruit = false,
    AutoFindFruit = false,
    AutoStoreFruit = false,

    ESPFruit = false,
    ESPChest = false,
    ESPPlayer = false,
    ESPIsland = false
}

local State = {
    Running = true,
    StatusText = "待機中",
    IsHealing = false,
    Connections = {},
    ActiveTween = nil,
    LastTweenTarget = nil,
    LastTweenTick = 0,
    Teleporting = false,
    CachedSessionID = nil,
    GCCombatController = nil,
    GCSendHits = nil,
    QuestTryCount = 0,
    LastQuestKey = "",
    ToggleControls = {},
    LearnedNPCs = {}
}

local Window = Rayfield:CreateWindow({
    name = "KANLINNIA hubX 喜蝦",
    subtitle = SCRIPT_VERSION .. " • " .. SeaTag,
    sidebarLayout = true,
    configuration = {
        enabled = true,
        folderName = "KANLINNIA_HubX",
        fileName = "Config_V325"
    }
})

--// ==========================================
--// 縮小膠囊文字與位置鎖定
--// ==========================================
task.spawn(function()
    local guiParent = CoreGui
    pcall(function() if type(gethui) == "function" then guiParent = gethui() end end)

    local pillCustomPos = UDim2.new(0, 14, 0.5, 0)
    local isDraggingPill = false

    local function BindPillDrag(pillFrame)
        if not pillFrame or pillFrame:GetAttribute("KANLINNIA_PillBound") then return end
        pillFrame:SetAttribute("KANLINNIA_PillBound", true)
        local dragStart, startPos = nil, nil
        pillFrame.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                isDraggingPill = true
                dragStart = input.Position
                startPos = pillFrame.Position
            end
        end)
        UserInputService.InputChanged:Connect(function(input)
            if isDraggingPill and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
                local delta = input.Position - dragStart
                pillCustomPos = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
                pillFrame.Position = pillCustomPos
            end
        end)
        UserInputService.InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                isDraggingPill = false
            end
        end)
    end

    table.insert(State.Connections, RunService.RenderStepped:Connect(function()
        if not State.Running then return end
        for _, gui in ipairs(guiParent:GetChildren()) do
            if gui:IsA("ScreenGui") and gui.Name:find("Rayfield") then
                for _, child in ipairs(gui:GetDescendants()) do
                    if child:IsA("TextLabel") then
                        local low = child.Text:lower()
                        if low:find("rayfield") then
                            child.Text = "KANLINNIA hubX 喜蝦"
                            child.TextTruncate = Enum.TextTruncate.None
                        elseif low:find("tap to show") then
                            child.Text = "點擊展開介面"
                        end
                    end
                    if child:IsA("Frame") and child.Visible then
                        local sz = child.AbsoluteSize
                        if sz.X >= 90 and sz.X <= 360 and sz.Y >= 24 and sz.Y <= 75 then
                            if child.Parent == gui or (child.Parent and child.Parent:IsA("ScreenGui")) then
                                BindPillDrag(child)
                                if child.Size.X.Scale == 0 and child.Size.X.Offset > 0 and child.Size.X.Offset < 235 then
                                    child.Size = UDim2.new(0, 235, child.Size.Y.Scale, child.Size.Y.Offset)
                                end
                                if not isDraggingPill and child.AbsolutePosition.Y < 110 then
                                    child.AnchorPoint = Vector2.new(0, 0.5)
                                    child.Position = pillCustomPos
                                end
                            end
                        end
                    end
                end
            end
        end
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

--// ==========================================
--// 完整去霧與視覺清理函數
--// ==========================================
local function ApplyNoFog()
    pcall(function()
        Lighting.FogEnd = 9e9
        Lighting.FogStart = 9e9
        for _, v in ipairs(Lighting:GetChildren()) do
            if v:IsA("Atmosphere") then
                v.Density = 0
                v.Offset = 0
                v.Glare = 0
                v.Haze = 0
            elseif v:IsA("BlurEffect") or v:IsA("ColorCorrectionEffect") or v:IsA("SunRaysEffect") then
                if v.Name:lower():find("rain") or v.Name:lower():find("fog") or v.Name:lower():find("mist") or v.Name:lower():find("sea") then
                    v.Enabled = false
                end
            end
        end
        for _, obj in ipairs(Workspace:GetDescendants()) do
            if obj:IsA("BasePart") then
                local n = obj.Name:lower()
                if n == "fog" or n:find("fogplane") or n:find("mist") or n:find("sea_fog") then
                    obj.Transparency = 1
                end
            end
        end
    end)
end
ApplyNoFog()

--// ==========================================
--// 基礎核心函數與互動觸發器
--// ==========================================
local function SafeInvoke(...)
    local args = { ... }
    task.spawn(function()
        pcall(function() CommF_:InvokeServer(table.unpack(args)) end)
    end)
end

local function SyncInvoke(...)
    local args = { ... }
    local ok, res = pcall(function() return CommF_:InvokeServer(table.unpack(args)) end)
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
    return hum ~= nil and hrp ~= nil and hum.Health > 0
end

local function GetModelPart(model)
    if not model then return nil end
    if model:IsA("BasePart") then return model end
    return model:FindFirstChild("HumanoidRootPart") or model:FindFirstChild("Handle") or model.PrimaryPart or model:FindFirstChildWhichIsA("BasePart")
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

local function InteractNearby(radius)
    local hrp = GetHRP()
    if not hrp then return end
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if obj:IsA("ProximityPrompt") and type(fireproximityprompt) == "function" then
            local p = obj.Parent
            local part = p and (p:IsA("BasePart") and p or (p:IsA("Model") and GetModelPart(p)))
            if part and (part.Position - hrp.Position).Magnitude <= radius then
                pcall(fireproximityprompt, obj)
            end
        elseif obj:IsA("ClickDetector") and type(fireclickdetector) == "function" then
            local p = obj.Parent
            local part = p and (p:IsA("BasePart") and p or (p:IsA("Model") and GetModelPart(p)))
            if part and (part.Position - hrp.Position).Magnitude <= radius then
                pcall(fireclickdetector, obj)
            end
        end
    end
end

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
            if part:IsA("BasePart") and part.CanCollide then part.CanCollide = false end
        end
    else
        if bv then bv:Destroy() end
    end
end

local boatSteerConnection = nil
local function StopBoatNavigation()
    if boatSteerConnection then
        pcall(function() boatSteerConnection:Disconnect() end)
        boatSteerConnection = nil
    end
    local folder = Workspace:FindFirstChild("Boats")
    if folder then
        for _, boat in ipairs(folder:GetChildren()) do
            local owner = boat:FindFirstChild("Owner")
            if owner and (tostring(owner.Value) == LocalPlayer.Name or tostring(owner.Value) == tostring(LocalPlayer.UserId)) then
                local seat = boat:FindFirstChildWhichIsA("VehicleSeat", true)
                if seat then
                    seat.AssemblyLinearVelocity = Vector3.zero
                    seat.AssemblyAngularVelocity = Vector3.zero
                end
            end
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
    local keepOn = {
        AutoPunch = true, FastAttack = true, AutoSkill = true,
        SkillZ = true, SkillX = true, SkillC = true,
        AutoHaki = true, AutoKen = true, BringMob = true,
        AutoBuyBait = true, NoFogLoop = true
    }
    for k, v in pairs(Config) do
        if type(v) == "boolean" and not keepOn[k] then
            SetToggleState(k, false)
        end
    end
    State.IsHealing = false
    StopBoatNavigation()
    StopTween()
    SetStatus("已緊急停止全部自動化")
    Notify(SCRIPT_TITLE, "已關閉所有自動農怪、副本與駕船開關！", 3)
end

local function RunBackgroundAutoCalibration()
    pcall(function()
        local npcs = Workspace:FindFirstChild("NPCs")
        if npcs then
            for _, npc in ipairs(npcs:GetChildren()) do
                local part = GetModelPart(npc)
                if part then State.LearnedNPCs[npc.Name] = part.Position end
            end
        end
    end)
end
task.spawn(RunBackgroundAutoCalibration)

local function RunDeepEnvironmentDump()
    RunBackgroundAutoCalibration()
    local lines = {
        "=== " .. SCRIPT_TITLE .. " 環境診斷報告 ===",
        "海域：" .. SeaTag .. " | 狀態：" .. State.StatusText
    }
    local hrp = GetHRP()
    if hrp then
        table.insert(lines, string.format("當前座標：%.1f, %.1f, %.1f", hrp.Position.X, hrp.Position.Y, hrp.Position.Z))
        table.insert(lines, "--- 周遭 150 格內互動物件 ---")
        for _, obj in ipairs(Workspace:GetDescendants()) do
            if (obj:IsA("ProximityPrompt") or obj:IsA("ClickDetector")) and obj.Parent then
                local p = obj.Parent
                local part = p:IsA("BasePart") and p or (p:IsA("Model") and GetModelPart(p))
                if part and (part.Position - hrp.Position).Magnitude <= 150 then
                    table.insert(lines, string.format("[%s] %s -> %s", obj.ClassName, obj.Name, p:GetFullName()))
                end
            end
        end
    end
    local fullText = table.concat(lines, "\n")
    if type(setclipboard) == "function" then
        pcall(setclipboard, fullText)
        Notify("診斷報告已複製", "已將周遭互動物件與座標複製到剪貼簿！", 5)
    else
        warn(fullText)
        Notify("診斷報告已輸出", "已輸出至 F9 控制台！", 4)
    end
end

--// ==========================================
--// 傳送門與飛行引擎
--// ==========================================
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
    local curDist = (hrp.Position - targetPos).Magnitude
    local best, bestDist = nil, math.huge
    for _, p in ipairs(portals) do
        local d = (p - targetPos).Magnitude
        if d < bestDist then bestDist = d best = p end
    end
    if best and (bestDist + 300 < curDist) then return best end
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

    if dist <= 14 then
        if State.ActiveTween then pcall(function() State.ActiveTween:Cancel() end) State.ActiveTween = nil end
        hrp.CFrame = targetCFrame
        hrp.AssemblyLinearVelocity = Vector3.zero
        return
    end

    if not State.Teleporting and dist > 1600 then
        local portal = FindNearestPortal(targetPos)
        if portal then
            State.Teleporting = true
            if State.ActiveTween then pcall(function() State.ActiveTween:Cancel() end) State.ActiveTween = nil end
            SafeInvoke("requestEntrance", portal)
            task.delay(1.0, function() State.Teleporting = false end)
            return
        end
    end

    local now = tick()
    if State.ActiveTween and State.LastTweenTarget and (State.LastTweenTarget - targetPos).Magnitude < 5 and (now - State.LastTweenTick) < 0.25 then
        return
    end
    if State.ActiveTween then pcall(function() State.ActiveTween:Cancel() end) end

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

--// ==========================================
--// 完整正常抽果系統 (自動飛往扭蛋 NPC + 雙重請求)
--// ==========================================
local function StoreAllBackpackFruits()
    for _, box in ipairs({ LocalPlayer.Backpack, LocalPlayer.Character }) do
        if box then
            for _, item in ipairs(box:GetChildren()) do
                if item:IsA("Tool") and (item.Name:find("Fruit") or item:GetAttribute("OriginalName")) then
                    local rawName = item:GetAttribute("OriginalName") or item.Name:gsub(" Fruit", "")
                    SafeInvoke("StoreFruit", rawName .. "-" .. rawName, item)
                end
            end
        end
    end
end

local isRollingFruit = false
local function RollGachaFruit(silent)
    if isRollingFruit then return end
    isRollingFruit = true

    local ok, err = pcall(function()
        -- 各海域真實 Blox Fruit Gacha / Zioles 位置
        local gachaPos = Sea3 and CFrame.new(-5058.77, 314.51, -3155.88)
            or (Sea2 and CFrame.new(-429.54, 71.76, 1836.18)
            or CFrame.new(-1448.0, 67.0, 11.0))

        RunBackgroundAutoCalibration()
        for npcName, pos in pairs(State.LearnedNPCs) do
            local low = npcName:lower()
            if low:find("gacha") or low:find("cousin") or low:find("zioles") then
                gachaPos = CFrame.new(pos)
                break
            end
        end

        if GetDistance(gachaPos) > 18 then
            if not silent then
                Notify(SCRIPT_TITLE, "正在飛往扭蛋 NPC (Blox Fruit Gacha)...", 3)
            end
            local startWait = tick()
            while GetDistance(gachaPos) > 18 and (tick() - startWait) < 10 and State.Running do
                TweenTo(gachaPos * CFrame.new(0, 3, 2))
                task.wait(0.2)
            end
        end

        StopTween()
        SetAntiGravity(true)
        InteractNearby(40)
        ClickDialogueOptionIfVisible()

        -- 嘗試新版與舊版 Remote 參數
        local _, res1 = SyncInvoke("Cousin", "Check")
        local _, res2 = SyncInvoke("Cousin", "Buy")
        local _, res3 = SyncInvoke("BloxFruitGacha", "Buy")

        task.wait(0.25)
        InteractNearby(40)
        ClickDialogueOptionIfVisible()

        if Config.AutoStoreFruit then
            task.wait(0.4)
            StoreAllBackpackFruits()
        end

        local finalReply = res2 or res3 or res1
        if not silent then
            if type(finalReply) == "string" and finalReply ~= "" then
                Notify(SCRIPT_TITLE, "抽果實結果：" .. finalReply, 4.5)
            else
                Notify(SCRIPT_TITLE, "已與扭蛋 NPC 互動抽果（若無獲得果實代表仍在 2 小時冷卻或貝里不足）", 4.5)
            end
        end
    end)

    isRollingFruit = false
    if not ok and not silent then
        Notify(SCRIPT_TITLE, "抽果實執行異常：" .. tostring(err), 3)
    end
end

--// ==========================================
--// 戰鬥 Hook、殘血高空回血鎖定與攻擊系統
--// ==========================================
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
                    if info and info.name == "SendHitsToServer" then State.GCSendHits = obj end
                end
            end
        end)
    end
end
ScanCombatHooks()

local function ResolveHitSessionID()
    if State.CachedSessionID and #State.CachedSessionID >= 8 then return State.CachedSessionID end
    local userSlice = tostring(LocalPlayer.UserId):sub(2, 4)
    local rawThread = tostring(coroutine.running())
    local hexPart = rawThread:match("0x([0-9a-fA-F]+)") or ""
    local suffix = (#hexPart >= 5) and hexPart:sub(-5) or tostring(math.random(10000, 99999))
    State.CachedSessionID = userSlice .. suffix
    return State.CachedSessionID
end

local lastHakiTick, lastAttackTick, lastSkillTick, lastBringTick = 0, 0, 0, 0
local skillRotateIdx, fruitComboIdx = 0, 0
local vimService = nil
pcall(function() vimService = game:GetService("VirtualInputManager") end)

local function PressKey(keyCodeEnum, hexCode)
    if vimService then
        pcall(function()
            vimService:SendKeyEvent(true, keyCodeEnum, false, game)
            task.delay(0.06, function() pcall(function() vimService:SendKeyEvent(false, keyCodeEnum, false, game) end) end)
        end)
    elseif type(keypress) == "function" and type(keyrelease) == "function" then
        pcall(function()
            keypress(hexCode)
            task.delay(0.06, function() pcall(keyrelease, hexCode) end)
        end)
    end
end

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

local function BringMobs(anchorEnemy, anchorCFrame)
    if not Config.BringMob or not anchorEnemy or not anchorCFrame then return end
    if tick() - lastBringTick < 0.12 then return end
    lastBringTick = tick()
    if type(sethiddenproperty) == "function" then
        pcall(sethiddenproperty, LocalPlayer, "SimulationRadius", math.huge)
        pcall(sethiddenproperty, LocalPlayer, "MaxSimulationRadius", math.huge)
    end
    local radius = tonumber(Config.BringRadius) or 350
    local anchorPos = anchorCFrame.Position
    for _, enemy in ipairs(EnemiesFolder:GetChildren()) do
        if enemy ~= anchorEnemy and enemy.Name == anchorEnemy.Name and IsAlive(enemy) then
            if not table.find({ "Shark", "Piranha", "Terrorshark", "Sea Beast", "Lava Golem" }, enemy.Name) then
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

local function CheckAndHandleSafeMode()
    if not Config.AutoSafeMode then
        State.IsHealing = false
        return false
    end
    local char = LocalPlayer.Character
    local hrp = GetHRP()
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hrp or not hum or hum.MaxHealth <= 0 then return false end

    local hpPct = (hum.Health / hum.MaxHealth) * 100
    if hpPct <= Config.SafeHealthPct then
        State.IsHealing = true
    elseif hpPct >= 75 then
        State.IsHealing = false
    end

    if State.IsHealing then
        StopBoatNavigation()
        StopTween()
        SetAntiGravity(true)
        SetStatus(string.format("殘血高空回血中 (%.0f%% / 75%%)", hpPct))
        if hrp.Position.Y < 450 then
            hrp.CFrame = CFrame.new(hrp.Position.X, hrp.Position.Y + 260, hrp.Position.Z)
        end
        hrp.AssemblyLinearVelocity = Vector3.zero
        return true
    end
    return false
end

local function PerformCombatAttack(targetEnemy, overrideWeaponType, customYOffset)
    if CheckAndHandleSafeMode() then return end

    local char = LocalPlayer.Character
    local hrp = GetHRP()
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not char or not hrp or not hum or not IsAlive(targetEnemy) then return end

    local tool = EquipWeapon(overrideWeaponType)
    if Config.AutoHaki and not char:FindFirstChild("HasBuso") and (tick() - lastHakiTick >= 2.5) then
        lastHakiTick = tick()
        SafeInvoke("Buso")
    end

    local eHrp = GetModelPart(targetEnemy)
    if not eHrp then return end

    BringMobs(targetEnemy, eHrp.CFrame)
    local distOffset = tonumber(Config.FarmDistance) or 6
    local yOffset = customYOffset or 1.2
    local standPos = (eHrp.CFrame * CFrame.new(0, yOffset, distOffset)).Position
    TweenTo(CFrame.new(standPos, Vector3.new(eHrp.Position.X, standPos.Y, eHrp.Position.Z)))

    if (hrp.Position - eHrp.Position).Magnitude > 32 then return end
    hrp.CFrame = CFrame.new(hrp.Position, Vector3.new(eHrp.Position.X, hrp.Position.Y, eHrp.Position.Z))
    if not tool then return end

    local now = tick()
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
            pcall(function() tool.LeftClickRemote:FireServer((eHrp.Position - hrp.Position).Unit, fruitComboIdx) end)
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
                pcall(function()
                    RegisterAttack:FireServer(0)
                    RegisterHit:FireServer(primaryPart, extraHits, ResolveHitSessionID())
                end)
            end
        end
    end

    if Config.AutoSkill and (now - lastSkillTick >= 0.75) then
        lastSkillTick = now
        local pool = {}
        if Config.SkillZ then table.insert(pool, { Enum.KeyCode.Z, 0x5A }) end
        if Config.SkillX then table.insert(pool, { Enum.KeyCode.X, 0x58 }) end
        if Config.SkillC then table.insert(pool, { Enum.KeyCode.C, 0x43 }) end
        if #pool > 0 then
            skillRotateIdx = (skillRotateIdx % #pool) + 1
            local chosen = pool[skillRotateIdx]
            if Camera then pcall(function() Camera.CFrame = CFrame.new(Camera.CFrame.Position, eHrp.Position) end) end
            PressKey(chosen[1], chosen[2])
        end
    end
end

local function AttackDestructiblePart(targetPart, islandCenterY)
    local char = LocalPlayer.Character
    local hrp = GetHRP()
    if not char or not hrp or not targetPart or not targetPart.Parent then return end

    local tool = EquipWeapon()
    if Config.AutoHaki and not char:FindFirstChild("HasBuso") and (tick() - lastHakiTick >= 2.5) then
        lastHakiTick = tick()
        SafeInvoke("Buso")
    end

    local maxSafeY = (islandCenterY or targetPart.Position.Y) + 115
    local desiredPos = targetPart.Position + Vector3.new(0, 3, 7)
    if desiredPos.Y > maxSafeY then
        desiredPos = Vector3.new(desiredPos.X, maxSafeY, desiredPos.Z)
    end

    TweenTo(CFrame.new(desiredPos, targetPart.Position))
    if (hrp.Position - targetPart.Position).Magnitude > 35 then return end

    hrp.CFrame = CFrame.new(hrp.Position, targetPart.Position)
    if not tool then return end

    local now = tick()
    if now - lastAttackTick >= 0.12 then
        lastAttackTick = now
        pcall(function() tool:Activate() end)
        local ctrl = State.GCCombatController
        if ctrl then
            pcall(function()
                ctrl.hitboxMagnitude = 80
                ctrl.timeToNextAttack = 0
                ctrl.attacking = false
                if type(ctrl.attack) == "function" then ctrl:attack() end
            end)
        end
        if tool.ToolTip == "Blox Fruit" and tool:FindFirstChild("LeftClickRemote") then
            fruitComboIdx = (fruitComboIdx % 4) + 1
            pcall(function() tool.LeftClickRemote:FireServer((targetPart.Position - hrp.Position).Unit, fruitComboIdx) end)
        else
            pcall(function()
                RegisterAttack:FireServer(0)
                RegisterHit:FireServer(targetPart, {}, ResolveHitSessionID())
            end)
        end
    end

    if Config.AutoSkill and (now - lastSkillTick >= 0.7) then
        lastSkillTick = now
        local pool = {}
        if Config.SkillZ then table.insert(pool, { Enum.KeyCode.Z, 0x5A }) end
        if Config.SkillX then table.insert(pool, { Enum.KeyCode.X, 0x58 }) end
        if Config.SkillC then table.insert(pool, { Enum.KeyCode.C, 0x43 }) end
        if #pool > 0 then
            skillRotateIdx = (skillRotateIdx % #pool) + 1
            local chosen = pool[skillRotateIdx]
            if Camera then pcall(function() Camera.CFrame = CFrame.new(Camera.CFrame.Position, targetPart.Position) end) end
            PressKey(chosen[1], chosen[2])
        end
    end
end

--// ==========================================
--// 防空船開走 + 貼水低空巡航駕船系統
--// ==========================================
local function FindAnySeaEventTarget()
    for _, enemy in ipairs(EnemiesFolder:GetChildren()) do
        if IsAlive(enemy) then
            local n = enemy.Name
            if n == "Shark" or n == "Piranha" or n == "Terrorshark" or n == "Fish Crew Member" or n == "Fish Crew Captain" or n == "Pirate Brigade" or n == "Pirate Grand Brigade" then
                return enemy, 15
            end
        end
    end
    local seaBeasts = Workspace:FindFirstChild("SeaBeasts")
    if seaBeasts then
        for _, sb in ipairs(seaBeasts:GetChildren()) do
            if GetModelPart(sb) then return sb, 26 end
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

local function GetNearestBoatDealerCFrame()
    RunBackgroundAutoCalibration()
    local hrp = GetHRP()
    local bestPos, minD = nil, math.huge
    for name, pos in pairs(State.LearnedNPCs) do
        if name:find("Boat Dealer") or name:find("Luxury Boat") then
            local d = hrp and (pos - hrp.Position).Magnitude or 0
            if d < minD then
                minD = d
                bestPos = CFrame.new(pos)
            end
        end
    end
    if bestPos then return bestPos end
    if Sea3 then return CFrame.new(-16202.0, 12.0, 439.5) end
    if Sea2 then return CFrame.new(-4914.0, 12.0, -2518.0) end
    return CFrame.new(-1141.0, 12.0, 3831.0)
end

local lastBoatActionTick = 0
local lastStuckCheckTick = 0
local lastStuckCheckPos = nil

local function SailDeepSeaForEvents(statusOverride)
    local hrp = GetHRP()
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hrp or not hum then return end

    local myBoat = FindMyOwnedBoat()
    if not myBoat then
        StopBoatNavigation()
        SetStatus(statusOverride or ("前往港口購買船隻 (" .. Config.SelectBoat .. ")"))
        local dealerPos = GetNearestBoatDealerCFrame()
        if GetDistance(dealerPos) > 22 then
            TweenTo(dealerPos)
        else
            StopTween()
            SetAntiGravity(true)
            if tick() - lastBoatActionTick >= 1.6 then
                lastBoatActionTick = tick()
                InteractNearby(35)
                SafeInvoke("BuyBoat", Config.SelectBoat)
            end
        end
        return
    end

    local seat = myBoat:FindFirstChildWhichIsA("VehicleSeat", true)
    if not seat then return end

    if hum.SeatPart ~= seat or (hrp.Position - seat.Position).Magnitude > 6.5 then
        StopBoatNavigation()
        seat.AssemblyLinearVelocity = Vector3.zero
        seat.AssemblyAngularVelocity = Vector3.zero
        SetStatus("飛向船隻並確認坐穩駕駛座")
        local distToSeat = (hrp.Position - seat.Position).Magnitude
        if distToSeat > 8 then
            TweenTo(seat.CFrame * CFrame.new(0, 3, 0))
        else
            StopTween()
            SetAntiGravity(false)
            hrp.AssemblyLinearVelocity = Vector3.zero
            hrp.CFrame = seat.CFrame * CFrame.new(0, 1.2, 0)
            pcall(function() seat:Sit(hum) end)
            if type(firetouchinterest) == "function" then
                pcall(function()
                    firetouchinterest(hrp, seat, 0)
                    firetouchinterest(hrp, seat, 1)
                end)
            end
        end
        return
    end

    StopTween()
    SetAntiGravity(false)
    SetStatus(statusOverride or "已坐穩駕駛座，貼水低空巡航中")

    if not boatSteerConnection then
        lastStuckCheckTick = tick()
        lastStuckCheckPos = seat.Position

        boatSteerConnection = RunService.Heartbeat:Connect(function(dt)
            if (not Config.AutoSailSea and not Config.AutoVolcanoEvent) or not State.Running then
                StopBoatNavigation()
                return
            end
            local b = FindMyOwnedBoat()
            local s = b and b:FindFirstChildWhichIsA("VehicleSeat", true)
            local c = LocalPlayer.Character
            local h = c and c:FindFirstChildOfClass("Humanoid")
            local pHrp = c and c:FindFirstChild("HumanoidRootPart")

            if not b or not s or not h or not pHrp or h.SeatPart ~= s or (pHrp.Position - s.Position).Magnitude > 6.5 then
                if s then
                    s.AssemblyLinearVelocity = Vector3.zero
                    s.AssemblyAngularVelocity = Vector3.zero
                end
                StopBoatNavigation()
                return
            end

            for _, part in ipairs(b:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.Anchored = false
                    part.CanCollide = false
                end
            end
            for _, part in ipairs(c:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = false
                end
            end

            local now = tick()
            local extraLiftY = 0
            if now - lastStuckCheckTick >= 1.2 then
                if lastStuckCheckPos and (s.Position - lastStuckCheckPos).Magnitude < 5.0 then
                    extraLiftY = 45
                end
                lastStuckCheckTick = now
                lastStuckCheckPos = s.Position
            end

            local deepGoal = Sea3 and Vector3.new(-38000, 28, 26000) or (Sea2 and Vector3.new(-19500, 28, 19500) or Vector3.new(26000, 28, 26000))
            local flatVec = Vector3.new(deepGoal.X - s.Position.X, 0, deepGoal.Z - s.Position.Z)
            if flatVec.Magnitude < 300 then
                deepGoal = Vector3.new(-deepGoal.X, 28, -deepGoal.Z)
                flatVec = Vector3.new(deepGoal.X - s.Position.X, 0, deepGoal.Z - s.Position.Z)
            end
            local dir = flatVec.Unit
            local spd = math.clamp(tonumber(Config.BoatSpeed) or 240, 80, 380)

            local cruiseY = math.max(28.0, s.Position.Y + extraLiftY)
            local nextPos = Vector3.new(s.Position.X + dir.X * spd * dt, cruiseY, s.Position.Z + dir.Z * spd * dt)
            s.AssemblyLinearVelocity = Vector3.new(dir.X * spd, 0, dir.Z * spd)
            s.AssemblyAngularVelocity = Vector3.zero
            s.CFrame = CFrame.new(nextPos, nextPos + dir)
        end)
    end
end

local function RunAutoSailAndSeaFarm()
    local seaTarget, yOff = FindAnySeaEventTarget()
    if seaTarget then
        StopBoatNavigation()
        SetStatus("討伐海上事件：" .. seaTarget.Name)
        PerformCombatAttack(seaTarget, nil, yOff)
        return
    end
    if not Config.AutoSailSea then
        StopBoatNavigation()
        return
    end
    SailDeepSeaForEvents()
end

--// ==========================================
--// 全自動史前火山島事件（Prehistoric Island / Volcano Event）
--// ==========================================
local function FindPrehistoricIslandModel()
    local lf = WorldOrigin:FindFirstChild("Locations")
    if lf then
        local loc = lf:FindFirstChild("Prehistoric Island")
        if loc then return loc end
    end
    local mapFolder = Workspace:FindFirstChild("Map")
    if mapFolder and mapFolder:FindFirstChild("Prehistoric Island") then
        return mapFolder:FindFirstChild("Prehistoric Island")
    end
    for _, obj in ipairs(Workspace:GetChildren()) do
        if obj.Name == "Prehistoric Island" then return obj end
    end
    return nil
end

local lastVolcanoInteractTick = 0

local function RunAutoVolcanoEvent()
    if not Sea3 then
        SetToggleState("AutoVolcanoEvent", false)
        Notify(SCRIPT_TITLE, "史前火山島事件僅在第三海生成！", 3)
        return
    end

    local island = FindPrehistoricIslandModel()
    if not island then
        SetStatus("火山事件：駕船巡航尋找史前火山島中...")
        SailDeepSeaForEvents("火山事件：駕船巡航尋找史前火山島中...")
        return
    end

    StopBoatNavigation()
    local islandPart = GetModelPart(island)
    local islandPos = islandPart and islandPart.Position or Vector3.new(0, 50, 0)
    local islandBaseY = islandPos.Y

    for _, obj in ipairs(Workspace:GetDescendants()) do
        if obj:IsA("BasePart") or obj:IsA("Model") then
            local n = obj.Name:lower()
            if n:find("dinosaurbone") or n:find("dinobone") or n == "bone" or n:find("dragonegg") then
                local p = GetModelPart(obj)
                if p and (p.Position - islandPos).Magnitude <= 850 then
                    SetStatus("火山事件：拾取獎勵 (" .. obj.Name .. ")")
                    TweenTo(p.CFrame * CFrame.new(0, 3, 0))
                    if GetDistance(p.CFrame) <= 22 then
                        TouchPart(p)
                        InteractNearby(35)
                    end
                    return
                end
            end
        end
    end

    for _, enemy in ipairs(EnemiesFolder:GetChildren()) do
        if IsAlive(enemy) then
            local n = enemy.Name:lower()
            if n:find("lava golem") or n:find("magma golem") or n:find("golem") then
                local ePart = GetModelPart(enemy)
                if ePart and (ePart.Position - islandPos).Magnitude <= 900 then
                    SetStatus("火山事件：擊殺熔岩魔像保護遺物")
                    PerformCombatAttack(enemy, nil, 4)
                    return
                end
            end
        end
    end

    local bestCrackPart = nil
    local minCrackDist = math.huge
    local hrp = GetHRP()
    for _, obj in ipairs(island:GetDescendants()) do
        if obj:IsA("BasePart") then
            local n = obj.Name:lower()
            local isCrack = n:find("crack") or n:find("lava") or n:find("vent") or n:find("weak") or n:find("spot")
            local hasOrangeEffect = false
            for _, ch in ipairs(obj:GetChildren()) do
                if ch:IsA("ParticleEmitter") or ch:IsA("PointLight") or ch:IsA("Fire") then
                    hasOrangeEffect = true
                    break
                end
            end
            if (isCrack or hasOrangeEffect) and obj.Transparency < 1 and obj.Size.Magnitude < 65 then
                if obj.Position.Y <= islandBaseY + 125 then
                    local d = hrp and (obj.Position - hrp.Position).Magnitude or 0
                    if d < minCrackDist then
                        minCrackDist = d
                        bestCrackPart = obj
                    end
                end
            end
        end
    end

    if bestCrackPart then
        SetStatus("火山事件：破壞火山裂縫降低壓力")
        AttackDestructiblePart(bestCrackPart, islandBaseY)
        return
    end

    local relicPart = nil
    for _, obj in ipairs(island:GetDescendants()) do
        if obj.Name:lower():find("relic") or obj.Name:lower():find("fossil") then
            local p = GetModelPart(obj)
            if p then relicPart = p break end
        end
    end

    local targetCF = relicPart and (relicPart.CFrame * CFrame.new(0, 4, 0)) or CFrame.new(islandPos + Vector3.new(0, 35, 0))
    if GetDistance(targetCF) > 18 then
        SetStatus("火山事件：飛往化石古代遺物")
        TweenTo(targetCF)
    else
        StopTween()
        SetAntiGravity(true)
        SetStatus("火山事件：啟動化石遺物 / 待機防守中")
        if tick() - lastVolcanoInteractTick >= 1.5 then
            lastVolcanoInteractTick = tick()
            if relicPart then TouchPart(relicPart) end
            InteractNearby(45)
            ClickDialogueOptionIfVisible()
        end
    end
end

--// ==========================================
--// 高相容 BillboardGui ESP 透視
--// ==========================================
local ESPContainer = Instance.new("ScreenGui")
ESPContainer.Name = "KANLINNIA_ESP_LAYER"
ESPContainer.ResetOnSpawn = false
ESPContainer.IgnoreGuiInset = true
ESPContainer.Parent = CoreGui

local ActiveESPMap = {}

local function UpsertBillboardESP(targetKey, adorneePart, displayText, accentColor)
    if not adorneePart or not adorneePart.Parent then return end
    local hrp = GetHRP()
    local dist = hrp and math.floor((adorneePart.Position - hrp.Position).Magnitude) or 0

    local rec = ActiveESPMap[targetKey]
    if not rec or not rec.Gui or not rec.Gui.Parent then
        local bb = Instance.new("BillboardGui")
        bb.Name = "ESP_Tag"
        bb.Adornee = adorneePart
        bb.Size = UDim2.new(0, 185, 0, 32)
        bb.StudsOffset = Vector3.new(0, 2.5, 0)
        bb.AlwaysOnTop = true
        bb.MaxDistance = 50000
        bb.Parent = ESPContainer

        local bg = Instance.new("Frame")
        bg.Size = UDim2.new(1, 0, 1, 0)
        bg.BackgroundColor3 = Color3.fromRGB(15, 19, 28)
        bg.BackgroundTransparency = 0.25
        bg.Parent = bb
        Instance.new("UICorner", bg).CornerRadius = UDim.new(1, 0)

        local st = Instance.new("UIStroke")
        st.Color = accentColor
        st.Thickness = 1.2
        st.Parent = bg

        local lbl = Instance.new("TextLabel")
        lbl.Size = UDim2.new(1, -12, 1, 0)
        lbl.Position = UDim2.new(0, 6, 0, 0)
        lbl.BackgroundTransparency = 1
        lbl.Font = Enum.Font.GothamBold
        lbl.TextSize = 11.5
        lbl.TextColor3 = accentColor
        lbl.Parent = bg

        rec = { Gui = bb, Label = lbl, Adornee = adorneePart }
        ActiveESPMap[targetKey] = rec
    end

    rec.Gui.Adornee = adorneePart
    rec.Label.Text = string.format("%s [%dm]", displayText, dist)
end

local function PruneStaleESP(validKeys)
    for k, rec in pairs(ActiveESPMap) do
        if not validKeys[k] or not rec.Adornee or not rec.Adornee.Parent then
            if rec.Gui then rec.Gui:Destroy() end
            ActiveESPMap[k] = nil
        end
    end
end

--// ==========================================
--// 精準任務與島嶼資料表 (涵蓋 1 ~ 2650+ 完整等級)
--// ==========================================
local function GetActiveQuestText()
    local mainGui = PlayerGui:FindFirstChild("Main")
    if not mainGui then return nil end
    local questFrame = mainGui:FindFirstChild("Quest")
    if questFrame and questFrame.Visible then
        local titleLbl = questFrame:FindFirstChild("Container") and questFrame.Container:FindFirstChild("QuestTitle")
        if titleLbl and titleLbl:IsA("TextLabel") and titleLbl.Text ~= "" then
            return titleLbl.Text
        end
        for _, desc in ipairs(questFrame:GetDescendants()) do
            if desc:IsA("TextLabel") and desc.Visible and desc.Text ~= "" and (desc.Text:find("/") or desc.Text:find("Defeat")) then
                return desc.Text
            end
        end
    end
    return nil
end

local function FindEnemyByNames(nameList, maxRange)
    local hrp = GetHRP()
    if not hrp then return nil end
    local minDist = maxRange or math.huge
    local lookup = {}
    for _, n in ipairs(nameList) do lookup[n] = true lookup[n:lower()] = true end
    local best = nil
    for _, enemy in ipairs(EnemiesFolder:GetChildren()) do
        if IsAlive(enemy) then
            local clean = enemy.Name:match("^(.-)%s*%[") or enemy.Name
            if lookup[clean] or lookup[enemy.Name] or lookup[clean:lower()] then
                local part = GetModelPart(enemy)
                if part then
                    local d = (part.Position - hrp.Position).Magnitude
                    if d < minDist then minDist = d best = enemy end
                end
            end
        end
    end
    return best
end

local function GetSpawnPoints(mobNameList, fallbackCFrame)
    local list = {}
    local spawnsFolder = WorldOrigin:FindFirstChild("EnemySpawns")
    if spawnsFolder then
        for _, sp in ipairs(spawnsFolder:GetChildren()) do
            if sp:IsA("BasePart") then
                local clean = sp.Name:match("^(.-)%s*%[") or sp.Name
                for _, mName in ipairs(mobNameList) do
                    if clean == mName or sp.Name:find(mName, 1, true) then
                        table.insert(list, sp.CFrame)
                        break
                    end
                end
            end
        end
    end
    if #list == 0 and fallbackCFrame then table.insert(list, fallbackCFrame) end
    return list
end

local QuestDatabase = {
    -- 第一海 (Lv.1 ~ 699)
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

    -- 第二海 (Lv.700 ~ 1499)
    { min = 700, max = 724, quest = "Area1Quest", idx = 1, mob = "Raider", npc = CFrame.new(-429.54, 71.76, 1836.18), spawn = CFrame.new(-728, 52, 2345) },
    { min = 725, max = 774, quest = "Area1Quest", idx = 2, mob = "Mercenary", npc = CFrame.new(-429.54, 71.76, 1836.18), spawn = CFrame.new(-1004, 80, 1424) },
    { min = 775, max = 799, quest = "Area2Quest", idx = 1, mob = "Swan Pirate", npc = CFrame.new(638.43, 71.76, 918.28), spawn = CFrame.new(1068, 137, 1322) },
    { min = 800, max = 874, quest = "Area2Quest", idx = 2, mob = "Factory Staff", npc = CFrame.new(638.43, 71.76, 918.28), spawn = CFrame.new(73, 81, -27) },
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

    -- 第三海 (Lv.1500 ~ 2650+)
    { min = 1500, max = 1524, quest = "PiratePortQuest", idx = 1, mob = "Pirate Millionaire", npc = CFrame.new(-290.07, 42.90, 5581.58), spawn = CFrame.new(-245, 47, 5584) },
    { min = 1525, max = 1574, quest = "PiratePortQuest", idx = 2, mob = "Pistol Billionaire", npc = CFrame.new(-290.07, 42.90, 5581.58), spawn = CFrame.new(-187, 86, 6013) },
    {
        min = 1575, max = 1599, quest = "DragonCrewQuest", idx = 1,
        mob = "Dragon Crew Warrior",
        mobs = { "Dragon Crew Warrior", "Hydra Enforcer" },
        npc = CFrame.new(6735.11, 126.99, -711.09),
        spawn = CFrame.new(6709, 52, -1139)
    },
    {
        min = 1600, max = 1624, quest = "DragonCrewQuest", idx = 2,
        mob = "Dragon Crew Archer",
        mobs = { "Dragon Crew Archer", "Venomous Assailant" },
        npc = CFrame.new(6735.11, 126.99, -711.09),
        spawn = CFrame.new(6668, 481, 329)
    },
    {
        min = 1625, max = 1649, quest = "VenomCrewQuest", idx = 1,
        mob = "Female Islander",
        mobs = { "Female Islander", "Hydra Enforcer", "Dragon Crew Warrior" },
        npc = CFrame.new(5446.87, 601.62, 749.45),
        spawn = CFrame.new(4685, 735, 815)
    },
    {
        min = 1650, max = 1699, quest = "VenomCrewQuest", idx = 2,
        mob = "Giant Islander",
        mobs = { "Giant Islander", "Venomous Assailant", "Dragon Crew Archer" },
        npc = CFrame.new(5446.87, 601.62, 749.45),
        spawn = CFrame.new(4729, 590, -36)
    },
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
    if lv >= 1 and lv <= 9 and tostring(LocalPlayer.Team) == "Marines" then
        return { quest = "MarineQuest", idx = 1, mob = "Trainee", mobs = { "Trainee" }, npc = CFrame.new(-2709.67, 24.52, 2104.24), spawn = CFrame.new(-2709, 24, 2104) }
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

local function HasItem(itemName)
    for _, box in ipairs({ LocalPlayer.Backpack, LocalPlayer.Character }) do
        if box then
            for _, obj in ipairs(box:GetChildren()) do
                if obj.Name:lower():find(itemName:lower(), 1, true) then return true end
            end
        end
    end
    return false
end

local IslandNames = {
    ["Windmill Village"] = "風車村 (海賊新手島)", ["Jungle"] = "叢林島", ["Pirate Village"] = "海賊村",
    ["Desert"] = "沙漠島", ["Frozen Village"] = "冰封村", ["Marine Fortress"] = "海軍要塞",
    ["Skylands"] = "空島第一層 (下層)", ["Prison"] = "推進城監獄", ["Colosseum"] = "鬥技場",
    ["Magma Village"] = "岩漿村", ["Underwater City"] = "魚人島 / 海底城市 (第一海)", ["Fountain City"] = "噴泉城",
    ["Kingdom of Rose"] = "薔薇王國", ["Cafe"] = "咖啡廳 (第二海安全區)", ["Mansion"] = "明哥豪宅 / 龜島豪宅",
    ["Green Zone"] = "綠色地帶", ["Graveyard"] = "墓地島", ["Snow Mountain"] = "雪山",
    ["Hot and Cold"] = "冰火島", ["Cursed Ship"] = "詛咒幽靈船", ["Ice Castle"] = "冰之城堡",
    ["Forgotten Island"] = "被遺忘的島嶼", ["Port Town"] = "港口小鎮", ["Hydra Island"] = "九頭蛇島",
    ["Dragon Dojo"] = "龍族道場", ["Great Tree"] = "巨樹島", ["Floating Turtle"] = "浮龜島",
    ["Castle on the Sea"] = "海上城堡", ["Haunted Castle"] = "鬧鬼城堡", ["Cake Loaf"] = "蛋糕島",
    ["Tiki Outpost"] = "提基前哨站", ["Submerged Island"] = "第三海海底城 (潛水艇)", ["Temple of Time"] = "時間神殿 (V4)",
    ["Prehistoric Island"] = "史前火山島 (火山事件)", ["Mirage Island"] = "海市蜃樓島"
}

--// ==========================================
--// 建立 Rayfield Gen2 分頁 (全繁體中文)
--// ==========================================
local Tabs = {
    Main = Window:CreateTab({ name = "自動農等 / 首領", icon = "rbxassetid://10734950309" }),
    RaidPrep = Window:CreateTab({ name = "覺醒副本 / 道場", icon = "rbxassetid://10723407389" }),
    Sea = Window:CreateTab({ name = "駕船出海 / 釣魚", icon = "rbxassetid://10709782497" }),
    Race = Window:CreateTab({ name = "種族進化 V2/3/4", icon = "rbxassetid://10747373176" }),
    Teleport = Window:CreateTab({ name = "全中文島嶼傳送", icon = "rbxassetid://10734886202" }),
    Shop = Window:CreateTab({ name = "完整功能商店", icon = "rbxassetid://10734952273" }),
    StatsFruit = Window:CreateTab({ name = "透視 / 果實 / 加點", icon = "rbxassetid://10723346959" }),
    Misc = Window:CreateTab({ name = "戰鬥增強 / 探測器", icon = "rbxassetid://10734950020" })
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
    name = "自動農等級 (精準接任 + 聚怪連擊)",
    default = false,
    flag = "AutoFarmLevel",
    callback = function(v)
        Config.AutoFarmLevel = v
        State.QuestTryCount = 0
        State.LastQuestKey = ""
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
    name = "自動刷果實專精 (殘血切果實尾刀)",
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
    name = "自動收集寶箱",
    default = false,
    flag = "AutoCollectChest",
    callback = function(v)
        Config.AutoCollectChest = v
        if not v then StopTween() end
    end
})

Tabs.Main:CreateDivider()

local bossList = {}
for _, f in ipairs({ ReplicatedStorage, EnemiesFolder }) do
    for _, o in ipairs(f:GetChildren()) do
        local h = o:FindFirstChildOfClass("Humanoid")
        if h and h.DisplayName:find("Boss") and not table.find(bossList, o.Name) then table.insert(bossList, o.Name) end
    end
end
if #bossList == 0 then table.insert(bossList, "目前無已載入 Boss") end

Tabs.Main:CreateDropdown({
    name = "選擇指定首領 (Boss)",
    options = bossList,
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

local MaterialTable = {
    ["皮革與廢金屬 (Leather + Scrap)"] = Sea1 and { mobs = { "Pirate", "Brute" }, pos = CFrame.new(-1257, 54, 4091) } or { mobs = { "Pirate Millionaire" }, pos = CFrame.new(-364, 116, 5692) },
    ["天使之翼 (Angel Wings)"] = { mobs = { "Royal Soldier", "Royal Squad" }, pos = CFrame.new(-7742, 5634, -1564) },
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
local matKeys = {}
for k in pairs(MaterialTable) do table.insert(matKeys, k) end

Tabs.Main:CreateDropdown({
    name = "選擇農取材料",
    options = matKeys,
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

--// 分頁 2：覺醒副本 / 道場 / 世界事件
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
    name = "立即購買選定副本晶片",
    callback = function()
        task.spawn(function()
            SyncInvoke("RaidsNpc", "Select", Config.SelectChip)
            local _, r = SyncInvoke("RaidsNpc", "Buy", Config.SelectChip)
            Notify(SCRIPT_TITLE, "買晶片回應：" .. tostring(r or "已發送請求"), 3)
        end)
    end
})

State.ToggleControls["AutoRaid"] = Tabs.RaidPrep:CreateToggle({
    name = "全自動覺醒副本 (買晶片 + 進艙啟動按鈕 + 清怪)",
    default = false,
    flag = "AutoRaid",
    callback = function(v)
        Config.AutoRaid = v
        if not v then StopTween() end
    end
})

Tabs.RaidPrep:CreateDivider()

State.ToggleControls["AutoFarmBones"] = Tabs.RaidPrep:CreateToggle({
    name = "自動農骨頭 (第三海鬧鬼城堡)",
    default = false,
    flag = "AutoFarmBones",
    callback = function(v)
        Config.AutoFarmBones = v
        if not v then StopTween() end
    end
})

Tabs.RaidPrep:CreateButton({
    name = "骨頭隨機抽獎 (死亡之王)",
    callback = function() SafeInvoke("Bones", "Buy", 1, 1) end
})

State.ToggleControls["AutoCakePrince"] = Tabs.RaidPrep:CreateToggle({
    name = "自動蛋糕王子 / 麵團王 (刷怪 + 討伐)",
    default = false,
    flag = "AutoCakePrince",
    callback = function(v)
        Config.AutoCakePrince = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoEliteHunter"] = Tabs.RaidPrep:CreateToggle({
    name = "自動精英獵人 (Elite Hunter)",
    default = false,
    flag = "AutoEliteHunter",
    callback = function(v)
        Config.AutoEliteHunter = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoPiratesSea"] = Tabs.RaidPrep:CreateToggle({
    name = "自動海賊襲擊 (海上城堡防守)",
    default = false,
    flag = "AutoPiratesSea",
    callback = function(v)
        Config.AutoPiratesSea = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoFactory"] = Tabs.RaidPrep:CreateToggle({
    name = "自動打 SMILE 工廠核心 (第二海)",
    default = false,
    flag = "AutoFactory",
    callback = function(v)
        Config.AutoFactory = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoDragonDojo"] = Tabs.RaidPrep:CreateToggle({
    name = "全自動龍族道場 & 龍緞帶 / 火焰餘燼任務",
    default = false,
    flag = "AutoDragonDojo",
    callback = function(v)
        Config.AutoDragonDojo = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoRainbowHaki"] = Tabs.RaidPrep:CreateToggle({
    name = "全自動彩色武裝色任務 (第三海)",
    default = false,
    flag = "AutoRainbowHaki",
    callback = function(v)
        Config.AutoRainbowHaki = v
        if not v then StopTween() end
    end
})

--// 分頁 3：駕船出海 / 釣魚 / 火山事件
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
    name = "船隻巡航加速倍率",
    min = 80,
    max = 380,
    default = 240,
    flag = "BoatSpeed",
    callback = function(v) Config.BoatSpeed = v end
})

State.ToggleControls["AutoSailSea"] = Tabs.Sea:CreateToggle({
    name = "全自動買船並駕船巡航 (確認坐穩才開船不丟下人)",
    default = false,
    flag = "AutoSailSea",
    callback = function(v)
        Config.AutoSailSea = v
        if not v then StopBoatNavigation() StopTween() end
    end
})

State.ToggleControls["AutoFarmSea"] = Tabs.Sea:CreateToggle({
    name = "自動擊殺海上事件 (海王類/恐怖鯊/海賊船)",
    default = false,
    flag = "AutoFarmSea",
    callback = function(v)
        Config.AutoFarmSea = v
        if not v then StopTween() end
    end
})

State.ToggleControls["AutoVolcanoEvent"] = Tabs.Sea:CreateToggle({
    name = "🌋 全自動史前火山島事件 (巡航找島+啟動遺物+清魔像/打裂縫+撿骨頭龍蛋)",
    default = false,
    flag = "AutoVolcanoEvent",
    callback = function(v)
        Config.AutoVolcanoEvent = v
        if not v then StopBoatNavigation() StopTween() end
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

State.ToggleControls["AutoBuyBait"] = Tabs.Sea:CreateToggle({
    name = "釣魚時魚餌不足自動購買",
    default = true,
    flag = "AutoBuyBait",
    callback = function(v) Config.AutoBuyBait = v end
})

State.ToggleControls["AutoFishing"] = Tabs.Sea:CreateToggle({
    name = "全自動釣魚 (自動拋竿 + 偵測浮標下沉收竿)",
    default = false,
    flag = "AutoFishing",
    callback = function(v) Config.AutoFishing = v end
})

--// 分頁 4：種族進化 V2/3/4
State.ToggleControls["AutoRaceV2"] = Tabs.Race:CreateToggle({
    name = "全自動種族 V2 進化 (第二海採集三色花)",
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

Tabs.Race:CreateButton({
    name = "傳送至第三海時間神殿",
    callback = function()
        if Sea3 then SafeInvoke("requestEntrance", Vector3.new(28282.57, 14896.85, 105.10)) end
    end
})

State.ToggleControls["AutoRaceV4Awaken"] = Tabs.Race:CreateToggle({
    name = "能量滿自動開啟 V4 覺醒變身 (自動按 Y)",
    default = false,
    flag = "AutoRaceV4Awaken",
    callback = function(v) Config.AutoRaceV4Awaken = v end
})

State.ToggleControls["AutoRaceSkillT"] = Tabs.Race:CreateToggle({
    name = "自動開啟種族 V3 技能 (自動按 T)",
    default = false,
    flag = "AutoRaceSkillT",
    callback = function(v) Config.AutoRaceSkillT = v end
})

--// 分頁 5：全中文島嶼傳送
Tabs.Teleport:CreateButton({ name = "傳送至第一海", callback = function() SafeInvoke("TravelMain") end })
Tabs.Teleport:CreateButton({ name = "傳送至第二海", callback = function() SafeInvoke("TravelDressrosa") end })
Tabs.Teleport:CreateButton({ name = "傳送至第三海", callback = function() SafeInvoke("TravelZou") end })
Tabs.Teleport:CreateDivider()

local DisplayToRaw = {}
local islandOpts = {}
local locsFolder = WorldOrigin:FindFirstChild("Locations")
if locsFolder then
    for _, loc in ipairs(locsFolder:GetChildren()) do
        local lbl = IslandNames[loc.Name] or loc.Name
        if not DisplayToRaw[lbl] then
            DisplayToRaw[lbl] = loc.Name
            table.insert(islandOpts, lbl)
        end
    end
end
if Sea3 then
    DisplayToRaw[IslandNames["Dragon Dojo"]] = "Dragon Dojo"
    table.insert(islandOpts, IslandNames["Dragon Dojo"])
end
if #islandOpts == 0 then table.insert(islandOpts, "無可用島嶼") end

Tabs.Teleport:CreateDropdown({
    name = "選擇目標島嶼",
    options = islandOpts,
    flag = "SelectedIsland",
    callback = function(v) Config.SelectedIsland = DisplayToRaw[v] or v end
})

Tabs.Teleport:CreateButton({
    name = "前往選定島嶼",
    callback = function()
        if Config.SelectedIsland == "Dragon Dojo" then
            TweenTo(CFrame.new(5863.45, 1208.35, 872.60))
            return
        end
        local lf = WorldOrigin:FindFirstChild("Locations")
        local target = lf and lf:FindFirstChild(Config.SelectedIsland)
        if target then TweenTo(target.CFrame * CFrame.new(0, 150, 0)) end
    end
})

Tabs.Teleport:CreateButton({ name = "緊急停止飛行", callback = StopTween })

--// 分頁 6：完整功能商店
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
    { "重置屬性點數 (Reset Stats)", { "BlackbeardReward", "Refund", "2" } },
    { "隨機重抽種族 (Race Reroll)", { "BlackbeardReward", "Reroll", "2" } }
}
for _, entry in ipairs(ShopItems) do
    Tabs.Shop:CreateButton({
        name = entry[1],
        callback = function() SafeInvoke(table.unpack(entry[2])) end
    })
end

--// 分頁 7：透視 / 果實 / 加點
State.ToggleControls["ESPFruit"] = Tabs.StatsFruit:CreateToggle({
    name = "惡魔果實位置與距離透視 (低畫質可用)",
    default = false,
    flag = "ESPFruit",
    callback = function(v) Config.ESPFruit = v end
})

State.ToggleControls["ESPChest"] = Tabs.StatsFruit:CreateToggle({
    name = "寶箱位置與距離透視 (低畫質可用)",
    default = false,
    flag = "ESPChest",
    callback = function(v) Config.ESPChest = v end
})

State.ToggleControls["ESPPlayer"] = Tabs.StatsFruit:CreateToggle({
    name = "玩家位置與距離透視 (低畫質可用)",
    default = false,
    flag = "ESPPlayer",
    callback = function(v) Config.ESPPlayer = v end
})

State.ToggleControls["ESPIsland"] = Tabs.StatsFruit:CreateToggle({
    name = "海島與特殊島嶼透視 (含史前火山島/海市蜃樓)",
    default = false,
    flag = "ESPIsland",
    callback = function(v) Config.ESPIsland = v end
})

Tabs.StatsFruit:CreateDivider()

Tabs.StatsFruit:CreateButton({
    name = "🎲 立即隨機抽取惡魔果實 (自動飛往扭蛋 NPC)",
    callback = function()
        task.spawn(function()
            RollGachaFruit(false)
        end)
    end
})

State.ToggleControls["AutoRandomFruit"] = Tabs.StatsFruit:CreateToggle({
    name = "自動定時抽果實 (自動飛往扭蛋 NPC 嘗試)",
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
    name = "立即將背包果實存入倉庫",
    callback = StoreAllBackpackFruits
})

State.ToggleControls["AutoStoreFruit"] = Tabs.StatsFruit:CreateToggle({
    name = "自動將背包果實存入倉庫",
    default = false,
    flag = "AutoStoreFruit",
    callback = function(v) Config.AutoStoreFruit = v end
})

Tabs.StatsFruit:CreateDivider()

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

--// 分頁 8：戰鬥增強 / 探測器
Tabs.Misc:CreateButton({
    name = "📡 匯出自動收集的 NPC / Remote 診斷報告",
    callback = RunDeepEnvironmentDump
})

Tabs.Misc:CreateButton({
    name = "☀️ 立即移除霧氣與雨雪特效 (徹底清霧)",
    callback = function()
        ApplyNoFog()
        Notify(SCRIPT_TITLE, "已清除全圖霧氣與天氣特效！", 2.5)
    end
})

State.ToggleControls["NoFogLoop"] = Tabs.Misc:CreateToggle({
    name = "持續鎖定去霧模式 (進出迷霧海域自動清除)",
    default = true,
    flag = "NoFogLoop",
    callback = function(v)
        Config.NoFogLoop = v
        if v then ApplyNoFog() end
    end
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
    name = "自動施放 Z / X / C 招式",
    default = true,
    flag = "AutoSkill",
    callback = function(v) Config.AutoSkill = v end
})

State.ToggleControls["AutoHaki"] = Tabs.Misc:CreateToggle({
    name = "自動開啟武裝色霸氣",
    default = true,
    flag = "AutoHaki",
    callback = function(v) Config.AutoHaki = v end
})

State.ToggleControls["AutoKen"] = Tabs.Misc:CreateToggle({
    name = "自動開啟見聞色霸氣 (Ken)",
    default = true,
    flag = "AutoKen",
    callback = function(v) Config.AutoKen = v end
})

State.ToggleControls["BringMob"] = Tabs.Misc:CreateToggle({
    name = "自動聚怪",
    default = true,
    flag = "BringMob",
    callback = function(v) Config.BringMob = v end
})

State.ToggleControls["AutoSafeMode"] = Tabs.Misc:CreateToggle({
    name = "殘血保命升空回血 (Auto Safe Mode)",
    default = false,
    flag = "AutoSafeMode",
    callback = function(v)
        Config.AutoSafeMode = v
        if not v then State.IsHealing = false end
    end
})

Tabs.Misc:CreateSlider({
    name = "保命觸發血量百分比 (%)",
    min = 10,
    max = 60,
    default = 30,
    flag = "SafeHealthPct",
    callback = function(v) Config.SafeHealthPct = v end
})

State.ToggleControls["WaterWalk"] = Tabs.Misc:CreateToggle({
    name = "水上行走 (Water Walk - 雙重防落水踏板)",
    default = false,
    flag = "WaterWalk",
    callback = function(v)
        Config.WaterWalk = v
        if not v then
            local pad = Workspace:FindFirstChild("KANLINNIA_WaterPad")
            if pad then pad:Destroy() end
            for _, obj in ipairs(Workspace:GetDescendants()) do
                if obj:IsA("BasePart") and obj.Name == "WaterBase-Plane" then
                    obj.CanCollide = false
                end
            end
        end
    end
})

State.ToggleControls["InfiniteJump"] = Tabs.Misc:CreateToggle({
    name = "空中無限跳 (Infinite Jump)",
    default = false,
    flag = "InfiniteJump",
    callback = function(v) Config.InfiniteJump = v end
})

Tabs.Misc:CreateSlider({
    name = "飛行移動速度",
    min = 80,
    max = 450,
    default = 300,
    flag = "TweenSpeed",
    callback = function(v) Config.TweenSpeed = v end
})

--// ==========================================
--// 主自動化迴圈
--// ==========================================
local patrolIdx, lastQuestAcceptTick, lastPrepTick = 1, 0, 0

task.spawn(function()
    while State.Running do
        local ok, err = pcall(function()
            if isRollingFruit then return end
            if CheckAndHandleSafeMode() then return end
            if Config.AutoVolcanoEvent then RunAutoVolcanoEvent() return end
            if Config.AutoSailSea or Config.AutoFarmSea then RunAutoSailAndSeaFarm() return end

            if Config.AutoRaid then
                if Sea1 then SetToggleState("AutoRaid", false) return end
                local hrp = GetHRP()
                if not hrp then return end
                local lf = WorldOrigin:FindFirstChild("Locations")
                if lf then
                    for i = 1, 5 do
                        local isl = lf:FindFirstChild("Island " .. i)
                        if isl and (isl.Position - hrp.Position).Magnitude < 4500 then
                            SetStatus("覺醒副本：清怪推進中")
                            local near, minD = nil, math.huge
                            for _, e in ipairs(EnemiesFolder:GetChildren()) do
                                if IsAlive(e) then
                                    local p = GetModelPart(e)
                                    if p and (p.Position - hrp.Position).Magnitude < minD then
                                        minD = (p.Position - hrp.Position).Magnitude
                                        near = e
                                    end
                                end
                            end
                            if near then PerformCombatAttack(near) return end
                            if (isl.Position - hrp.Position).Magnitude > 140 then TweenTo(isl.CFrame * CFrame.new(0, 75, 0)) return end
                        end
                    end
                end
                local sciCFrame = Sea2 and CFrame.new(-6438.73, 250.64, -4501.50) or CFrame.new(-5017.40, 314.84, -2823.01)
                if not HasItem("Microchip") and not HasItem("Chip") then
                    SetStatus("覺醒副本：飛向科學家購買晶片")
                    if GetDistance(sciCFrame) > 35 then TweenTo(sciCFrame) return end
                    if tick() - lastPrepTick >= 1.8 then
                        lastPrepTick = tick()
                        SafeInvoke("RaidsNpc", "Select", Config.SelectChip)
                        SafeInvoke("RaidsNpc", "Buy", Config.SelectChip)
                    end
                    return
                end
                SetStatus("覺醒副本：進入傳送艙啟動按鈕")
                local padPart = nil
                for _, obj in ipairs(Workspace:GetDescendants()) do
                    if obj:IsA("BasePart") and (obj.Position - sciCFrame.Position).Magnitude <= 160 then
                        if obj.Name == "Pad" or obj.Name == "RaidPad" or obj.Name == "TeleportPad" or (obj.BrickColor == BrickColor.new("Lime green") and obj.Size.Y < 3) then
                            padPart = obj
                            break
                        end
                    end
                end
                local standCF = padPart and (padPart.CFrame * CFrame.new(0, 3.5, 0)) or sciCFrame
                if GetDistance(standCF) > 10 then
                    TweenTo(standCF)
                else
                    StopTween()
                    SetAntiGravity(true)
                    hrp.CFrame = standCF
                    if tick() - lastPrepTick >= 1.0 then
                        lastPrepTick = tick()
                        SafeInvoke("RaidsNpc", "Start")
                        InteractNearby(180)
                    end
                end
                return
            end

            if Config.AutoDragonDojo then
                if not Sea3 then SetToggleState("AutoDragonDojo", false) return end
                for _, obj in ipairs(Workspace:GetDescendants()) do
                    if obj:IsA("BasePart") and (obj.Name == "BlazeEmber" or obj.Name == "DragonRibbon") and GetDistance(obj.CFrame) <= 2500 then
                        TweenTo(obj.CFrame)
                        if GetDistance(obj.CFrame) <= 22 then TouchPart(obj) end
                        return
                    end
                end
                local dojoPos = CFrame.new(5863.45, 1208.35, 872.60)
                if not GetActiveQuestText() and GetDistance(dojoPos) > 16 then
                    TweenTo(dojoPos)
                    return
                elseif not GetActiveQuestText() then
                    StopTween()
                    if tick() - lastPrepTick >= 1.5 then
                        lastPrepTick = tick()
                        InteractNearby(45)
                        ClickDialogueOptionIfVisible()
                        SafeInvoke("DragonDojo", "RequestQuest")
                        SafeInvoke("DojoTrainer", "RequestQuest")
                    end
                end
                local mob = FindEnemyByNames({ "Dragon Crew Warrior", "Dragon Crew Archer", "Hydra Enforcer", "Venomous Assailant" })
                if mob then PerformCombatAttack(mob) else TweenTo(CFrame.new(6709, 52, -1139)) end
                return
            end

            if Config.AutoRainbowHaki then
                if not Sea3 then SetToggleState("AutoRainbowHaki", false) return end
                if not GetActiveQuestText() then
                    local hp = CFrame.new(-11892.07, 930.57, -8760.15)
                    if GetDistance(hp) > 16 then TweenTo(hp) return end
                    StopTween()
                    if tick() - lastPrepTick >= 1.5 then
                        lastPrepTick = tick()
                        InteractNearby(45)
                        ClickDialogueOptionIfVisible()
                        SafeInvoke("HornedMan", "Bet")
                    end
                    return
                end
                local boss = FindEnemyByNames({ "Stone", "Island Empress", "Kilo Admiral", "Captain Elephant", "Beautiful Pirate" })
                if boss then PerformCombatAttack(boss) end
                return
            end

            if Config.AutoRaceV2 and Sea2 then
                local f1, f2, f3 = HasItem("Flower 1"), HasItem("Flower 2"), HasItem("Flower 3")
                local alc = CFrame.new(-2779.83, 72.96, -3574.02)
                if f1 and f2 and f3 then
                    if GetDistance(alc) > 16 then TweenTo(alc) else SafeInvoke("Alchemist", "3") end
                    return
                end
                if not f1 or not f2 then
                    for _, obj in ipairs(Workspace:GetDescendants()) do
                        if (obj.Name == "Flower1" and not f1) or (obj.Name == "Flower2" and not f2) then
                            local p = GetModelPart(obj)
                            if p and p.Transparency < 1 then
                                TweenTo(p.CFrame)
                                if GetDistance(p.CFrame) <= 20 then TouchPart(p) end
                                return
                            end
                        end
                    end
                end
                if not f3 then
                    local sm = FindEnemyByNames({ "Swan Pirate" })
                    if sm then PerformCombatAttack(sm) else TweenTo(CFrame.new(1068, 137, 1322)) end
                    return
                end
                if GetDistance(alc) > 16 then TweenTo(alc) else SafeInvoke("Alchemist", "2") end
                return
            end

            if Config.AutoRaceV3 and Sea2 then
                local aro = CFrame.new(-1981.14, 123.38, -76.54)
                if GetDistance(aro) > 16 then TweenTo(aro) else SafeInvoke("Wenlocktoad", "2") SafeInvoke("Wenlocktoad", "3") end
                return
            end

            if Config.AutoFactory and Sea2 then
                local core = FindEnemyByNames({ "Core" })
                if core then PerformCombatAttack(core) else TweenTo(CFrame.new(448.46, 199.35, -441.38)) end
                return
            end

            if Config.AutoFarmLevel then
                local q = GetCurrentQuestData()
                local mobList = q.mobs or { q.mob }
                local qKey = q.quest .. "_" .. tostring(q.idx)
                SetStatus("自動農等：" .. q.mob)

                if State.LastQuestKey ~= qKey then
                    State.LastQuestKey = qKey
                    State.QuestTryCount = 0
                end

                local activeText = GetActiveQuestText()
                local valid = false
                if activeText then
                    for _, mName in ipairs(mobList) do
                        if string.find(activeText, mName, 1, true) then
                            valid = true
                            break
                        end
                    end
                end

                if valid then
                    State.QuestTryCount = 0
                elseif State.QuestTryCount < 4 then
                    if activeText and not valid then
                        SafeInvoke("AbandonQuest")
                        task.wait(0.2)
                    end
                    if GetDistance(q.npc) > 14 then
                        TweenTo(q.npc * CFrame.new(0, 3, 2))
                    else
                        StopTween()
                        SetAntiGravity(true)
                        if tick() - lastQuestAcceptTick >= 1.1 then
                            lastQuestAcceptTick = tick()
                            State.QuestTryCount += 1
                            InteractNearby(40)
                            ClickDialogueOptionIfVisible()
                            SafeInvoke("StartQuest", q.quest, q.idx)
                        end
                    end
                    return
                end

                local target = FindEnemyByNames(mobList)
                if target then
                    if Config.AutoFarmMastery then
                        local hum = target:FindFirstChildOfClass("Humanoid")
                        if hum and hum.MaxHealth > 0 and (hum.Health / hum.MaxHealth * 100) <= Config.MasteryHealthPct then
                            PerformCombatAttack(target, "Blox Fruit")
                            return
                        end
                    end
                    PerformCombatAttack(target)
                else
                    local spawns = GetSpawnPoints(mobList, q.spawn)
                    if #spawns > 0 then
                        if patrolIdx > #spawns then patrolIdx = 1 end
                        local nextPt = spawns[patrolIdx] * CFrame.new(0, 12, 0)
                        TweenTo(nextPt)
                        if GetDistance(nextPt) < 30 then
                            patrolIdx += 1
                            if patrolIdx > #spawns then
                                patrolIdx = 1
                            end
                        end
                    end
                end
                return
            end

            if Config.AutoFarmNearest then
                local hrp = GetHRP()
                if hrp then
                    local near, minD = nil, math.huge
                    for _, e in ipairs(EnemiesFolder:GetChildren()) do
                        if IsAlive(e) then
                            local p = GetModelPart(e)
                            if p and (p.Position - hrp.Position).Magnitude < minD then
                                minD = (p.Position - hrp.Position).Magnitude
                                near = e
                            end
                        end
                    end
                    if near then PerformCombatAttack(near) end
                end
                return
            end

            if Config.AutoAttackBoss and Config.ChooseBoss ~= "" and Config.ChooseBoss ~= "目前無已載入 Boss" then
                local boss = FindEnemyByNames({ Config.ChooseBoss })
                if boss then PerformCombatAttack(boss) end
                return
            end

            if Config.AutoAttackAllBoss then
                for _, e in ipairs(EnemiesFolder:GetChildren()) do
                    if IsAlive(e) and e:GetAttribute("IsBoss") then PerformCombatAttack(e) return end
                end
                return
            end

            if Config.AutoFarmMaterial and Config.ChooseMaterial ~= "" then
                local mat = MaterialTable[Config.ChooseMaterial]
                if mat then
                    local mob = FindEnemyByNames(mat.mobs)
                    if mob then PerformCombatAttack(mob) elseif mat.pos then TweenTo(mat.pos) end
                end
                return
            end

            if Config.AutoFarmBones then
                local mob = FindEnemyByNames({ "Reborn Skeleton", "Living Zombie", "Demonic Soul", "Posessed Mummy" })
                if mob then PerformCombatAttack(mob) else TweenTo(CFrame.new(-9506, 172, 6032)) end
                return
            end

            if Config.AutoCakePrince then
                local boss = FindEnemyByNames({ "Cake Prince", "Dough King" })
                if boss then PerformCombatAttack(boss) return end
                local mob = FindEnemyByNames({ "Cookie Crafter", "Cake Guard", "Baking Staff", "Head Baker" })
                if mob then PerformCombatAttack(mob) else TweenTo(CFrame.new(-2091, 70, -12142)) end
                return
            end

            if Config.AutoEliteHunter then
                local elite = FindEnemyByNames({ "Diablo", "Deandre", "Urban" })
                if elite then PerformCombatAttack(elite) elseif not GetActiveQuestText() then SafeInvoke("EliteHunter") end
                return
            end

            if Config.AutoPiratesSea then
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
                local targetPart = nil
                local lf = WorldOrigin:FindFirstChild("Locations")
                if lf then
                    targetPart = lf:FindFirstChild("Mirage Island") or lf:FindFirstChild("Prehistoric Island")
                end
                if not targetPart then
                    for _, obj in ipairs(Workspace:GetDescendants()) do
                        if obj.Name == "Mirage Island" or obj.Name == "Prehistoric Island" then
                            targetPart = GetModelPart(obj)
                            if targetPart then break end
                        end
                    end
                end
                if targetPart then TweenTo(targetPart.CFrame * CFrame.new(0, 140, 0)) end
                return
            end

            if Config.AutoCollectAzureEmber then
                for _, obj in ipairs(Workspace:GetDescendants()) do
                    if obj:IsA("BasePart") and (obj.Name == "AzureEmber" or obj.Name == "AttachedAzureEmber") then
                        TweenTo(obj.CFrame)
                        if GetDistance(obj.CFrame) <= 22 then TouchPart(obj) end
                        return
                    end
                end
                return
            end

            if Config.AutoFindFruit then
                for _, obj in ipairs(Workspace:GetDescendants()) do
                    if (obj:IsA("Tool") or obj:IsA("Model")) and (obj.Name:find("Fruit") or obj:GetAttribute("OriginalName")) then
                        if not Players:GetPlayerFromCharacter(obj.Parent) and obj.Parent ~= LocalPlayer.Backpack then
                            local p = GetModelPart(obj)
                            if p then
                                TweenTo(p.CFrame)
                                if GetDistance(p.CFrame) <= 22 then TouchPart(p) end
                                return
                            end
                        end
                    end
                end
            end

            if Config.AutoCollectChest then
                local hrp = GetHRP()
                if hrp then
                    local best, minD = nil, math.huge
                    for _, chest in ipairs(CollectionService:GetTagged("_ChestTagged")) do
                        if chest and chest:IsA("BasePart") and not chest:GetAttribute("IsDisabled") and chest.Transparency < 1 then
                            local d = (chest.Position - hrp.Position).Magnitude
                            if d < minD then minD = d best = chest end
                        end
                    end
                    if best then
                        TweenTo(best.CFrame)
                        if GetDistance(best.CFrame) <= 22 then TouchPart(best) end
                        return
                    end
                end
            end

            SetStatus("待機中")
        end)
        task.wait(ok and 0.06 or 0.25)
    end
end)

--// ==========================================
--// 雙重防落水水上行走迴圈
--// ==========================================
table.insert(State.Connections, RunService.Heartbeat:Connect(function()
    if not Config.WaterWalk or not State.Running then return end
    local hrp = GetHRP()
    if not hrp then return end

    local pad = Workspace:FindFirstChild("KANLINNIA_WaterPad")
    if not pad then
        pad = Instance.new("Part")
        pad.Name = "KANLINNIA_WaterPad"
        pad.Size = Vector3.new(26, 1.5, 26)
        pad.Anchored = true
        pad.CanCollide = true
        pad.Transparency = 1
        pad.Parent = Workspace
    end

    local waterY = 0
    local mapFolder = Workspace:FindFirstChild("Map")
    local wp = mapFolder and mapFolder:FindFirstChild("WaterBase-Plane")
    if wp and wp:IsA("BasePart") then
        wp.CanCollide = true
        waterY = wp.Position.Y + (wp.Size.Y * 0.5)
    end

    if hrp.Position.Y >= waterY - 2 then
        pad.CFrame = CFrame.new(hrp.Position.X, waterY - 0.75, hrp.Position.Z)
    else
        hrp.CFrame = CFrame.new(hrp.Position.X, waterY + 3.5, hrp.Position.Z)
        pad.CFrame = CFrame.new(hrp.Position.X, waterY - 0.75, hrp.Position.Z)
    end
end))

--// ==========================================
--// ESP 透視、自動見聞色、全自動釣魚與持續去霧迴圈
--// ==========================================
local lastFishCastTick, lastBaitBuyTick, lastBobberY, lastKenTick, lastRaceTTick, lastV4YTick, lastNoFogTick = 0, 0, nil, 0, 0, 0, 0

local function IsKenActive(char)
    if not char then return false end
    if char:FindFirstChild("Highlight") or char:FindFirstChild("Ken") or char:FindFirstChild("Observation") then
        return true
    end
    for _, obj in ipairs(char:GetChildren()) do
        if obj:IsA("Highlight") or obj.Name:lower():find("ken") then
            return true
        end
    end
    return false
end

task.spawn(function()
    while State.Running do
        pcall(function()
            local validKeys = {}

            if Config.NoFogLoop and (tick() - lastNoFogTick >= 2.0) then
                lastNoFogTick = tick()
                ApplyNoFog()
            end

            if Config.ESPFruit then
                for _, obj in ipairs(Workspace:GetDescendants()) do
                    if (obj:IsA("Tool") or obj:IsA("Model")) and (obj.Name:find("Fruit") or obj:GetAttribute("OriginalName")) then
                        if not Players:GetPlayerFromCharacter(obj.Parent) and obj.Parent ~= LocalPlayer.Backpack then
                            local part = GetModelPart(obj)
                            if part then
                                local k = "Fruit_" .. tostring(obj:GetDebugId())
                                validKeys[k] = true
                                UpsertBillboardESP(k, part, "🍎 " .. tostring(obj:GetAttribute("OriginalName") or obj.Name), Color3.fromRGB(255, 95, 95))
                            end
                        end
                    end
                end
            end

            if Config.ESPChest then
                for _, chest in ipairs(CollectionService:GetTagged("_ChestTagged")) do
                    if chest and chest:IsA("BasePart") and not chest:GetAttribute("IsDisabled") and chest.Transparency < 1 then
                        local k = "Chest_" .. tostring(chest:GetDebugId())
                        validKeys[k] = true
                        UpsertBillboardESP(k, chest, "💰 寶箱", Color3.fromRGB(255, 215, 70))
                    end
                end
            end

            if Config.ESPPlayer then
                for _, plr in ipairs(Players:GetPlayers()) do
                    if plr ~= LocalPlayer and plr.Character then
                        local pHrp = plr.Character:FindFirstChild("HumanoidRootPart")
                        if pHrp then
                            local k = "Plr_" .. tostring(plr.UserId)
                            validKeys[k] = true
                            UpsertBillboardESP(k, pHrp, "👤 " .. plr.DisplayName, Color3.fromRGB(95, 205, 255))
                        end
                    end
                end
            end

            if Config.ESPIsland then
                local lf = WorldOrigin:FindFirstChild("Locations")
                if lf then
                    for _, loc in ipairs(lf:GetChildren()) do
                        if loc:IsA("BasePart") then
                            local k = "Isl_" .. loc.Name
                            validKeys[k] = true
                            UpsertBillboardESP(k, loc, "🏝 " .. (IslandNames[loc.Name] or loc.Name), Color3.fromRGB(130, 255, 175))
                        end
                    end
                end
            end

            PruneStaleESP(validKeys)

            if Config.AutoStats then
                local data = LocalPlayer:FindFirstChild("Data")
                local pts = data and data:FindFirstChild("Points")
                if pts and pts.Value > 0 then SafeInvoke("AddPoint", Config.SelectedStat, math.min(pts.Value, 3)) end
            end
            if Config.AutoStoreFruit then StoreAllBackpackFruits() end

            if Config.AutoKen and LocalPlayer.Character and not IsKenActive(LocalPlayer.Character) and (tick() - lastKenTick >= 2.2) then
                lastKenTick = tick()
                if CommE then
                    pcall(function() CommE:FireServer("Ken", true) end)
                end
                PressKey(Enum.KeyCode.E, 0x45)
            end

            if Config.AutoRaceSkillT and (tick() - lastRaceTTick >= 3.0) then
                lastRaceTTick = tick()
                PressKey(Enum.KeyCode.T, 0x54)
            end
            if Config.AutoRaceV4Awaken and LocalPlayer.Character then
                local re = LocalPlayer.Character:FindFirstChild("RaceEnergy")
                local rt = LocalPlayer.Character:FindFirstChild("RaceTransformed")
                if re and re.Value >= 1 and (not rt or not rt.Value) and (tick() - lastV4YTick >= 1.5) then
                    lastV4YTick = tick()
                    PressKey(Enum.KeyCode.Y, 0x59)
                end
            end

            if Config.AutoFishing then
                if Config.AutoBuyBait and (tick() - lastBaitBuyTick >= 15.0) then
                    lastBaitBuyTick = tick()
                    SafeInvoke("Fishing", "BuyBait", Config.SelectBait, 5)
                end
                local char = LocalPlayer.Character
                local hum = char and char:FindFirstChildOfClass("Humanoid")
                local tool = char and char:FindFirstChildWhichIsA("Tool")
                if (not tool or not tool.Name:lower():find("rod")) and hum then
                    for _, t in ipairs(LocalPlayer.Backpack:GetChildren()) do
                        if t:IsA("Tool") and t.Name:lower():find("rod") then hum:EquipTool(t) tool = t break end
                    end
                end
                if tool and tool.Name:lower():find("rod") then
                    local bobber = tool:FindFirstChild("Bobber", true) or Workspace:FindFirstChild(LocalPlayer.Name .. "_Bobber") or Workspace:FindFirstChild("Bobber")
                    if not bobber then
                        lastBobberY = nil
                        if tick() - lastFishCastTick >= 2.2 then
                            lastFishCastTick = tick()
                            pcall(function() tool:Activate() end)
                            SafeInvoke("Fishing", "Cast")
                        end
                    else
                        local bPart = GetModelPart(bobber)
                        if bPart then
                            local curY = bPart.Position.Y
                            if (lastBobberY and (lastBobberY - curY) > 0.55) or (tick() - lastFishCastTick >= 12.0) then
                                lastFishCastTick = tick()
                                lastBobberY = nil
                                pcall(function() tool:Activate() end)
                                SafeInvoke("Fishing", "Reel")
                            else
                                lastBobberY = curY
                            end
                        end
                    end
                end
            end
        end)
        task.wait(0.25)
    end
end)

table.insert(State.Connections, UserInputService.JumpRequest:Connect(function()
    if Config.InfiniteJump and LocalPlayer.Character then
        local hum = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
        if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
    end
end))

task.spawn(function()
    while State.Running do
        if Config.AutoRandomFruit then
            pcall(function() RollGachaFruit(true) end)
        end
        task.wait(6.0)
    end
end)

table.insert(State.Connections, LocalPlayer.Idled:Connect(function()
    pcall(function() VirtualUser:CaptureController() VirtualUser:ClickButton2(Vector2.new()) end)
end))

_G.KANLINNIA_CLEANUP = function()
    State.Running = false
    State.IsHealing = false
    StopBoatNavigation()
    StopTween()
    if Workspace:FindFirstChild("KANLINNIA_WaterPad") then
        pcall(function() Workspace.KANLINNIA_WaterPad:Destroy() end)
    end
    for _, conn in ipairs(State.Connections) do pcall(function() conn:Disconnect() end) end
    if ESPContainer then pcall(function() ESPContainer:Destroy() end) end
    pcall(function() Rayfield:Destroy() end)
end

Notify(SCRIPT_TITLE, "V3.25 已載入：完整正常抽果、全圖持續去霧與精準任務接取！", 4.5)

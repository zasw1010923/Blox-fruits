repeat task.wait(0.05) until game:IsLoaded()

if _G.KANLINNIA_CLEANUP then
    pcall(_G.KANLINNIA_CLEANUP)
    task.wait(0.15)
end

local SCRIPT_VERSION = "V5.0"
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
local StatsService = game:GetService("Stats")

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
    ["野獸獵人號 (Beast Hunter - 利維坦專用)"] = "Beast Hunter",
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
    TweenSpeed = 310,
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

    SelectedFightingStyle = "血腥藝術 (Sanguine Art)",
    AutoFarmFightingStyleMat = false,

    AutoFarmBones = false,
    AutoCakePrince = false,
    AutoEliteHunter = false,
    AutoEliteLoop = false,
    AutoPiratesSea = false,
    AutoFactory = false,
    AutoDragonDojo = false,
    AutoRainbowHaki = false,

    AutoBountyHunter = false,
    BountySkipHighHP = true,

    SelectChip = "Flame",
    AutoRaid = false,

    SelectBoat = "Beast Hunter",
    BoatSpeed = 240,
    AutoSailSea = false,
    AutoFarmSea = false,
    ProtectBoatMode = true,
    AutoLeviathan5P = false,
    AutoVolcanoEvent = false,
    AutoMirageIsland = false,
    AutoCollectAzureEmber = false,
    SelectBait = "Basic Bait",
    AutoBuyBait = true,
    AutoFishing = false,

    AutoRaceV1 = false,
    AutoRaceV2 = false,
    AutoRaceV3 = false,
    AutoRaceV4Trial = false,
    AutoRaceV4Awaken = false,

    -- 聖誕節活動開關
    XmasAutoPresent = false,
    XmasAutoGiftBox = false,
    XmasAutoDelivery = false,
    XmasAutoKrampus = false,

    SelectedIsland = "",
    SelectedStat = "Melee",
    AutoStats = false,
    AutoRandomFruit = false,
    AutoFindFruit = false,
    AutoStoreFruit = false,

    ESPFruit = false,
    ESPChest = false,
    ESPPlayer = false,
    ESPIsland = false,

    ColorESPFruit = Color3.fromRGB(255, 95, 95),
    ColorESPChest = Color3.fromRGB(255, 215, 70),
    ColorESPPlayer = Color3.fromRGB(95, 205, 255),
    ColorESPIsland = Color3.fromRGB(130, 255, 175)
}

local State = {
    Running = true,
    StatusText = "待機中",
    IsHealing = false,
    Connections = {},
    ActiveTween = nil,
    LastTweenTarget = nil,
    LastTweenTick = 0,
    LastStuckPos = nil,
    LastStuckTick = 0,
    Teleporting = false,
    CachedSessionID = nil,
    GCCombatController = nil,
    GCSendHits = nil,
    QuestTryCount = 0,
    LastQuestKey = "",
    ToggleControls = {},
    LearnedNPCs = {},
    SkippedBountyTargets = {}
}

--// ==========================================
--// 純本地深紫色儀表板 UI (相容 Rayfield Gen2 API)
--// ==========================================
local LocalUI = {}
local StartClock = os.clock()

function LocalUI:CreateWindow(opts)
    local guiParent = CoreGui
    pcall(function()
        if type(gethui) == "function" then guiParent = gethui() end
    end)

    local Theme = {
        Bg = Color3.fromRGB(15, 11, 24),
        Panel = Color3.fromRGB(22, 16, 36),
        Card = Color3.fromRGB(30, 22, 48),
        CardHover = Color3.fromRGB(40, 30, 64),
        Accent = Color3.fromRGB(130, 75, 245),
        Text = Color3.fromRGB(238, 230, 255),
        Muted = Color3.fromRGB(150, 130, 190),
        Bad = Color3.fromRGB(255, 95, 115),
    }

    local function Make(cls, props, parent)
        local inst = Instance.new(cls)
        for k, v in pairs(props or {}) do inst[k] = v end
        if parent then inst.Parent = parent end
        return inst
    end

    local SG = Make("ScreenGui", {
        Name = "KANLINNIA_Dashboard_V5",
        ResetOnSpawn = false,
        IgnoreGuiInset = true,
        ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
    }, guiParent)

    local Pill = Make("TextButton", {
        Position = UDim2.new(0, 14, 0.5, -18),
        Size = UDim2.fromOffset(190, 36),
        BackgroundColor3 = Theme.Panel,
        Text = "KANLINNIA hubX (展開)",
        Font = Enum.Font.GothamBold,
        TextColor3 = Theme.Text,
        TextSize = 12,
        Visible = false,
    }, SG)
    Make("UICorner", { CornerRadius = UDim.new(1, 0) }, Pill)
    Make("UIStroke", { Color = Theme.Accent, Thickness = 1.4 }, Pill)

    local Main = Make("Frame", {
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(0.5, 0.5),
        Size = UDim2.fromOffset(820, 500),
        BackgroundColor3 = Theme.Bg,
        BorderSizePixel = 0,
        ClipsDescendants = true,
    }, SG)
    Make("UICorner", { CornerRadius = UDim.new(0, 14) }, Main)
    Make("UIStroke", { Color = Theme.Accent, Thickness = 1.5, Transparency = 0.4 }, Main)

    local TopBar = Make("Frame", {
        Size = UDim2.new(1, 0, 0, 50),
        BackgroundColor3 = Theme.Panel,
        BorderSizePixel = 0,
    }, Main)

    do
        local dragging, dragStart, startPos
        TopBar.InputBegan:Connect(function(inp)
            if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
                dragging, dragStart, startPos = true, inp.Position, Main.Position
            end
        end)
        table.insert(State.Connections, UserInputService.InputChanged:Connect(function(inp)
            if dragging and (inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch) then
                local d = inp.Position - dragStart
                Main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
            end
        end))
        table.insert(State.Connections, UserInputService.InputEnded:Connect(function(inp)
            if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
                dragging = false
            end
        end))
    end

    Make("TextLabel", {
        Position = UDim2.fromOffset(18, 7),
        Size = UDim2.fromOffset(260, 20),
        BackgroundTransparency = 1,
        Font = Enum.Font.FredokaOne,
        Text = (opts and opts.name) or "KANLINNIA hubX 喜蝦",
        TextColor3 = Theme.Text,
        TextSize = 16,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, TopBar)

    Make("TextLabel", {
        Position = UDim2.fromOffset(18, 27),
        Size = UDim2.fromOffset(260, 16),
        BackgroundTransparency = 1,
        Font = Enum.Font.Gotham,
        Text = (opts and opts.subtitle) or (SCRIPT_VERSION .. " • " .. SeaTag),
        TextColor3 = Theme.Muted,
        TextSize = 11,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, TopBar)

    local MinBtn = Make("TextButton", {
        AnchorPoint = Vector2.new(1, 0.5),
        Position = UDim2.new(1, -50, 0.5, 0),
        Size = UDim2.fromOffset(28, 28),
        BackgroundColor3 = Theme.Card,
        Text = "—",
        Font = Enum.Font.GothamBold,
        TextColor3 = Theme.Text,
        TextSize = 13,
    }, TopBar)
    Make("UICorner", { CornerRadius = UDim.new(0, 6) }, MinBtn)
    MinBtn.MouseButton1Click:Connect(function()
        Main.Visible = false
        Pill.Visible = true
    end)
    Pill.MouseButton1Click:Connect(function()
        Main.Visible = true
        Pill.Visible = false
    end)

    local CloseBtn = Make("TextButton", {
        AnchorPoint = Vector2.new(1, 0.5),
        Position = UDim2.new(1, -14, 0.5, 0),
        Size = UDim2.fromOffset(28, 28),
        BackgroundColor3 = Theme.Card,
        Text = "X",
        Font = Enum.Font.GothamBold,
        TextColor3 = Theme.Bad,
        TextSize = 13,
    }, TopBar)
    Make("UICorner", { CornerRadius = UDim.new(0, 6) }, CloseBtn)
    CloseBtn.MouseButton1Click:Connect(function()
        if _G.KANLINNIA_CLEANUP then _G.KANLINNIA_CLEANUP() else SG:Destroy() end
    end)

    local Side = Make("Frame", {
        Position = UDim2.fromOffset(12, 62),
        Size = UDim2.fromOffset(186, 424),
        BackgroundColor3 = Theme.Panel,
        BorderSizePixel = 0,
    }, Main)
    Make("UICorner", { CornerRadius = UDim.new(0, 10) }, Side)

    local Avatar = Make("ImageLabel", {
        AnchorPoint = Vector2.new(0.5, 0),
        Position = UDim2.new(0.5, 0, 0, 12),
        Size = UDim2.fromOffset(48, 48),
        BackgroundColor3 = Theme.Card,
        BorderSizePixel = 0,
    }, Side)
    Make("UICorner", { CornerRadius = UDim.new(1, 0) }, Avatar)
    task.spawn(function()
        local ok, img = pcall(function()
            return Players:GetUserThumbnailAsync(LocalPlayer.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size100x100)
        end)
        if ok and img then Avatar.Image = img end
    end)

    Make("TextLabel", {
        Position = UDim2.fromOffset(8, 64),
        Size = UDim2.new(1, -16, 0, 16),
        BackgroundTransparency = 1,
        Font = Enum.Font.GothamBold,
        Text = LocalPlayer.DisplayName,
        TextColor3 = Theme.Text,
        TextSize = 12,
        TextTruncate = Enum.TextTruncate.AtEnd,
    }, Side)

    local StatLbl = Make("TextLabel", {
        Position = UDim2.fromOffset(8, 82),
        Size = UDim2.new(1, -16, 0, 16),
        BackgroundTransparency = 1,
        Font = Enum.Font.Gotham,
        Text = "FPS: -- | PING: --",
        TextColor3 = Theme.Muted,
        TextSize = 10,
    }, Side)

    local TabList = Make("ScrollingFrame", {
        Position = UDim2.fromOffset(8, 108),
        Size = UDim2.new(1, -16, 1, -118),
        BackgroundTransparency = 1,
        ScrollBarThickness = 2,
        CanvasSize = UDim2.new(),
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
    }, Side)
    Make("UIListLayout", { Padding = UDim.new(0, 6) }, TabList)

    local StatusBar = Make("Frame", {
        Position = UDim2.fromOffset(210, 444),
        Size = UDim2.fromOffset(598, 42),
        BackgroundColor3 = Theme.Panel,
        BorderSizePixel = 0,
    }, Main)
    Make("UICorner", { CornerRadius = UDim.new(0, 10) }, StatusBar)

    local StatusTextLbl = Make("TextLabel", {
        Position = UDim2.fromOffset(14, 0),
        Size = UDim2.new(1, -28, 1, 0),
        BackgroundTransparency = 1,
        Font = Enum.Font.GothamSemibold,
        Text = "狀態：待機中",
        TextColor3 = Theme.Text,
        TextSize = 12,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd,
    }, StatusBar)

    task.spawn(function()
        local frames, lastT = 0, os.clock()
        local conn = RunService.RenderStepped:Connect(function() frames += 1 end)
        table.insert(State.Connections, conn)
        while State.Running and SG.Parent do
            task.wait(1)
            local now = os.clock()
            local fps = math.floor(frames / math.max(0.01, now - lastT))
            frames, lastT = 0, now
            local ping = 0
            pcall(function() ping = math.floor(StatsService.Network.ServerStatsItem["Data Ping"]:GetValue()) end)
            local sec = math.floor(now - StartClock)
            StatLbl.Text = string.format("FPS %d | %dms | %dm%ds", fps, ping, math.floor(sec / 60), sec % 60)
            StatusTextLbl.Text = "狀態：" .. tostring(State.StatusText or "待機中")
        end
    end)

    local NotifHolder = Make("Frame", {
        AnchorPoint = Vector2.new(1, 1),
        Position = UDim2.new(1, -18, 1, -18),
        Size = UDim2.fromOffset(270, 260),
        BackgroundTransparency = 1,
    }, SG)
    Make("UIListLayout", {
        VerticalAlignment = Enum.VerticalAlignment.Bottom,
        Padding = UDim.new(0, 6),
    }, NotifHolder)

    function LocalUI:Notify(nOpts)
        local card = Make("Frame", {
            Size = UDim2.new(1, 0, 0, 56),
            BackgroundColor3 = Theme.Panel,
            BorderSizePixel = 0,
        }, NotifHolder)
        Make("UICorner", { CornerRadius = UDim.new(0, 8) }, card)
        Make("UIStroke", { Color = Theme.Accent, Thickness = 1.2 }, card)
        Make("TextLabel", {
            Position = UDim2.fromOffset(10, 6),
            Size = UDim2.new(1, -20, 0, 16),
            BackgroundTransparency = 1,
            Font = Enum.Font.GothamBold,
            Text = tostring(nOpts.title or "通知"),
            TextColor3 = Theme.Text,
            TextSize = 12,
            TextXAlignment = Enum.TextXAlignment.Left,
        }, card)
        Make("TextLabel", {
            Position = UDim2.fromOffset(10, 24),
            Size = UDim2.new(1, -20, 0, 26),
            BackgroundTransparency = 1,
            Font = Enum.Font.Gotham,
            Text = tostring(nOpts.content or ""),
            TextColor3 = Theme.Muted,
            TextSize = 11,
            TextWrapped = true,
            TextXAlignment = Enum.TextXAlignment.Left,
        }, card)
        task.delay(nOpts.duration or 3.5, function()
            if card and card.Parent then card:Destroy() end
        end)
    end

    function LocalUI:Destroy()
        if SG and SG.Parent then SG:Destroy() end
    end

    local winObj = {}
    local allTabs = {}

    function winObj:CreateTab(tOpts)
        local tName = (tOpts and tOpts.name) or "分頁"
        local page = Make("ScrollingFrame", {
            Position = UDim2.fromOffset(210, 62),
            Size = UDim2.fromOffset(598, 370),
            BackgroundColor3 = Theme.Panel,
            BorderSizePixel = 0,
            ScrollBarThickness = 3,
            CanvasSize = UDim2.new(),
            AutomaticCanvasSize = Enum.AutomaticSize.Y,
            Visible = (#allTabs == 0),
        }, Main)
        Make("UICorner", { CornerRadius = UDim.new(0, 10) }, page)
        Make("UIPadding", {
            PaddingTop = UDim.new(0, 10),
            PaddingLeft = UDim.new(0, 10),
            PaddingRight = UDim.new(0, 10),
            PaddingBottom = UDim.new(0, 10),
        }, page)
        Make("UIListLayout", { Padding = UDim.new(0, 7) }, page)

        local btn = Make("TextButton", {
            Size = UDim2.new(1, 0, 0, 32),
            BackgroundColor3 = (#allTabs == 0) and Theme.Accent or Theme.Card,
            Text = tName,
            Font = Enum.Font.GothamSemibold,
            TextColor3 = (#allTabs == 0) and Color3.new(1, 1, 1) or Theme.Muted,
            TextSize = 11,
            TextTruncate = Enum.TextTruncate.AtEnd,
        }, TabList)
        Make("UICorner", { CornerRadius = UDim.new(0, 7) }, btn)

        local rec = { Page = page, Button = btn }
        table.insert(allTabs, rec)

        btn.MouseButton1Click:Connect(function()
            for _, t in ipairs(allTabs) do
                t.Page.Visible = false
                t.Button.BackgroundColor3 = Theme.Card
                t.Button.TextColor3 = Theme.Muted
            end
            page.Visible = true
            btn.BackgroundColor3 = Theme.Accent
            btn.TextColor3 = Color3.new(1, 1, 1)
        end)

        local tab = {}

        function tab:CreateDivider()
            Make("Frame", {
                Size = UDim2.new(1, 0, 0, 1),
                BackgroundColor3 = Theme.CardHover,
                BorderSizePixel = 0,
            }, page)
        end

        function tab:CreateButton(bOpts)
            local b = Make("TextButton", {
                Size = UDim2.new(1, 0, 0, 34),
                BackgroundColor3 = Theme.Card,
                Text = tostring(bOpts.name or "Button"),
                Font = Enum.Font.GothamSemibold,
                TextColor3 = Theme.Text,
                TextSize = 12,
            }, page)
            Make("UICorner", { CornerRadius = UDim.new(0, 8) }, b)
            b.MouseButton1Click:Connect(function()
                if bOpts.callback then task.spawn(bOpts.callback) end
            end)
            return b
        end

        function tab:CreateToggle(gOpts)
            local state = gOpts.default or false
            local row = Make("Frame", {
                Size = UDim2.new(1, 0, 0, 36),
                BackgroundColor3 = Theme.Card,
                BorderSizePixel = 0,
            }, page)
            Make("UICorner", { CornerRadius = UDim.new(0, 8) }, row)
            Make("TextLabel", {
                Position = UDim2.fromOffset(12, 0),
                Size = UDim2.new(1, -74, 1, 0),
                BackgroundTransparency = 1,
                Font = Enum.Font.GothamSemibold,
                Text = tostring(gOpts.name or "Toggle"),
                TextColor3 = Theme.Text,
                TextSize = 11.5,
                TextXAlignment = Enum.TextXAlignment.Left,
                TextTruncate = Enum.TextTruncate.AtEnd,
            }, row)
            local sw = Make("TextButton", {
                AnchorPoint = Vector2.new(1, 0.5),
                Position = UDim2.new(1, -12, 0.5, 0),
                Size = UDim2.fromOffset(42, 22),
                BackgroundColor3 = state and Theme.Accent or Color3.fromRGB(55, 45, 75),
                Text = "",
            }, row)
            Make("UICorner", { CornerRadius = UDim.new(1, 0) }, sw)
            local knob = Make("Frame", {
                AnchorPoint = Vector2.new(0, 0.5),
                Position = state and UDim2.new(1, -19, 0.5, 0) or UDim2.new(0, 3, 0.5, 0),
                Size = UDim2.fromOffset(16, 16),
                BackgroundColor3 = Color3.new(1, 1, 1),
            }, sw)
            Make("UICorner", { CornerRadius = UDim.new(1, 0) }, knob)

            local function apply(val, fireCb)
                state = (val == true)
                TweenService:Create(sw, TweenInfo.new(0.14), {
                    BackgroundColor3 = state and Theme.Accent or Color3.fromRGB(55, 45, 75)
                }):Play()
                TweenService:Create(knob, TweenInfo.new(0.14), {
                    Position = state and UDim2.new(1, -19, 0.5, 0) or UDim2.new(0, 3, 0.5, 0)
                }):Play()
                if fireCb and gOpts.callback then task.spawn(gOpts.callback, state) end
            end

            sw.MouseButton1Click:Connect(function() apply(not state, true) end)
            return {
                Set = function(_, v) apply(v, false) end
            }
        end

        function tab:CreateSlider(sOpts)
            local minV, maxV = sOpts.min or 0, sOpts.max or 100
            local val = math.clamp(sOpts.default or minV, minV, maxV)
            local row = Make("Frame", {
                Size = UDim2.new(1, 0, 0, 46),
                BackgroundColor3 = Theme.Card,
                BorderSizePixel = 0,
            }, page)
            Make("UICorner", { CornerRadius = UDim.new(0, 8) }, row)
            local lbl = Make("TextLabel", {
                Position = UDim2.fromOffset(12, 4),
                Size = UDim2.new(1, -24, 0, 18),
                BackgroundTransparency = 1,
                Font = Enum.Font.GothamSemibold,
                Text = string.format("%s: %d", tostring(sOpts.name or "Slider"), val),
                TextColor3 = Theme.Text,
                TextSize = 11.5,
                TextXAlignment = Enum.TextXAlignment.Left,
            }, row)
            local bar = Make("TextButton", {
                Position = UDim2.fromOffset(12, 28),
                Size = UDim2.new(1, -24, 0, 8),
                BackgroundColor3 = Theme.Bg,
                Text = "",
                AutoButtonColor = false,
            }, row)
            Make("UICorner", { CornerRadius = UDim.new(1, 0) }, bar)
            local fill = Make("Frame", {
                Size = UDim2.new((val - minV) / math.max(1, maxV - minV), 0, 1, 0),
                BackgroundColor3 = Theme.Accent,
                BorderSizePixel = 0,
            }, bar)
            Make("UICorner", { CornerRadius = UDim.new(1, 0) }, fill)

            local sliding = false
            local function update(x)
                local pct = math.clamp((x - bar.AbsolutePosition.X) / math.max(1, bar.AbsoluteSize.X), 0, 1)
                val = math.floor(minV + (maxV - minV) * pct + 0.5)
                fill.Size = UDim2.new(pct, 0, 1, 0)
                lbl.Text = string.format("%s: %d", tostring(sOpts.name or "Slider"), val)
                if sOpts.callback then sOpts.callback(val) end
            end
            bar.InputBegan:Connect(function(inp)
                if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
                    sliding = true
                    update(inp.Position.X)
                end
            end)
            table.insert(State.Connections, UserInputService.InputChanged:Connect(function(inp)
                if sliding and (inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch) then
                    update(inp.Position.X)
                end
            end))
            table.insert(State.Connections, UserInputService.InputEnded:Connect(function(inp)
                if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
                    sliding = false
                end
            end))
        end

        function tab:CreateDropdown(dOpts)
            local list = dOpts.options or {}
            local idx = 1
            for i, v in ipairs(list) do
                if v == dOpts.default then idx = i break end
            end
            local btn = Make("TextButton", {
                Size = UDim2.new(1, 0, 0, 36),
                BackgroundColor3 = Theme.Card,
                Text = string.format("%s：%s  ▼", tostring(dOpts.name or "選項"), tostring(list[idx] or "")),
                Font = Enum.Font.GothamSemibold,
                TextColor3 = Theme.Text,
                TextSize = 11.5,
                TextTruncate = Enum.TextTruncate.AtEnd,
            }, page)
            Make("UICorner", { CornerRadius = UDim.new(0, 8) }, btn)
            btn.MouseButton1Click:Connect(function()
                if #list == 0 then return end
                idx = (idx % #list) + 1
                btn.Text = string.format("%s：%s  ▼", tostring(dOpts.name or "選項"), tostring(list[idx]))
                if dOpts.callback then dOpts.callback(list[idx]) end
            end)
        end

        function tab:CreateColorPicker(cOpts)
            local palette = {
                cOpts.default or Color3.fromRGB(255, 95, 95),
                Color3.fromRGB(255, 215, 70),
                Color3.fromRGB(95, 205, 255),
                Color3.fromRGB(130, 255, 175),
                Color3.fromRGB(185, 110, 255),
                Color3.fromRGB(255, 255, 255),
            }
            local idx = 1
            local row = Make("Frame", {
                Size = UDim2.new(1, 0, 0, 34),
                BackgroundColor3 = Theme.Card,
                BorderSizePixel = 0,
            }, page)
            Make("UICorner", { CornerRadius = UDim.new(0, 8) }, row)
            Make("TextLabel", {
                Position = UDim2.fromOffset(12, 0),
                Size = UDim2.new(1, -64, 1, 0),
                BackgroundTransparency = 1,
                Font = Enum.Font.GothamSemibold,
                Text = tostring(cOpts.name or "顏色"),
                TextColor3 = Theme.Text,
                TextSize = 11.5,
                TextXAlignment = Enum.TextXAlignment.Left,
            }, row)
            local swatch = Make("TextButton", {
                AnchorPoint = Vector2.new(1, 0.5),
                Position = UDim2.new(1, -12, 0.5, 0),
                Size = UDim2.fromOffset(36, 20),
                BackgroundColor3 = palette[idx],
                Text = "",
            }, row)
            Make("UICorner", { CornerRadius = UDim.new(0, 5) }, swatch)
            swatch.MouseButton1Click:Connect(function()
                idx = (idx % #palette) + 1
                swatch.BackgroundColor3 = palette[idx]
                if cOpts.callback then cOpts.callback(palette[idx]) end
            end)
        end

        return tab
    end

    return winObj
end

local Rayfield = LocalUI
local Window = Rayfield:CreateWindow({
    name = "KANLINNIA hubX 喜蝦",
    subtitle = SCRIPT_VERSION .. " • " .. SeaTag .. " 本地儀表板版"
})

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

--// 完整去霧與天氣清理函數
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
                local n = v.Name:lower()
                if n:find("rain") or n:find("fog") or n:find("mist") or n:find("sea") or n:find("storm") then
                    v.Enabled = false
                end
            end
        end
    end)
end
ApplyNoFog()

--// 基礎核心函數與互動觸發器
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
            if btn:IsA("TextButton") and btn.Visible and (btn.Name:find("Option") or btn.Name == "Accept" or btn.Name == "Next" or btn.Name == "Yes") then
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
    State.LastStuckPos = nil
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
        AutoBuyBait = true, NoFogLoop = true, ProtectBoatMode = true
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
    Notify(SCRIPT_TITLE, "已關閉所有自動農怪、副本、獵賞與駕船開關！", 3)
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

--// 傳送門與防卡牆飛行引擎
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
    if best and (bestDist + 350 < curDist) then return best end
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
    if targetPos.Y < -500 or targetPos.Magnitude > 140000 then return end

    local dist = (hrp.Position - targetPos).Magnitude
    SetAntiGravity(true)

    if dist <= 16 then
        if State.ActiveTween then pcall(function() State.ActiveTween:Cancel() end) State.ActiveTween = nil end
        hrp.CFrame = targetCFrame
        hrp.AssemblyLinearVelocity = Vector3.zero
        State.LastStuckPos = nil
        return
    end

    if not State.Teleporting and dist > 1500 then
        local portal = FindNearestPortal(targetPos)
        if portal then
            State.Teleporting = true
            if State.ActiveTween then pcall(function() State.ActiveTween:Cancel() end) State.ActiveTween = nil end
            local beforePos = hrp.Position
            SafeInvoke("requestEntrance", portal)
            task.delay(0.85, function()
                State.Teleporting = false
                local curHrp = GetHRP()
                if curHrp and (curHrp.Position - beforePos).Magnitude < 50 then
                    curHrp.CFrame = CFrame.new(curHrp.Position.X, math.max(curHrp.Position.Y + 180, 260), curHrp.Position.Z)
                end
            end)
            return
        end
    end

    local now = tick()
    if State.LastStuckPos and (now - State.LastStuckTick) >= 0.9 then
        if (hrp.Position - State.LastStuckPos).Magnitude < 4.0 and dist > 25 then
            if State.ActiveTween then pcall(function() State.ActiveTween:Cancel() end) State.ActiveTween = nil end
            hrp.CFrame = CFrame.new(hrp.Position.X, hrp.Position.Y + 85, hrp.Position.Z)
            State.LastStuckPos = hrp.Position
            State.LastStuckTick = now
            return
        end
        State.LastStuckPos = hrp.Position
        State.LastStuckTick = now
    elseif not State.LastStuckPos then
        State.LastStuckPos = hrp.Position
        State.LastStuckTick = now
    end

    if State.ActiveTween and State.LastTweenTarget and (State.LastTweenTarget - targetPos).Magnitude < 6 and (now - State.LastTweenTick) < 0.25 then
        return
    end
    if State.ActiveTween then pcall(function() State.ActiveTween:Cancel() end) end

    local speed = math.clamp(tonumber(customSpeed) or tonumber(Config.TweenSpeed) or 310, 60, 450)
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

--// 遠端抽果系統 (優化：先 Check 再只發一次 Buy)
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
        local _, checkRes = SyncInvoke("Cousin", "Check")
        local _, directReply = SyncInvoke("Cousin", "Buy")
        directReply = directReply or checkRes

        local gotFruitInBag = false
        for _, box in ipairs({ LocalPlayer.Backpack, LocalPlayer.Character }) do
            if box then
                for _, it in ipairs(box:GetChildren()) do
                    if it:IsA("Tool") and it.Name:find("Fruit") then
                        gotFruitInBag = true
                        break
                    end
                end
            end
        end

        if not gotFruitInBag and (directReply == nil or directReply == false) then
            local hrp = GetHRP()
            local savedOriginCF = hrp and hrp.CFrame or nil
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

            if not silent then Notify(SCRIPT_TITLE, "遠端距離受限，正在前往扭蛋 NPC 抽果...", 2.5) end
            local startWait = tick()
            while GetDistance(gachaPos) > 18 and (tick() - startWait) < 9 and State.Running do
                TweenTo(gachaPos * CFrame.new(0, 3, 2))
                task.wait(0.15)
            end

            StopTween()
            SetAntiGravity(true)
            InteractNearby(45)
            ClickDialogueOptionIfVisible()
            local _, n1 = SyncInvoke("Cousin", "Buy")
            directReply = n1 or directReply
            if savedOriginCF and GetHRP() then
                task.wait(0.25)
                TweenTo(savedOriginCF)
            end
        end

        if Config.AutoStoreFruit then
            task.wait(0.35)
            StoreAllBackpackFruits()
        end

        if not silent then
            if type(directReply) == "string" and directReply ~= "" then
                Notify(SCRIPT_TITLE, "抽果實回應：" .. directReply, 4)
            else
                Notify(SCRIPT_TITLE, "抽果請求已執行完成（若無果實代表仍在冷卻或貝里不足）", 4)
            end
        end
    end)

    isRollingFruit = false
    if not ok and not silent then Notify(SCRIPT_TITLE, "抽果執行異常：" .. tostring(err), 3) end
end

--// 節流版實體果實偵測器
local lastFruitScanTick, cachedFruitObj, cachedFruitHandle = 0, nil, nil
local function FindSpawnedFruitOnMap()
    if cachedFruitObj and cachedFruitObj.Parent and cachedFruitHandle and cachedFruitHandle.Parent then
        return cachedFruitObj, cachedFruitHandle
    end
    if tick() - lastFruitScanTick < 1.5 then
        return nil, nil
    end
    lastFruitScanTick = tick()
    for _, obj in ipairs(Workspace:GetChildren()) do
        if (obj:IsA("Tool") or obj:IsA("Model")) and (obj.Name:find("Fruit") or obj:GetAttribute("OriginalName")) then
            if not Players:GetPlayerFromCharacter(obj.Parent) and obj.Parent ~= LocalPlayer.Backpack then
                local handle = obj:FindFirstChild("Handle") or obj:FindFirstChildWhichIsA("BasePart")
                if handle and handle:IsA("BasePart") and handle.Transparency < 1 and handle.Position.Y > -400 then
                    cachedFruitObj, cachedFruitHandle = obj, handle
                    return obj, handle
                end
            end
        end
    end
    cachedFruitObj, cachedFruitHandle = nil, nil
    return nil, nil
end

--// 戰鬥 Hook、殘血高空回血與攻擊系統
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
            if not table.find({ "Shark", "Piranha", "Terrorshark", "Sea Beast", "Lava Golem", "Leviathan" }, enemy.Name) then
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
    if not Players:GetPlayerFromCharacter(targetEnemy) then BringMobs(targetEnemy, eHrp.CFrame) end

    local distOffset = tonumber(Config.FarmDistance) or 6
    local yOffset = customYOffset or 1.5
    local standPos = (eHrp.CFrame * CFrame.new(0, yOffset, distOffset)).Position
    TweenTo(CFrame.new(standPos, Vector3.new(eHrp.Position.X, standPos.Y, eHrp.Position.Z)))

    if (hrp.Position - eHrp.Position).Magnitude > 35 then return end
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
    if desiredPos.Y > maxSafeY then desiredPos = Vector3.new(desiredPos.X, maxSafeY, desiredPos.Z) end
    TweenTo(CFrame.new(desiredPos, targetPart.Position))
    if (hrp.Position - targetPart.Position).Magnitude > 35 then return end
    hrp.CFrame = CFrame.new(hrp.Position, targetPart.Position)
    if not tool then return end
    local now = tick()
    if now - lastAttackTick >= 0.12 then
        lastAttackTick = now
        pcall(function() tool:Activate() end)
        pcall(function()
            RegisterAttack:FireServer(0)
            RegisterHit:FireServer(targetPart, {}, ResolveHitSessionID())
        end)
    end
end

--// 船隻保護、五人利維坦集結與海上事件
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

local function FindAnySeaEventTarget()
    local myBoat = FindMyOwnedBoat()
    local boatPos = myBoat and (GetModelPart(myBoat) and GetModelPart(myBoat).Position) or nil
    local bestEnemy, bestY, bestDist = nil, 15, math.huge
    for _, enemy in ipairs(EnemiesFolder:GetChildren()) do
        if IsAlive(enemy) then
            local n = enemy.Name
            if n == "Shark" or n == "Piranha" or n == "Terrorshark" or n == "Fish Crew Member" or n == "Fish Crew Captain" or n == "Pirate Brigade" or n == "Pirate Grand Brigade" or n:find("Leviathan") then
                local ePart = GetModelPart(enemy)
                if ePart then
                    local d = boatPos and (ePart.Position - boatPos).Magnitude or GetDistance(ePart.Position)
                    if d < bestDist then
                        bestDist = d
                        bestEnemy = enemy
                        bestY = (n == "Terrorshark" or n:find("Leviathan")) and 24 or 15
                    end
                end
            end
        end
    end
    if bestEnemy then return bestEnemy, bestY end
    local seaBeasts = Workspace:FindFirstChild("SeaBeasts")
    if seaBeasts then
        for _, sb in ipairs(seaBeasts:GetChildren()) do
            if GetModelPart(sb) then return sb, 28 end
        end
    end
    return nil, nil
end

local function GetNearestBoatDealerCFrame()
    RunBackgroundAutoCalibration()
    local hrp = GetHRP()
    local bestPos, minD = nil, math.huge
    for name, pos in pairs(State.LearnedNPCs) do
        if name:find("Boat Dealer") or name:find("Luxury Boat") then
            local d = hrp and (pos - hrp.Position).Magnitude or 0
            if d < minD then minD = d bestPos = CFrame.new(pos) end
        end
    end
    if bestPos then return bestPos end
    if Sea3 then return CFrame.new(-16202.0, 12.0, 439.5) end
    if Sea2 then return CFrame.new(-4914.0, 12.0, -2518.0) end
    return CFrame.new(-1141.0, 12.0, 3831.0)
end

local function CountNearbyPlayers(radius)
    local hrp = GetHRP()
    if not hrp then return 1 end
    local count = 0
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
            if (plr.Character.HumanoidRootPart.Position - hrp.Position).Magnitude <= radius then
                count += 1
            end
        end
    end
    return count
end

local lastBoatActionTick, lastStuckBoatTick, lastStuckBoatPos = 0, 0, nil
local function SailDeepSeaForEvents(statusOverride, targetGoalVec)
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
        if (hrp.Position - seat.Position).Magnitude > 8 then
            TweenTo(seat.CFrame * CFrame.new(0, 3, 0))
        else
            StopTween()
            SetAntiGravity(false)
            hrp.AssemblyLinearVelocity = Vector3.zero
            hrp.CFrame = seat.CFrame * CFrame.new(0, 1.2, 0)
            pcall(function() seat:Sit(hum) end)
        end
        return
    end
    StopTween()
    SetAntiGravity(false)
    SetStatus(statusOverride or "已坐穩駕駛座，海域巡航中（護船模式）")
    if not boatSteerConnection then
        lastStuckBoatTick = tick()
        lastStuckBoatPos = seat.Position
        boatSteerConnection = RunService.Heartbeat:Connect(function(dt)
            if (not Config.AutoSailSea and not Config.AutoVolcanoEvent and not Config.AutoLeviathan5P) or not State.Running then
                StopBoatNavigation()
                return
            end
            local b = FindMyOwnedBoat()
            local s = b and b:FindFirstChildWhichIsA("VehicleSeat", true)
            local c = LocalPlayer.Character
            local h = c and c:FindFirstChildOfClass("Humanoid")
            local pHrp = c and c:FindFirstChild("HumanoidRootPart")
            if not b or not s or not h or not pHrp or h.SeatPart ~= s or (pHrp.Position - s.Position).Magnitude > 6.5 then
                StopBoatNavigation()
                return
            end
            for _, part in ipairs(b:GetDescendants()) do
                if part:IsA("BasePart") then part.Anchored = false part.CanCollide = false end
            end
            local now = tick()
            local extraLiftY = 0
            if now - lastStuckBoatTick >= 1.2 then
                if lastStuckBoatPos and (s.Position - lastStuckBoatPos).Magnitude < 5.0 then extraLiftY = 45 end
                lastStuckBoatTick = now
                lastStuckBoatPos = s.Position
            end
            local deepGoal = targetGoalVec or (Sea3 and Vector3.new(-38000, 28, 26000) or (Sea2 and Vector3.new(-19500, 28, 19500) or Vector3.new(26000, 28, 26000)))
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
    if Config.ProtectBoatMode or Config.AutoFarmSea then
        local seaTarget, yOff = FindAnySeaEventTarget()
        if seaTarget then
            StopBoatNavigation()
            SetStatus("保護船隻：優先擊殺 " .. seaTarget.Name)
            PerformCombatAttack(seaTarget, nil, yOff)
            return
        end
    end
    if not Config.AutoSailSea then StopBoatNavigation() return end
    SailDeepSeaForEvents()
end

local function FindFrozenDimensionModel()
    local lf = WorldOrigin:FindFirstChild("Locations")
    if lf and lf:FindFirstChild("Frozen Dimension") then return lf:FindFirstChild("Frozen Dimension") end
    for _, obj in ipairs(Workspace:GetChildren()) do
        if obj.Name == "Frozen Dimension" then return obj end
    end
    return nil
end

local function RunAutoLeviathan5P()
    if not Sea3 then
        SetToggleState("AutoLeviathan5P", false)
        Notify(SCRIPT_TITLE, "利維坦僅在第三海生成！", 3)
        return
    end
    if Config.ProtectBoatMode then
        local threat, yOff = FindAnySeaEventTarget()
        if threat and not threat.Name:find("Leviathan") then
            StopBoatNavigation()
            SetStatus("利維坦護船：擊殺 " .. threat.Name)
            PerformCombatAttack(threat, nil, yOff)
            return
        end
    end
    for _, enemy in ipairs(EnemiesFolder:GetChildren()) do
        if IsAlive(enemy) and enemy.Name:find("Leviathan") then
            StopBoatNavigation()
            SetStatus("討伐利維坦：" .. enemy.Name)
            PerformCombatAttack(enemy, nil, 24)
            return
        end
    end
    local frozenDim = FindFrozenDimensionModel()
    if frozenDim then
        StopBoatNavigation()
        local fPart = GetModelPart(frozenDim)
        if fPart then
            SetStatus("發現冰封海域！前往召喚利維坦")
            if GetDistance(fPart.CFrame) > 35 then TweenTo(fPart.CFrame * CFrame.new(0, 25, 0))
            else StopTween() InteractNearby(60) ClickDialogueOptionIfVisible() end
            return
        end
    end
    local nearbyCount = CountNearbyPlayers(350)
    if nearbyCount < 5 then
        StopBoatNavigation()
        SetStatus(string.format("利維坦集結中：目前周圍 %d / 5 人", nearbyCount))
        return
    end
    SailDeepSeaForEvents(string.format("已滿 %d 人！巡航深海尋找利維坦...", nearbyCount), Vector3.new(-55000, 28, 35000))
end

local function FindPrehistoricIslandModel()
    local lf = WorldOrigin:FindFirstChild("Locations")
    if lf and lf:FindFirstChild("Prehistoric Island") then return lf:FindFirstChild("Prehistoric Island") end
    local mapFolder = Workspace:FindFirstChild("Map")
    if mapFolder and mapFolder:FindFirstChild("Prehistoric Island") then return mapFolder:FindFirstChild("Prehistoric Island") end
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
        SailDeepSeaForEvents("火山事件：駕船巡航尋找史前火山島中...")
        return
    end
    StopBoatNavigation()
    local islandPart = GetModelPart(island)
    local islandPos = islandPart and islandPart.Position or Vector3.new(0, 50, 0)
    local islandBaseY = islandPos.Y
    for _, enemy in ipairs(EnemiesFolder:GetChildren()) do
        if IsAlive(enemy) then
            local n = enemy.Name:lower()
            if n:find("lava golem") or n:find("magma golem") or n:find("golem") then
                local ePart = GetModelPart(enemy)
                if ePart and (ePart.Position - islandPos).Magnitude <= 900 then
                    SetStatus("火山事件：擊殺熔岩魔像")
                    PerformCombatAttack(enemy, nil, 4)
                    return
                end
            end
        end
    end
    local bestCrackPart, minCrackDist = nil, math.huge
    local hrp = GetHRP()
    for _, obj in ipairs(island:GetDescendants()) do
        if obj:IsA("BasePart") then
            local n = obj.Name:lower()
            local isCrack = n:find("crack") or n:find("lava") or n:find("vent") or n:find("weak") or n:find("spot")
            if isCrack and obj.Transparency < 1 and obj.Size.Magnitude < 65 and obj.Position.Y <= islandBaseY + 125 then
                local d = hrp and (obj.Position - hrp.Position).Magnitude or 0
                if d < minCrackDist then minCrackDist = d bestCrackPart = obj end
            end
        end
    end
    if bestCrackPart then
        SetStatus("火山事件：破壞火山裂縫")
        AttackDestructiblePart(bestCrackPart, islandBaseY)
        return
    end
    if tick() - lastVolcanoInteractTick >= 1.5 then
        lastVolcanoInteractTick = tick()
        InteractNearby(45)
        ClickDialogueOptionIfVisible()
    end
end

--// ESP 透視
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
        st.Thickness = 1.3
        st.Parent = bg

        local lbl = Instance.new("TextLabel")
        lbl.Size = UDim2.new(1, -12, 1, 0)
        lbl.Position = UDim2.new(0, 6, 0, 0)
        lbl.BackgroundTransparency = 1
        lbl.Font = Enum.Font.GothamBold
        lbl.TextSize = 11.5
        lbl.TextColor3 = accentColor
        lbl.Parent = bg

        rec = { Gui = bb, Label = lbl, Stroke = st, Adornee = adorneePart }
        ActiveESPMap[targetKey] = rec
    end
    rec.Gui.Adornee = adorneePart
    rec.Stroke.Color = accentColor
    rec.Label.TextColor3 = accentColor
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

--// 任務與島嶼資料表
local function GetActiveQuestText()
    local mainGui = PlayerGui:FindFirstChild("Main")
    if not mainGui then return nil end
    local questFrame = mainGui:FindFirstChild("Quest")
    if questFrame and questFrame.Visible then
        local titleLbl = questFrame:FindFirstChild("Container") and questFrame.Container:FindFirstChild("QuestTitle")
        if titleLbl and titleLbl:IsA("TextLabel") and titleLbl.Text ~= "" then return titleLbl.Text end
        for _, desc in ipairs(questFrame:GetDescendants()) do
            if desc:IsA("TextLabel") and desc.Visible and desc.Text ~= "" and (desc.Text:find("/") or desc.Text:find("Defeat") or desc.Text:find("Collect")) then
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
    { min = 1500, max = 1524, quest = "PiratePortQuest", idx = 1, mob = "Pirate Millionaire", npc = CFrame.new(-290.07, 42.90, 5581.58), spawn = CFrame.new(-245, 47, 5584) },
    { min = 1525, max = 1574, quest = "PiratePortQuest", idx = 2, mob = "Pistol Billionaire", npc = CFrame.new(-290.07, 42.90, 5581.58), spawn = CFrame.new(-187, 86, 6013) },
    { min = 1575, max = 1599, quest = "DragonCrewQuest", idx = 1, mob = "Dragon Crew Warrior", mobs = { "Dragon Crew Warrior", "Hydra Enforcer" }, npc = CFrame.new(6735.11, 126.99, -711.09), spawn = CFrame.new(6709, 52, -1139) },
    { min = 1600, max = 1624, quest = "DragonCrewQuest", idx = 2, mob = "Dragon Crew Archer", mobs = { "Dragon Crew Archer", "Venomous Assailant" }, npc = CFrame.new(6735.11, 126.99, -711.09), spawn = CFrame.new(6668, 481, 329) },
    { min = 1625, max = 1649, quest = "VenomCrewQuest", idx = 1, mob = "Female Islander", mobs = { "Female Islander", "Hydra Enforcer", "Dragon Crew Warrior" }, npc = CFrame.new(5446.87, 601.62, 749.45), spawn = CFrame.new(4685, 735, 815) },
    { min = 1650, max = 1699, quest = "VenomCrewQuest", idx = 2, mob = "Giant Islander", mobs = { "Giant Islander", "Venomous Assailant", "Dragon Crew Archer" }, npc = CFrame.new(5446.87, 601.62, 749.45), spawn = CFrame.new(4729, 590, -36) },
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

local FightingStyleRecipes = {
    ["血腥藝術 (Sanguine Art)"] = { desc = "第三海地下室 Shafi", mobs = { "Demonic Soul", "Vampire" }, pos = Sea3 and CFrame.new(-9505, 172, 6158) or CFrame.new(-6030, 6, -1281), buyArgs = { "BuySanguineArt" } },
    ["神人拳 (Godhuman)"] = { desc = "第三海巨樹內部", mobs = { "Dragon Crew Archer", "Fishman Captain", "Water Fighter", "Lava Pirate" }, pos = Sea3 and CFrame.new(6689, 378, 331) or CFrame.new(-3350, 282, -10527), buyArgs = { "BuyGodhuman" } },
    ["龍爪拳 (Dragon Talon)"] = { desc = "第三海鬧鬼城堡 Uzoth", mobs = { "Reborn Skeleton", "Living Zombie", "Demonic Soul" }, pos = CFrame.new(-9506, 172, 6032), buyArgs = { "BuyDragonTalon" } },
    ["電爪 (Electric Claw)"] = { desc = "第三海浮龜島前英雄", mobs = { "Forest Pirate", "Mythological Pirate" }, pos = CFrame.new(-13274, 332, -7769), buyArgs = { "BuyElectricClaw" } },
    ["鯊人空手道 (Sharkman Karate)"] = { desc = "第二海遺忘之島 Daigrock", mobs = { "Water Fighter", "Sea Soldier" }, pos = CFrame.new(-3352, 285, -10534), buyArgs = { "BuySharkmanKarate" } },
    ["死亡之步 (Death Step)"] = { desc = "第二海冰之城堡 Phoeyu", mobs = { "Arctic Warrior", "Snow Lurker" }, pos = CFrame.new(5966, 62, -6179), buyArgs = { "BuyDeathStep" } },
    ["超人拳 (Superhuman)"] = { desc = "第二海雪山秘道", mobs = { "Snow Trooper", "Winter Warrior" }, pos = CFrame.new(1142, 475, -5199), buyArgs = { "BuySuperhuman" } }
}

--// 建立分頁
local Tabs = {
    Main = Window:CreateTab({ name = "自動農等 / 首領" }),
    Christmas = Window:CreateTab({ name = "聖誕節活動 2026" }),
    EliteBounty = Window:CreateTab({ name = "菁英怪 / 自動獵賞" }),
    RaidPrep = Window:CreateTab({ name = "副本 / 道場 / 拳法V2" }),
    Sea = Window:CreateTab({ name = "利維坦5人 / 駕船護航" }),
    Race = Window:CreateTab({ name = "全種族進化 V1~V4" }),
    Teleport = Window:CreateTab({ name = "全中文島嶼傳送" }),
    Shop = Window:CreateTab({ name = "完整拳法 / 技能商店" }),
    StatsFruit = Window:CreateTab({ name = "遠端抽果 / 透視調色" })
}

--// 分頁：聖誕節活動 2026
Tabs.Christmas:CreateButton({
    name = "前往北極 (North Pole)",
    callback = function()
        local lf = WorldOrigin:FindFirstChild("Locations")
        local np = lf and (lf:FindFirstChild("North Pole") or lf:FindFirstChild("Christmas Island"))
        if np then
            TweenTo(np.CFrame * CFrame.new(0, 80, 0))
            Notify(SCRIPT_TITLE, "正在飛往北極活動區...", 3)
        else
            Notify(SCRIPT_TITLE, "未偵測到北極地點座標，請先點羅盤禮物圖示傳送", 3)
        end
    end
})
State.ToggleControls["XmasAutoPresent"] = Tabs.Christmas:CreateToggle({
    name = "自動領取北極每小時免費禮物",
    default = false,
    callback = function(v)
        Config.XmasAutoPresent = v
        if not v then StopTween() end
    end
})
State.ToggleControls["XmasAutoGiftBox"] = Tabs.Christmas:CreateToggle({
    name = "自動打島嶼禮盒並擊殺節日敵人",
    default = false,
    callback = function(v)
        Config.XmasAutoGiftBox = v
        if not v then StopTween() end
    end
})
State.ToggleControls["XmasAutoDelivery"] = Tabs.Christmas:CreateToggle({
    name = "自動送禮任務 (自動偵測煙囪/Santa)",
    default = false,
    callback = function(v)
        Config.XmasAutoDelivery = v
        if not v then StopTween() end
    end
})
State.ToggleControls["XmasAutoKrampus"] = Tabs.Christmas:CreateToggle({
    name = "自動討伐 Krampus Boss",
    default = false,
    callback = function(v)
        Config.XmasAutoKrampus = v
        if not v then StopTween() end
    end
})

--// 分頁 1：自動農等 / 首領
Tabs.Main:CreateButton({
    name = "緊急停止全部自動化 (一鍵關閉農怪、副本與駕船)",
    callback = StopAllAutomation
})
Tabs.Main:CreateDivider()

Tabs.Main:CreateDropdown({
    name = "選擇使用武器類型",
    options = { "格鬥拳法 (Melee)", "劍術 (Sword)", "惡魔果實 (Blox Fruit)", "槍械 (Gun)" },
    default = "格鬥拳法 (Melee)",
    callback = function(v) Config.WeaponTool = WeaponMap[v] or "Melee" end
})
State.ToggleControls["AutoFarmLevel"] = Tabs.Main:CreateToggle({
    name = "自動農等級 (精準核對任務欄 + 聚怪連擊)",
    default = false,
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
    callback = function(v) Config.AutoFarmNearest = v if not v then StopTween() end end
})
State.ToggleControls["AutoFarmMastery"] = Tabs.Main:CreateToggle({
    name = "自動刷果實專精 (殘血切果實尾刀)",
    default = false,
    callback = function(v) Config.AutoFarmMastery = v if not v then StopTween() end end
})
Tabs.Main:CreateSlider({
    name = "專精切換血量百分比 (%)",
    min = 5, max = 80, default = 25,
    callback = function(v) Config.MasteryHealthPct = v end
})
State.ToggleControls["AutoCollectChest"] = Tabs.Main:CreateToggle({
    name = "自動收集寶箱",
    default = false,
    callback = function(v) Config.AutoCollectChest = v if not v then StopTween() end end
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
    callback = function(v) Config.ChooseBoss = v end
})
State.ToggleControls["AutoAttackBoss"] = Tabs.Main:CreateToggle({
    name = "自動討伐指定首領",
    default = false,
    callback = function(v) Config.AutoAttackBoss = v if not v then StopTween() end end
})
State.ToggleControls["AutoAttackAllBoss"] = Tabs.Main:CreateToggle({
    name = "自動討伐所有已生成首領",
    default = false,
    callback = function(v) Config.AutoAttackAllBoss = v if not v then StopTween() end end
})

local MaterialTable = {
    ["皮革與廢金屬 (Leather + Scrap)"] = Sea1 and { mobs = { "Pirate", "Brute" }, pos = CFrame.new(-1257, 54, 4091) } or { mobs = { "Pirate Millionaire" }, pos = CFrame.new(-364, 116, 5692) },
    ["天使之翼 (Angel Wings)"] = { mobs = { "Royal Soldier", "Royal Squad" }, pos = CFrame.new(-7742, 5634, -1564) },
    ["岩漿礦石 (Magma Ore)"] = Sea1 and { mobs = { "Military Soldier" }, pos = CFrame.new(-5408, 11, 8456) } or { mobs = { "Lava Pirate" }, pos = CFrame.new(-5241, 50, -4713) },
    ["魚尾 (Fish Tail)"] = Sea1 and { mobs = { "Fishman Warrior" }, pos = CFrame.new(60931, 19, 1574) } or { mobs = { "Fishman Captain", "Fishman Raider" }, pos = CFrame.new(-10679, 398, -8975) },
    ["神秘水滴 (Mystic Droplet)"] = { mobs = { "Water Fighter" }, pos = CFrame.new(-3350, 282, -10527) },
    ["放射性物質 (Radioactive)"] = { mobs = { "Factory Staff" }, pos = CFrame.new(-73, 149, -112) },
    ["吸血鬼尖牙 (Vampire Fang)"] = { mobs = { "Vampire" }, pos = CFrame.new(-6030, 6, -1281) },
    ["惡魔微粒 (Demonic Wisp)"] = { mobs = { "Demonic Soul" }, pos = CFrame.new(-9505, 172, 6158) },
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
    callback = function(v) Config.ChooseMaterial = v end
})
State.ToggleControls["AutoFarmMaterial"] = Tabs.Main:CreateToggle({
    name = "自動農取選定材料",
    default = false,
    callback = function(v) Config.AutoFarmMaterial = v if not v then StopTween() end end
})

--// 分頁 2：菁英怪 / 自動獵賞
State.ToggleControls["AutoEliteHunter"] = Tabs.EliteBounty:CreateToggle({
    name = "自動接取並討伐精英怪 (Diablo / Deandre / Urban)",
    default = false,
    callback = function(v) Config.AutoEliteHunter = v if not v then StopTween() end end
})
State.ToggleControls["AutoEliteLoop"] = Tabs.EliteBounty:CreateToggle({
    name = "無限循環刷精英怪",
    default = false,
    callback = function(v) Config.AutoEliteLoop = v if not v then StopTween() end end
})
Tabs.EliteBounty:CreateButton({
    name = "立即查看精英獵人進度 (Elite Hunter)",
    callback = function()
        task.spawn(function()
            local _, r = SyncInvoke("EliteHunter", "Check")
            Notify(SCRIPT_TITLE, "精英獵人進度：" .. tostring(r or "已查詢"), 4)
        end)
    end
})
Tabs.EliteBounty:CreateDivider()
State.ToggleControls["AutoBountyHunter"] = Tabs.EliteBounty:CreateToggle({
    name = "全自動獵賞 (自動鎖定非安全區玩家)",
    default = false,
    callback = function(v)
        Config.AutoBountyHunter = v
        State.SkippedBountyTargets = {}
        if not v then StopTween() end
    end
})
State.ToggleControls["BountySkipHighHP"] = Tabs.EliteBounty:CreateToggle({
    name = "獵賞時自動跳過保護罩或安全區玩家",
    default = true,
    callback = function(v) Config.BountySkipHighHP = v end
})
Tabs.EliteBounty:CreateButton({
    name = "清除已跳過的獵賞名單",
    callback = function()
        State.SkippedBountyTargets = {}
        Notify(SCRIPT_TITLE, "已重置獵賞過濾清單！", 2.5)
    end
})

--// 分頁 3：副本 / 道場 / 拳法 V2
Tabs.RaidPrep:CreateDropdown({
    name = "選擇拳法 V2 / 血腥藝術目標",
    options = {
        "血腥藝術 (Sanguine Art)", "神人拳 (Godhuman)", "龍爪拳 (Dragon Talon)",
        "電爪 (Electric Claw)", "鯊人空手道 (Sharkman Karate)", "死亡之步 (Death Step)", "超人拳 (Superhuman)"
    },
    default = "血腥藝術 (Sanguine Art)",
    callback = function(v) Config.SelectedFightingStyle = v end
})
State.ToggleControls["AutoFarmFightingStyleMat"] = Tabs.RaidPrep:CreateToggle({
    name = "全自動農取選定拳法 V2 / 血拳所需怪物材料",
    default = false,
    callback = function(v) Config.AutoFarmFightingStyleMat = v if not v then StopTween() end end
})
Tabs.RaidPrep:CreateButton({
    name = "立即嘗試購買/學習選定拳法 V2",
    callback = function()
        local rec = FightingStyleRecipes[Config.SelectedFightingStyle]
        if rec then
            SafeInvoke(table.unpack(rec.buyArgs))
            Notify(SCRIPT_TITLE, "已發送學習請求：" .. Config.SelectedFightingStyle, 4)
        end
    end
})
Tabs.RaidPrep:CreateDivider()
State.ToggleControls["AutoDragonDojo"] = Tabs.RaidPrep:CreateToggle({
    name = "全自動龍族道場任務",
    default = false,
    callback = function(v) Config.AutoDragonDojo = v if not v then StopTween() end end
})
State.ToggleControls["AutoRainbowHaki"] = Tabs.RaidPrep:CreateToggle({
    name = "全自動彩色武裝色任務 (第三海)",
    default = false,
    callback = function(v) Config.AutoRainbowHaki = v if not v then StopTween() end end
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
    callback = function(v) Config.SelectChip = ChipMap[v] or "Flame" end
})
State.ToggleControls["AutoRaid"] = Tabs.RaidPrep:CreateToggle({
    name = "全自動覺醒副本",
    default = false,
    callback = function(v) Config.AutoRaid = v if not v then StopTween() end end
})
State.ToggleControls["AutoFarmBones"] = Tabs.RaidPrep:CreateToggle({
    name = "自動農骨頭 (第三海鬧鬼城堡)",
    default = false,
    callback = function(v) Config.AutoFarmBones = v if not v then StopTween() end end
})
State.ToggleControls["AutoCakePrince"] = Tabs.RaidPrep:CreateToggle({
    name = "自動蛋糕王子 / 麵團王",
    default = false,
    callback = function(v) Config.AutoCakePrince = v if not v then StopTween() end end
})
State.ToggleControls["AutoPiratesSea"] = Tabs.RaidPrep:CreateToggle({
    name = "自動海賊襲擊 (海上城堡防守)",
    default = false,
    callback = function(v) Config.AutoPiratesSea = v if not v then StopTween() end end
})
State.ToggleControls["AutoFactory"] = Tabs.RaidPrep:CreateToggle({
    name = "自動打 SMILE 工廠核心 (第二海)",
    default = false,
    callback = function(v) Config.AutoFactory = v if not v then StopTween() end end
})

--// 分頁 4：利維坦 5 人 / 駕船護航 / 釣魚
Tabs.Sea:CreateDropdown({
    name = "選擇自動購買船隻",
    options = {
        "野獸獵人號 (Beast Hunter - 利維坦專用)", "守護者號 (Guardian)", "海賊大帆船 (PirateGrandBrigade)",
        "哨兵號 (Sentinel)", "海賊雙桅船 (PirateBrigade)", "執法者號 (Enforcer)", "奇蹟號 (Miracle)"
    },
    default = "野獸獵人號 (Beast Hunter - 利維坦專用)",
    callback = function(v) Config.SelectBoat = BoatMap[v] or "Beast Hunter" end
})
Tabs.Sea:CreateSlider({
    name = "船隻巡航加速倍率",
    min = 80, max = 380, default = 240,
    callback = function(v) Config.BoatSpeed = v end
})
State.ToggleControls["ProtectBoatMode"] = Tabs.Sea:CreateToggle({
    name = "船隻保護模式",
    default = true,
    callback = function(v) Config.ProtectBoatMode = v end
})
State.ToggleControls["AutoLeviathan5P"] = Tabs.Sea:CreateToggle({
    name = "滿五人自動出海尋覓並討伐利維坦",
    default = false,
    callback = function(v) Config.AutoLeviathan5P = v if not v then StopBoatNavigation() StopTween() end end
})
State.ToggleControls["AutoSailSea"] = Tabs.Sea:CreateToggle({
    name = "全自動買船並駕船巡航",
    default = false,
    callback = function(v) Config.AutoSailSea = v if not v then StopBoatNavigation() StopTween() end end
})
State.ToggleControls["AutoFarmSea"] = Tabs.Sea:CreateToggle({
    name = "自動擊殺海上事件",
    default = false,
    callback = function(v) Config.AutoFarmSea = v if not v then StopTween() end end
})
State.ToggleControls["AutoVolcanoEvent"] = Tabs.Sea:CreateToggle({
    name = "全自動史前火山島事件",
    default = false,
    callback = function(v) Config.AutoVolcanoEvent = v if not v then StopBoatNavigation() StopTween() end end
})
State.ToggleControls["AutoMirageIsland"] = Tabs.Sea:CreateToggle({
    name = "自動飛往海市蜃樓島 / 史前火山島",
    default = false,
    callback = function(v) Config.AutoMirageIsland = v if not v then StopTween() end end
})
State.ToggleControls["AutoCollectAzureEmber"] = Tabs.Sea:CreateToggle({
    name = "自動收集狐狸島藍焰",
    default = false,
    callback = function(v) Config.AutoCollectAzureEmber = v if not v then StopTween() end end
})
Tabs.Sea:CreateDivider()
Tabs.Sea:CreateDropdown({
    name = "選擇自動購買魚餌類型",
    options = {
        "基礎魚餌 (Basic Bait)", "海帶魚餌 (Kelp Bait)", "優質魚餌 (Good Bait)",
        "寒冰魚餌 (Frozen Bait)", "深海魚餌 (Abyssal Bait)"
    },
    default = "基礎魚餌 (Basic Bait)",
    callback = function(v) Config.SelectBait = BaitMap[v] or "Basic Bait" end
})
State.ToggleControls["AutoFishing"] = Tabs.Sea:CreateToggle({
    name = "全自動釣魚",
    default = false,
    callback = function(v) Config.AutoFishing = v end
})

--// 分頁 5：全種族進化 V1 ~ V4
State.ToggleControls["AutoRaceV1"] = Tabs.Race:CreateToggle({ name = "全自動種族 V1 基礎任務引導", default = false, callback = function(v) Config.AutoRaceV1 = v if not v then StopTween() end end })
State.ToggleControls["AutoRaceV2"] = Tabs.Race:CreateToggle({ name = "全自動種族 V2 進化 (第二海三色花)", default = false, callback = function(v) Config.AutoRaceV2 = v if not v then StopTween() end end })
State.ToggleControls["AutoRaceV3"] = Tabs.Race:CreateToggle({ name = "全自動種族 V3 進化 (Arowe 任務)", default = false, callback = function(v) Config.AutoRaceV3 = v if not v then StopTween() end end })
State.ToggleControls["AutoRaceV4Trial"] = Tabs.Race:CreateToggle({ name = "全自動種族 V4 神殿試煉", default = false, callback = function(v) Config.AutoRaceV4Trial = v if not v then StopTween() end end })
State.ToggleControls["AutoRaceV4Awaken"] = Tabs.Race:CreateToggle({ name = "能量滿自動開啟 V4 覺醒 (Y)", default = false, callback = function(v) Config.AutoRaceV4Awaken = v end })
State.ToggleControls["AutoRaceSkillT"] = Tabs.Race:CreateToggle({ name = "自動開啟種族 V3 技能 (T)", default = false, callback = function(v) Config.AutoRaceSkillT = v end })
Tabs.Race:CreateButton({
    name = "傳送至第三海時間神殿 (Temple of Time)",
    callback = function() if Sea3 then SafeInvoke("requestEntrance", Vector3.new(28282.57, 14896.85, 105.10)) end end
})

--// 分頁 6：全中文島嶼傳送
Tabs.Teleport:CreateButton({ name = "傳送至第一海", callback = function() SafeInvoke("TravelMain") end })
Tabs.Teleport:CreateButton({ name = "傳送至第二海", callback = function() SafeInvoke("TravelDressrosa") end })
Tabs.Teleport:CreateButton({ name = "傳送至第三海", callback = function() SafeInvoke("TravelZou") end })
Tabs.Teleport:CreateDivider()

local DisplayToRaw, islandOpts = {}, {}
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
    callback = function(v) Config.SelectedIsland = DisplayToRaw[v] or v end
})
Tabs.Teleport:CreateButton({
    name = "前往選定島嶼 (防卡牆自動高空飛抵)",
    callback = function()
        if Config.SelectedIsland == "Dragon Dojo" then
            TweenTo(CFrame.new(5863.45, 1208.35, 872.60))
            return
        end
        local lf = WorldOrigin:FindFirstChild("Locations")
        local target = lf and lf:FindFirstChild(Config.SelectedIsland)
        if target then
            local hrp = GetHRP()
            if hrp and hrp.Position.Y < 220 then hrp.CFrame = CFrame.new(hrp.Position.X, 240, hrp.Position.Z) end
            TweenTo(target.CFrame * CFrame.new(0, 140, 0))
            Notify(SCRIPT_TITLE, "正在飛往：" .. (IslandNames[Config.SelectedIsland] or Config.SelectedIsland), 3)
        else
            Notify(SCRIPT_TITLE, "找不到該島嶼座標，請確認是否在同一海域！", 3)
        end
    end
})
Tabs.Teleport:CreateButton({ name = "緊急停止飛行", callback = StopTween })

--// 分頁 7：完整拳法 / 技能商店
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
    Tabs.Shop:CreateButton({ name = entry[1], callback = function() SafeInvoke(table.unpack(entry[2])) end })
end

--// 分頁 8：遠端抽果 / 透視調色
Tabs.StatsFruit:CreateButton({
    name = "遠端立即抽惡魔果實",
    callback = function() task.spawn(function() RollGachaFruit(false) end) end
})
State.ToggleControls["AutoRandomFruit"] = Tabs.StatsFruit:CreateToggle({ name = "自動定時遠端抽果實", default = false, callback = function(v) Config.AutoRandomFruit = v end })
State.ToggleControls["AutoFindFruit"] = Tabs.StatsFruit:CreateToggle({ name = "僅在有實體果實生成時自動飛去拾取", default = false, callback = function(v) Config.AutoFindFruit = v if not v then StopTween() end end })
State.ToggleControls["AutoStoreFruit"] = Tabs.StatsFruit:CreateToggle({ name = "自動將背包果實存入倉庫", default = false, callback = function(v) Config.AutoStoreFruit = v end })
Tabs.StatsFruit:CreateDivider()

State.ToggleControls["ESPFruit"] = Tabs.StatsFruit:CreateToggle({ name = "惡魔果實透視", default = false, callback = function(v) Config.ESPFruit = v end })
Tabs.StatsFruit:CreateColorPicker({ name = "惡魔果實透視顏色", default = Color3.fromRGB(255, 95, 95), callback = function(c) Config.ColorESPFruit = c end })
State.ToggleControls["ESPChest"] = Tabs.StatsFruit:CreateToggle({ name = "寶箱透視", default = false, callback = function(v) Config.ESPChest = v end })
Tabs.StatsFruit:CreateColorPicker({ name = "寶箱透視顏色", default = Color3.fromRGB(255, 215, 70), callback = function(c) Config.ColorESPChest = c end })
State.ToggleControls["ESPPlayer"] = Tabs.StatsFruit:CreateToggle({ name = "玩家透視", default = false, callback = function(v) Config.ESPPlayer = v end })
Tabs.StatsFruit:CreateColorPicker({ name = "玩家透視顏色", default = Color3.fromRGB(95, 205, 255), callback = function(c) Config.ColorESPPlayer = c end })
State.ToggleControls["ESPIsland"] = Tabs.StatsFruit:CreateToggle({ name = "海島透視", default = false, callback = function(v) Config.ESPIsland = v end })
Tabs.StatsFruit:CreateColorPicker({ name = "海島透視顏色", default = Color3.fromRGB(130, 255, 175), callback = function(c) Config.ColorESPIsland = c end })
Tabs.StatsFruit:CreateDivider()

Tabs.StatsFruit:CreateDropdown({
    name = "選擇自動加點屬性",
    options = { "近戰 (Melee)", "防禦 (Defense)", "刀劍 (Sword)", "槍砲 (Gun)", "惡魔果實 (Demon Fruit)" },
    default = "近戰 (Melee)",
    callback = function(v) Config.SelectedStat = StatMap[v] or "Melee" end
})
State.ToggleControls["AutoStats"] = Tabs.StatsFruit:CreateToggle({ name = "自動分配屬性點數", default = false, callback = function(v) Config.AutoStats = v end })
State.ToggleControls["NoFogLoop"] = Tabs.StatsFruit:CreateToggle({ name = "持續去霧與清除雨雪特效", default = true, callback = function(v) Config.NoFogLoop = v if v then ApplyNoFog() end end })
State.ToggleControls["AutoSafeMode"] = Tabs.StatsFruit:CreateToggle({ name = "殘血保命升空回血", default = false, callback = function(v) Config.AutoSafeMode = v if not v then State.IsHealing = false end end })
State.ToggleControls["WaterWalk"] = Tabs.StatsFruit:CreateToggle({
    name = "水上行走 (Water Walk)",
    default = false,
    callback = function(v)
        Config.WaterWalk = v
        if not v then
            local pad = Workspace:FindFirstChild("KANLINNIA_WaterPad")
            if pad then pad:Destroy() end
        end
    end
})
State.ToggleControls["InfiniteJump"] = Tabs.StatsFruit:CreateToggle({ name = "空中無限跳", default = false, callback = function(v) Config.InfiniteJump = v end })
Tabs.StatsFruit:CreateSlider({ name = "飛行移動速度", min = 80, max = 450, default = 310, callback = function(v) Config.TweenSpeed = v end })

--// 主自動化迴圈
local patrolIdx, lastQuestAcceptTick, lastPrepTick = 1, 0, 0
task.spawn(function()
    while State.Running do
        local ok = pcall(function()
            if isRollingFruit then return end
            if CheckAndHandleSafeMode() then return end
            if Config.AutoVolcanoEvent then RunAutoVolcanoEvent() return end
            if Config.AutoLeviathan5P then RunAutoLeviathan5P() return end
            if Config.AutoSailSea or Config.AutoFarmSea then RunAutoSailAndSeaFarm() return end

            -- 聖誕節活動邏輯
            if Config.XmasAutoKrampus then
                local boss = FindEnemyByNames({ "Krampus" })
                if boss then
                    SetStatus("聖誕活動：討伐 Krampus")
                    PerformCombatAttack(boss, nil, 10)
                    return
                end
            end

            if Config.XmasAutoGiftBox then
                local giftMob = FindEnemyByNames({ "Elf", "Gift", "Snowman", "Santa" }, 2500)
                if giftMob then
                    SetStatus("聖誕活動：擊殺節日敵人 " .. giftMob.Name)
                    PerformCombatAttack(giftMob)
                    return
                end
            end

            if Config.XmasAutoPresent then
                for _, obj in ipairs(Workspace:GetChildren()) do
                    if obj.Name:lower():find("present") or obj.Name:lower():find("gift") then
                        local p = GetModelPart(obj)
                        if p and GetDistance(p.CFrame) <= 2500 then
                            SetStatus("聖誕活動：飛往領取禮物 " .. obj.Name)
                            TweenTo(p.CFrame * CFrame.new(0, 3, 0))
                            if GetDistance(p.CFrame) <= 18 then TouchPart(p) InteractNearby(35) end
                            return
                        end
                    end
                end
            end

            if Config.XmasAutoDelivery then
                InteractNearby(45)
                ClickDialogueOptionIfVisible()
            end

            -- 1. 自動獵賞
            if Config.AutoBountyHunter then
                local hrp = GetHRP()
                if hrp then
                    local bestTarget, minD = nil, math.huge
                    for _, plr in ipairs(Players:GetPlayers()) do
                        if plr ~= LocalPlayer and not State.SkippedBountyTargets[plr.UserId] and plr.Character then
                            local tHrp = plr.Character:FindFirstChild("HumanoidRootPart")
                            local tHum = plr.Character:FindFirstChildOfClass("Humanoid")
                            local hasFF = plr.Character:FindFirstChildOfClass("ForceField") ~= nil
                            local sameTeam = (LocalPlayer.Team == plr.Team and tostring(LocalPlayer.Team) == "Marines")
                            if tHrp and tHum and tHum.Health > 0 and not hasFF and not sameTeam then
                                local d = (tHrp.Position - hrp.Position).Magnitude
                                if d < minD then minD = d bestTarget = plr end
                            end
                        end
                    end
                    if bestTarget and bestTarget.Character then
                        SetStatus("獵賞追擊目標：" .. bestTarget.DisplayName)
                        PerformCombatAttack(bestTarget.Character, nil, 2.0)
                    else
                        SetStatus("獵賞掃描中：目前無可攻擊玩家")
                    end
                end
                return
            end

            -- 2. 覺醒副本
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
                if GetDistance(sciCFrame) > 10 then
                    TweenTo(sciCFrame)
                else
                    StopTween()
                    SetAntiGravity(true)
                    if tick() - lastPrepTick >= 1.0 then
                        lastPrepTick = tick()
                        SafeInvoke("RaidsNpc", "Start")
                        InteractNearby(180)
                    end
                end
                return
            end

            -- 3. 龍族道場任務
            if Config.AutoDragonDojo then
                if not Sea3 then SetToggleState("AutoDragonDojo", false) return end
                local dojoPos = CFrame.new(5863.45, 1208.35, 872.60)
                if not GetActiveQuestText() then
                    SetStatus("龍族道場：前往道場接取任務")
                    if GetDistance(dojoPos) > 16 then TweenTo(dojoPos) return end
                    StopTween()
                    SetAntiGravity(true)
                    if tick() - lastPrepTick >= 1.3 then
                        lastPrepTick = tick()
                        InteractNearby(55)
                        ClickDialogueOptionIfVisible()
                        SafeInvoke("DragonDojo", "RequestQuest")
                        SafeInvoke("DojoTrainer", "RequestQuest")
                    end
                    return
                end
                local mob = FindEnemyByNames({ "Dragon Crew Warrior", "Dragon Crew Archer", "Hydra Enforcer", "Venomous Assailant" })
                if mob then PerformCombatAttack(mob) else TweenTo(CFrame.new(6709, 52, -1139)) end
                return
            end

            -- 4. 拳法 V2 / 血腥藝術材料刷取
            if Config.AutoFarmFightingStyleMat then
                local rec = FightingStyleRecipes[Config.SelectedFightingStyle]
                if rec then
                    SetStatus("刷取拳法材料：" .. Config.SelectedFightingStyle)
                    local mob = FindEnemyByNames(rec.mobs)
                    if mob then PerformCombatAttack(mob) else TweenTo(rec.pos) end
                end
                return
            end

            -- 5. 主線農等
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
                        if string.find(activeText, mName, 1, true) then valid = true break end
                    end
                end
                if valid then
                    State.QuestTryCount = 0
                elseif State.QuestTryCount < 4 then
                    if activeText and not valid then SafeInvoke("AbandonQuest") task.wait(0.2) end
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
                            if patrolIdx > #spawns then patrolIdx = 1 end
                        end
                    end
                end
                return
            end

            -- 6. 菁英怪 / 最近 / Boss / 材料 / 骨頭 / 蛋糕 / 海賊
            if Config.AutoEliteHunter or Config.AutoEliteLoop then
                local elite = FindEnemyByNames({ "Diablo", "Deandre", "Urban" })
                if elite then SetStatus("討伐精英怪：" .. elite.Name) PerformCombatAttack(elite) return end
                if not GetActiveQuestText() then SafeInvoke("EliteHunter") end
                if Config.AutoEliteLoop then
                    local q = GetCurrentQuestData()
                    local mob = FindEnemyByNames(q.mobs or { q.mob })
                    if mob then PerformCombatAttack(mob) end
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

            if Config.AutoFindFruit then
                local fruitObj, fruitHandle = FindSpawnedFruitOnMap()
                if fruitObj and fruitHandle then
                    SetStatus("發現實體果實，飛往拾取：" .. fruitObj.Name)
                    TweenTo(fruitHandle.CFrame)
                    if GetDistance(fruitHandle.CFrame) <= 22 then TouchPart(fruitHandle) end
                    return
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

--// 水上行走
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

--// ESP、屬性加點、見聞色、種族技與釣魚迴圈
local lastFishCastTick, lastBaitBuyTick, lastBobberY, lastKenTick, lastRaceTTick, lastV4YTick, lastNoFogTick = 0, 0, nil, 0, 0, 0, 0
local function IsKenActive(char)
    if not char then return false end
    if char:FindFirstChild("Highlight") or char:FindFirstChild("Ken") or char:FindFirstChild("Observation") then return true end
    for _, obj in ipairs(char:GetChildren()) do
        if obj:IsA("Highlight") or obj.Name:lower():find("ken") then return true end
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
                for _, obj in ipairs(Workspace:GetChildren()) do
                    if (obj:IsA("Tool") or obj:IsA("Model")) and (obj.Name:find("Fruit") or obj:GetAttribute("OriginalName")) then
                        if not Players:GetPlayerFromCharacter(obj.Parent) and obj.Parent ~= LocalPlayer.Backpack then
                            local part = GetModelPart(obj)
                            if part then
                                local k = "Fruit_" .. tostring(obj:GetDebugId())
                                validKeys[k] = true
                                UpsertBillboardESP(k, part, tostring(obj:GetAttribute("OriginalName") or obj.Name), Config.ColorESPFruit)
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
                        UpsertBillboardESP(k, chest, "寶箱", Config.ColorESPChest)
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
                            UpsertBillboardESP(k, pHrp, plr.DisplayName, Config.ColorESPPlayer)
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
                            UpsertBillboardESP(k, loc, IslandNames[loc.Name] or loc.Name, Config.ColorESPIsland)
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
                if CommE then pcall(function() CommE:FireServer("Ken", true) end) end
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
        if Config.AutoRandomFruit then pcall(function() RollGachaFruit(true) end) end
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

Notify(SCRIPT_TITLE, "V5.0 本地儀表板完整版已載入！", 5)
